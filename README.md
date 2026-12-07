# DeltaX-Soil
Inteligencia territorial del suelo para analizar humedad, fertilidad, erosión, degradación, carbono orgánico, textura y capacidad productiva. Integra información satelital, cartográfica y científica para evaluar sostenibilidad y riesgos agrícolas.

## Aplicación

Desde este directorio ejecuta `python3 -m http.server 8150` y abre `http://localhost:8150`. Selecciona el país y carga un CSV UTF-8 con los encabezados `sitio,ph,humedad_pct,carbono_pct`. Los archivos se procesan en el navegador.

La ficha JSON de trazabilidad registra país, referencia y fecha de fuente declaradas, conteos y huellas SHA-256 del archivo de entrada y del CSV exportado. La ficha se genera localmente en HTTPS o localhost. Conserva ambos archivos junto con la ficha para verificar el análisis.

## SoilGrids 2.0 — consulta remota

El adaptador `soilgrids_gee.py` utiliza los activos comunitarios de ISRIC en Earth Engine, con el proyecto autorizado existente por ADC. Calcula valores puntuales de pH, carbono orgánico, densidad aparente, arena, limo y arcilla a seis intervalos de profundidad. Conserva unidades, activo, banda y datos ausentes. No descarga imágenes completas. Resolución nominal 250 m; estimaciones de modelos, no muestras de campo ni certificados de carbono. La interfaz original permanece disponible.

Instalar `earthengine-api` y usar `python soilgrids_gee.py --country Perú --lon LONGITUD --lat LATITUD --out soil-report.json` en entorno autorizado. El código rechaza esquemas de bandas inesperados. Pendiente comprobar activos y bandas reales e integrar el adaptador con la plataforma web. No se ha ejecutado la consulta. Pruebas: `python -m unittest discover -s tests -p 'test_soilgrids.py'`.

Fuentes: https://docs.isric.org/globaldata/soilgrids/access_on_gee.html y https://docs.isric.org/globaldata/soilgrids/SoilGrids_faqs_01.html. La REST API de SoilGrids está temporalmente pausada según ISRIC; no se utiliza.
