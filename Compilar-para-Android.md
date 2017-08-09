# Compilar para Android

## Instalar SDK de Android
[https://dl.google.com/android/repository/tools_r25.2.3-linux.zip?hl=es-419](https://dl.google.com/android/repository/tools_r25.2.3-linux.zip?hl=es-419) descargamos
ese fichero, lo descomprimimos en el directorio que deseemos (este directorio contendrá todo
el contenido relativo a Android)
En mi caso lo descomprimí en la ruta $HOME/android. Desde el directorio en el que hayamos
descomprimido el fichero ejecutamos tools/android sdk
Instalamos los paquetes que vayamos a utilizar, para esta aplicación optamos por el SDK
correspondiente a Android 4.0 en adelante. Solo SDK marcamos SDK Platform correspondiente
a cada versión de Android de la 4.0 en adelante.

A continuación debemos iniciar la variable de entorno $ANDROID_HOME indicando la
dirección hasta la carpeta en la que descomprimimos tools, en mi caso sería:
export ANDROID_HOME="/home/user/android"
Esta variable se puede añadir al archivo /etc/environment para que se inicialice con el
sistema.


## Generamos la clave para firmar la APP
> keytool -genkey -v -keystore key123.keystore -alias key123 -keyalg RSA
-keysize 2048 -validity 10000

En mi caso la he generado en el directorio en el cual se encuentran
los proyectos de ionic. Pedirá que se introduzca una contraseña, esta
se utilizará cada vez que firmemos una aplicación.


## Generamos la APP
Desde el directorio del proyecto ejecutamos ionic build android --
release --prod


## Firmamos la APP
Desde el directorio en el que pusimos la clave.

> jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore key123.keystore ieeeDay/platforms/android/build/outputs/apk/android-release-unsigned.apk key123

> $ANDROID_HOME/build-tools/25.0.2/zipalign -v 4 ieeeDay/platforms/android/build/outputs/apk/android-release-
unsigned.apk ieeeday.apk

Y ya tendremos la aplicación en el directorio en el que nos
encontramos.