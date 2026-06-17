# Project-Setup-Features für belegerfassung-csharp

## Archetyp

**E — Sonstiges / Hybrid**

Herleitung: Die Spec verlangt Backend in **C#/.NET 10 (ASP.NET Core)** und Frontend in **React**, mit
persistenter Speicherung. Der Blueprint-Entscheidungsbaum kennt kein .NET — kein A–D passt
(„Sonst → E"). C#/.NET zählt zu den „exotischen Toolchains" → Archetyp E, Feature-Set einzeln
zusammengestellt. Dies ist die **Stack-Variante** des Java-Schwesterprojekts `belegerfassung`
(Archetyp C); die Fachdomäne ist identisch.

## Hinweis: Blueprint-Lücke (Sonderfall nach CLAUDE.md)

Der Blueprint hat **kein .NET-Feature** und **keinen .NET-Toolchain-Pin** (`catalog/toolchains.md`
führt Java/Node/Python, nicht .NET). Daher wurden die Defaults **hand-gerollt** und hier begründet
dokumentiert. Konkretes Vorbild ist das bereits gebaute und verifizierte Java-Projekt
`~/dev/belegerfassung` (Goldstandard): die DevContainer-/Service-/Browser-Bausteine sind 1:1
übernommen, nur die Java→.NET-Schicht getauscht.
Ein wiederverwendbares Blueprint-Feature `dotnet-aspnetcore` (+ Toolchain-Pin) anzulegen, ist eine
**getrennte Wartungsaufgabe**, nicht Teil dieses Laufs.

## Review-Entscheidung

- **Umfang dieses Laufs:** infra-only — DevContainer + Docs + Keycloak/DB/Mailpit. **Kein App-Code**;
  die `dotnet`-Schritte in `post-create.sh` sind geguarded, bis ein `.sln`/`.csproj` existiert.
- **Datenbank:** PostgreSQL 16 (wie Java-Schwesterprojekt).
- **Frontend:** React (wie Java-Schwesterprojekt) — nur das Backend ist C#/.NET.
- **Authentifizierung:** Keycloak (OIDC); ASP.NET Core als Resource-Server.
- **.NET-Version:** 10 (LTS, Release 2025-11-11) — vom User vorgegeben.
- **Git-Remote:** `github-ralpheng` (siehe unten).

## Features

### Pflicht (Fundament — projektübergreifend)

- [X] devcontainer-foundation — DevContainer (compose-basiert, Service `app`), siehe DevContainer-Regel
  in `rules.md`. Hand-gerollt nach Java-Goldstandard.
- [X] claude-state-persistence — Host-Mount für persistenten `.claude`-State
  (`~/dev/.claude-devcontainers/belegerfassung-csharp/.claude`).
- [X] claude-code-runtime — Claude Code samt Laufzeit im Container (`post-create.sh`).
- [X] git-integration — SSH-/gitconfig-Mounts, `safe.directory`, git-delta, globales gitignore.
- [ ] repo-hygiene — `.gitignore`/`.editorconfig`/`.gitattributes` vorhanden (übernommen, für .NET angepasst).
- [ ] project-instructions — `CLAUDE.md` im Zielprojekt (noch offen).

### Stack-Default (.NET) — vorgeschlagen, noch nicht im Blueprint

- [X] dotnet-aspnetcore — .NET 10 SDK via `ghcr.io/devcontainers/features/dotnet:2` (`version: 10.0`),
  C#-Extensions `ms-dotnettools.csharp` + `ms-dotnettools.csdevkit`.
  Begründung: Stack-Vorgabe „C#/.NET 10". `dotnet`-CLI statt MSBuild-Direktaufruf (Archetyp-E-„situativ").
- [ ] aspnetcore-skeleton — ASP.NET-Core-Grundgerüst (App-Code, noch offen).

### Stack-Default (Node) — vorgeschlagen, noch nicht im Blueprint

- [X] react-frontend — React-App (Node 22 via fnm), getrenntes Frontend-Modul.
  Begründung: Stack-Vorgabe „React". (Skelett noch nicht angelegt — geguarded.)

### Archetyp-Default (Web mit DB) — vorgeschlagen, noch nicht im Blueprint

- [X] db-service — PostgreSQL 16 als docker-compose-Service (Healthcheck).
- [X] keycloak-auth — Keycloak 26.6.3 (OIDC), ASP.NET Core als Resource-Server
  (`Authority` + `MetadataAddress`). Realm/Rollen identisch zum Java-Projekt.
- [X] mailpit — lokaler SMTP-Test-Server für Prüfer-Benachrichtigungen.
- [ ] ef-core-postgres — EF-Core-Persistenz für das Domänenmodell (App-Code, noch offen).
- [ ] db-migrations — versionierte Schema-Migrationen (EF-Migrations) (App-Code, noch offen).
- [ ] file-storage — Ablage der PDF/PNG-Belegdateien (App-Code, noch offen).
- [ ] pdf-to-image — PDF→PNG-Konvertierung für die Belegvorschau (App-Code, noch offen).

### Opt-in, aktiviert

- [X] web-research — `browser-use` (LLM-Browser) via `uv`-Tool + Browser-Laufzeit unter WSLg
  (Chrome + Fonts + `uvx`, WSLg-Volumes, `shm_size`, `DISPLAY`). Aus dem Java-Goldstandard übernommen.
- [X] playwright-e2e — Playwright für E2E-Tests des React-Frontends (Chromium via
  `npx playwright install`, Modul `e2e-tests/` geguarded). Teilt die Browser-Laufzeit mit `web-research`.

### Opt-in, weiter verfügbar

- [ ] authoring-environment — VSCode-Autoren-Workspace (Archetyp F)
- [ ] document-conversion — Claude-Dokumenten-Skills Word/PDF/PPTX/XLSX (Archetyp F)

## Versionsbindungen

- **.NET 10 (LTS, Release 2025-11-11)** via DevContainer-Feature
  `ghcr.io/devcontainers/features/dotnet:2` (`version: "10.0"`). **Sonderfall:** im Blueprint/
  `catalog/toolchains.md` noch nicht gepinnt; per Recherche am 2026-06-17 als aktueller LTS bestimmt.
- Node.js 22 (LTS) via fnm (React-Frontend, Playwright).
- Python 3.13 via uv (Tooling, browser-use, ast-grep).
- PostgreSQL 16, Mailpit latest, Keycloak 26.6.3 als docker-compose-Services.
- browser-use `>= 0.12.9` (uv-Tool), Playwright latest (Chromium), Google Chrome stable.
- Claude-Plugin-Marktplätze: `anthropics/skills`, `trailofbits/skills`.

## Git-Remote

`github-ralpheng` → `git@github.com:RalphEng/belegerfassung-csharp.git`
(nur konfiguriert; **kein Push** durch den Generator — Blueprint-Regel).

## Nachtrag: DevContainer hand-gerollt nach Java-Goldstandard

Vorbild: `~/dev/belegerfassung` (Java/Spring, Archetyp C). Stack-agnostische Bausteine 1:1 übernommen
(uv+`uvx`, fnm/Node, zsh, Chrome+Fonts, git-delta, fzf, ast-grep, Keycloak-Realm, Postgres, Mailpit,
WSLg/`shm_size`, `post_install.py`-Logik). Getauschte Java→.NET-Schicht:

- **devcontainer.json:** Feature `java` → `dotnet:2 (10.0)`; `JAVA_HOME` raus, `DOTNET_CLI_TELEMETRY_OPTOUT`/
  `DOTNET_NOLOGO`/`ConnectionStrings__Default`/`Keycloak__Authority`/`Keycloak__MetadataAddress` rein;
  Extensions `redhat.java`/`vscode-java-pack`/`boot-dev-pack`/`lombok` → `ms-dotnettools.csharp`+`csdevkit`;
  `java.configuration.runtimes` → `dotnet.defaultSolution: disable`; `~/.m2`-Mount → NuGet-**Named-Volume**
  (`/home/vscode/.nuget/packages`; Named Volume statt Host-Bind, um Host-`NuGet.config`-Feeds zu vermeiden);
  Port-8080-Label „Spring Boot" → „ASP.NET Core".
- **docker-compose.yml:** `DB_URL: jdbc:...` → `ConnectionStrings__Default` (Npgsql-Format);
  `ASPNETCORE_HTTP_PORTS=8080`, `ASPNETCORE_ENVIRONMENT=Development`, `Keycloak__Authority`/
  `Keycloak__MetadataAddress` ergänzt.
- **Dockerfile:** `.m2` → `.nuget` (Cache-Verzeichnis); .NET kommt aus dem Feature, kein SDK-Install im Image.
- **post-create.sh:** Maven-`dependency:go-offline` → geguardetes `dotnet restore` (`*.sln`/`*.csproj`).
- **post_install.py:** gitignore-Patterns Java → .NET (`bin/`,`obj/`,…); Ownership-Fix `~/.m2` → `~/.nuget`.
- **keycloak/README.md:** Spring-`jwk-set-uri`-Beispiel → ASP.NET-`AddJwtBearer`-Beispiel
  (`Authority` + `MetadataAddress`).

## Nachtrag: Keycloak & Browser-Support

Identisch zum Java-Projekt übernommen (Realm `belegerfassung`, Rollen erfasser/pruefer/admin,
SPA-Client Redirect `localhost:5173`, Doppelhost via `KC_HOSTNAME`+`KC_HOSTNAME_BACKCHANNEL_DYNAMIC`;
Playwright + browser-use inkl. `uvx`-Fix). Details: [`.devcontainer/keycloak/README.md`](.devcontainer/keycloak/README.md).

Offene Hinweise:

- ASP.NET Core nutzt `Authority` (öffentlicher Issuer) + `MetadataAddress` (interner Discovery-Host)
  statt Spring-`jwk-set-uri` — App-Code dafür existiert noch nicht (Skelett offen).
- Der `db`-Service publisht **keinen Host-Port** (anders als der Java-Goldstandard): so laufen Java-
  und C#-Projekt parallel ohne 5432-Konflikt; intern `db:5432`, extern via VS-Code-forwardPorts.
- DevContainer im echten Bau **verifiziert** (2026-06-17, sauberer `devcontainer up`): .NET SDK
  **10.0.301**; Services app/db/mail/keycloak up (parallel zum Java-Projekt); Keycloak `UP` + Realm
  importiert; `dotnet restore` korrekt als „übersprungen"; Playwright (chromium-1228) + browser-use
  0.13.1 (chromium-1223) installiert; `uvx` vorhanden.
