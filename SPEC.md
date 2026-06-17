# SPEC — Belegerfassung (C#/.NET-Neuimplementierung)

## Ziel

Neuentwicklung des Barbuda-**Beleg-Management-Systems** ("Belegerfassung") als eigenständige
Anwendung im **C#/.NET-Stack**.
Dieses Projekt ist die **Stack-Variante** zum Schwesterprojekt `belegerfassung` (Java/Spring): die
Fachdomäne ist identisch, nur die Technologie unterscheidet sich.
Die Software wird **neu** umgesetzt — keine Migration, keine Code-Übernahme.

## Technologie-Vorgabe

- **Backend:** C# / **ASP.NET Core** (.NET 10, LTS)
- **Frontend:** React
- **Persistenz:** relationale Datenbank (PostgreSQL)
- **Auth:** Keycloak (OIDC)

Der ursprüngliche Stack (.NET Framework 4.8, ASP.NET MVC, AngularJS 1.4, NHibernate, Spring.NET,
SQL Server) dient ausschließlich als **fachliche Referenz**, nicht als technische Vorlage.

## Fachlicher Umfang (Kurzfassung)

Erfassung, Verwaltung, Prüfung und Freigabe von Eingangsrechnungen (Belegen):

- PDF-Belegerfassung mit Vorschau und visueller Positions-Markierung (Y-Koordinaten)
- Zuordnung von Positionen zu Projektvorgängen, Kostenträgern, Kostenstellen, Buchungskonten und Prüfern
- Mehrstufiger Prüf-/Freigabe-Workflow (Vier-Augen-Prinzip)
- CSV-Export für ERP-Integration (ursprünglich Sage)
- Stornobuchungen mit Beleg-Verkettung (Predecessor)
- Duplikatserkennung
- E-Mail-Benachrichtigungen an Prüfer

Details, Domänenmodell, Workflows und Geschäftsregeln: siehe Referenz-Dokumente.

## Referenz-Dokumente

Die vollständigen Anforderungen, das Domänenmodell und die Workflows liegen unter
[`belegerfassung-aufgabe/`](belegerfassung-aufgabe/) (identisch mit dem Java-Schwesterprojekt).

## Abgrenzung / Offene Punkte

- Das Flowers-Subsystem (externe API-Integration) ist im Altsystem parallel und entkoppelt — ob
  es im ersten Umfang ist, ist offen.
- ERP-Zielsystem für den Export (Sage vs. generisch) ist zu klären.
- ORM-/Migrations-Strategie (z. B. EF Core + EF-Migrations vs. Dapper + eigenes Schema-Tooling) ist
  im Setup zu entscheiden.
