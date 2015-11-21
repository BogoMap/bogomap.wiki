En esta sección se describen los datasets que han sido liberados como parte del proyecto BogoMap. Todos estos datos han sido recopilados por el grupo de BogoMap, abordando buses, siguiendo buses, recorriendo la ciudad en bus o en carro, o viendo pasar buses, y recopilando todo lo que se ve por medio de aplicaciones de celulares o en hojas de papel.

# Paraderos

## Descripción de los campos

Los datos que hemos recolectado para los paraderos son:

* Ubicación por medio de GPS. La posición no "cercana" ya que no se tomó el criterio de tomar la posición en la tabla de rutas, en el cobertizo o en frente de la línea amarilla; sin embargo, la posición tomada es cercana a estos tres elementos. Además, cuando hay varios cobertizos con diferentes tablas de rutas, la posición se tomó arbitraria a los diferentes cobertizos.
* Código de paradero. Como son los paraderos de la zona central, los tres últimos dígitos se eliminaron, ya que todos tiene 00 al final del código. Como se dijo anteriormente, el paradero hace referencia a la posición del conjunto de cobertizos, pero no a un cobertizo ni tabla de rutas puntual. Por este motivo, los códigos de paraderos no tienen la letra intermedia. De acuerdo a las dos razones anteriormente descritas, el código del paradero corresponde a los tres primeros dígitos del código que identifican de manera única los paraderos. Algunos no tienen código, ya que cuando se hizo el recorrido, tan solo había la línea amarilla y/o eventualmente la varilla que soporta las tablas de rutas, pero no había una identificación visible. Algunos paraderos son viejos, y no tenían código.
* Nombre del paradero. Algunos paraderos no tienen nombre, ya que cuando se hizo el recorrido no había la tabla de rutas con el nombre del paradero. En algunos casos, el nombre del paradero corresponde al nombre viejo de la tabla de rutas, cuando no tenían códigos. Para los nombres, se usaron abreviaturas en algunos casos diferentes a las propuestas por la tabla de ruta, sin embargo siguen siendo claras para el usuario.
* Elevación. Estos datos los tomaba el dispositivo con GPS, sin embargo en algunos casos no los tomó.

## Descripción de los datos

Los datos de los paraderos que hacen parte de este dataset corresponden a la zona central o zona neutra del sistema de transporte de Bogotá. Esta zona está comprendida entre la calle 1 y la calle 100, y entre La NQS y los cerros orientales.

## Lugares de publicación

Los datos de paraderos han sido liberados en varias plataformas (datahub.io, umap, GeoNames), y aquí se publican como archivos Shape en: https://github.com/BogoMap/bogomap/tree/master/src/shp y separados por coma (CVS): https://github.com/BogoMap/bogomap/blob/master/src/csv/paraderos.csv

## Datos de recolección

Los archivos "fuente" que sirviendon para construir este dataset se encuentran publicados en OpenStreetMap como trazas GPS con las etiquetas SITP, BogoMap, paraderos: http://www.openstreetmap.org/traces/tag/SITP

Los datos fueron recogidos recorriendo la ciudad a pie, automóvil o en bus y cuando se estaba cerca de un paradero se tomaban los datos. Cabe aclarar que los datos son cercanos al paradero, pero no aseguran que sea exactamente la posición de la tabla de rutas, del cobertizo o de la línea amarilla. La posición de los paraderos es cercana a la posición real.

Los datos fueron recogidos como parte del proyecto BogoMap, y los editores de este dataset son los miembros de BogoMap.

## Fechas
El proceso de recolección de datos comenzó en febrero de 2015, y se ha venido mejorando el dataset a medida que los datos tienen más precisión y la infraestructura del sistema de transporte ha mejorado. La fecha en que se publicaron los dataset es la fecha del commit en GitHub.

Los datos se mejorarán a medida que la comunidad retroalimente este proyecto, y nosotros nos encargaremos de limpiar los datos y publicarlos. Sin embargo, no hay fechas puntuales de publicación de actualización del dataset.

## Idioma

Este dataset está en Español, ya que los nombres de los paraderos es en este idioma. La gran mayoría de nombres corresponde a nombres propios de elementos de la ciudad, por lo que no hay mucho a traducir, más allá del tipo de elemento al que hace referencia. Por ejemplo, para el inglés: Avenida - Avenue, Parque - Park, Colegio - School, Embajada - Embassy.

## Calidad

Los datos han sido recogidos con herramientas de captura de coordenadas GPS, como Open GPS Tracker, que va creando un conjunto de líneas de acuerdo al trayecto realizado, y un conjunto de puntos de objetos a lo largo del trayecto. La posición de los paraderos no es puntual a una parte del paradero (tabla de rutas, comienzo de la línea amarilla, cobertizo), sino que hace referencia a una distancia de menos de 10 metros con el punto real del paradero.

## Palabras clave

transporte, bogota, sitp, bus, sistema, transmilenio, paradero, pasajeros, ciudad, parada