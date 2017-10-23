# Icono y splash (Desactualizado para las nuevas versiones de ionic)
Info aquí ([icono](https://cordova.apache.org/docs/en/latest/config_ref/images.html) y [splash](https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-splashscreen/)) con plantillas para crear
el icono y el splash

##  Icono
El icono es la imagen de la aplicación, la que aparece en el escritorio del teléfono. La imagen
debe tener un tamaño mínimo de 192x192 px. Situamos la imagen con el nombre icon.png/.psd
o .ai en la carpeta resources del proyecto que tenemos creado. Nos colocamos en el directorio
resources y ejecutamos ionic resources --icon.

## Splash
Splash es la pantalla que sale al inicio de la aplicación mientras se está cargando el contenido.
El tamaño mínimo es de 2208x2208 px. A continuación realizamos lo mismo que con icon, el
nombre debe ser splash.png/.psd o .ai. Esta vez ejecutamos ionic resources --splash.
Existe la opción de generar ambos simultáneamente. Se colocan splash e icon en su sitio y se
ejecuta ionic resources.