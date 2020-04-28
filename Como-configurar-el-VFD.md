### ¿Que es el VFD?
El vfd es la pantallita, que tiene algunos tvbox en el frontal. Que suele indicarnos la hora.

### ¿Que funciones, podemos darle actualmente?
Por ahora en EmuELEC, solo podemos usarlo para visualizar la hora.

### ¿Funcionan los iconos del VFD?
No esta implementado, por ahora.

### ¿Como lo hacemos funcionar?
1. Nos vamos al repositorio de Arthur de VFDs (https://github.com/arthur-liberman/vfd-configurations)
2. Descargamos la configuración que concuerde con nuestro dispositivo y lo renombramos a vfd.conf.
3. Copiamos el vfd.conf a /storage/.config de nuestro dispositivo.
4. Reiniciamos el tvbox.

### Ajustar zona horaria
Tendremos que ajustar la zona de horaria de nuestro tvbox. Ya que por defecto, esta con la franja horaria de Mexico, por lo que tendremos la hora de ese país.

Para cambiar la zona horario, tendremos que modificar el fichero de configuración que encontraremos en la siguiente ruta: **"storage/.configfiles/emuelec/configs/emuelec.conf "**

A continuación, buscamos **"Language and keyboard"** y editamos la linea **"system.timezone=Mexico/General"**.

En mi caso, como soy de España(Península), la linea quedaría así:
**"system.timezone=Europe/Madrid"**.

Guardamos los cambios y reiniciamos. Y ya tendremos nuestro tvbox, con la hora correcta.

