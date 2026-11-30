# Lector MD (mdreader-pwa)

PWA de un solo HTML, publicada en Vercel (mdreader.jhproyectos.com.ar). Repo público, licencia MIT.

## Mapa
- `index.html`: todo el lector. En orden: `<style>` principal; `<script>` con `TEXTOS` (textos de la interfaz es/en); la ayuda embebida en `#ayudaSrc-es` y `#ayudaSrc-en`; el `<script>` principal (documentos en `DOCS`, GitHub en `REPOS_GITHUB`, texto a voz con prefijo `voz` y constantes `VOZ_`).
- `ejemplo.md` / `example.md`: copias de la ayuda embebida; tienen que coincidir con `#ayudaSrc-es` / `#ayudaSrc-en`.
- `sw.js`: service worker; `VERSION` se sube con cada función nueva. Cachés: `lector-md-<VERSION>`, `lector-md-img-github`, `lector-md-voz` (Supertonic).
- `voz-worker.js`: voz mejorada offline (Supertonic 2) en un worker.
- `vercel.json`: encabezados y rewrite de `/share-target`.
- `docs/plans/`: planes por partes; las decisiones de arquitectura van en `DECISIONS.md`.

## Convenciones
- `index.html`, `ejemplo.md`, `example.md` y `README.md` usan CRLF: no editarlos con `sed -i` desde Git Bash.
- No hay Python ni Node en la PC: los scripts son PowerShell 5.1, guardados en UTF-8 con BOM.

Plan activo: docs/plans/voces-neuronales-azure/ (usar /next-task para avanzar)
