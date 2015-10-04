Como podrás saber, el mapa es una iniciativa privada e independiente, que ha tomado los datos que se encuentran en las calles y los ha puesto a disposición de todos de manera gratuita. Además, el sistema de transporte de Bogotá, es un ente viviente que va evolucionando de diversas maneras. Debido a estos dos elementos, la información que se muestra en el mapa puede estar desactualizada, o simplemente le falta información.

Debido a que los usuarios del sistema de transporte están yendo a los paraderos y abordando los diferentes buses, son ellos los que ven los cambios y viven su evolución. Un usuario del sistema, una persona como tu, podrá identificar fácilmente qué información del mapa que no concuerda, y cuando nos reportas esa diferencia te haremos una retribución. Lo mejor de todo es que puedes reportar esto por medio de tu teléfono móvil enviando la información por Internet.

A continuación una lista de tipos de datos que podrás reportarnos:

* Paradero faltante.
* Nombre de paradero incorrecto.
* Número de paradero incorrecto.
* Posición de paradero incorrecto.
* Ruta faltante.
* Destino de ruta incorrecto.
* Código de ruta incorrecto.
* Trayecto de ruta incorrecto.

Es importante que nos reportes los datos faltantes y su ubicación. Cuando tomes fotos, activa la posición GPS para ayudar a ubicar las imágenes sobre el mapa. Para trayectos, usa una aplicación que [genere archivos GPX](https://github.com/BogoMap/bogomap/wiki/C%C3%B3mo-colaborar). Si nos envías datos que no tienen coordenadas geográficas, no los podremos utilizar.

Los datos que nos interesan actualmente son de la zona de la ciudad que comprende:

* De la Calle 1 hacia el norte.
* De la Calle 100 hacia el sur.
* De la Carrera 30 hacia los cerros.

# Tipos de datos

A continuación los elementos requeridos para reportar los datos anteriores.

## Paradero faltante

**El símbolo de paradero no está sobre el mapa.** Debido a que los paraderos de Bogotá no son todos estándares, tendrás que tomar fotos de la zona alrededor para que podamos identificar el paradero.

Hay tres elementos que identifican el paradero:

* La línea amarilla sobre el sardinel (borde del andén). Está en todos los paraderos.
* La tabla de rutas, que es un poste pequeño con un cuadro azul de un bus, con un número en la parte superior sobre fondo amarillo. Está en casi todos los paraderos, en los nuevos puede faltar, y por el momento solo hay una varilla metálica.
* El cobertizo metálico. En algunos paraderos hay. Sin embargo, no todos los cobertizos metálicos son paraderos.

Lo más importante aquí es tomar una foto de cada lado de la tabla de rutas, además de unas fotos alrededor del paradero; esto nos dará una idea del contexto del paradero, sobretodo para que sepamos dónde es su ubicación exacta.
Si no hay tabla de rutas, toma fotos desde lejos del sardinel (borde del paradero), para que sepamos dónde queda ubicado el paradero.

Hay varios cobertizos metálicos en Bogotá, que no son usados por el sistema de transporte integrado, por lo que no se considera como información faltante, y por este mismo motivo no nos los reportes.

La información tendrá mayor precisión y la valoraremos si la acompañas de una [traza GPX](https://github.com/BogoMap/bogomap/wiki/C%C3%B3mo-colaborar), o si tu foto incluye las coordenadas GPS. De lo contrario puede que tus datos no los aceptemos.

## Nombre de paradero incorrecto

**El nombre del paradero no es correcto.** Toma una foto a la tabla de rutas, en donde se vea claro el número de paradero y la tabla de rutas.
Además, reporta la dirección aproximada del paradero.

Actualmente, en el mapa impreso no aparecen los nombres de los paraderos.

## Número de paradero incorrecto

**Los tres primeros dígitos del número de paradero que aparece sobre el mapa no son correctos.** Necesitas tomar una foto a la tabla de rutas, en donde se pueda ver el número de paradero, el nombre del paradero y la lista de rutas. Con esta información podemos cambiar el número del paradero sobre el mapa.

Además, puedes incluir la dirección aproximada del paradero, y valoraremos aún más tu aporte si las fotos vienen con coordenadas GPS.

## Posición de paradero incorrecto

**La posición del símbolo del paradero no es la correcta sobre el mapa.** Aquí es necesario que tomes fotos de la zona para nosotros poder identificar la posición correcta. Si la acompañas de una [traza GPX](https://github.com/BogoMap/bogomap/wiki/C%C3%B3mo-colaborar) será aun mejor, ya que datos sin coordenas puede que no los podamos usar.

## Ruta faltante

**Una ruta existente no está presente en el mapa.** Sabemos que no todas las rutas están en el mapa, y aquí es donde __más__ necesitamos tu ayuda. Si ves que el mapa no tiene una ruta que realizas con regularida, entonces podrás registrar su trayecto por medio de [un "GPS Tracker" y nos envías el archivo GPX](https://github.com/BogoMap/bogomap/wiki/C%C3%B3mo-colaborar) que se genera.

El trayecto que realices debe ser al menos sobre nuestra zona de interés (entre la calle 1 y 100, de la carrera 30 a los cerros). Esto quiere decir, que el trayecto que hagas tiene que ser de una ruta que entre a esa zona, haga su recorrido y vuelva a salir de la zona. Lo mejor es que hagas el trayecto completo desde el paradero, y vuelva al punto de inicio.

Te damos una pista, si quieres saber cuáles rutas ya están, visita esta página: https://github.com/BogoMap/bogomap/blob/master/rutas.md

## Destino de ruta incorrecto

**Los destinos de las rutas pueden ser incorrectos.** Para reportar esto, solo toma una foto del tablero del bus en donde se vea el número de ruta y el destino. Lo que se necesita es una aclaración gráfica de los destinos. Lo importante es que la foto tenga el tablero, puedes tomar la foto dentro o fuera del bus pero es importante que se vea la tabla completa.

NOTA: Se considera correcto el nombre de destino que aparece en el tablero del bus y no el que aparece sobre la tabla de rutas en el paradero.

## Código de ruta incorrecto

**El trayecto de la ruta que está sobre el mapa es correcto, pero el código es otro.** Para esto es necesario que hagas el trayecto de nuevo registrándolo por medio de tu celular, y nos [envías el archivo GPX](https://github.com/BogoMap/bogomap/wiki/C%C3%B3mo-colaborar) con el código de la ruta correcto.

## Trayecto de ruta incorrecto

Si alguna parte del trayecto de la ruta es incorrecto, nos lo puedes reportar [registrando en un archivo GPX](https://github.com/BogoMap/bogomap/wiki/C%C3%B3mo-colaborar) y nos lo envías.

Algunos detalles de las rutas son omitidas sobre el mapa para así reducir su complejidad. El mapa puede mostrar cruces hacia la izquierda, o cosas similares, pero esto se hace para reducir la cantidad de líneas que no son importantes en el trayecto de las rutas.

Te damos una pista, si quieres los trayectos de las rutas que ya están, visita esta página https://github.com/BogoMap/bogomap/blob/master/rutas.md

# Cómo reportar

Hay cuatro pasos necesarios para poder reportar los problemas encontrados:

* Identificar información faltante o erronea en el mapa. Esto se logra usando el mapa y comparando la información del mapa con la que observas en la calle.
* Recopilar la información según se explicó anteriormente, ya sea por medio de fotos y/o por medio de [trazas GPX de un trayecto](https://github.com/BogoMap/bogomap/wiki/C%C3%B3mo-colaborar). Recuerda que los datos con coordenadas geográficas son los que más valoramos.
* [Crear un tiquete en la zona "issues"](https://github.com/BogoMap/bogomap/issues/new) de esta página y describir el error que encontraste. Probablemente tienes que crear una cuenta en GitHub. La sección __issues__ está en la parte superior derecha, con un icono de signo de admiración.
* Enviar las fotos y/o archivos a [contacto@bogomap.co](mailto:contacto@bogomap.co) en donde describes el error, y asocias el número de tiquete en el mensaje. Como parte del mensaje, recuerda incluir:
  * Nombre completo.
  * Número de cédula.
  * Teléfono de contacto (fijo o celular).
  * Correo electrónico.
  * Versión de BogoMap que estás usando (Debajo del logo de la portada del mapa).

Si varias personas reportan el mismo error, solo se hará la retribución económica a la **primera** persona que reporte el mismo error por medio de la sección __issues__. Por eso es importante que crees el tiquete aquí ya que es la única manera de hacer público quién indico un problema.

Cuando nos envías estos datos, estás de acuerdo que esos datos se liberen bajo los términos de [ODbL](http://opendatacommons.org/licenses/odbl/). Por este motivo, los datos deben ser "tuyos".

Si ves que [ya hay un tiquete reportando un error que encontraste](https://github.com/BogoMap/bogomap/issues), léelo, y si no hemos dado una respuesta, es porque estamos trabajando en él.