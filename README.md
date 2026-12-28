# Calidad de aguas superficiales de la cuenca del río Mapocho

Proyecto independiente de análisis de datos y divulgación científica.

**Autor:** Luis Ignacio Figueroa Gómez, Bioquímico USACH.

## Visor interactivo

[Explorar el visor de calidad de aguas superficiales](https://luisignaciofigueroa.github.io/mapocho-calidad-agua-2026/)

**Última actualización de datos: 27 de diciembre de 2026.**

## Cobertura de los datos

Periodo de muestreo: 22 de julio de 2024 al 23 de diciembre de 2026.

|Indicador|Cantidad|
|-|-:|
|Determinaciones analíticas y fisicoquímicas|32.772|
|Identidades de monitoreo|83|
|Identidades georreferenciadas|46|
|Determinaciones georreferenciadas|27.562|
|Parámetros|97|
|Fechas de muestreo|131|
|Figuras científicas|9|

### Actualizaciones del 27 de diciembre de 2026

* Incorporación de 474 determinaciones históricas de la Dirección General de Aguas (DGA), correspondientes a los años 2024 y 2025.
* Incorporación de 238 determinaciones de la campaña CEA del 23 de diciembre de 2026, correspondientes a 17 estaciones de monitoreo.
* Incorporación de 209 determinaciones verificadas de la campaña CEA del 17 de diciembre de 2026, correspondientes a 15 estaciones de monitoreo.
* Incorporación de 28.043 determinaciones históricas adicionales procedentes de documentación presentada ante la Superintendencia del Medio Ambiente (SMA).

  * 27.943 determinaciones procedentes de planillas del titular, sometidas a una auditoría estructural.
  * 100 determinaciones cotejadas individualmente con certificados analíticos e informes de terreno.
* Enriquecimiento del respaldo documental de 25 registros preexistentes, sin duplicar determinaciones ni modificar sus valores originales.
* Verificación de identificadores, consistencia analítica, unidades, coordenadas y trazabilidad documental.
* Conservación de los registros incorporados en versiones anteriores.

### Revisión metodológica e interfaz del 28 de diciembre de 2026

* Corrección del rótulo del eje temporal para series que abarcan más de un año.
* Distinción entre la cobertura total de la base y las determinaciones disponibles según filtros generales.
* Precisión del tratamiento de registros sin coordenadas utilizables y unidades pendientes.
* Revisión de concordancia entre la documentación, los archivos públicos y los indicadores del visor. Se mantiene la versión de datos 2.4; no se modifican sus determinaciones ni los informes científicos.

## Metodología y revisión abierta

* [Documento metodológico v1.1 — 28 de diciembre de 2026](Metodologia_y_transparencia_Mapocho_v1_1.pdf): adquisición, homologación, auditoría, evidencia documental, georreferenciación, análisis, publicación y procedimiento propuesto de revisión de observaciones.
* [Reportar una posible inconsistencia (GitHub Issues)](https://github.com/LuisIgnacioFigueroa/mapocho-calidad-agua-2026/issues). Para facilitar la revisión, indique el identificador del registro, si está disponible, la estación, fecha, parámetro, observación y fuente documental. No es necesario demostrar previamente que existe un error.

## Informes de divulgación científica

* [**Segunda versión — 25 de diciembre de 2026**](Informe_calidad_aguas_Mapocho_2026_v2.pdf)  
Análisis histórico, temporal, multielemental, fisicoquímico e hidrográfico, con datos de muestreo hasta el 22 de diciembre de 2026.
* [Primera versión — 22 de diciembre de 2026](Informe_calidad_aguas_Mapocho_2026.pdf)  
Antecedente documental del proyecto y análisis exploratorio inicial.

Los informes y las figuras científicas conservan sus respectivos periodos de análisis. El visualizador incorpora información adicional que aún no forma parte de esos análisis publicados.

## Funcionalidades

* Visualización cartográfica mediante Leaflet y OpenStreetMap.
* Exploración de resultados por campaña y parámetro.
* Visualización de factores de superación de las referencias para riego.
* Comparación histórica interactiva entre múltiples estaciones y parámetros.
* Construcción personalizada de gráficos con escalas lineales y logarítmicas.
* Identificación de estaciones mediante formas y de parámetros mediante colores.
* Diferenciación de los niveles de evidencia documental.
* Inclusión o exclusión de determinaciones históricas de planillas sin cotejo individual.
* Selección de fechas y determinaciones individuales.
* Descarga de datos seleccionados en CSV, base completa en JSON y gráficos en PNG.
* Identificación de resultados censurados y datos sin valor reportado.
* Trazabilidad documental de las mediciones.
* Galería de siete figuras principales y dos suplementarias.

## Fuentes de información

La base integra antecedentes históricos de la Dirección General de Aguas (DGA), informes de monitoreo, certificados analíticos, documentación presentada ante la Superintendencia del Medio Ambiente (SMA) y otras fuentes identificadas.

Entre las principales fuentes documentales se encuentran:

* [DGA: informes del Laboratorio Ambiental](https://sniaqa.mop.gob.cl/informes-laboratorio-ambiental/).
* [SMA / SNIFA: expediente MP-016-2026](https://snifa.sma.gob.cl/MedidaProvisional/Ficha/536).
* Certificados analíticos e informes de terreno incorporados en los anexos del expediente.
* Planilla histórica `FormatoSMA\_Agua superficial2026\_complementaria.xlsx`, hoja `DatosMonitoreo`.
* Publicaciones municipales y otras fuentes documentales identificadas.

Cada registro conserva información sobre su procedencia, fecha de muestreo y documentación de respaldo disponible.

## Consideraciones metodológicas

* Los resultados censurados conservan sus límites analíticos y no se interpretan como concentraciones cuantificadas.
* Las equivalencias entre estaciones se establecen mediante criterios documentales y geográficos.
* Los registros sin coordenadas utilizables permanecen disponibles para consulta tabular y, cuando tienen una magnitud representable, para comparación temporal. No se ubican como puntos individuales en el mapa por campaña. Los marcadores de estaciones de la comparación histórica son ubicaciones de referencia, no ubicaciones verificadas de todas las muestras.
* En los datos v2.4 existen 120 determinaciones sin unidad informada, incluidas 115 clasificadas como cuantificadas. No se les asigna una unidad por inferencia ni se grafica su magnitud mientras la unidad esté pendiente.
* Se conservan las advertencias geográficas y las discrepancias pendientes de revisión.
* Se distingue entre matrices superficiales confirmadas y probables.
* Se diferencian los registros cotejados con certificados analíticos de aquellos procedentes de planillas históricas sometidas a controles estructurales.
* La presentación de planillas ante la SMA no equivale a una validación individual de sus resultados por dicho organismo.
* Los valores de referencia para riego se utilizan con fines comparativos y descriptivos.
* No se realizan interpolaciones espaciales de concentraciones.
* Las diferencias temporales entre campañas no implican necesariamente cambios continuos entre las fechas de muestreo.

Las mediciones corresponden a las fechas y estaciones de muestreo identificadas y se presentan con fines de consulta, análisis y divulgación científica.

La interpretación técnica integral de los resultados corresponde a especialistas de las disciplinas pertinentes, mientras que la definición y adopción de medidas ambientales y sanitarias compete a las autoridades y organismos públicos responsables.

## Versiones

* \- Interfaz del visualizador: 3.3.
* \- Documento metodológico: 1.1.
* \- Versión de datos: 2.4.
* \- Última actualización de datos: 27 de diciembre de 2026.
* \- Última actualización de interfaz y metodología: 28 de diciembre de 2026.
* \- Último muestreo incorporado: 23 de diciembre de 2026.

