 a partir de la versión 3.2, hay algunas opciones  en el menú principal de EmuELEC (start/ EmuELEC settings) dentro de la sección **Zona de peligro** encontrará las siguientes opciones:

**1.RESPALDAR CONFIGURACIÓNES DE EMUELEC**

\- Esto le permitirá hacer una copia de seguridad de la configuración más importante en la carpeta / storage / **downloads** (desde samba / carpeta compartida por red: "Downloads") en un archivo llamado **ee\_backup\_config.zip,** pero tenga en cuenta que algunas opciones de emulador no están incluidas en la copia de seguridad.

¡ADVERTENCIA !: ¡Asegúrese de copiar este archivo en un lugar seguro ya que **se eliminará en el próximo reinicio!**

Para recuperar su configuración, simplemente copie este archivo en la misma ruta /storage/downloads/ee\_backup\_config.zip y reinicie, advirtiendo que el archivo se eliminará después de que se haya aplicado, así que asegúrese de tener una copia.

Archivos respaldados:

    zip ${BACKUPFILE} /storage/.local/share/VVVVVV/\* \\

                     /storage/.cache/bluetooth/\* \\

                     /storage/.cache/connman\* \\

                     /emuelec/configs/emuoptions.conf \\

                     /emuelec/configs/emuelec.conf \\

                     /storage/.emulationstation/es\_\*.cfg \\

                     /tmp/joypads/\* \\

                     /storage/.config/retroarch/\*.cfg \\

                     /storage/.config/ppsspp/\* \\

                     /storage/.config/retroarch/config/\* \\

                     /storage/.emulationstation/scripts/drastic/config/\* \\

                     /storage/.emulationstation/scripts/drastic/\*.dsv

**2.RESTABLECER LOS SCRIPTS Y BINARIOS DE EMUELEC POR DEFECTO**

*   Esto restablecerá todos los scripts y binarios incluidos en EmuELEC a los correspondientes a la versión instalada, esta es la opción que elige si tiene **problemas relacionados con la ejecución de los emuladores**, tenga en cuenta que algunas de sus configuraciones se mantendrán. Es **recomendable después de cada actualización** del sistema para evitar fallos provocados por configuraciones heredadas .

**3.RESTABLECER SISTEMA PARA CONFIGURAR POR DEFECTO**

\- ADVERTENCIA: esto **restablecerá por completo todas las configuraciones a las predeterminadas**, use esta opción SOLAMENTE si desea un nuevo comienzo de EmuELEC desde 0, no se creará una copia de respaldo, así que asegúrese de crear una  primero. La carpeta "roms" y su contenido no se verá afectado.