EmuELEC permite usar sus ROMS desde PenDrives o Discos Duros USB.

Se recomienda que el dispositivo USB este en formato NTFS, pero tambien deberia funcionar sin problemas en formato FAT32 y EXT4.

Para hacer esto, simplemente tienes que crear un directorio o carpeta en la raiz de tu dispositivo llamado "roms". En su interior, crea un fichero (no carpeta) llamado "emuelecroms" (¡SIN EXTENSION!)

Luego de esto, tendras que crear las carpetas de los diferentes sistemas dentro del directorio "roms". En este enlace, tienes los nombres correctos de cada directorio: https://github.com/EmuELEC/EmuELEC/wiki/Plataformas-soportadas-y-su-correcto-directorio-de-ROMS

Finalmente, te tendra que quedar algo como a continuacion:

```
USB/  
   /roms
    /roms/nes
    /roms/snes
    /roms/genesis
    ...(all of your systems, etc)
    /roms/emuelecroms
```

A continuacion, conecta tu USB y reinicia EmulationStation desde su menu.