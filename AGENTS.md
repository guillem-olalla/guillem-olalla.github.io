# AGENTS.md: guillem-olalla.github.io

Portfolio técnico público de Guillem: fichas de arquitectura de sistemas reales. GitHub Pages publica la rama `main` desde la raíz, así que cada fusión sale a internet en el momento.

## Cómo se comprueba

- No hay build ni dependencias: `index.html` lleva estilos y script en el mismo archivo. Se ve en local con `python -m http.server 8000` desde la raíz, en http://localhost:8000.
- Un cambio se comprueba abriendo la página, no solo leyendo el diff: cada ficha, el pie con el enlace a `privacidad.html` y el ancho de móvil.
- CI, en cada PR: `pr-con-issue.yml`, el check obligatorio de issue y trailers, que exige el ruleset de `main`; y `html.yml`, con dos jobs. `html` falla si una página no es HTML válido o si un enlace interno o un ancla no existe (será obligatorio cuando el ruleset lo pida, guillem-olalla/AI-Brain#64). `enlaces externos (informativo)` avisa de las webs de fuera caídas y nunca bloquea.
- La parte de HTML válido, en local y antes del push: `npm ci --prefix .github/html --ignore-scripts && .github/html/node_modules/.bin/html-validate --preset recommended .`. Los enlaces, con lychee (la versión y los argumentos están en `html.yml`).
- Si html-validate se queja, se arregla la página; una regla solo se desactiva con su motivo escrito al lado.

## Qué no se toca

- **Es texto de cara afuera:** se escribe con el tono de Guillem, y cada ficha describe el sistema real, no una propuesta. Una cifra o una afirmación técnica se comprueba en el repo del sistema antes de publicarla.
- **Los repos de los sistemas son privados:** la página no enlaza a ninguno ni publica rutas, IPs, nombres de máquinas o datos de terceros.
- **`registrar-apps.html`** (guillem-olalla/AI-Brain#23 y guillem-olalla/AI-Brain#190) registra las GitHub Apps de brAIn desde su manifiesto, con los permisos exactos de su ADR: no se enlaza desde el portfolio, lleva `noindex` y una CSP sin red (solo el formulario a github.com). Solo lleva nombres y permisos de las Apps. Su CSP fija el sha256 del `<style>` y del `<script>`: si cambia uno, se recalcula (el comentario de la cabecera dice cómo) y se prueba en ancho de móvil.
- **`privacidad.html`** es la política de privacidad de la app OAuth de mailagent, que exige Google: no se borra ni se mueve, y su contenido tiene que coincidir con lo que hace mailagent.
- **El ruleset de `main`** lo administra Guillem.

## Issues

Las issues viven en guillem-olalla/AI-Brain: rama `<n>-slug` y trailers `Issue`, `Actor` y `Sesion` en cada commit. Abiertas sobre este repo: guillem-olalla/AI-Brain#49 (web de desarrollador que lo sustituye), guillem-olalla/AI-Brain#64 (check html obligatorio) y guillem-olalla/AI-Brain#210 (que las fichas no se queden atrás).
