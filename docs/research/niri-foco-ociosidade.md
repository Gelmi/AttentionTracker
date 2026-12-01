# Foco e ociosidade no niri

Pesquisa do ticket #2. Pergunta: como o daemon Go obtém, em tempo real, a janela em Primeiro plano no niri, e como detecta ociosidade de input (desktop e notebook)?

Versão de referência: **niri v26.04** (a que roda na máquina; `niri --version` → `niri 26.04 (8ed0da4)`). As citações de código apontam para a tag `v26.04` de [YaLTeR/niri](https://github.com/YaLTeR/niri/tree/v26.04).

## 1. Janela em foco: IPC do niri (event stream)

### Protocolo

- O niri expõe um socket UNIX em `$NIRI_SOCKET`. O cliente escreve um `Request` JSON numa linha e lê um `Reply` JSON numa linha. `niri msg --json` é só um invólucro fino sobre esse socket, e o niri recomenda acessar o socket direto ([docs/wiki/IPC.md, "Programmatic Access"](https://github.com/YaLTeR/niri/blob/v26.04/docs/wiki/IPC.md); [niri-ipc/src/lib.rs, doc do módulo](https://github.com/YaLTeR/niri/blob/v26.04/niri-ipc/src/lib.rs)).
- Depois de `"EventStream"`, o niri **para de ler requests** naquela conexão e passa a escrever um `Event` JSON por linha. Para fazer consultas ao mesmo tempo é preciso uma segunda conexão ([lib.rs, linhas 7–9](https://github.com/YaLTeR/niri/blob/v26.04/niri-ipc/src/lib.rs#L7-L9)).
- Testado localmente, sem `niri msg`, só com o socket:

  ```
  → "EventStream"\n
  ← {"Ok":"Handled"}
  ← {"WorkspacesChanged":{"workspaces":[...]}}
  ← {"WindowsChanged":{"windows":[...]}}
  ← {"KeyboardLayoutsChanged":...}  {"OverviewOpenedOrClosed":...}  {"ConfigLoaded":...}  {"CastsChanged":...}
  ```

  Ou seja, ao conectar chega primeiro um **snapshot completo** (todas as janelas, cada uma com `is_focused`) e depois só deltas. `ConfigLoaded` "sempre" chega ao conectar ([lib.rs, `Event::ConfigLoaded`](https://github.com/YaLTeR/niri/blob/v26.04/niri-ipc/src/lib.rs#L1672-L1681)).
- Não precisa de biblioteca: em Go é `net.Dial("unix", os.Getenv("NIRI_SOCKET"))` + `bufio.Scanner` + `encoding/json`. Cada linha é um objeto com uma única chave (o nome da variante).

### Eventos relevantes para o Primeiro plano

Do enum `Event` ([lib.rs, linhas ~1570–1707](https://github.com/YaLTeR/niri/blob/v26.04/niri-ipc/src/lib.rs#L1570-L1707)):

| Evento | Uso no daemon |
|---|---|
| `WindowsChanged { windows }` | Snapshot inicial. Substitui todo o estado de janelas. |
| `WindowOpenedOrChanged { window }` | Janela nova **ou** mudança de título/app_id. "Se a janela está focada, todas as outras deixam de estar." |
| `WindowClosed { id }` | Remove a janela do mapa local. |
| `WindowFocusChanged { id: Option<u64> }` | **Evento principal.** `null` quando nenhuma janela tem foco. |
| `WorkspacesChanged` / `WorkspaceActivated` / `WorkspaceActiveWindowChanged` | Só se o workspace interessar (não interessa à v1). |
| `WindowFocusTimestampChanged` | **Não usar** para medir tempo: tem debounce para o Alt-Tab (ver abaixo). |

O servidor emite `WindowOpenedOrChanged` quando `title` ou `app_id` mudam ([src/ipc/server.rs, ~linhas 720–735](https://github.com/YaLTeR/niri/blob/v26.04/src/ipc/server.rs#L700-L790)), então trocas de aba no Firefox (que mudam o título) chegam como evento. Também há um caminho explícito que emite `WindowFocusChanged { id: None }` quando o foco some (mesmo arquivo, ~linha 781).

### Campos da janela (`struct Window`)

[lib.rs, linhas 1297–1337](https://github.com/YaLTeR/niri/blob/v26.04/niri-ipc/src/lib.rs#L1297-L1337): `id` (estável enquanto a janela existe, sem garantia de ser crescente), `title: Option`, `app_id: Option`, `pid: Option<i32>`, `workspace_id: Option`, `is_focused`, `is_floating`, `is_urgent`, `layout`, `focus_timestamp`.

Exemplo real (`niri msg --json focused-window`):

```json
{"id":98,"title":"(1) ... - YouTube — Mozilla Firefox","app_id":"org.mozilla.firefox","pid":191634,"workspace_id":5,"is_focused":true,...,"focus_timestamp":{"secs":30440,"nanos":219801008}}
```

- `app_id` é a chave natural da Entidade de janela (`org.mozilla.firefox`, `com.microsoft.VSCode`). `title` serve como fallback e para depuração. O domínio da aba ativa **não** vem daqui: o título do Firefox não traz o domínio, e isso é assunto da extensão.
- `focus_timestamp` usa o relógio monotônico e só atualiza após um debounce, "para que trocas rápidas não marquem janelas intermediárias como focadas recentemente" ([lib.rs, `focus_timestamp`](https://github.com/YaLTeR/niri/blob/v26.04/niri-ipc/src/lib.rs#L1329-L1336)). Por isso o daemon deve marcar o tempo com o **próprio relógio de parede** quando recebe `WindowFocusChanged`, e não usar esse campo.

### Quando o foco vira `null`

O foco de teclado é calculado em `update_keyboard_focus` ([src/niri.rs, ~linhas 1135–1245](https://github.com/YaLTeR/niri/blob/v26.04/src/niri.rs#L1135-L1280)). A prioridade é: diálogo de saída → **tela de bloqueio** → UI de screenshot → MRU (Alt-Tab) → layer-shell/overview/layout. Quando o foco sai de `KeyboardFocus::Layout`, a janela que tinha foco recebe `set_is_focused(false)` (mesmo trecho, ~linhas 1257–1263). Como o IPC lê `mapped.is_focused()`, o daemon recebe `WindowFocusChanged { id: null }` em todos estes casos:

- **sessão bloqueada** (`ext-session-lock`, por exemplo swaylock);
- **overview aberto** (`KeyboardFocus::Overview`, ~linha 1230);
- Alt-Tab (MRU) aberto, UI de screenshot, diálogo de saída;
- superfície layer-shell com foco exclusivo ou sob demanda (launcher, menu de barra).

Isso é inferido do código; não bloqueei a sessão para testar.

### Bloqueio e suspensão

- **Não existe evento de lock no IPC** (nenhuma variante de `Event` fala de lock ou idle; [lib.rs](https://github.com/YaLTeR/niri/blob/v26.04/niri-ipc/src/lib.rs#L1570-L1707)). O sinal efetivo no IPC é o foco virar `null`, como descrito acima.
- Sinal alternativo e explícito: quando roda como sessão, o niri seta a propriedade **`LockedHint`** da sessão no logind ([src/niri.rs, `update_locked_hint`, ~linhas 5958–6010](https://github.com/YaLTeR/niri/blob/v26.04/src/niri.rs#L5958-L6010)). Ela pode ser observada via D-Bus (`org.freedesktop.login1.Session.LockedHint`, `PropertiesChanged`). Localmente: `busctl get-property ... session/auto ... LockedHint` → `b false`.
- **Suspensão:** o niri não emite nada no IPC. O sinal canônico é `org.freedesktop.login1.Manager.PrepareForSleep(bool)` no barramento do sistema, o mesmo que o swayidle usa ([swayidle/main.c, `prepare_for_sleep`](https://github.com/swaywm/swayidle/blob/master/main.c)). Durante a suspensão o processo congela; ao acordar, a conexão de IPC continua viva.
- **Cuidado com relógio:** `CLOCK_MONOTONIC` "não conta o tempo em que o sistema está suspenso" ([clock_gettime(2)](https://man7.org/linux/man-pages/man2/clock_gettime.2.html)). Intervalos devem ser gravados com hora de parede (UTC) e fechados em `PrepareForSleep(true)`, sem depender de duração monotônica.
- Se o niri reiniciar, o socket fecha (EOF): o daemon reconecta e reprocessa o snapshot.

### Estabilidade

A saída JSON "deve permanecer estável" (campos e variantes não são renomeados, campos obrigatórios não são removidos), mas **novos campos e variantes serão adicionados**, então o cliente precisa ignorar o que não conhece ([IPC.md, "Backwards Compatibility"](https://github.com/YaLTeR/niri/blob/v26.04/docs/wiki/IPC.md)). As atualizações do stream nem sempre são atômicas entre si (mesma página).

## 2. Ociosidade de input: `ext-idle-notify-v1`

### O niri implementa, inclusive a v2

- O niri usa o `IdleNotifierState` do Smithay ([src/niri.rs, linha ~2301](https://github.com/YaLTeR/niri/blob/v26.04/src/niri.rs#L2301); [src/handlers/mod.rs, linhas 517–520](https://github.com/YaLTeR/niri/blob/v26.04/src/handlers/mod.rs#L517-L520)), fixado no commit `ff5fa7df` do Smithay ([Cargo.toml](https://github.com/YaLTeR/niri/blob/v26.04/Cargo.toml#L28-L32)). Nesse commit o global é anunciado na **versão 2** e trata `GetInputIdleNotification` ([smithay idle_notify/mod.rs @ff5fa7df, linhas 119 e 301](https://github.com/Smithay/smithay/blob/ff5fa7df392cecfba049ffed55cdaa4e98a8e7ef/src/wayland/idle_notify/mod.rs#L119)).
- Protocolo ([ext-idle-notify-v1.xml](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/staging/ext-idle-notify/ext-idle-notify-v1.xml)):
  - `get_idle_notification(timeout_ms, seat)` (v1) **respeita inibidores**: se algum cliente tem um `zwp_idle_inhibitor_v1`, o `idled` não chega.
  - `get_input_idle_notification(timeout_ms, seat)` (desde a v2) **ignora inibidores**: "só input do usuário, como teclado ou mouse, conta como atividade".
  - Eventos: `idled` (depois de ≥ timeout sem input) e `resumed` (input voltou; o timer reinicia).
- **Para nós isso importa muito.** No niri, a inibição vale quando há uma superfície inibidora visível ou um inibidor via `org.freedesktop.ScreenSaver` ([src/niri.rs, `refresh_idle_inhibit`, ~linhas 3993–4005](https://github.com/YaLTeR/niri/blob/v26.04/src/niri.rs#L3993-L4005)). O Firefox tocando vídeo inibe. Com a v1, um YouTube em foco deixaria o daemon **cego para a ociosidade**. A regra decidida ("3 min sem input encerra o Primeiro plano, exceto se a Entidade em foco toca mídia") pede ociosidade de input pura, e a exceção de mídia fica com o próprio daemon. Isso é exatamente a `get_input_idle_notification`.
- O que conta como atividade: todo `InputEvent` menos `DeviceAdded`/`DeviceRemoved` ([src/input/mod.rs, `should_notify_activity`, ~linha 4568](https://github.com/YaLTeR/niri/blob/v26.04/src/input/mod.rs#L4568-L4573)). Isso inclui teclado, mouse, touchpad, tablet e switches (tampa do notebook). Com os monitores desligados, só o input que os religa conta (~linhas 125–139). Ao desbloquear a sessão, o niri chama `notify_activity()` ([handlers/mod.rs, ~linha 471](https://github.com/YaLTeR/niri/blob/v26.04/src/handlers/mod.rs#L460-L472)).
- **Fim retroativo:** quando `idled` chega, a última entrada foi há cerca de `timeout` antes (o protocolo garante "pelo menos" o timeout). O daemon fecha o Primeiro plano em `agora − 180 s`, como decidido no mapa.

### Opções em Go

| Opção | Situação | Avaliação |
|---|---|---|
| **[rajveermalviya/go-wayland](https://github.com/rajveermalviya/go-wayland)**: cliente Wayland em Go puro, sem cgo | **Arquivado** (último push em jan/2023). Traz `staging/ext-idle-notify-v1` gerado, mas **só a v1** (`GetIdleNotification`; não tem `GetInputIdleNotification`). Inclui o gerador `cmd/go-wayland-scanner`. | Viável: gerar a binding v2 a partir do XML oficial com o scanner e versionar o arquivo gerado no repo (cerca de 200 linhas). O núcleo `client` (wl_display/registry/seat) é pequeno e estável. Forks recentes existem (por exemplo [MatthiasKunnen/go-wayland](https://github.com/MatthiasKunnen/go-wayland)). |
| cgo + libwayland-client | Exige toolchain C e headers. | Funciona, mas complica o build. Desnecessário. |
| Processo auxiliar **swayidle** | v1.9.1 (out/2026). Usa a v2 se disponível, **mas os `timeout` comuns pedem `obey_inhibitors=true`** ([main.c, `register_timeout` e chamadas, ~linhas 578–615](https://github.com/swaywm/swayidle/blob/master/main.c)), então caem no `get_idle_notification`, que respeita inibidores. | **Inadequado:** com vídeo tocando, nunca dispara. Além disso, é mais um processo para supervisionar. |
| `logind IdleHint` | Depende de alguém setá-lo (o swayidle faz isso com `idlehint`). | Indireto e com o mesmo problema dos inibidores. |

Vários projetos Go já falam `ext_idle_notifier_v1` direto (busca de código no GitHub), o que confirma que o caminho em Go puro é comum.

### Desktop vs notebook

Não há diferença de mecanismo: o mesmo niri, o mesmo `$NIRI_SOCKET` e o mesmo `ext-idle-notify` no `wl_seat`. O notebook só acrescenta a **suspensão** como caso frequente (tampa → logind suspende). Ela é tratada com `PrepareForSleep` (fechar intervalos) e, de quebra, gera `idled`/`resumed`. Detalhe: o daemon precisa rodar dentro da sessão gráfica (por exemplo, serviço `systemd --user` ligado a `graphical-session.target`) para ter `WAYLAND_DISPLAY` e `NIRI_SOCKET`.

## Recomendação

1. **Foco:** o daemon abre uma conexão própria ao `$NIRI_SOCKET`, manda `"EventStream"` e mantém um mapa `id → {app_id, title}` a partir de `WindowsChanged`, `WindowOpenedOrChanged` e `WindowClosed`. O Primeiro plano muda em `WindowFocusChanged`, e em `WindowOpenedOrChanged` da janela focada quando o título muda. `id: null` encerra o Primeiro plano (cobre lock, overview e launchers). Hora de parede, decodificação tolerante a variantes desconhecidas, reconexão com backoff. Sem biblioteca.
2. **Ociosidade:** binding Wayland em Go puro, gerada com `go-wayland-scanner` a partir do `ext-idle-notify-v1.xml` **v2** e versionada no repo, usando **`get_input_idle_notification(180000)`** (ignora inibidores). `idled` encerra o Primeiro plano em `agora − 180 s`, salvo a exceção de mídia, que o daemon decide (via MPRIS, outro ticket); `resumed` reabre conforme o foco atual. **Sem processo auxiliar** (o swayidle respeita inibidores e falharia com vídeo).
3. **Lock e suspensão:** assinar o logind no barramento do sistema ([godbus/dbus](https://github.com/godbus/dbus)): `PrepareForSleep` fecha todos os intervalos abertos antes de dormir. `LockedHint` é um cinto de segurança opcional além do foco `null`.
4. Se a v2 do idle-notify não estiver disponível (versão anunciada < 2), cair para a v1 e registrar um aviso. No niri atual isso não acontece.
