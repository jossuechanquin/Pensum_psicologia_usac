# Mapas de Cursos · Escuela de Ciencias Psicológicas (USAC)

Portal estático (GitHub Pages) que ofrece, como menú, la Licenciatura en Psicología,
sus 4 especialidades y las 5 carreras técnicas, cada una con su **mapa de cursos
interactivo**. Incluye contador de **visitas**, de **descargas** y detección del
**país** del visitante.

## Estructura
```
index.html                  Página principal (el menú)
assets/                     Logos
mallas/                     Los 10 mapas (.html interactivo + .pdf)
Mallas_Psicologia_USAC.zip  Paquete con las 10 carreras (html+pdf+png)
```

## 1) Publicar en GitHub Pages (gratis)
1. Crea un repositorio nuevo en GitHub (ej. `mapas-psicologia`).
2. Sube **todo el contenido de esta carpeta** (index.html, assets/, mallas/, el .zip).
   - Por web: "Add file" → "Upload files" → arrastra todo → "Commit".
   - O por consola: `git init && git add . && git commit -m "sitio" && git branch -M main && git remote add origin URL_DEL_REPO && git push -u origin main`
3. En el repo: **Settings → Pages**.
4. En "Build and deployment" → **Deploy from a branch** → Branch: **main** / carpeta **/(root)** → **Save**.
5. En 1–2 minutos tu sitio estará en: `https://TU_USUARIO.github.io/mapas-psicologia/`

> Si prefieres, puedes mover todo a una subcarpeta `docs/` y elegir esa carpeta en Pages.

## 2) Contadores (visitas y descargas)
Usan **countapi.mileshilliard.com** (sin registro). En `index.html`, arriba del `<script>`:
```js
const KEY='psicousac_mallas_k9x4m2';   // cámbialo por algo único TUYO
```
- Cambia ese sufijo por uno propio y único (ej. `psicousac_2026_miclave_x7q`).
- **Importante:** los valores son **públicos** (cualquiera con la clave puede leerlos o
  reiniciarlos). No guardes nada sensible. Sirve para una idea de popularidad, no como
  métrica auditada.
- Para ver el conteo de un país concreto, abre en el navegador:
  `https://countapi.mileshilliard.com/api/v1/get/TU_CLAVE_pais_GT` (GT, US, MX, …).

El **país del visitante** se detecta con **GeoJS** (`get.geojs.io`, sin clave) y se
muestra en vivo en la tarjeta "Tu país".

## 3) (Recomendado) Analítica real con desglose por país
Los contadores anteriores no te dan un panel con histórico ni el listado completo de
países. Para eso, activa **un servicio gratuito** y pega su código antes de `</head>`:

**GoatCounter** (gratis, respeta la privacidad, da países y visitas):
1. Crea cuenta en https://www.goatcounter.com/ (te dan `TU_CODIGO.goatcounter.com`).
2. Pega en `index.html`, antes de `</head>`:
```html
<script data-goatcounter="https://TU_CODIGO.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>
```
3. Entra a tu panel de GoatCounter para ver visitas, países, referencias, etc.

Alternativas equivalentes: **Google Analytics 4** o **Statcounter** (también muestran
geolocalización). Cualquiera de ellas se pega igual, antes de `</head>`.

## 4) Créditos
Edita el pie de página en `index.html` (busca "Elaborado por") para poner tu nombre,
sección o redes.

---
Construido a partir de las hojas de pensum oficiales (Adecuación curricular 2022;
Acta 04-2022, Licenciatura act. Acta 59-2024). Proyecto académico independiente, sin
fines de lucro. No es un sitio oficial de la Escuela.
