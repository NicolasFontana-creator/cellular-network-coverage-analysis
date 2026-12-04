# Arquitectura de adquisición

![Flujo desde el iPhone hasta Worldmap y MATLAB](../assets/diagrams/architecture-es.svg)

El bot recibe la captura y luego la ubicación. Node-RED prepara la imagen, ejecuta Tesseract, estructura los campos en JSON y los asocia con las coordenadas antes de preparar e insertar el registro SQL. La confirmación de almacenamiento cierra la adquisición. Worldmap y MATLAB acceden luego a los registros para representarlos y analizarlos.
