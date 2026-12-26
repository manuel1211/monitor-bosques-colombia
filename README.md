# Monitor de Bosques de Colombia

Pérdida de cobertura arbórea en Colombia, año a año (2001–2025), por departamento y región natural, con alertas de 2026 y una comparación entre satélites. Complementa el [Boletín Climático de Colombia](https://manuel1211.github.io/colombia-climate-bulletin/) y usa sus mismos límites.

Adaptado del Módulo 1, Opción 1 del curso GIS_ESP del Campus IAI. No es un producto del IAI ni del IDEAM.

Sitio: <https://manuel1211.github.io/monitor-bosques-colombia/>

## Publicar en GitHub Pages

En *Settings > Pages*, elija *Deploy from a branch*, rama `main`, carpeta `/ (root)`. Con una cuenta gratuita, el repositorio debe ser público.

`index.html` lleva los datos dentro y también abre con doble clic. El mapa de la sección 1 necesita internet.

## Contenido

| Ruta | Qué es |
|---|---|
| `index.html` | El monitor |
| `gee/monitor_bosques_colombia.js` | Script de Google Earth Engine que produce las cifras |
| `gee/comparacion_satelites_colombia.js` | Script de la comparación entre satélites y métodos |
| `data/` | Tablas en CSV: departamentos, regiones, causas, alertas, satélites, métodos y coincidencia |

## Datos

| Tema | Fuente | Periodo |
|---|---|---|
| Cobertura y pérdida | `UMD/hansen/global_forest_change_2025_v1_13` (~30 m) | 2000–2025 |
| Causas | `projects/landandcarbon/assets/wri_gdm_drivers_forest_loss_1km/v1_3_2001_2025` | 2001–2025 |
| Alertas | `projects/radar-wur/raddalert/v1` (RADD), versión del 20-12-2026 | 2025 y enero–junio de 2026 |
| Sentinel-2 | `projects/glad/S2alert` (GLAD-S2), hasta el 24-12-2026 | 2020–2026 |
| Otros métodos con Landsat | `projects/JRC/TMF/v1_2025` y MapBiomas Colombia, colección 3 | 2001–2025 y 2001–2024 |
| Teselas del mapa | Global Forest Watch: `umd_tree_cover_loss` v1.13 y `umd_tree_cover_density_2000` v1.8 | 2000–2025 |
| Deforestación oficial | IDEAM (SMByC) | 2013–2025 |

- «Bosque» es dosel de 30 % o más en 2000. Las áreas se suman a la resolución nativa.
- Pérdida de cobertura arbórea no es deforestación: incluye incendios, caídas naturales y cosecha de plantaciones.
- No se descuenta la regeneración.
- Las regiones no cubren el 0,8 % del bosque, en costas y fronteras: aparece como «Fuera del límite regional».
- La comparación entre satélites y métodos se mide solo en bosque húmedo primario, para que todos vean el mismo terreno. Dos satélites coinciden si detectan pérdida a un píxel (30 m) o menos.
- Desde julio de 2026 RADD está incompleto en el oriente del país, y por eso la comparación llega a junio.

## Actualizar

Hansen publica una versión nueva cada año. En el script, cambie el conjunto de datos y `ANIO_FIN`, y ejecútelo: la tabla completa queda en *Tasks* para exportarla a Drive. Los datos de `index.html` están en las constantes `DATOS` y `AL`.
