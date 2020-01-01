Abrir el menú principal ir a "Network Settings" Habilitar el Wifi, después introducir el SSID y la contraseña (nota: es importante respetar mayúsculas y minúsculas) una vez introducido correctamente, seleccionar "Back" y si todo es correcto el dispositivo debe conectarse a la red.

Métodos alternos:

Abrir el archivo /emuelec/configs/emuelec.conf (o configfiles/emuelec/configs/emuelec.conf usando samba share)
introducir la información manualmente en los campos correspondientes, ejemplo:

```
wifi.enabled=1
wifi.ssid=REDSSID
wifi.key=laContra2020
```
guardar el archivo y reiniciar el dispositivo.

Usando Retroarch:

Entrar a retroarch desde el menú de "Quit" (o iniciando cualquier juego que utilice Retroarch) en el menú principal ir a "Settings" y después "WiFi" seleccionar el SSID e introducir la contraseña