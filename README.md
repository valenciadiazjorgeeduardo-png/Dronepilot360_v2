# DronePilot 360 Pro 2.0 — Marketing Drone Bogotá

PWA estática para evaluación meteorológica y documentación preoperacional UAS. No autoriza vuelos, no certifica cumplimiento RAC 100 y no sustituye mediciones locales o manual del fabricante.

## Publicar en GitHub Pages
1. Descarga y descomprime el ZIP. Conserva la estructura y archivos; `index.html` debe quedar en la raíz del repositorio.
2. En https://github.com/new crea un repositorio público `dronepilot360` (o utiliza tu repositorio V1). Si ya tienes V1, exporta primero su bitácora y conserva una copia de los archivos anteriores.
3. En el repositorio, `Add file > Upload files`. Carga `index.html`, `style.css`, `core.js`, `app.js`, `manifest.json`, `sw.js`, ambos iconos, README y `.nojekyll` si el selector permite archivos ocultos. La carpeta `tests` es opcional para publicación. Confirma `Commit changes` en `main`.
4. En `Settings > Pages > Build and deployment` selecciona `Deploy from a branch`, rama `main`, carpeta `/(root)`, `Save`. GitHub muestra la URL cuando termine. Ejemplo: `https://TU-USUARIO.github.io/dronepilot360/` (no es una URL real hasta publicar).
5. Abre la URL HTTPS en Chrome Android. Menú > Instalar aplicación / Añadir a pantalla de inicio. Autoriza ubicación si deseas usar GPS. Si actualizas V1, recarga; si persiste versión anterior, cierra y vuelve a abrir. No borres datos del sitio sin respaldo.

## Uso
- Panel: GPS o coordenadas, sitios guardados, consulta automática cada cinco minutos mientras la página esté visible, estado de fuentes, ventanas de hasta 72 h.
- Pronóstico: siete días de meteorología (si la fuente los entrega), Kp NOAA en intervalos de 3 h; las horas sin Kp pronosticado no se califican favorables. Hora meteorológica en zona del sitio, NOAA UTC en tabla. La consulta periódica no garantiza que el proveedor haya generado datos nuevos.
- Mapa: OpenStreetMap, carga explícita y enlaces oficiales Aerocivil. No contiene capas aeronáuticas, ni NOTAM automáticos ni detección geográfica de restricciones.
- Flota: crea perfiles y ajusta límites. El perfil DJI Mini 5 Pro inicial usa umbrales ilustrativos, no especificaciones del fabricante. El límite de altura de 120 m es alcance del modelo de cribado, no permiso. Viento por bandas y ráfagas a 10 m; no se extrapola a todas las alturas.
- Operación: checklist, fecha planificada, evidencia manual, piloto, altura, decisión. El informe registra la evaluación de condiciones de la última consulta; no certifica las condiciones en la fecha planificada. Usa la altura de la misión si se indica. PDF mediante diálogo del navegador > Guardar como PDF.
- Bitácora: guarda evaluaciones, exporta CSV o respaldo JSON, importa respaldos V2 sin duplicar IDs. No hay nube, autenticación ni sincronización. Se intenta migrar registros V1 y límites si la URL/origen del navegador coincide; el checklist V1 no se migra. Exporta respaldo regularmente. El respaldo incluye bitácora, no perfiles ni sitios.

## Fuentes y límites de licencia
- https://open-meteo.com/en/docs : modelos de pronóstico; API gratuita solo para uso no comercial, sin garantía de servicio. Para uso profesional/comercial contrata o integra un proveedor autorizado; no publiques una clave comercial en GitHub público.
- https://services.swpc.noaa.gov/products/noaa-planetary-k-index.json : Kp observado.
- https://services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json : Kp pronosticado; solo intervalos etiquetados predicted/forecast se utilizan como pronósticos.
- https://www.openstreetmap.org/ : cartografía base con atribución del visor. No se cachean teselas.
- https://www.aerocivil.gov.co/ : normativa y verificación manual de espacio aéreo.
- La interfaz puede abrir sin conexión después de la primera carga, pero no guarda pronósticos para uso operacional offline. No hay datos inventados ni notificaciones en segundo plano; la interfaz indica datos faltantes o no vigentes. El Kp es planetario, no calidad GNSS local. El piloto debe verificar condiciones in situ, documentos, aeronave, restricciones, autorización y contingencias.
- La ubicación se envía a Open-Meteo al consultar y a OpenStreetMap si se abre el mapa; el resto de registros permanece local salvo exportación. Una página pública en GitHub no publica automáticamente tus registros locales.

## Pruebas
`node tests/core.test.js` para pruebas de lógica; `node --check app.js` y `node --check sw.js` para sintaxis. Para prueba local, `python -m http.server 8000` y abre `http://localhost:8000/`. En el despliegue real comprueba GPS, datos de ambas API, zona horaria, mapa, instalación, modo offline, respaldo y PDF antes de usar la aplicación. Las pruebas de desarrollo no certifican aptitud aeronáutica.
