EmuELEC **solamente** funciona en dispositivos Amlogic S905, S912, S905x2, S905x3, S922x, A311D

# Cómo instalar

1. Baja la imagen que corresponde a tu dispositivo, si no existe una imagen exacta para tu dispositivo utiliza la versión genérica
* EmuELEC-Amlogic.arm-x.x.x-generic.img.gz es para dispositivos S905/S912 
* EmuELEC-Amlogic-ng.arm-x.x.x-generic.img.gz es para dispositivos S905x2,S905x3 S922x/A311D (nota el `ng` en el nombre)  

2. Utiliza la tarjeta SD más rápida que puedas obtener, ¡ya que esto hace mucha diferencia! No todas las tarjetas son iguales e impactara bastante cuanto tiempo tarda en arrancar EmuELEC o incluso con algunos ROMs grandes (como los isos) cuando haya operaciones de lectura/escritura. Después utiliza Win32DiskImager (o algún programa similar, como Etcher, pero ten en cuenta Etcher ha tenido varios problemas para flashear imagenes) para grabar la imagen a la tarjeta SD. 

3. Una vez que la imagen haya sido grabada, si estas usando la versión genérica asegúrate de utilizar el DTB correcto para tu dispositivo,  puedes encontrarlos en el directorio llamado  "device_trees" en la raíz de la tarjeta que acabas de grabar.

**¡NO UTILICES NINGUN OTRO DTB DE CUALQUIER OTRO DISTRO!**

Ejemplo de algunos DTBs :
* Amlogic S905 = p200/p201
* Amlogic S905X = p212
* Amlogic S905D = p230/231
* Amlogic S905W  = p281
* Amlogic S912 = q200/q201
* Amlogic S905x3 = s905x3
* Amlogic S905x2 = s905x2
* Amlogic S905x3 = s922x
* 1Gbit = Ethernet Gigabit
* 2g/4g = 2Gb de ram / 4gb de ram.

Es decir, que si tienes por ejemplo un tvbox con S905x3 con 4gb de ram y gigabit el dtb seria sm1_s905x3_4g_1gbit. Pero si fuera un s905 con 1gb de ram y ethernet de 100 podría ser el gxbb_p200_1G o gxbb_p201_1G.

**Nota:** Usando Android puedes darte una idea de qué DTB necesitas, usando el Terminal Emulator escribe esto `cat /proc/device-tree/amlogic-dt-id` no te dirá el DTB exacto pero será muy similar con ello podrás deducir con facilidad cuál es el que necesitas.   

También puedes intentar buscar tu dispositivo en esta lista: https://pastebin.com/MzcGntYB

Ahora que ya sabes cuál es tu DTB cópialo a la raíz de tu tarjeta SD y renómbralo a `dtb.img` sobrescribiendo el que ya existe (en caso de que exista). 

4. Introduce tu tarjeta SD al dispositivo, si es la primera vez que ejecutas EmuELEC es necesario que presiones el botón de “reset” antes de encender tu dispositivo, (algunas veces llamado recovery) que en muchos casos se encuentra por la parte de abajo. Utiliza un palillo, presiona el botón y conecta el dispositivo a la fuente de alimentación. 
5. Esperamos un poco a que se expandan las particiones, el dispositivo se reiniciará y si todo salió bien, verás el video de introducción seguido por una pantalla que te dejará configurar tu control (mando/gamepad). 

NOTA: Dependiendo de la velocidad de tu tarjeta y algunos otros factores, en algunas ocasiones la expansión de las particiones puede ser muy lenta. 


# Como Actualizar
Para actualizar tu instalación de EmuELEC tienes que copiar el .tar correspondiente usando Samba/winscp/sftp a la carpeta llamada `Update` (/storage/.update) una vez que se copia el archivo, reinicia tu dispositivo y esperar a que termine la actualización. 
  
Nota: Si al actualizar tienes algún problema, o notas que no se actualizo correctamente puedes forzar el update en el menú de   
`EmuELEC – Danger Zone – RESET EMUELEC SCRIPTS AND BINARIES TO DEFAULT”`

* EmuELEC-Amlogic.arm-x.x.x.tar es para S905/S912
* EmuELEC-Amlogic-ng.arm-x.x.x.tar es para S905x2,S905x3 S922x/A311D

# Pandora's Key 7 

Si tienes un Pandora's Key 7 (Amlogic S912) puedes leer este tutorial:
http://www.emuline.org/topic/1436-tuto-modding-of-s912-based-pandora%C2%B4s-key-7-treasure-3d-and-clones/
