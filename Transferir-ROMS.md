Para transferir juegos a nuestro dispositivos, tenemos diferentes métodos para hacerlo: Mediante USB, SFTP o Carpetas compartidas en Windows (Samba).

 **AVISO: No recomendamos "Paragon Linux File System para Windows", ya que a la mayoría de usuarios se le ha terminado corrompido la SD/Pendrive por usarlo.**

# Método por SD (EmuELEC 4.0 o posterior)
A partir de EmuELEC 4.0. En la tarjeta SD que tenemos instalado el sistema, se crea una partición en FAT32 llamada EEROMS. Facilitándonos la tarea de transferir las roms a la SD.

**Requisitos:**

- Tener un PC con Windows, Linux o MacOS

**Instrucciones:**
1. Acceder a la partición EEROMS
2. Mover la rom a la carpeta de la consola.
3. Extraer con seguridad la SD y a disfrutar.

**Problemas comunes:**

1. Acabo de crear la SD con EmuELEC, pero no aparece la particion EEROMS.

Cuando creas la SD, no se crea la partición EEROMS. Antes tienes que iniciar EmuELEC en tu dispositivo, para que se cree la partición.

2. No me aparece la partición EEROMS.

Primero comprueba que estas usando EmuELEC 4.0 o posterior. Si es así y usas Windows en tu ordenador, vete al administrador de discos y prueba a asignarle una letra a la partición.

3. Uso Windows 7 y me da un error el administrador de discos cuando le asigno una letra.

En proceso.


# Método por USB:

Actualmente en EmuELEC, puedes copiar fácilmente las ROMS desde cualquier dispositivo externo (pendrive o hdd) diferente a donde tengamos instalado EmuELEC, utilizando el script  `11 - Copy USB roms to device`, que se encuentra en la categoría **"Setup"** del **EmulationStation**.

Para hacer esto, debemos crear un fichero llamado `emuelec_copy_roms_from_here` **(sin extensión)** en el directorio **"roms" (En minúsculas)**, que debe estar en la **raiz del pendrive**. A continuación, en el mismo directorio **"roms"**. Creamos las carpetas de los **"sistemas, consolas o bios"** que vamos a transferir y en su interior metemos las **"juego o bios"** que deseamos. Quedándote algo como lo de a continuación:

Ejemplo de como debería quedar la estructura de directorios y el fichero "emuelec_cpy_roms_from_here" dentro del pendrive.

**P.D:** USB es la raiz del pendrive o HDD
```
USB
   /roms/nes
   /roms/psx
   /roms/snes
   /roms/bios
   /roms/(todos los otros folders de roms)...
   /roms/emuelec_copy_roms_from_here
```
Ejemplo del interior del directorio de la consola que deseamos emular, en este caso PSX.
```
USB/roms/psx
            /driver.iso
            /spyro.chd
            /crash.eboot
```
Ya con el pendrive preparado, lo insertamos en el dispositivo con EmuELEC ya iniciado y esperamos a que se monte el pendrive en el sistema. A continuación, nos aseguramos que haya espacio suficiente en la memoria donde tengamos instalado EmuELEC. Después en el sistema nos vamos a **"setup"** y seleccionamos el script `11 - Copy USB roms to device` y seguimos las indicaciones que se nos van mostrando en pantalla.

Finalmente, cuando el script haya terminado de copiar los ficheros, retiramos el pendrive y reiniciamos el dispositivo con EmuELEC. Ahora nos tendrían que aparecer las roms que acabamos de pasar en EmulationStation.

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