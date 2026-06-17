# Belegerfassung (C#/.NET)

Neuentwicklung des Barbuda-Beleg-Management-Systems (Erfassung, Prüfung und Freigabe von
Eingangsrechnungen) im **C#/.NET-10-Stack**: ASP.NET-Core-Backend + React-Frontend mit PostgreSQL.
**Stack-Variante** des Schwesterprojekts `belegerfassung` (Java/Spring) — gleiche Fachdomäne.

- Fachliche Anforderungen: [`belegerfassung-aufgabe/`](belegerfassung-aufgabe/)
- Setup-Entscheidungen (Archetyp, Features, Versionen): [`Project-Setup-Features.md`](Project-Setup-Features.md)
- Auth-/Keycloak-Details: [`.devcontainer/keycloak/README.md`](.devcontainer/keycloak/README.md)

Die Entwicklung läuft vollständig in einem **DevContainer** (compose-basiert). Lokal muss außer der
unten genannten Host-Umgebung nichts installiert werden (kein .NET SDK, Node, PostgreSQL etc.).

## Voraussetzungen auf dem Host (WSL2 / Windows 11)

- **Windows 11 mit WSL2** und einer Linux-Distro (Ubuntu). WSLg ist dort Standard und wird für den
  *headed* Browser-Modus (Playwright/browser-use sichtbar auf dem Windows-Desktop) gebraucht.
  Headless funktioniert auch ohne WSLg.
- **Docker** mit laufendem Daemon **in der WSL2-Distro** (Docker Desktop mit WSL-Integration oder
  Docker Engine direkt in der Distro). Der Daemon muss in WSL2 laufen, damit die WSLg-Pfade
  (`/tmp/.X11-unix`, `/mnt/wslg`) im Container ankommen.
- **VS Code** mit den Erweiterungen **Dev Containers** und **WSL**. Projekt aus dem WSL-Pfad heraus
  öffnen (`code .`).
  Alternativ die [`devcontainer`-CLI](https://github.com/devcontainers/cli): `devcontainer up --workspace-folder .`.
- **Git + SSH-Key** in der WSL-Home (`~/.ssh`), passend zum Remote (GitHub).

## Auschecken

Projektpfad-Konvention: `~/dev/<projektname>`.

```bash
cd ~/dev
git clone git@github.com:RalphEng/belegerfassung-csharp.git
code belegerfassung-csharp      # dann: „Reopen in Container“
```

### Host-Verzeichnisse, die vorhanden sein müssen

Der Container bindet diese Host-Pfade ein (siehe `.devcontainer/devcontainer.json` → `mounts`).
Fehlt ein Pfad, legt Docker stillschweigend ein **leeres** Verzeichnis an. Vor dem ersten Start
sicherstellen:

| Host-Pfad | Zweck | Anlegen |
|---|---|---|
| `~/dev/.claude-devcontainers/belegerfassung-csharp/.claude` | **Persistenter Claude-Code-State** (Settings, Login, History) pro Projekt — überlebt Container-Rebuilds | **automatisch** durch `initializeCommand`; manuell: `mkdir -p ~/dev/.claude-devcontainers/belegerfassung-csharp/.claude` |
| `~/.ssh` (read-only) | Git über SSH (Clone/Push) | muss mit deinem Key existieren |
| `~/.gitconfig` (read-only) | Git-Identität/Einstellungen | automatisch (leer) angelegt durch `initializeCommand`, falls nicht vorhanden |
| `/tmp/.X11-unix`, `/mnt/wslg` | WSLg-Sockets für headed Browser | unter WSL2 automatisch vorhanden |

> Der **Claude-State liegt bewusst außerhalb des Repos** (`~/dev/.claude-devcontainers/<projekt>/`),
> getrennt je Projekt.

> **NuGet-Cache:** liegt in einem **Docker-Named-Volume** (`belegerfassung-csharp-nuget-…`), nicht im
> Host-`~/.nuget`. Damit werden private Host-Feeds (`NuGet.config`) bewusst nicht in den Container
> gezogen; Pakete kommen aus nuget.org bzw. einer projekteigenen `nuget.config`.

### Optional

- `ANTHROPIC_API_KEY` als Host-Env setzen — wird durchgereicht und von `browser-use`
  (LLM-Web-Recherche) genutzt. Niemals committen.

## Was der Container bereitstellt

Toolchain: **.NET 10 SDK** + C#-Extensions (C# Dev Kit), Node 22 (fnm), Python 3.13 (uv), Playwright,
browser-use, Chrome, Claude Code. Begründung/Versionen: [`Project-Setup-Features.md`](Project-Setup-Features.md).

Services (docker-compose) und Ports (per VS Code geforwardet):

| Port | Service | Hinweis |
|---|---|---|
| 8080 | ASP.NET Core (Kestrel) | App-Code noch nicht angelegt |
| 8081 | Keycloak (OIDC) | Admin/Realm/Test-User s. [keycloak/README](.devcontainer/keycloak/README.md) |
| 5173 | Vite (React-Frontend) | App-Code noch nicht angelegt |
| 5432 | PostgreSQL 16 | DB `belegerfassung` |
| 8025 | Mailpit (Web-UI) | Test-Postfach |
| 1025 | Mailpit (SMTP) | Mailversand der App |

Beim ersten Start (`post-create.sh`) werden Claude Code installiert, auf DB/Keycloak gewartet und
die Browser (Playwright-Chromium, browser-use) geladen. Backend/Frontend/E2E-Schritte sind
*geguarded* und laufen erst, sobald das jeweilige Skelett (`backend/` mit `.sln`/`.csproj`,
`frontend/`, `e2e-tests/`) existiert.

## Browser-Automation (Playwright & browser-use)

- **Headless** funktioniert sofort.
- **Headed** (Fenster auf dem Windows-Desktop) braucht WSLg; `DISPLAY=:0` ist gesetzt.
- Schlägt der Chromium-Start im Container fehl, `chromiumSandbox: false` / `--no-sandbox` setzen
  (übliche Container-Praxis).

## Hilfsskripte

- `claude-yolo.sh` / `claude-yolo.bat` starten Claude Code mit `--dangerously-skip-permissions`
  (im Container auch als Alias `claude-yolo`). Nur im isolierten DevContainer verwenden.
