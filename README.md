# Planificación y Análisis de Cobertura de Redes Celulares

[Español](README.md) · [English](README.en.md)

Comunicaciones II — Comunicaciones Móviles, UTN Facultad Regional Paraná, 2026. Nicolás Nahuel Fontana registró la celda servidora y sus parámetros durante recorridos de campo. La consigna proponía G-NetTrack Lite para Android. En iOS se utilizó Field Test y se automatizó la asociación de capturas con la ubicación de cada observación.

Dentro de un radio de análisis de **800 m** hubo **cinco** registros superiores a −75 dBm. El mejor fue **−71 dBm a 308,7 m** y el peor **−113 dBm a 494,7 m** de la estación de referencia. El círculo delimita la consulta geográfica. Quedó sin verificar la asociación entre los Cell ID y estaciones físicas.

El registro más débil se tomó desde un automóvil en una zona arbolada. La carrocería y la vegetación pudieron contribuir a la atenuación. No se observó pérdida completa de servicio. El procedimiento permitió pasar de capturas de iOS a series temporales y mapas consultables. Una campaña posterior con registros de señalización permitiría clasificar los cambios de celda.

## Documentación

- [Problema y método](docs/methodology.md)
- [Arquitectura de adquisición](docs/architecture.md)
- [Parámetros radioeléctricos](docs/radio-parameters.md)
- [Procesamiento y consultas](docs/data-processing.md)
- [Cobertura y evolución temporal](docs/coverage-analysis.md)
- [Cambios de celda servidora](docs/cell-transition-analysis.md)
- [Resultados y limitaciones](docs/results.md)

[Engineering Portfolio](https://nicolasfontana-creator.github.io/engineering-portfolio/)
