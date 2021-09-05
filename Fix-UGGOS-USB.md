Por lo que sea algunos tvbox de la marca Ugoos, no le funciona los USBs con EmuELEC como pude ser los X2. Para solventarlo, tendremos que modificar un fichero en emuelec, para solventarlo.

Requisitos:
- Tener conectado el tvbox por cable al router.
- Un dispositivo para conetarte por sh al tvbox.

Instrucciones:
1. Conectarnos mediante ssh a nuestro tvbox, para ellos tendremos que abrir un CMD(Windows 10), terminal (linux o mac) y introducir el siguiente comando.

`ssh root@emuelec
o
ssh root@(La ip de nuestro tvbox)`

2. Cuando solicite una clave introducimos: `emuelec`
3. Modificamos el fichero custom_start.sh con el siguinte comando
`nano /storage/.config/custom_start.sh` y introducimos la sguientes lineas.
