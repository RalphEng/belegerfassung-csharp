# Keycloak (DevContainer)

OIDC-Provider für die lokale Entwicklung.
Service-Definition: [`../docker-compose.yml`](../docker-compose.yml) → Service `keycloak`.
Feature-Begründung und Versionsbindung: [`../../Project-Setup-Features.md`](../../Project-Setup-Features.md).

## Modus

`start-dev --import-realm` — eingebettete H2-DB, kein eigener DB-Service.
Der Realm wird bei jedem Container-Create aus `belegerfassung-realm.json` neu geseedet.

> Im Admin-Console vorgenommene Änderungen überleben einen Container-**Rebuild** nicht.
> Um sie dauerhaft zu machen: Realm exportieren und `belegerfassung-realm.json` ersetzen
> (`/opt/keycloak/bin/kc.sh export --dir /tmp/export --realm belegerfassung`).

## Zugänge (nur Entwicklung!)

| Zweck            | URL / Wert                                  |
|------------------|---------------------------------------------|
| Admin-Console    | http://localhost:8081 (admin / admin)       |
| Realm            | `belegerfassung`                            |
| Issuer (Browser) | http://localhost:8081/realms/belegerfassung |
| JWKS (Backend)   | http://keycloak:8081/realms/belegerfassung/protocol/openid-connect/certs |
| SPA-Client       | `belegerfassung-frontend` (public, PKCE S256) |

### Test-Benutzer

| Benutzer    | Passwort   | Realm-Rollen              |
|-------------|------------|---------------------------|
| `erfasser`  | `erfasser` | erfasser                  |
| `pruefer`   | `pruefer`  | pruefer                   |
| `admin-fach`| `admin`    | admin, erfasser, pruefer  |

## Doppelter Host (DevContainer-Besonderheit)

Der Browser erreicht Keycloak über den geforwardeten Host `localhost:8081`, das Backend
im Container über den Compose-Servicenamen `keycloak:8081`. Damit der Issuer (`iss`-Claim)
trotzdem stabil bleibt, ist konfiguriert:

- `KC_HOSTNAME=http://localhost:8081` — fixiert Frontend-/Issuer-URL.
- `KC_HOSTNAME_BACKCHANNEL_DYNAMIC=true` — Backchannel-/JWKS-URLs folgen dem internen Host.

**ASP.NET-Core-Resource-Server** deshalb mit getrennter `Authority` und `MetadataAddress`:
`Authority` ist der öffentliche Issuer (für den `iss`-Claim), `MetadataAddress` der intern
erreichbare Discovery-Endpunkt (der Backend-Container erreicht `localhost:8081` nicht).

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // Authority  -> Keycloak__Authority      = http://localhost:8081/realms/belegerfassung
        // Metadata    -> Keycloak__MetadataAddress = http://keycloak:8081/realms/.../.well-known/openid-configuration
        options.Authority = builder.Configuration["Keycloak:Authority"];
        options.MetadataAddress = builder.Configuration["Keycloak:MetadataAddress"];
        options.RequireHttpsMetadata = false; // nur Dev
        options.TokenValidationParameters.ValidIssuer = builder.Configuration["Keycloak:Authority"];
    });
```

`Keycloak__Authority`, `Keycloak__MetadataAddress` (sowie die generischen `OIDC_ISSUER_URI`/
`OIDC_JWK_SET_URI`) werden vom DevContainer als Env-Variablen gesetzt.
