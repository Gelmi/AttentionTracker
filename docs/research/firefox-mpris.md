# MPRIS do Firefox e atribuição de Mídia em segundo plano a domínio

Pesquisa para a issue #3. Pergunta: que metadados o Firefox expõe via MPRIS, se há uma instância por aba ou uma global, se dá para atribuir uma **Mídia em segundo plano** a um domínio só pelo MPRIS ou se é preciso combinar com `tab.audible` da extensão, e qual deve ser a fonte de verdade.

Fontes: código do Firefox (`mozilla-firefox/firefox`, branch `main`, consultado em 2026-12-01), Bugzilla, especificação MPRIS 2.2 e MDN. Observação ao vivo: Firefox 160.0 no niri desta máquina.

## 1. Uma instância por processo Firefox, não por aba

- O nome no barramento é `org.mpris.MediaPlayer2.firefox.instance` seguido do **nome único da conexão D-Bus**, com `:` e `.` trocados por `_`. Não é o PID. ([`MPRISServiceHandler.cpp` `SetServiceName`, L375–381, chamado em L414 com `g_dbus_connection_get_unique_name`](https://github.com/mozilla-firefox/firefox/blob/main/widget/gtk/MPRISServiceHandler.cpp#L375-L414)). Ao vivo: `org.mpris.MediaPlayer2.firefox.instance_1_378`, dono `:1.378`.
- Existe **um único** `MPRISServiceHandler` por processo pai. Ele mostra só o **controller principal** do `MediaControlService` ([`MediaControlService.cpp` `UpdateMainControllerInternal`, L410–441](https://github.com/mozilla-firefox/firefox/blob/main/dom/media/mediacontrol/MediaControlService.cpp#L410-L441)).
- Como o principal é escolhido: um controller (uma aba) vira principal quando passa a `Playing`. Se a aba principal sai, assume a anterior na lista. Uma aba em PiP ou tela cheia não perde o posto para uma aba comum ([mesmo arquivo, L195–222 e L333–353](https://github.com/mozilla-firefox/firefox/blob/main/dom/media/mediacontrol/MediaControlService.cpp#L195-L353)).
- Suporte a vários players (um por aba) é o [bug 1710229](https://bugzilla.mozilla.org/show_bug.cgi?id=1710229). Ele está aberto desde 2021 e ainda **ASSIGNED**: há patch WIP de 2025-11 ("per-tab MediaControlKeyManager"), mas nada entrou no `main`. A descrição do bug confirma o comportamento: com dois vídeos em abas diferentes, só um aparece no MPRIS.
- A especificação MPRIS só pede que cada instância extra use o nome base seguido de `.` e um identificador único ([MPRIS 2.2, "Bus Name Policy"](https://specifications.freedesktop.org/mpris/latest/)). O Firefox cumpre isso com uma instância por processo. Dois perfis abertos ao mesmo tempo geram duas instâncias.

## 2. Metadados expostos

Em `GetMetadataAsGVariant` ([L790–835](https://github.com/mozilla-firefox/firefox/blob/main/widget/gtk/MPRISServiceHandler.cpp#L790-L835)):

| Chave | Origem |
|---|---|
| `mpris:trackid` | Fixo, `/org/mpris/MediaPlayer2/firefox`. Não identifica a aba. |
| `xesam:title` | `MediaMetadata.title` da Media Session API. Sem Media Session, usa o título do documento ([`MediaStatusManager.cpp` `GetDefaultTitle`, L256–284](https://github.com/mozilla-firefox/firefox/blob/main/dom/media/mediacontrol/MediaStatusManager.cpp#L256-L284)). |
| `xesam:album`, `xesam:artist` | Media Session. Ficam vazios se o site não os definir. |
| `mpris:artUrl` | Arte copiada para um PNG local (`file://…/firefox-mpris/<pid>_N.png`). |
| `xesam:url` | **URI do documento de topo da aba**: `GetDocumentURI()` do `WindowGlobalParent` do browsing context de topo ([`GetUrl`, L286–307](https://github.com/mozilla-firefox/firefox/blob/main/dom/media/mediacontrol/MediaStatusManager.cpp#L286-L307)). |
| `mpris:length` | Duração vinda do `PositionState`, quando o site a informa. |

- `xesam:url` chegou no **Firefox 132** ([bug 1815783](https://bugzilla.mozilla.org/show_bug.cgi?id=1815783), "Show media URL on the virtual control interface (MPRIS)", commit `4a657340f5`, 2024-09). Como é a URL do documento de **topo**, um player embutido num iframe é atribuído à página que o contém. Para domínio, é isso que queremos.
- **Navegação privada:** `GetUrl` devolve string vazia, então `xesam:url` **não aparece**. O título passa a ser o genérico (`GetFallbackTitle`) e a Media Session é ignorada ([`GetCurrentMediaMetadata`, L544–560](https://github.com/mozilla-firefox/firefox/blob/main/dom/media/mediacontrol/MediaStatusManager.cpp#L544-L560)).
- `Identity` vale `"<vendor> <remotingName>"`. `DesktopEntry` vale o remoting name ([`InitIdentity`, L479–499](https://github.com/mozilla-firefox/firefox/blob/main/widget/gtk/MPRISServiceHandler.cpp#L479-L499)). Ao vivo: `Identity = "Mozilla org.mozilla.firefox"`, `DesktopEntry = "org.mozilla.firefox"`.
- `PlaybackStatus` é `Playing`, `Paused` ou `Stopped`. `Stopped` corresponde a não haver controller ([L547–556](https://github.com/mozilla-firefox/firefox/blob/main/widget/gtk/MPRISServiceHandler.cpp#L547-L556)).

Amostra ao vivo (`busctl --user get-property … Metadata`) com um vídeo do YouTube tocando:

```
"mpris:trackid" o "/org/mpris/MediaPlayer2/firefox"
"xesam:title"   s "TRABALHAR COM TI ME DEIXA EXAUSTO [...] | Tecnologia e Classe"
"xesam:artist"  as ["Tecnologia e Classe (TeClas)"]
"mpris:artUrl"  s "file:///home/gelmi/.mozilla/firefox/firefox-mpris/191634_7.png"
"xesam:url"     s "https://www.youtube.com/watch?v=NBid5GrVp_s"
```

## 3. Quando uma aba aparece (ou não) no MPRIS

- Só mídia **controlável** entra no MPRIS. Ficam de fora: `<video>`/`<audio>` com menos de **3 s** (pref `media.mediacontrol.eligible.media.duration.s = 3.0`, para excluir sons de notificação) e fontes `MediaStream`/WebRTC. PiP, tela cheia e streams ao vivo sempre entram ([`HTMLMediaElement.cpp` L8985–9015](https://github.com/mozilla-firefox/firefox/blob/main/dom/media/mediaelement/HTMLMediaElement.cpp#L8985-L9015); [`StaticPrefList.yaml`](https://github.com/mozilla-firefox/firefox/blob/main/modules/libpref/init/StaticPrefList.yaml)).
- A mídia só se registra quando fica **audível**. Mídia muda ou com volume 0 não se registra (`StartMediaControlKeyListenerIfNeeded`, L9017+).
- Áudio que vem só do Web Audio API ativa o controle apenas com `media.mediacontrol.webaudio.activation.enabled`. Essa pref vem ligada só no Nightly; nas versões estáveis, essas páginas **não aparecem** ([`MediaController.cpp` `ShouldActivateController`, L496–542](https://github.com/mozilla-firefox/firefox/blob/main/dom/media/mediacontrol/MediaController.cpp#L496-L542)).
- Depois de pausada, a aba continua controlada (`Paused`) por até **24 h** (`media.mediacontrol.stopcontrol.timer.ms = 86400000`). O controle termina quando a mídia acaba (`stopcontrol.aftermediaends`).

## 4. O lado da extensão (`tabs`)

- `tabs.Tab.audible`: "Indicates whether the tab is producing sound. However, the user will not hear the sound if the tab is muted (see the `mutedInfo` property)" ([MDN tabs.Tab](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/Tab)). Ou seja, uma aba silenciada pode ter `audible = true`. Para saber se o usuário ouve, é preciso olhar também `mutedInfo.muted`.
- `tab.url` e `tab.title` só vêm com a permissão `"tabs"` ou uma host permission correspondente (mesma página).
- `tabs.onUpdated` notifica mudanças de `audible`, `mutedInfo`, `url` e `title`, e aceita filtro `properties: ["audible", "mutedInfo", "url"]` ([MDN tabs.onUpdated](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/onUpdated)).
- A extensão vê **todas** as abas audíveis ao mesmo tempo, cada uma com sua URL, e não depende de Media Session nem do limite de 3 s. Em janela privada, ela só vê as abas se o usuário permitir a extensão em janelas privadas.

## 5. Atribuir Mídia em segundo plano a domínio só com MPRIS?

**Dá certo no caso comum.** Com uma aba tocando, fora da navegação privada e no Firefox ≥ 132, o host de `xesam:url` dá o domínio de topo diretamente. Não é preciso adivinhar pelo título.

**Falha nestes casos:**
1. **Duas ou mais abas tocando**: o MPRIS mostra só a principal, então a outra Mídia em segundo plano se perde (bug 1710229 continua aberto).
2. **Navegação privada**: não há `xesam:url` e o título é genérico.
3. Mídia com menos de 3 s, WebRTC/`MediaStream` e páginas só com Web Audio (no estável) nunca aparecem.
4. **Aba silenciada após começar a tocar**: o MPRIS continua `Playing`, embora nada seja ouvido.
5. **Não identifica a aba**: `mpris:trackid` é fixo e não há id de aba. Por isso não dá para cruzar o MPRIS com o Primeiro plano da extensão (por exemplo, para saber se a mídia está na aba ativa) sem comparar URLs.

## Recomendação

- **Fonte de verdade para Mídia em segundo plano vinda do Firefox: a WebExtension.** Para cada aba com `audible && !mutedInfo.muted`, há Mídia no domínio de `tab.url`. Use `tabs.onUpdated` filtrado por `audible`, `mutedInfo` e `url`, mais um snapshot com `tabs.query({audible: true})` no heartbeat. Não é Mídia em segundo plano quando a aba é a ativa da janela em foco, porque aí ela já é Primeiro plano.
- **O daemon ignora os players `org.mpris.MediaPlayer2.firefox.*`** (filtro pelo prefixo do nome ou por `DesktopEntry`). Isso evita contar duas vezes. O MPRIS continua sendo a fonte para os outros players do Linux (por exemplo Showtime e mpv), atribuídos à Entidade do app.
- Opcional: descartar trechos audíveis de menos de ~3 s, igual ao critério do Firefox, para não contar sons de notificação.
- Fallback aceitável: se a extensão não estiver rodando, o daemon pode usar o MPRIS do Firefox (`xesam:url`, ou a Entidade Firefox sem domínio se a URL faltar). Isso é uma degradação, não o caminho principal.
- Fica uma pergunta para o grilling: em janela privada, a extensão deve rodar e registrar o domínio, ou o Uso vira "Firefox sem domínio"?
