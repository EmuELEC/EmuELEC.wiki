Hay en ocasiones, que no sabemos el procesador que tiene nuestro dispositivo, porque nos lo han regalado o por ejemplo, si solo queremos comprobar que el tvbox realmente viene con el procesador indicado por el vendedor. Para ello, podemos utilizar los siguientes métodos.

# Método 1 (Aida 64)
1. Nos descargamos "**Aida64"** del PlayStore (https://play.google.com/store/apps/details?id=com.finalwire.aida64&hl=es_419)
2. Abrimos la app y nos vamos a la pestaña **"CPU"**
3. Comprobamos en **"Modelo de SoC"**, si el procesador, es el indicado por el fabricante.

# Método 2 (CPU-Z)
1. Nos descargamos **"CPU-Z"** del Playstore (https://play.google.com/store/apps/details?id=com.cpuid.cpu_z&hl=es_419)
2. La verdad, es que esta aplicación no tiene mucha complicación. Es abrirla y ya se nos mostrada el procesador que tiene nuestro dispositivo.

# Método 3 (Terminal)
Este método realmente, no nos dice el procesador que tiene nuestro dispositivo. Sino el dtb que usa y con el, podemos hacernos una idea mas o menos del procesador que tiene. Igualmente, sino esta muy familiarizado, os recomendamos los métodos anteriores, al ser menos complejos.
1. Nos descargamos **"Terminal Emulator for Android"** del Playstore (https://play.google.com/store/apps/details?id=com.cpuid.cpu_z&hl=es_419)
2. Introducimos el comando **"cat /proc/device-tree/amlogic-dt-id"** en el terminal y se nos mostrara un nombre. Depende de la numeración, sabremos si es un procesador o otro:
- Amlogic S905 = p200/p201
- Amlogic S905X = p212
- Amlogic S905D = p230/231
- Amlogic S905W = p281
- Amlogic S912 = q200/q201
- Amlogic S905X2 = G12A
- Amlogic S905X3 = SM1
- Amlogic S922X = G12B

