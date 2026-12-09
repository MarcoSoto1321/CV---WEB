# CLAUDE.md — Marco Soto CV web

Static site (HTML/CSS/JS, no build) served by nginx. Pushing to `main` triggers
GitHub Actions (build ARM64 image → GHCR) and ArgoCD deploys it. See `README.md`.

## Reglas obligatorias

1. **Cache-busting:** cada vez que se modifique `css/styles.css` o `js/main.js`,
   subir el número de versión en `index.html` (+1), si no, el navegador y
   Cloudflare siguen sirviendo el archivo viejo y los cambios no se ven:
   - `<link rel="stylesheet" href="css/styles.css?v=N" />`
   - `<script src="js/main.js?v=N"></script>`
   Cada archivo lleva su propio contador. Revisar el valor actual en `index.html`
   antes de subirlo.
2. **No hacer `git push` (ni commit) sin confirmación explícita de Marco.**
   Probar siempre primero en local (`python3 -m http.server 8000`).
3. **Mantener sincronizado el contenido del CV en 3 lugares:**
   - `index.html` (versión larga, con modales de detalle)
   - `../latex/cv_eng/main.tex`
   - `../latex/cv_es/main.tex`
   Tras cambiar los `.tex`, recompilar y copiar los PDFs a
   `assets/cv/marco-soto-cv-en.pdf` y `assets/cv/marco-soto-cv-es.pdf`.

## Notas

- Las entradas de experiencia usan `data-detail` + `<template class="detail-content">`
  (el modal se arma desde ese template).
- Los logros se redactan con hechos verificables; no inventar métricas.
