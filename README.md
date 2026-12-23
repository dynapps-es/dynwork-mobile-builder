# dynwork-mobile-builder

Builder **público** del iOS de **DynWork** (app móvil). Este repo **no contiene el código**: se trae el
commit del repo privado [`dynapps-es/dynwork-mobile`](https://github.com/dynapps-es/dynwork-mobile),
compila en un runner **macOS** (gratis solo en repos públicos) y lo sube a **TestFlight**.

Mismo modelo que el builder de la app inBuilt (`indawsodoo/instaladores-app-builder`): sirve para
publicar a TestFlight **sin un Mac físico**.

## Cómo funciona

1. El código privado se trae con `git init` + `git fetch` del sha/ref, mandando el token como cabecera
   `Authorization: Basic` **enmascarada** (nunca en la URL ni en `.git/config`).
2. Toda la lógica de build/firma/subida es del propio código traído: `bun script/testflight.ts`
   (`script/asc.ts` + `signing.ts` + `ios.ts`). Aquí solo se inyectan las credenciales y se invoca.
3. Se **reutiliza** la identidad de distribución del `.p12` (el workflow la convierte a los
   `distribution-key.pem` / `distribution.cer` que espera `signing.ts`), para no emitir un cert nuevo
   en cada run y agotar el límite de Apple.

## Disparo

- **A mano**: Actions → *iOS TestFlight (builder)* → *Run workflow* (`ref`, `sha`, `build_number`).
- **Automático**: `repository_dispatch` tipo `ios-testflight` desde el repo privado (p. ej. al crear un tag).

Nunca por push/commit — los minutos de macOS son caros.

## Secrets (environment `release`)

Son los **mismos items** del vault 1Password que usa el builder de inBuilt (DynWork e inBuilt comparten
el equipo Apple `9U2YABY5RU` y la misma `.p8` dynwork-testflight). El único valor propio de DynWork es su
`ASC_APP_ID`.

| Secret | Qué es |
|---|---|
| `SOURCE_READ_TOKEN` | PAT fine-grained de solo-lectura (Contents: read) sobre `dynapps-es/dynwork-mobile` |
| `ASC_KEY_P8_BASE64` | la API key `.p8` (dynwork-testflight) en base64 |
| `ASC_KEY_ID` | `RG46D4AWND` |
| `ASC_ISSUER_ID` | `1a722a11-ddda-4893-96f4-bbf8d559418c` |
| `ASC_TEAM_ID` | `9U2YABY5RU` |
| `ASC_APP_ID` | Apple ID numérico de DynWork en App Store Connect |
| `IOS_DIST_CERT_P12_BASE64` | el `.p12` de distribución INDAWS (9U2YABY5RU) en base64 |
| `IOS_DIST_CERT_PASSWORD` | la contraseña de ese `.p12` |
