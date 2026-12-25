# Revisión con skills · diciembre 2026

Proyecto: mapa interactivo (red neuronal) del pensum 1323 de Ingeniería Ambiental. Sitio estático de un solo archivo (`index.html`, d3 por CDN) más `tutorial.mp4`, publicado con GitHub Pages (`.nojekyll`). Repositorio **público**.

## Qué se revisó
- **Secretos y datos personales (prioridad 1):** búsqueda de claves, tokens, JWT, correos, cédulas y URLs de servicios en el árbol de trabajo (3 archivos). **No se encontró nada.** Los datos embebidos son el plan de estudios (cursos, prerrequisitos, RAG). No se revisó el historial completo (clon superficial, 1 commit).
- **Consola/red:** carga con Playwright (Chromium) sirviendo el sitio con `python3 -m http.server`.
- **Accesibilidad básica (criterios de `frontend-a11y`):** nombres accesibles en botones, `alt`, ids duplicados, landmarks, diálogo, desbordamiento en móvil (375 px), teclado en nodos (67 con `tabindex`).
- **Seguridad (guía `security-review`, sin ejecutar Strix ni escanear sitios en vivo):** recursos de terceros, uso de `innerHTML` (18 usos; los datos son constantes del propio archivo y hay función `esc`).

## Arreglos aplicados (`index.html`)
1. **d3 fijado y con SRI:** `d3@7` (versión flotante) pasó a `d3@7.9.0/dist/d3.min.js` con `integrity` sha384 y `crossorigin`. Evita que una versión nueva o un CDN comprometido ejecute código en la página.
2. **Video con ruta relativa:** `tutorial.mp4` en vez de la URL absoluta de `profejuanito.github.io`; funciona en local, en forks y si cambia el dominio.
3. **Landmark `<main>`:** el contenedor `#stage` es ahora `<main>` (mismos estilos, selectores por id).
4. **Diálogo del video:** `aria-modal="true"`.
5. **`<meta name="description">`** estándar (solo existía `claude:search`).

## Verificación real
Playwright con d3 servido localmente (el CDN estaba bloqueado en el entorno): el SRI se validó contra d3 7.9.0 (si el hash fallara, el mapa no cargaría).
- Antes: 67 cursos / 8 nodos / 66+4+135 aristas; sin `main`, sin meta description, sin `aria-modal`; video apuntando a github.io.
- Después: mismas cifras del mapa, `main`=true, meta=true, `aria-modal`=true, video `http://localhost:8801/tutorial.mp4`, **0 errores de consola**, sin desbordamiento horizontal a 375 px.
- No probado: carga real desde jsDelivr (red bloqueada aquí), reproducción del video, lector de pantalla, contraste con herramienta automática.

## Hallazgos no arreglados
| Severidad | Hallazgo |
|---|---|
| Media | `tutorial.mp4` pesa ~32 MB en el repo; cada cambio de video infla el historial. Considerar Git LFS o hospedarlo aparte. |
| Baja | El diálogo del video no atrapa el foco con Tab (Esc y botón de cierre sí funcionan). |
| Baja | Sin Content-Security-Policy (GitHub Pages no permite cabeceras; se podría usar `<meta http-equiv>`, pero hay `style` en línea y script en línea que obligarían a `unsafe-inline`). |
| Baja | Archivo único de ~226 KB con datos y lógica juntos: difícil de revisar; separar `datos.json` facilitaría auditar cambios académicos. |
| Info | No hay `README.md` ni `CLAUDE.md`. |

## Recomendaciones de automatización (`claude-automation-recommender`)
- **GitHub Action** al abrir PR: servir el sitio y ejecutar una prueba Playwright como la usada aquí (`window.__MAPA` con 67 cursos, 0 errores de consola).
- **Escaneo de secretos** (gitleaks) en PR, dado que el repo es público.
- **Dependabot/Renovate** no aplica (CDN); revisar la versión de d3 a mano 1–2 veces al año y regenerar el hash SRI.
- **Hook** local de Claude Code que avise al editar `index.html` si `window.__MAPA` cambia de cifras sin que el cambio sea académico.
- Un `README.md` breve con cómo servir y publicar.
