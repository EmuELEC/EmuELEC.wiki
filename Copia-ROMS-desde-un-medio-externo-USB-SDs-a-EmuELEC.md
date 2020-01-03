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
