# TORUS-Reporteria · avance de obra

Tablero público de avance de obra de los proyectos de TORUS, publicado con GitHub Pages e insertado en el sitio de TORUS (Wix).

- `reporte.js` — tablero embebible (avance, curva histórica, carrusel de fotos con descripciones cortas).
- `<proyecto>/datos.json` — datos públicos del proyecto. **Nunca** contiene presupuesto, renglones, pendientes ni acuerdos.
- `<proyecto>/fotos/` — fotos publicadas (sin metadatos de ubicación).
- `<proyecto>/index.html` — página lista para mostrar dentro de Wix.
- `tools/sincronizar.py` — reconstruye `datos.json` y las fotos de un proyecto a partir de los reportes emitidos en la bitácora (lo usa el botón **Publicar en sitio**).
- `tools/publicar.py` — versión anterior, para publicar un solo reporte a mano.

Se actualiza desde la bitácora de obra con el botón **Publicar en sitio**.

## Proyectos publicados

| Proyecto | Carpeta |
|---|---|
| Remodelación Dunkin' Pasaje Rubio | `pasaje-rubio-7k4m/` |
| Las Delicias Agua | `las-delicias-agua-8f33/` |
| Las Delicias Agua · tablero de seguimiento (con clave, datos en Google Drive) | `las-delicias-tablero-e3eb0b/` |
