# SPEC: Attention Tracker Cross-Device (Linux + Android + Home Server)

> Fonte primária original. Decisões posteriores vivem no mapa do wayfinder (issue `wayfinder:map`), em `GLOSSARY.md` e em `docs/adr/`; em caso de conflito, eles prevalecem sobre este documento.

## 1. Visão Geral & Objetivos

Sistema pessoal e *self-hosted* de monitoramento e bloqueio de tempo de uso (estilo *StayFocused*) com **cota global unificada entre dispositivos**. O sistema contabiliza tanto o uso visual em primeiro plano quanto a reprodução de mídia em segundo plano (ex.: YouTube com tela desligada no celular ou em aba minimizada no computador).

---

## 2. Especificação Funcional

### 2.1. Conceitos do Domínio

* **Entidade (`entity_id`):** Identificador normalizado de um app ou domínio (ex.: `youtube.com`, `com.google.android.youtube`, `reddit.com`).
* **Grupo / Regra (`Rule`):** Agrupa uma ou mais entidades de plataformas diferentes sob um mesmo orçamento de tempo (ex.: Regra *"YouTube"* engloba `youtube.com` + `com.google.android.youtube`).
* **Modos de Rastreamento (`track_type`):**
  * `FOREGROUND`: Janela/aba/app visível e em foco no dispositivo (exclusivo: apenas 1 ativo por vez em cada dispositivo).
  * `BACKGROUND_MEDIA`: Reprodução de áudio ou vídeo ativa enquanto o app/aba não está em foco ou a tela está bloqueada (pode rodar simultaneamente a um app em `FOREGROUND`).

### 2.2. Funcionalidades Principais

1. **Orçamento Unificado Cross-Device:**
   * O tempo consumido no Linux e no Android é somado em tempo real no servidor. Se a cota diária de uma regra é de 60 minutos e 40 minutos são gastos no PC, restam 20 minutos no celular.
2. **Política de Mídia em Segundo Plano:**
   * Cada regra define um multiplicador de peso para segundo plano (`background_weight`):
     * `1.0`: Consome a cota normalmente (padrão).
     * `0.5`: Cada 2 minutos ouvindo em 2º plano consomem 1 minuto da cota (útil para podcasts).
     * `0.0`: Rastreia para fins de estatística, mas não bloqueia.
3. **Tipos de Restrição:**
   * **Cota Diária:** Limite total de minutos por dia, com horário de reset configurável (ex.: `04:00` da manhã).
   * **Janelas de Bloqueio (Schedule):** Bloqueio total em dias/horários específicos (ex.: Seg–Sex, `09:00–18:00`), independente de haver saldo na cota diária.
4. **Notificações e Enforcement (Bloqueio Ativo):**
   * **Aviso (`WARN`):** Quando restam ≤ 5 minutos, emite notificação nativa no dispositivo ativo.
   * **Bloqueio (`BLOCK`):**
     * *Primeiro Plano:* Exibe tela de bloqueio no navegador (Linux) ou *overlay* sobre o app (Android).
     * *Segundo Plano:* Envia comando de pausa (`Pause`) diretamente para a sessão de mídia ativa, interrompendo o áudio imediatamente.
5. **Modo Estrito (Anti-Burla):**
   * Impede aumentar limites, desativar regras ou alterar horários enquanto uma regra estiver em estado `BLOCK` ou dentro de uma janela restrita (exige *cooldown* de 15 minutos após solicitar desbloqueio).
6. **Operação Offline-First:**
   * Se o Home Server estiver inacessível, os clientes continuam registrando eventos localmente e aplicam bloqueios com base no último saldo conhecido + consumo local acumulado desde a última sincronização.

---

## 3. Arquitetura do Monorepo & Fluxo de IA

Todo o código, contratos de API e instruções para agentes de IA residem em um único repositório.

### 3.1. Estrutura de Diretórios

```text
attention-tracker/
├── AGENTS.md                       # Contexto global, regras de arquitetura e invariantes do sistema
├── SPEC.md                         # Este documento
├── justfile                        # Automação (codegen, testes, builds por módulo)
│
├── contracts/                      # Fonte Única da Verdade (Single Source of Truth)
│   ├── api-spec.yaml               # OpenAPI 3.1 (endpoints, schemas, enums)
│   └── domain-rules.md             # Regras matemáticas de merge de intervalos e reset diário
│
├── .agents/                        # Skills modulares para codificação assistida por IA
│   └── skills/
│       ├── backend-go/SKILL.md     # Convenções Go, SQLite WAL, deduplicação e testes
│       ├── linux-client/SKILL.md   # Regras D-Bus MPRIS, Wayland/X11 e WebExtension MV3
│       └── android-kotlin/SKILL.md # Regras UsageStatsManager, MediaSessionManager, Room, Compose
│
├── backend/                        # Servidor Central + Dashboard Web
│   ├── cmd/server/main.go
│   ├── internal/
│   │   ├── api/                    # Handlers gerados/validados pelo api-spec.yaml
│   │   ├── aggregator/             # Merge de heartbeats/intervalos e cálculo de cota
│   │   └── storage/                # Camada SQLite (migrations + queries)
│   └── web/                        # UI estática servida pelo binário (HTML + HTMX/Alpine)
│
├── client-linux/                   # Agente Desktop + Extensão de Navegador
│   ├── daemon/                     # Serviço systemd (Go)
│   │   ├── internal/window/        # Captura de janela ativa (Wayland/X11) e AFK
│   │   ├── internal/mpris/         # Escuta e controle D-Bus MPRIS (YouTube 2º plano)
│   │   └── internal/localapi/      # Servidor HTTP local (127.0.0.1:19840) para a extensão
│   └── extension/                  # WebExtension Manifest V3 (TypeScript)
│       └── src/
│           ├── background.ts       # Monitoramento de abas ativas e tab.audible
│           └── blocker.ts          # Bloqueio de página/DOM
│
└── client-android/                 # App Mobile Nativo
    └── app/src/main/java/dev/tracker/
        ├── tracking/
        │   ├── ForegroundTracker.kt      # UsageStatsManager (queryEvents)
        │   ├── BackgroundMediaTracker.kt # NotificationListener + MediaSessionManager
        │   └── BrowserUrlTracker.kt      # AccessibilityService (opcional para domínios)
        ├── enforcement/
        │   ├── BlockingOverlayActivity.kt # Tela de bloqueio (SYSTEM_ALERT_WINDOW)
        │   └── MediaPauser.kt            # Envia transportControls.pause()
        ├── data/                         # Room DB (cache offline) + Retrofit/Ktor
        └── sync/                         # WorkManager (sync periódico + checagem on-demand)
```

### 3.2. Estratégia de Contratos e Versionamento

* **Codegen Centralizado:** Alterações de API ocorrem primeiro em `contracts/api-spec.yaml`. O comando `just gen` gera automaticamente:
  * `structs` Go (`oapi-codegen`) para `backend/` e `client-linux/daemon/`.
  * Tipos TypeScript (`openapi-typescript`) para `client-linux/extension/`.
  * `data classes` Kotlin (`openapi-generator`) para `client-android/`.
* **Versionamento Independente por Tags:**
  * `backend/vX.Y.Z` → Gera binário Linux ARM64/AMD64 ou imagem Docker para o Home Server.
  * `linux/vX.Y.Z` → Gera binário do daemon + pacote `.zip`/`.xpi` da extensão.
  * `android/vX.Y.Z` → Gera APK assinado via CI.

---

## 4. Especificação Técnica por Componente

### 4.1. Contrato de Dados (`contracts/api-spec.yaml`)

#### Ingestão de Eventos: `POST /api/v1/events/batch`

```json
{
  "device_id": "linux-desktop-01",
  "events": [
    {
      "event_id": "uuid-v4",
      "entity_id": "youtube.com",
      "entity_type": "DOMAIN",
      "track_type": "BACKGROUND_MEDIA",
      "start_ts": 1732734000,
      "end_ts": 1732734180,
      "meta": { "title": "Podcast #102", "source": "firefox-mpris" }
    }
  ]
}
```

#### Consulta de Regras e Saldos: `GET /api/v1/rules/status`

```json
{
  "server_ts": 1732734200,
  "rules": [
    {
      "rule_id": "rule-youtube",
      "label": "YouTube",
      "targets": ["youtube.com", "com.google.android.youtube"],
      "limit_sec": 3600,
      "background_weight": 1.0,
      "effective_used_sec": 3360,
      "remaining_sec": 240,
      "status": "WARN"
    }
  ]
}
```

---

### 4.2. Componente 1: Backend Central (`backend/`)

* **Stack:** Go 1.23+, `chi` router, `modernc.org/sqlite` (sem CGO, facilita cross-compile), rede via **Tailscale / WireGuard**.
* **Schema SQLite (Modo `WAL` ativado):**
  * `devices (id TEXT PK, name TEXT, platform TEXT, last_seen_ts INT)`
  * `raw_events (event_id TEXT PK, device_id TEXT, entity_id TEXT, track_type TEXT, start_ts INT, end_ts INT)` — `event_id` garante idempotência em reenvios offline.
  * `usage_intervals (id INT PK, device_id TEXT, entity_id TEXT, track_type TEXT, start_ts INT, end_ts INT)` — intervalos consolidados.
  * `rules (id TEXT PK, label TEXT, daily_limit_sec INT, bg_weight REAL, reset_hour INT, strict_mode BOOL, schedule_json TEXT)`
  * `rule_targets (rule_id TEXT, entity_id TEXT, PRIMARY KEY(rule_id, entity_id))`
* **Algoritmo de Consolidação (`internal/aggregator`):**
  * Ao receber um lote, ordena por `start_ts`. Se dois intervalos possuem mesmo `(device_id, entity_id, track_type)` e `next.start_ts - prev.end_ts <= 10s`, mescla em um único registro (`prev.end_ts = max(prev.end_ts, next.end_ts)`).
  * Calcula consumo efetivo do dia: `effective_sec = sum(FOREGROUND) + sum(BACKGROUND_MEDIA) * bg_weight`.

---

### 4.3. Componente 2: Cliente Linux (`client-linux/`)

* **Daemon (`daemon/`):**
  * Roda como `systemd --user` service.
  * **Janela Ativa (`FOREGROUND`):**
    * *Wayland:* IPC nativo em Hyprland/Sway (`wlr-foreign-toplevel-management`) ou extensão D-Bus leve no GNOME/KDE.
    * *X11:* EWMH (`_NET_ACTIVE_WINDOW` + `WM_CLASS`).
  * **Ociosidade (AFK):** Consulta `org.freedesktop.ScreenSaver.GetSessionIdleTime()`. Se `idle > 60s` e não houver `BACKGROUND_MEDIA` ativo, suspende o rastreamento.
  * **YouTube em 2º Plano (`BACKGROUND_MEDIA`):**
    * Escuta sinais D-Bus `org.freedesktop.DBus.Properties.PropertiesChanged` em `org.mpris.MediaPlayer2.*`.
    * Quando `PlaybackStatus == "Playing"` e os metadados (`xesam:url` ou `xesam:title` + `Identity` do navegador) correspondem a uma entidade monitorada (ex.: YouTube), abre um intervalo `BACKGROUND_MEDIA`.
    * **Bloqueio:** Invoca `org.mpris.MediaPlayer2.Player.Pause()` via D-Bus quando o status da regra vira `BLOCK`.
* **WebExtension (`extension/` — Manifest V3):**
  * Monitora `tabs.onActivated`, `tabs.onUpdated` e a propriedade booleana `tab.audible` (detecta abas tocando áudio em segundo plano).
  * Envia *heartbeats* a cada 5s para `http://127.0.0.1:19840/heartbeat`.
  * Quando o daemon responde `status: "BLOCK"`, redireciona a aba para `moz-extension://.../blocked.html` (ou `chrome-extension://...`).

---

### 4.4. Componente 3: Cliente Android (`client-android/`)

* **Stack:** Kotlin, Jetpack Compose, Room (SQLite local), WorkManager, Ktor Client.
* **Permissões Obrigatórias:**
  * `PACKAGE_USAGE_STATS` (Acesso de Uso)
  * `BIND_NOTIFICATION_LISTENER_SERVICE` (Acesso a Notificações — necessário para ler `MediaSessionManager`)
  * `SYSTEM_ALERT_WINDOW` (Exibir sobre outros apps)
  * `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` (Manter `ForegroundService` vivo)
* **Rastreamento & Bloqueio:**
  1. **Primeiro Plano (`ForegroundTracker`):** Lê `UsageStatsManager.queryEvents()` em janelas incrementais pareando `ACTIVITY_RESUMED` e `ACTIVITY_PAUSED`.
  2. **YouTube em 2º Plano (`BackgroundMediaTracker`):**
     * Registra um `MediaSessionManager.OnActiveSessionsChangedListener`.
     * Para cada `MediaController` cujo `packageName` seja `com.google.android.youtube` (ou clientes/navegadores configurados), escuta `MediaController.Callback.onPlaybackStateChanged()`.
     * Sempre que `state == PlaybackState.STATE_PLAYING` e o pacote **não** estiver em `FOREGROUND` (incluindo tela desligada), cronometra `BACKGROUND_MEDIA`.
  3. **Enforcement (`MediaPauser` + `BlockingOverlayActivity`):**
     * Um loop leve (1s) no `ForegroundService` verifica `consumo_cache_local + consumo_servidor >= limit_sec`.
     * Ao atingir o limite: dispara `mediaController.transportControls.pause()` (corta o áudio com a tela apagada) e inicia `BlockingOverlayActivity` se o app estiver na tela.
  4. **Sincronização (`WorkManager`):**
     * Envia eventos do banco Room para `/api/v1/events/batch` a cada 15 min (com *retry* exponencial).
     * Ao detectar abertura de um app monitorado, executa fetch assíncrono em `/api/v1/rules/status` para atualizar o saldo local imediatamente.

---

## 5. Roadmap de Implementação (Sprints)

1. **Sprint 1 — Fundação do Monorepo & Backend Core:**
   * Criar estrutura de pastas, `AGENTS.md`, `contracts/api-spec.yaml` e `justfile`.
   * Implementar servidor Go + SQLite WAL com ingestão idempotente, deduplicação de intervalos e cálculo de saldo.
2. **Sprint 2 — Cliente Linux (Daemon + WebExtension):**
   * Implementar daemon Go com captura de janela ativa + listener D-Bus MPRIS (`Pause()` e `Playing`).
   * Implementar WebExtension MV3 monitorando `tab.audible` e tela de bloqueio local.
3. **Sprint 3 — Cliente Android (Tracking + MediaSession):**
   * Criar projeto Kotlin/Compose com Room e `ForegroundService`.
   * Implementar `UsageStatsManager` + `MediaSessionManager` (`BACKGROUND_MEDIA` e `transportControls.pause()`) + `BlockingOverlayActivity`.
4. **Sprint 4 — Dashboard Web & Modo Estrito:**
   * Construir UI web no backend para gestão de regras, visualização de timeline (`FOREGROUND` vs `BACKGROUND_MEDIA`) e trava de *Modo Estrito*.
