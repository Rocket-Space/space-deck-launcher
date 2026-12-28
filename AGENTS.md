# Instrucciones para agentes — Space Deck Launcher (repo público)

Este repo NO contiene código de la app a propósito. Es solo el compilador:

- Contenido permitido: README corto («Actualizaciones Deck»), este
  AGENTS.md y `.github/workflows/ephemeral-build.yml`. Nada más.
- La compilación es EFÍMERA: el código llega en un ZIP temporal subido
  como draft release por `scripts/ephemeral-build.sh` desde el repo
  privado `Rocket-Space/gamedeck`; el workflow lo descomprime, compila
  (Rust + Gradle, mismo pipeline que el build.yml bueno), borra el draft
  y deja el APK como asset del draft `ephemeral-latest`.
- No compiles en local (regla del usuario): todo va por GitHub Actions.
- No hagas push de código de la app a este repo jamás. Los cambios de
  código viven en el repo privado; aquí solo se dispara el workflow.
- Firma con secrets del repo (`KEYSTORE_B64`, `KEYSTORE_PASSWORD`,
  `KEY_ALIAS`, `KEY_PASSWORD`): nunca subir la llave a git.
- Antes de lanzar CI, avisar al usuario (regla permanente).
