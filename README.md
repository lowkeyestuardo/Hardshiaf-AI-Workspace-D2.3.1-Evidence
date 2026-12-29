# HARDSHIAF D2.3.1 — Evidencia pública

**Estado:** `D2.3.1 — UX REFINED — OPENCODE SIMPLIFIED — MIND ADAPTIVE LEARNING — NEURAL VISUALIZATION — LOGO INTEGRATED — PRODUCTION NOT AUTHORIZED.`

Este repositorio contiene **solo evidencia binaria pública** de la entrega local HARDSHIAF D2.3.1:

| Carpeta | Contenido | Cantidad |
|---|---|---|
| `screenshots/` | Capturas reales de la app (22 secciones, estados Mind, OpenCode simplificado, diálogos, reinicio, apariencia, DPI 125 %/150 % y redimensionados) | 71 PNG |
| `before_after/` | Comparativas lado a lado D2.3.0 → D2.3.1 | 7 PNG |
| `docs/` | Guía imprimible de primeros pasos (4 páginas) | 1 PDF |
| `resources/` | Iconos oficiales HARDSHIAF (ICO multi-tamaño + PNG 512×512) | 2 archivos |

## Código, documentación y manifiesto

El código fuente completo, la documentación (`docs/D2_3_1_*.md`), los scripts de prueba/publicación, el manifiesto SHA-256 (`D2_3_1_SHA256_MANIFEST.txt`), la verificación de publicación y los índices están en el **Gist secreto** de la entrega:

- <https://gist.github.com/lowkeyestuardo/23ae30a872c1e30bf56c565cbd9c4129>

Empieza por `D2_3_1_GIST_INDEX.md` y `D2_3_1_README_START_HERE.md` dentro del Gist. El Gist incluye `D2_3_1_GIST_PUBLICATION_INDEX.txt` (mapa nombre plano → ruta original) y `D2_3_1_GIST_EXACT_BYTES_RECOVERY.json` (recuperación exacta de los archivos CRLF normalizados a LF por GitHub).

## Verificación

- Las capturas se generaron en un **perfil QA aislado** con datos de prueba (`test.invalid`, «Tienda QA D2.3.1»); no contienen datos del perfil real ni secretos. En el perfil QA la lista de sesiones de OpenCode se filtró a las sesiones de validación para no exponer sesiones personales.
- Los archivos de este repositorio se publican byte a byte desde el staging congelado; sus SHA-256 están en `D2_3_1_VALIDATION/SHA256_MANIFEST.txt` y en `D2_3_1_PUBLICATION_VERIFICATION.json` (Gist).
- No se publica: `.env`, tokens, contraseñas, claves privadas, direcciones de pago reales, `brand.json`, `settings.json`, `mind.sqlite3`, backups, perfiles QA ni `Hardshiaf.exe`.

## Ejecutable

`Hardshiaf.exe` (55.986.790 bytes, SHA-256 `426da34bcf275fff69f3c438275a42b03da922aa7f23255fa21264c944cb5d07`) se entrega en el paquete local `D2_3_1_DEVELOPMENT/dist_portable/Hardshiaf Workspace/`. No se publica como Release por el límite de 5 MiB por transferencia de la herramienta de navegador y la ausencia de `gh`/token; puede reconstruirse desde el código del Gist con `BUILD_PORTABLE.bat` e `INSTALL.md`.

## Enlaces rápidos

- Capturas: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.3.1-Evidence/tree/main/screenshots>
- Comparativas antes/después: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.3.1-Evidence/tree/main/before_after>
- Guía PDF: <https://raw.githubusercontent.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.3.1-Evidence/main/docs/README_PRIMEROS_PASOS.pdf>
- Iconos: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.3.1-Evidence/tree/main/resources>

`D2.3.1 — UX REFINED — OPENCODE SIMPLIFIED — MIND ADAPTIVE LEARNING — NEURAL VISUALIZATION — LOGO INTEGRATED — PRODUCTION NOT AUTHORIZED.`
