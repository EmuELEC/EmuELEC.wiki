Para transferir juegos a nuestro dispositivos, tenemos diferentes métodos para hacerlo: Mediante USB, SFTP o Carpetas compartidas en Windows (Samba).

 **AVISO: No recomendamos "Paragon Linux File System para Windows", ya que a la mayoría de usuarios se le ha terminado corrompido la SD/Pendrive por usarlo.**

# Método por USB:

Actualmente en EmuELEC, puedes copiar fácilmente las ROMS desde cualquier dispositivo externo utilizando el script  `11 - Copy USB roms to device`, que se encuentra en la categoría "Setup" del EmulationStation.

Para hacer esto, debes crear un fichero llamado `emuelec_copy_roms_from_here` sin extensión en el directorio "roms" (En minúsculas). Quedándote algo como lo de a continuación:

```
USB
   /roms/nes
   /roms/psx
   /roms/snes
   /roms/(todos los otros folders de roms)...
   /roms/emuelec_copy_roms_from_here
```
Ya con el dispositivo externo preparado, insértelo en su TvBox con EmuELEC iniciado y espere a que se monte el dispositivo. A continuación, asegúrate que haya espacio suficiente en el medio donde tengas instalado EmuELEC. Después selecciona el script y sigue las instrucciones que se muestran en pantalla.

Finalmente, cuando el script termine de copiar los ficheros, retira el dispositivo externo y reinicia el TvBox. Ahora te tendrían que aparecer las ROMs que acabas de pasar.

# Método SFTP
**Requisitos:**
- Estar conectado a internet (Mejor por cable Ethernet, por ser mas eficiente. Pero tambien nos sirve el wifi)
- El programa Filezilla (Es multi-plataforma. Por lo que lo podras encontrar tanto en windows, mac o linux)

**Configuración de conexión**
* Servidor: La IP de nuestro tvbox o dispositivo con EmuELEC, la podemos encontrar en Menú Principal -> Configuración de red
* Usuario: root
* Contraseña: emuelec
* Puerto: 22

**¿Donde meto los juegos?**
* En Filezilla, nos vamos a /storage/roms y aquí introducimos el juego en el directorio correspondiente a la consola. Simplemente arrastrando el juego.

# Método Carpetas Compartidas(Samba)
**Requisitos:**
- Estar conectado a internet (Mejor por cable Ethernet, por ser mas eficiente. Pero tambien nos sirve el wifi)

**¿Como lo hago en Windows?**
1. Nos vamos a explorador archivos de windows y arriba donde pone el directorio que estamos. Ejemplo "Este Equipo", tenemos que sustituirlo por:
*  La IP de nuestro dispositivo con EmuELEC (Ej: `\\192.168.31` (La IP la podemos encontrar en Menú Principal -> Configuración de red)) 
*  La otra opción, es poniendo `\\EmuELEC`, sin necesidad de poner la IP.
2. Si todo ha salido correctamente, accederemos a una "carpeta" con diferentes directorios. En nuestro caso, estamos interesado en el directorio ROMS.
3. Dentro de este directorio, encontraremos un directorio para consola. Entonces, ya solo tendríamos que arrastrar nuestros juegos al directorio que le corresponde, con esto ya habríamos pasado los juegos a EmuELEC.

# Método Linux:
**Requisito:**
* Tener un ordenador Linux

**¿Que hago?**
1. Conectar la SD al pc y acceder a esta desde el pc, como cualquier medio extraible.
2. Irnos a /storage/roms y arrastrar los juegos al directorio de la consola correspondiente.

**¿Por qué no puedo hacer esto con Windows o Mac?**

Porque Windows o Mac, no es capaz de acceder a particiones en formato EXT4. Cosa que Linux si puede hacer.