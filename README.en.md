# Cellular Network Planning and Coverage Analysis

[Español](README.md) · [English](README.en.md)

Mobile Communications, UTN Facultad Regional Paraná, 2026. Nicolás Nahuel Fontana recorded the serving cell and its parameters along field routes. The assignment specified G-NetTrack Lite for Android. On iOS, Field Test supplied diagnostic readings and an automated workflow paired screenshots with the location of each observation.

Within the **800 m** analysis radius, **five** readings exceeded −75 dBm. The strongest was **−71 dBm at 308.7 m** and the weakest **−113 dBm at 494.7 m** from the reference station. The circle defines the geographic query. The mapping from Cell IDs to physical sites remains unverified.

The weakest sample was taken inside a car in a wooded area. The vehicle body and vegetation may have contributed to attenuation. No complete service loss was observed. The workflow converted iOS screenshots into queryable time series and maps. A future campaign with signalling traces could classify the cell changes.

## Documentation

- [Problem and method](docs/en/methodology.md)
- [Acquisition architecture](docs/en/architecture.md)
- [Radio parameters](docs/en/radio-parameters.md)
- [Processing and queries](docs/en/data-processing.md)
- [Coverage and time series](docs/en/coverage-analysis.md)
- [Serving-cell changes](docs/en/cell-transition-analysis.md)
- [Results and limitations](docs/en/results.md)

[Engineering Portfolio](https://nicolasfontana-creator.github.io/engineering-portfolio/)
