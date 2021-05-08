Desde la versión 4.2 de EmuELEC se implemento una nueva opción, que nos permite elegir entre 4 sistemas de ficheros para la partición de EEROMS: `fat32`(predeterminado), `ext4`, `extfat` y `ntfs`. Eso si, el formato de esta partición la tendremos que definir antes del primer arranque del sistema. Para ello, tenemos que crear un fichero en la raíz de la SD o pendrive llamado `ee-fstype`(Sin ninguna extensión). Si el fichero no existe, por defecto la partición `EEROMS` se formateara en `fat32`. Pero si existe y tiene escrito `ext4`, `ntfs` o `extfat`, la particion se formateara en ese formato que hayamos escrito.

## Instrucciones
1. Prepara una SD/Pendrive con la imagen correspondiente para tu dispositivo.
2. Inmediatamente sin quitar la SD/Pendrive, accedemos a la partición EMUELEC
3. Creamos un fichero llamado `ee_fstype` (Sin ninguna extensión).
4. Lo editamos y escribimos el formato que deseamos `exfat`, `ntfs` o `ext4`. Posteriormente guardamos los cambios.
5. Introducimos en la partición EMUELEC los ficheros que necesite nuestros dispositivo (dtb, ee_default.txt, etc)
6. Insertamos la SD/Pendrive en el dispositivo y si todo 