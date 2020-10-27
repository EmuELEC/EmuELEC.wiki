En EmuELEC se usa EmulationStation como interfaz, dando la posibilidad de poner nuestro sistema a nuestro gusto. Eso si, tenemos que tener en cuenta que no todos los temas van a ser totalmente compatible.

# Desde EmuELEC
### Requisitos:
- Tener Internet

### Instrucciones
1. En el menú de selección de lo emuladores y pulsamos la tecla **"Start"**.
2. A continuación, nos vamos a **"ACTUALIZACIONES y DESCARGAS" -> TEMAS**  y nos saldrá un listado de temas que han sido probados en EmuELEC.
3. Elegimos  el tema que deseamos descargar y presionamos a **"Instalar"**.
4. Nos saldrá una notificación, indicándonos que se esta descargando el tema y cuando termine nos saltara otra, de que el tema ha sido instalado.
5. Para aplicar el nuevo tema, volvemos al "Menú principal" y nos vamos a **"CONFIGURACIÓN DE INTERFAZ" -> "TEMA ACTUAL"**
6. Aplicamos el tema

# Desde el exterior
Tenemos que tener en cuenta, que sinos descargamos algún tema que no este disponible desde EmuELEC. Como es este caso, nos podremos encontrar que no sea totalmente funcional, siendo lo mas común que falte el icono de Setup. 
### Requisitos:
- PC
- Que el PC y el dispositivo con EmuELEC, estén en la misma RED.

### Instrucciones:
1. Descargamos el tema que deseamos de internet y lo descomprimimos, en caso de que no lo este. Quedando como resultado, una carpeta con el nombre del tema y en su interior estarán los archivos necesarios para su funcionamiento (fondos, iconos, musica, etc).
2. Conectamos mediante Samba o SFTP al TvBox y nos vamos al siguiente directorio:
- En Samba: /Emulastation Config/themes
- En SFTP: /storage/.emulationstation/themes
3. Pegamos la carpeta que descomprimimos en el primer paso y reiniciamos Emulation Station
4. A continuación desde EmuELEC, para aplicar el nuevo tema. Vamos al "Menú principal" (Presionando Start) y nos vamos a **"CONFIGURACIÓN DE INTERFAZ" -> "TEMA ACTUAL"**

# FAQ
### ¿Puedo solucionar que falte el icono setup?
Si es un tema para retropie, lo mas sencillo. Dentro de la carpeta del tema, buscamos la carpeta "retropie" y lo renombramos a "setup". Ya se debería visualizar.

### En la Odroid Go Advance no se me visualiza correctamente los temas ¿Que hago?
Actualmente, la mayoría de temas no están adaptados para visualizarse correctamente en este dispositivos. Por lo que si vas a buscar una skin compatible con ella, Fíjate que el tema sea compatible con el factor de forma 3:2 o con la resolución 480x320.

### ¿Cual es el usuario, contraseña y puerto para conectar mediante SFTP?
- **Usuario:** root
- **Contraseña:** emuelec
- **Puerto:** 22