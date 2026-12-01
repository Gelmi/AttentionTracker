# Rastreamento no Android atual (Pixel 9a)

Pesquisa do ticket #5 (mapa #1). Pergunta: no Pixel 9a stock, com o Android atual, como rastrear **Primeiro plano** e **Mídia em segundo plano**, se é preciso um ForegroundService e como disparar o sync ao chegar à rede de casa.

**Contexto da plataforma.** O Android 17 (API 37) é a versão estável atual. Ele chegou ao Pixel 9a em 16/06/2026, no build `CP2A.260605.012` ([9to5Google](https://9to5google.com/2026/06/16/google-android-17-pixel-launch/), [Droid Life](https://www.droid-life.com/2026/06/16/android-17-update-pixel-phones-download/)). Por isso as mudanças de comportamento consideradas aqui vão do Android 15 ao 17. O app é instalado por sideload e não passa pela Play Store, então valem só as regras do sistema operacional, não as políticas da Play.

---

## 1. `UsageStatsManager.queryEvents` para reconstruir o Primeiro plano

### Quais eventos usar

Fonte: [`UsageEvents.Event`](https://developer.android.com/reference/android/app/usage/UsageEvents.Event).

| Evento | Valor | O que diz a documentação |
|---|---|---|
| `ACTIVITY_RESUMED` | 1 | Uma Activity foi para o primeiro plano. Traz pacote e classe e é emitido **para cada Activity** (`onResume()`). |
| `ACTIVITY_PAUSED` | 2 | Uma Activity foi para o segundo plano (`onPause()`). |
| `ACTIVITY_STOPPED` | 23 | A Activity ficou invisível (`onStop()`). |
| `SCREEN_INTERACTIVE` / `SCREEN_NON_INTERACTIVE` | 15 / 16 | A tela ficou interativa ou deixou de estar (desligada, ou só em ambient display). |
| `KEYGUARD_SHOWN` / `KEYGUARD_HIDDEN` | 17 / 18 | O keyguard apareceu ("whether or not the screen is off") ou sumiu ("typically happens when the user unlocks"). |
| `DEVICE_SHUTDOWN` / `DEVICE_STARTUP` | 26 / 27 | O runtime desligou ou iniciou. |
| `FOREGROUND_SERVICE_START` / `_STOP` | 19 / 20 | Um FGS iniciou ou parou, com pacote e classe. |

`MOVE_TO_FOREGROUND` e `MOVE_TO_BACKGROUND` estão obsoletos desde a API 29. Eles foram substituídos por `ACTIVITY_RESUMED` e `ACTIVITY_PAUSED`, com os mesmos valores 1 e 2 ([fonte](https://developer.android.com/reference/android/app/usage/UsageEvents.Event)).

**Desligamento.** A documentação dá uma regra explícita: depois de um `DEVICE_SHUTDOWN`, todas as Activities e FGS devem ser tratados como parados, sem `ACTIVITY_STOPPED` explícito. O timestamp do `DEVICE_SHUTDOWN` é a **última vez que o banco foi persistido**, e os eventos entre ele e o desligamento real se perdem. Por isso, "any open events without matching close events between DEVICE_SHUTDOWN and DEVICE_STARTUP should be ignored because the closing time is unknown" ([fonte](https://developer.android.com/reference/android/app/usage/UsageEvents.Event)).

### Retenção

- A documentação de `queryEvents` diz que "Events are only kept by the system for a few days" ([UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager#queryEvents(long,%20long))).
- No AOSP (`UserUsageStatsService.reportEvent`), a lista de eventos só é gravada nas estatísticas **diárias** (`currentDailyStats.addEvent(event)`), e `queryEvents` consulta `INTERVAL_DAILY` ([AOSP](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/usage/java/com/android/server/usage/UserUsageStatsService.java)).
- Os arquivos diários são apagados depois de **10 dias** (`prune()` faz `mCal.addDays(-10)` em `INTERVAL_DAILY`), com teto de 100 arquivos diários ([AOSP `UsageStatsDatabase`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/usage/java/com/android/server/usage/UsageStatsDatabase.java)).
- `queryStats` junta o que está em disco com as estatísticas **em memória** do intervalo atual. Assim, eventos recentes aparecem na consulta sem esperar o flush para o disco ([AOSP](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/usage/java/com/android/server/usage/UserUsageStatsService.java)).

Na prática, há cerca de 10 dias de histórico de eventos. Um cliente que lê de forma incremental (a cada minutos ou horas) tem folga enorme. Se ficar mais de alguns dias sem rodar, perde dados.

### Tela desligada e bloqueio

- A partir do Android 11 (R), `queryEvents` **retorna `null`** se o usuário não está desbloqueado (`UserManager.isUserUnlocked()`). Isso vale para o período depois do boot e antes do primeiro desbloqueio, não para o keyguard comum ([fonte](https://developer.android.com/reference/android/app/usage/UsageStatsManager#queryEvents(long,%20long))). A consulta precisa tratar `null` e tentar de novo depois.
- Quando a tela desliga, os eventos `SCREEN_NON_INTERACTIVE` e `KEYGUARD_SHOWN` são registrados de forma independente do ciclo de vida da Activity. *Inferência:* na maioria dos casos a Activity do topo também recebe `PAUSED`/`STOPPED` quando o keyguard aparece, mas Activities com `showWhenLocked` e outros casos de borda existem. Por isso o reconstrutor deve **cortar qualquer intervalo de Primeiro plano em `SCREEN_NON_INTERACTIVE`/`KEYGUARD_SHOWN`** e só reabrir com um novo `ACTIVITY_RESUMED` depois de `KEYGUARD_HIDDEN`/`SCREEN_INTERACTIVE`.
- *Inferência:* como cada Activity gera seus próprios eventos, inclusive em multi-janela e PiP, o pareamento deve ser feito por **(pacote, classe)**. O Primeiro plano do pacote vale enquanto houver alguma Activity dele em estado RESUMED.

**Resposta (1).** Sim, `queryEvents` é confiável para reconstruir o Primeiro plano retroativamente com estas condições:

- parear `ACTIVITY_RESUMED` com `ACTIVITY_PAUSED`/`ACTIVITY_STOPPED` por classe;
- cortar os intervalos em tela desligada ou bloqueada;
- descartar intervalos abertos que atravessam `DEVICE_SHUTDOWN`;
- ler com frequência bem menor que 10 dias, guardando um cursor (timestamp do último evento lido) no Room.

---

## 2. `MediaSessionManager.getActiveSessions` via NotificationListenerService

### Acesso

- `getActiveSessions(ComponentName)` exige `MEDIA_CONTENT_CONTROL`, que é de sistema, **ou** que o app seja um notification listener habilitado e passe o `ComponentName` dele. Os controllers vêm "in priority order with the most important controller at index 0" ([MediaSessionManager](https://developer.android.com/reference/android/media/session/MediaSessionManager#getActiveSessions(android.content.ComponentName))).
- `addOnActiveSessionsChangedListener(listener, notificationListener[, handler])` segue a mesma regra e avisa quando a lista de sessões muda ([fonte](https://developer.android.com/reference/android/media/session/MediaSessionManager)).
- A API 37 adicionou `getActiveSessionsForPackage` e `addOnActiveSessionsForPackageChangedListener`, que também aceitam o listener de notificações ([fonte](https://developer.android.com/reference/android/media/session/MediaSessionManager)). Elas são úteis para filtrar por pacote, mas não são necessárias.

### Dados disponíveis por sessão

Fonte: [`MediaController`](https://developer.android.com/reference/android/media/session/MediaController).

- `getPackageName()` é o pacote dono da sessão. Ele vira a Entidade.
- `getPlaybackState()` traz o `PlaybackState` (estado, como `STATE_PLAYING`/`STATE_PAUSED`, posição e `lastPositionUpdateTime`) e pode ser `null`.
- `getMetadata()` traz `MediaMetadata` (título, artista etc.) e pode ser `null`.
- `getPlaybackInfo()` diz se a reprodução é local ou remota (cast).
- `registerCallback(Callback, Handler)` entrega `onPlaybackStateChanged`, `onMetadataChanged` e `onSessionDestroyed`.

### Confiabilidade

- **O que é detectado:** todo app que publica uma `MediaSession`. Isso inclui YouTube, players de música e podcast, e navegadores que expõem mídia web como sessão. No Android, o navegador é uma Entidade de pacote, o que combina com a decisão do mapa.
- **Limites:**
  - Um app que toca áudio **sem** publicar `MediaSession` fica invisível para esta API.
  - Uma sessão pode continuar "ativa" estando pausada, então o critério tem de ser `PlaybackState.state == STATE_PLAYING`, não a simples presença na lista.
  - Mídia remota (cast) aparece com `PlaybackInfo` remoto. A v1 precisa decidir se cast conta.
- **Mudança do Android 17:** o "background audio hardening" restringe apps que *tocam* áudio, focus ou volume em segundo plano ([behavior-changes-all 17](https://developer.android.com/about/versions/17/behavior-changes-all)). Ele não afeta quem só **observa** sessões, mas reforça que os players legítimos tocam em segundo plano com FGS `mediaPlayback` ([tipos de FGS](https://developer.android.com/develop/background-work/services/fgs/service-types)).
- **Sinal retroativo complementar (inferência):** `FOREGROUND_SERVICE_START`/`STOP` no `queryEvents` mostram quando o player manteve um FGS. Isso serve para preencher lacunas se o listener esteve fora do ar, mas não informa se a mídia estava tocando ou pausada.
- **Restrições do listener:** a classe não pode ser vinculada em aparelhos low-RAM até o Android Q, e o sistema ignora listeners de perfil de trabalho ([NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)). Nenhuma das duas se aplica aqui.

**Resposta (2).** Sim. Com o listener de notificações habilitado, dá para obter de forma confiável o **pacote**, o **estado de reprodução** (com transições por callback), os metadados (título) e o tipo local/remoto, desde que o app publique uma `MediaSession`. A Mídia em segundo plano é **ao vivo, não retroativa**: os intervalos precisam ser abertos e fechados pelo nosso processo a partir dos callbacks. Dá para cruzar com o Primeiro plano (vindo do `queryEvents`) para excluir os trechos em que o próprio app está na tela.

---

## 3. ForegroundService ou WorkManager + NotificationListener?

### O NotificationListenerService já mantém o processo vivo

No AOSP, o `ManagedServices`, que vincula os notification listeners, usa:

```java
return BIND_AUTO_CREATE | BIND_FOREGROUND_SERVICE | BIND_ALLOW_WHITELIST_MANAGEMENT;
```

Em `onBindingDied`, ele reagenda o `reregisterService` depois de `ON_BINDING_DIED_REBIND_DELAY_MS = 10000` (10 s) ([AOSP `ManagedServices`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/notification/ManagedServices.java)).

Ou seja, enquanto o acesso a notificações estiver concedido, o próprio `system_server` mantém o serviço vinculado, com importância de foreground service, e o religa se o processo morrer. *Inferência:* isso torna o listener um ótimo hospedeiro para o `OnActiveSessionsChangedListener` e os `MediaController.Callback`, sem notificação persistente.

Outros pontos sobre o listener:

- Os callbacks de `NotificationListenerService` rodam na main thread desde o Android N.
- Só é seguro operar depois de `onListenerConnected()`.
- `requestRebind(ComponentName)` é o único método permitido depois de `onListenerDisconnected()` ([fonte](https://developer.android.com/reference/android/service/notification/NotificationListenerService)).

### Restrições de FGS, caso se decida usar um

- Desde o Android 14, todo FGS precisa declarar um tipo e a permissão `FOREGROUND_SERVICE_<TIPO>` correspondente ([tipos de FGS](https://developer.android.com/develop/background-work/services/fgs/service-types)).
- **`dataSync` não serve para um serviço contínuo.** Com target ≥ 35 ele tem limite de **6 h a cada 24 h**, compartilhado entre todos os `dataSync` do app, e o timer só reinicia se o usuário trouxer o app ao primeiro plano. Depois disso vem `onTimeout()` e uma exceção se o serviço não parar ([behavior-changes-15](https://developer.android.com/about/versions/15/behavior-changes-15)). Ele também não pode ser iniciado a partir de `BOOT_COMPLETED` com target ≥ 35.
- **`specialUse`** é o tipo para "any valid foreground service use cases that aren't covered by the other types". Não tem pré-requisito em tempo de execução. O `<property android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE>` só é revisado pela Play, o que não importa no sideload ([tipos de FGS](https://developer.android.com/develop/background-work/services/fgs/service-types)). Se houver FGS, é esse o tipo.
- `shortService` dura cerca de 3 min. `connectedDevice` e `systemExempted` não se aplicam semanticamente ou exigem papéis especiais ([fonte](https://developer.android.com/develop/background-work/services/fgs/service-types)).
- Pela regra de início em segundo plano (target ≥ 31), um app pode iniciar FGS do background quando **"The user turns off battery optimizations for your app"**, além de casos como `BOOT_COMPLETED` e `MY_PACKAGE_REPLACED` ([restrictions-bg-start](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)). Com o app em "Sem restrição" de bateria, qualquer componente pode iniciar o FGS.

### WorkManager para o Primeiro plano e o sync

- O `PeriodicWorkRequest` tem intervalo mínimo de **15 min** ([define-work](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)). Como o Primeiro plano é reconstruído retroativamente com cerca de 10 dias de folga, isso basta.
- Android 16: o quota de execução de jobs passa a valer também para jobs iniciados com o app visível e para jobs que rodam junto com um FGS. Mesmo apps no bucket ACTIVE têm um quota "generoso" ([behavior-changes-all 16](https://developer.android.com/about/versions/16/behavior-changes-all)). Workers curtos (ler eventos, gravar no Room, mandar um POST) cabem com folga.
- Os buckets acima de FREQUENT podem ter a rede restringida em segundo plano ([UsageStatsManager, STANDBY_BUCKET_*](https://developer.android.com/reference/android/app/usage/UsageStatsManager)). *Inferência:* como o listener mantém o processo com importância de FGS e o app vai estar isento de otimização de bateria, o efeito prático deve ser pequeno. Ainda assim, vale medir.
- Android 17: há novos limites de memória por app, e a morte por esse motivo aparece como `REASON_OTHER` com `"MemoryLimiter:AnonSwap"` em `ApplicationExitInfo` ([behavior-changes-all 17](https://developer.android.com/about/versions/17/behavior-changes-all)). O processo deve ser leve.

**Resposta (3).** Para a v1, que só rastreia, **um FGS não é necessário**. O desenho é este:

- **NotificationListenerService**, mantido vivo e religado pelo sistema, hospeda o rastreador de Mídia em segundo plano.
- **WorkManager** periódico (≥ 15 min) faz a reconstrução incremental do Primeiro plano via `queryEvents` e o sync.

Pedir ao usuário o modo de bateria "Sem restrição" (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) continua recomendado, porque reduz a restrição de rede e de jobs e libera o início de FGS se for preciso mais tarde. Um FGS `specialUse` fica como plano B, para o caso de os testes mostrarem o listener sendo morto ou callbacks perdidos. Nunca usar `dataSync` para isso.

---

## 4. Disparar o sync ao entrar na rede de casa

### Mecanismos

- **`ConnectivityManager.registerNetworkCallback(NetworkRequest, PendingIntent)`:** "the request may outlive the calling application and get called back when a suitable network is found". O broadcast traz `EXTRA_NETWORK` e `EXTRA_NETWORK_REQUEST`, vai para um receiver do manifest ou registrado, e há limite de 100 requests por UID ([ConnectivityManager](https://developer.android.com/reference/android/net/ConnectivityManager)). É o gatilho mais direto para "conectou numa rede Wi-Fi", com `NetworkRequest` de `TRANSPORT_WIFI`, mesmo com o processo morto.
- **`registerNetworkCallback(NetworkRequest, NetworkCallback)`:** os callbacks valem "until either the application exits or `unregisterNetworkCallback`" ([fonte](https://developer.android.com/reference/android/net/ConnectivityManager)). Pode ser registrado no próprio processo do listener, que fica vivo.
- **WorkManager com constraint de rede:** `setRequiredNetworkType(NetworkType.UNMETERED)` (Wi-Fi) ou `CONNECTED`. O worker roda quando a constraint é satisfeita e é parado se ela deixa de valer ([define-work](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)). O trabalho acelerado (`setExpedited`) roda logo se houver quota e usa um quota mais restrito, baseado no standby bucket ([fonte](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)).

### Como saber que a rede é "a de casa"

- Ler o SSID exige permissão de localização. Sem ela, `WifiInfo.getSSID()` retorna `UNKNOWN_SSID` e `getBSSID()` retorna `"02:00:00:00:00:00"` ([WifiInfo](https://developer.android.com/reference/android/net/wifi/WifiInfo)). Para obter o `WifiInfo` com esses campos via `NetworkCapabilities`, é preciso um `NetworkCallback` com `FLAG_INCLUDE_LOCATION_INFO` ([ConnectivityManager](https://developer.android.com/reference/android/net/ConnectivityManager)), além da localização ligada. Isso é muita fricção para pouco ganho.
- *Recomendação (inferência):* não identificar a rede. Em qualquer rede Wi-Fi, ou qualquer rede, tentar alcançar o servidor (IP fixo na LAN ou nome) com timeout curto. Se responder, a rede é a de casa. Assim o código não depende de SSID nem de localização, e o cliente segue offline-first.

### Bloqueio novo no Android 17: permissão de rede local

- Com **target SDK 37**, o acesso à LAN fica **bloqueado por padrão**. Isso inclui TCP de saída, UDP e resolução `.local`, e vale para todas as APIs de rede, inclusive OkHttp. É preciso declarar e pedir em tempo de execução **`ACCESS_LOCAL_NETWORK`**, do grupo `NEARBY_DEVICES`. Sem a permissão, o TCP costuma dar **timeout** ([local-network-permission](https://developer.android.com/privacy-and-security/local-network-permission), [behavior-changes-17](https://developer.android.com/about/versions/17/behavior-changes-17)).
- Com target ≤ 36, a permissão é concedida implicitamente via `INTERNET`, e a documentação pede para **não** declará-la ([fonte](https://developer.android.com/privacy-and-security/local-network-permission)). Por ser sideload, dá para fixar `targetSdk = 36` e escapar disso, mas o mais limpo é usar target 37 e pedir `ACCESS_LOCAL_NETWORK` na tela de permissões.
- O DNS na porta 53 de um servidor local é isento ([fonte](https://developer.android.com/privacy-and-security/local-network-permission)).
- HTTP em texto puro: o Android 17 anuncia a futura descontinuação de `usesCleartextTraffic`. Para HTTP na LAN, usar um **network security config** que libere o domínio ou IP do servidor ([behavior-changes-all 17](https://developer.android.com/about/versions/17/behavior-changes-all)).

**Resposta (4).** Combinar dois mecanismos:

- Um `registerNetworkCallback(Wi-Fi, PendingIntent)` dispara um `OneTimeWorkRequest` acelerado, com constraint `CONNECTED`, que tenta o servidor. Alternativa equivalente: o mesmo callback registrado no processo do listener.
- Um `PeriodicWorkRequest` com constraint `UNMETERED` funciona como rede de segurança.

"Casa" é definido como "o servidor respondeu", não pelo SSID. Com target 37, pedir `ACCESS_LOCAL_NETWORK`, porque sem ela o sync falha por timeout de forma silenciosa.

---

## Recomendação

1. **Primeiro plano:** reconstruir retroativamente com `queryEvents`, usando um cursor persistido e um worker periódico de 15 min (e também a cada sync). O reconstrutor pareia `ACTIVITY_RESUMED` com `ACTIVITY_PAUSED`/`ACTIVITY_STOPPED` por (pacote, classe), corta em `SCREEN_NON_INTERACTIVE`/`KEYGUARD_SHOWN`, descarta intervalos abertos no `DEVICE_SHUTDOWN` e trata o retorno `null` antes do primeiro desbloqueio. A retenção é de cerca de 10 dias.
2. **Mídia em segundo plano:** um `NotificationListenerService` hospeda o `OnActiveSessionsChangedListener` e os `MediaController.Callback`. Um intervalo é aberto em `STATE_PLAYING` e fechado em qualquer outro estado ou em `onSessionDestroyed`. A Entidade é `getPackageName()`. Ao reconectar (`onListenerConnected`), ressincronizar o estado com `getActiveSessions`. Aceitar que apps sem `MediaSession` não são vistos.
3. **Sem ForegroundService na v1.** O sistema vincula o listener com `BIND_FOREGROUND_SERVICE` e o religa em 10 s se ele morrer. Pedir "Sem restrição" de bateria. Plano B: FGS `specialUse`, nunca `dataSync`, por causa do limite de 6 h/24 h.
4. **Sync:** um `NetworkCallback` de Wi-Fi via `PendingIntent` dispara trabalho acelerado, e um periódico `UNMETERED` serve de reserva. "Casa" significa que o servidor respondeu, sem SSID e sem localização. Com `targetSdk 37`, pedir `ACCESS_LOCAL_NETWORK` e configurar o network security config para HTTP na LAN.
5. **Permissões da tela de status:** Acesso de uso (`PACKAGE_USAGE_STATS`), Acesso a notificações, Dispositivos próximos/rede local (`ACCESS_LOCAL_NETWORK`) e isenção de otimização de bateria.
6. **Validar no aparelho antes de fechar o spec:** (a) se o listener sobrevive dias sem FGS; (b) a sequência real de eventos ao bloquear a tela com YouTube e navegador; (c) o comportamento com PiP e tela dividida.
