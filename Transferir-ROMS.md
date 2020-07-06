Para transferir juegos a nuestro dispositivos, tenemos diferentes métodos para hacerlo: Mediante USB, SFTP o Carpetas compartidas en Windows (Samba).

 **AVISO: No recomendamos "Paragon Linux File System para Windows", ya que a la mayoria de usuarios se le ha corrompido la SD/Pendrive por usarlo.**

# Método por USB:
Ya esta explicado aqui: https://github.com/EmuELEC/EmuELEC/wiki/Copia-ROMS-desde-un-medio-externo-USB-SDs-a-EmuELEC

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