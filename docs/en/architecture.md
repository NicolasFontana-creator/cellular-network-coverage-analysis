# Acquisition architecture

![Data path from iPhone to Worldmap and MATLAB](../../assets/diagrams/architecture-en.svg)

The bot receives the screenshot followed by its location. Node-RED prepares the image, runs Tesseract, structures the fields as JSON and pairs them with the coordinates before preparing and inserting the SQL record. A storage acknowledgement completes acquisition. Worldmap and MATLAB then use the stored observations for mapping and analysis.
