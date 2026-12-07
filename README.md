# DeltaX-Soil
Inteligencia territorial del suelo para analizar humedad, fertilidad, erosión, degradación, carbono orgánico, textura y capacidad productiva. Integra información satelital, cartográfica y científica para evaluar sostenibilidad y riesgos agrícolas.

## Aplicación

Desde este directorio ejecuta `python3 -m http.server 8150` y abre `http://localhost:8150`. Selecciona el país y carga un CSV UTF-8 con los encabezados `sitio,ph,humedad_pct,carbono_pct`. Los archivos se procesan en el navegador.

La ficha JSON de trazabilidad registra país, referencia y fecha de fuente declaradas, conteos y huellas SHA-256 del archivo de entrada y del CSV exportado. La ficha se genera localmente en HTTPS o localhost. Conserva ambos archivos junto con la ficha para verificar el análisis.
