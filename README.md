# Panel Atraso Legacy

Cuánto está abajo el web (agrosys, rama staging) frente a VB6, según los avisos del canal Discord #actualizaciones-de-legacy.

Publicado en https://agrosistemasweb.github.io/panel-atraso-legacy/

- `index.html`: el panel (estático, lee `datos.json`).
- `datos.json`: un registro por cambio avisado (SP, tabla, parámetro, código VB6 o funcionalidad) con su estado: Falta en web / Revisar / Falta código VB6 / Al día / No aplica.

Los datos se generan con `analizar_atraso.py` y `armar_panel.py` (cruce del canal con agrosys staging, las 5 bases de staging y la copia VB6 local).
