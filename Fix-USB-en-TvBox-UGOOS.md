Por lo que sea algunos tvbox de la marca Ugoos, no le funciona los USBs de serie con EmuELEC, como pude ser los X2 o X3 Plus. Para solventarlo, tendremos que modificar un fichero en EmuElec para solventarlo.

## Requisitos:
- Tener conectado el tvbox por cable al router.
- Un dispositivo para conectarte por sh al tvbox.

## Instrucciones:
1. Conectarnos mediante ssh a nuestro tvbox, para ellos tendremos que abrir un CMD(Windows 10), terminal (linux o mac) y introducir el siguiente comando.
```
ssh root@emuelec
```
Si da error, tambien podemos usar este otro:
```
ssh root@(La ip de nuestro tvbox)
```
**P.D:** Si usas Windows 8 o inferior, tendrás que usar putty para conectarte mediante SSH al tvbox.

2. Cuando solicite una clave introducimos: 
```
emuelec
```
3. Modificamos el fichero custom_start.sh con el siguiente comando
`nano /storage/.config/custom_start.sh` y introducimos la siguientes lineas.
```
echo 432 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio432/direction
echo 1 >  /sys/class/gpio/gpio432/value
echo 432 > /sys/class/gpio/unexport
```
4. Reiniciamos el nuestro tvbox Ugoos y ya deberíamos tener los USBs funcionando.

## Agradecimientos a
- **Redeye80** por comprobar que el fix funcionaba en EmuELEC en X3 Plus (https://github.com/EmuELEC/EmuELEC/issues/360#issuecomment-739692171)
