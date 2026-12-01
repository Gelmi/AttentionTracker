# Extensão Firefox MV3: comunicação com o daemon, ciclo de vida e assinatura

Pesquisa do ticket #4 (mapa #1). Pergunta: para uma extensão Firefox MV3 de uso pessoal que reporta a aba ativa e `tab.audible` ao daemon local,

1. HTTP em localhost ou native messaging (prós/contras, permissões, CSP)?
2. Como se comporta o background script no Firefox MV3 (event page, suspensão) quando os reportes são contínuos?
3. Como assinar e instalar permanentemente uma extensão pessoal no Firefox estável?

Fontes: MDN WebExtensions, extensionworkshop.com, código-fonte do Firefox (`mozilla-firefox/firefox`, branch `main`, lido em 2026-12) e do `web-ext`, além do Bugzilla. Quando uma afirmação vem só de código ou de bug, e não da documentação, isso está indicado.

---

## 1. Background no Firefox MV3: event page, não service worker

- No Firefox, o MV3 usa `background.scripts` (ou `background.page`). **`background.service_worker` não é suportado** (bug 1573659). Um manifesto com os dois campos funciona: o Firefox usa `scripts` e o Chrome usa `service_worker`. [MDN: manifest.json/background](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background)
- No MV3, `persistent` vale `false` por padrão, e **`persistent: true` é erro**. A página "pode ser descarregada da memória quando ociosa e recriada quando necessário". Os registros de listeners sobrevivem à descarga; as outras variáveis, não. [MDN: manifest.json/background](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background)
- O Firefox suporta event pages não persistentes desde a versão 106. Até a 105, elas rodavam como se fossem persistentes. [Extension Workshop: MV3 migration guide](https://extensionworkshop.com/documentation/develop/manifest-v3-migration-guide/)

### Quando a event page é suspensa

- A documentação diz apenas que os background scripts "unload after a few seconds of inactivity". [MDN: Background scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_scripts)
- No código, o tempo de ociosidade é a pref `extensions.background.idle.timeout`, com **padrão de 30 000 ms** e limites de 100 ms a 5 min. ([`parent/ext-backgroundPage.js`](https://github.com/mozilla-firefox/firefox/blob/main/toolkit/components/extensions/parent/ext-backgroundPage.js)). Cada chamada de API da extensão ao processo pai reinicia esse timer (`reason: "parentapicall"` em [`ExtensionParent.sys.mjs`](https://github.com/mozilla-firefox/firefox/blob/main/toolkit/components/extensions/ExtensionParent.sys.mjs)).
- Segundo o mesmo código, a suspensão **não acontece** quando:
  - há uma **porta de native messaging aberta** (`runtime.connectNative`) ou um `sendNativeMessage` ainda sem resposta. O comentário no código diz: *"extensions non-persistent background scripts with a nativeMessaging port still open or a sendNativeMessage request still pending an answer are exempt from being terminated when the idle timeout expires"*, no mesmo espírito da regra do Chrome MV3;
  - um listener ainda tem promessa pendente (isso adia a suspensão uma vez só);
  - há um StreamFilter ativo, ou o DevTools está anexado à extensão.
  ([`parent/ext-backgroundPage.js`](https://github.com/mozilla-firefox/firefox/blob/main/toolkit/components/extensions/parent/ext-backgroundPage.js), [`ExtensionParent.sys.mjs` `hasActiveNativeAppPorts`](https://github.com/mozilla-firefox/firefox/blob/main/toolkit/components/extensions/ExtensionParent.sys.mjs))
- Portas de `runtime.connect`/`sendMessage` comuns **não** seguram a página viva: *"Message ports cannot prevent an event page from shutting down."* [MDN: Background scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_scripts)

### Consequências para reportes contínuos

- **`setTimeout`/`setInterval` não sobrevivem à suspensão**: *"DOM-based timers, such as setTimeout(), do not remain active after an event page has idled. Instead, use the alarms API."* Um heartbeat de 5 s feito com `setInterval`, como o SPEC.md §4.3 propõe, não funciona em MV3 por HTTP. [MDN: Background scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_scripts)
- Para o `alarms`, a MDN documenta o mínimo de 30 s **só para o Chrome** e não diz qual é o piso no Firefox. Por isso, não convém contar com alarmes abaixo de 1 min sem testar antes. [MDN: alarms.create](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/alarms/create)
- Os listeners precisam ser registrados **de forma síncrona, no topo do script**, para que o evento acorde a página. Variáveis globais se perdem quando a página é suspensa; o estado deve ficar em `storage.session` ou `storage.local`. [MDN: Background scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_scripts)
- `tabs.onUpdated` aceita o filtro `properties: ["audible", "url", ...]` (o `"url"` existe desde o Firefox 88). Assim a página só acorda nas mudanças que interessam. [MDN: tabs.onUpdated](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/onUpdated)
- Se o processo de extensões cair, os scripts não persistentes só reiniciam quando algum listener for disparado. [MDN: Background scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_scripts)

Conclusão desta parte: com HTTP, a extensão precisa **reportar mudanças de estado** (evento → `fetch`), não fazer heartbeat. O daemon trata o último estado recebido como vigente até o próximo. Com native messaging e uma porta aberta, a event page fica viva na prática, e um heartbeat ou um canal bidirecional passam a ser viáveis.

---

## 2. Opção A: HTTP em `127.0.0.1`

**Permissões e CORS**
- Para fazer `fetch` sem as restrições de CORS, a extensão precisa de `host_permissions: ["http://127.0.0.1/*"]` (a regra não vale para content scripts). Sem essa permissão, o daemon tem que responder com cabeçalhos CORS. [MDN: host_permissions](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions)
- No MV3, as host permissions são tratadas como opcionais e o usuário pode revogá-las. Desde o Firefox 127, as que estão em `host_permissions` aparecem no prompt de instalação e são concedidas na hora. Até o 126, não eram. A MDN recomenda conferir com `permissions.contains`. [MDN: host_permissions](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions)
- Para ler `tab.url` (e daí o domínio), é preciso a permissão `tabs` ou uma host permission para os sites. [MDN: host_permissions](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions)

**CSP**
- A CSP padrão das páginas de extensão no MV3 é `script-src 'self'; upgrade-insecure-requests;`. Ela restringe scripts e não diz nada sobre `connect-src`. [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy)
- O `upgrade-insecure-requests` converte `http:` em `https:`, mas desde o Firefox 65 **não se aplica a loopback** (127.0.0.0/8, ::1). Bug 1447784, RESOLVED FIXED: *"Upgrade insecure requests should not be applied to potentially trustworthy loopback"*. [Bugzilla 1447784](https://bugzilla.mozilla.org/show_bug.cgi?id=1447784). Mesmo assim, use `127.0.0.1` em vez de `localhost`, porque o bug fala de endereços.

**Local Network Access (risco novo)**
- O Firefox está implantando prompts de Local Network Access, que pedem permissão quando uma origem acessa `localhost` ou a rede local. [SUMO: local network permissions](https://support.mozilla.org/en-US/kb/control-personal-device-local-network-permissions-firefox), [política `LocalNetworkAccess`](https://firefox-admin-docs.mozilla.org/reference/policies/localnetworkaccess/)
- Num bug fechado como WORKSFORME, um dev da Mozilla diz que requisições vindas de extensões *"should be given access to the local host resources without prompting"*. Não confirmei que isso chegou ao código ([Bugzilla 1984359](https://bugzilla.mozilla.org/show_bug.cgi?id=1984359)). No código de `nsHttpChannel::UpdateLocalNetworkAccessPermissions` não achei uma isenção explícita para principals de extensão. **Não verificado**: talvez apareça um prompt (uma vez, depois vira permissão permanente) ou o `fetch` seja bloqueado. Dá para contornar pela política `LocalNetworkAccess` (`SkipDomains`/`Enabled`).

**Prós**: é simples (fetch + servidor HTTP que o daemon já teria) e fácil de depurar com `curl`. Não precisa instalar nada fora do Firefox.
**Contras**:
- A event page dorme depois de cerca de 30 s, então não há heartbeat e o daemon não consegue mandar mensagens para a extensão.
- Qualquer processo local, e talvez páginas web (dependendo do LNA e do CORS), pode mandar POST para a porta. Por isso o daemon deveria exigir um token.
- O daemon não fica sabendo que o Firefox fechou; ele precisa deduzir isso pela janela no niri.
- Há o risco de LNA descrito acima.

---

## 3. Opção B: native messaging

**Mecânica** ([MDN: Native messaging](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging), [MDN: Native manifests](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_manifests))
- A extensão declara a permissão `"nativeMessaging"` (em `permissions` ou `optional_permissions`).
- O manifesto do host fica em `~/.mozilla/native-messaging-hosts/<name>.json` (por usuário) ou em `/usr/lib{,64}/mozilla/native-messaging-hosts/`. Os campos são `name`, `description`, `path` (absoluto no Linux), `type: "stdio"` e `allowed_extensions: ["<gecko.id>"]`.
- **Quem inicia o host é o Firefox**. Com `runtime.connectNative()`, o processo vive até `Port.disconnect()` ou até a página que conectou fechar. Com `sendNativeMessage()`, cada mensagem cria um processo novo. Quando a conexão fecha, o Firefox manda SIGTERM e, depois, SIGKILL.
- O formato é JSON UTF-8 com um prefixo de 32 bits (tamanho, na ordem de bytes nativa) em stdin/stdout. O limite é de 1 MB por mensagem do host para a extensão. O stderr vai para o console do navegador.
- A documentação não fala de Flatpak nem de Snap. Com o Firefox em Flatpak, o host não estaria no caminho padrão, mas isso não se aplica se o Firefox for o RPM do Fedora.

**Encaixe com o daemon `systemd --user`**: o Firefox sempre cria um processo filho próprio, então o host seria um **shim**, por exemplo o próprio binário do daemon com um subcomando `native-host`. O shim repassa as mensagens por um socket Unix ao daemon que já está rodando.

**Prós**
- **A porta aberta impede a suspensão da event page** (seção 1). Com isso a extensão pode ter heartbeat, o canal é bidirecional (o daemon pode pedir o estado atual depois de reiniciar) e o EOF no stdin do shim avisa na hora que o Firefox fechou ou que a extensão caiu.
- O canal é autenticado por `allowed_extensions`: só essa extensão consegue falar com o host. Não há porta TCP aberta, e CORS, CSP e LNA não entram em jogo.
**Contras**
- É preciso instalar mais um arquivo (o manifesto do host) e escrever o shim com framing de stdio.
- A depuração é um pouco mais chata.
- Depende de onde o Firefox está empacotado (Flatpak ou Snap complicam).

---

## 4. Assinatura e instalação permanente no Firefox estável

- No Firefox **release e beta**, toda extensão precisa ser assinada pela Mozilla. Só no **Developer Edition, Nightly e ESR** dá para desligar `xpinstall.signatures.required` e instalar sem assinatura, e mesmo assim a extensão precisa de um ID. [Extension Workshop: Signing and distribution overview](https://extensionworkshop.com/documentation/publish/signing-and-distribution-overview/)
- Para uso pessoal, o caminho é a distribuição **unlisted** (self-distributed): o AMO assina, mas a extensão não aparece publicamente. A assinatura pode levar **até 24 h**, ou mais se a extensão cair em revisão manual. [Signing and distribution overview](https://extensionworkshop.com/documentation/publish/signing-and-distribution-overview/)
- Comando: `web-ext sign --channel=unlisted --api-key=$AMO_JWT_ISSUER --api-secret=$AMO_JWT_SECRET`, com credenciais geradas no AMO. O `--channel` é obrigatório. Os metadados (`--amo-metadata`) só são exigidos na primeira versão **listed**. O `web-ext` 8 ou mais novo suporta submissão inicial e atualizações unlisted. [web-ext command reference](https://extensionworkshop.com/documentation/develop/web-ext-command-reference/), [Getting started with web-ext](https://extensionworkshop.com/documentation/develop/getting-started-with-web-ext/)
- **Em MV3, `browser_specific_settings.gecko.id` é obrigatório**: o `web-ext sign` só gera ID automaticamente para MV2 e, em MV3, falha com *"An extension ID must be specified in the manifest.json file."* ([`web-ext/src/cmd/sign.js`](https://github.com/mozilla/web-ext/blob/master/src/cmd/sign.js)). No código, o `.xpi` assinado é baixado para o `artifactsDir` (`downloadDir: artifactsDir`; o padrão é `./web-ext-artifacts`).
- **Novo desde 3 nov. 2025**: extensões novas precisam declarar `browser_specific_settings.gecko.data_collection_permissions`. Quem não coleta nada usa `"required": ["none"]`. A página não diz se a regra vale também para unlisted, nem se mandar dados a um daemon local conta como "transmissão". A definição cobre dados manipulados "outside the add-on or the local browser", então declarar alguma categoria (por exemplo, `browsingActivity`) é a leitura mais conservadora. [Extension Workshop: Firefox built-in data consent](https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/)
- Instalação: abra o `.xpi` assinado no Firefox ou use about:addons → "Install Add-on From File". A instalação é permanente. Cada versão nova precisa ser reassinada e reinstalada (ou servida por `update_url`). Durante o desenvolvimento, use `web-ext run` ou about:debugging (instalação temporária).

---

## Recomendação

1. **Native messaging, com o binário do daemon servindo de shim** (`daemon native-host` ↔ socket Unix ↔ daemon). Assim a extensão fica numa event page MV3 que a porta mantém viva, com canal bidirecional, sem porta TCP e sem o risco de LNA. A extensão abre a porta no `runtime.onStartup`/`onInstalled`, reconecta quando a porta cai e reporta **mudanças de estado** (aba ativa, `url`, `audible`), não amostras. O SPEC.md (§3.1 `localapi` em 127.0.0.1:19840 e heartbeats de 5 s via `setInterval`) deve ser revisto nesse ponto.
2. Mesmo assim, o protocolo deve ser **orientado a eventos e idempotente**: cada mensagem carrega o estado completo, e o daemon pede um snapshot (`tabs.query`) ao reconectar. Isso protege contra uma suspensão inesperada em versões futuras do Firefox.
3. Se for preferir HTTP pela simplicidade: use `127.0.0.1` (não `localhost`), `host_permissions: ["http://127.0.0.1/*"]`, reportes por evento sem timers, e um token no daemon. Antes de decidir, **teste o prompt de LNA** no Firefox atual.
4. Distribuição: `gecko.id` fixo + `data_collection_permissions` + `web-ext sign --channel=unlisted` (às vezes demora até 24 h) e instalação do `.xpi` por arquivo. Fica num `just` recipe junto ao instalador do manifesto do host em `~/.mozilla/native-messaging-hosts/`.
