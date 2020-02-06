Tenemos que tener en cuenta, que existen distintos TvBox con diferentes chips bluetooth, entre otras cosas. 
Por ello, se recomienda evitar utilizar el Bluetooth en EmuELEC. Pero con esto, no se quiere decir que no pueda utilizar, sino que no se le podrá ayudar si tiene algún problema.

# Versiones 3.0 o Superiores
Nos vamos al menú principal de EmulationStation y después a "Controller Settings". Ponemos nuestro mando en modo emparejamiento y seleccionamos la opción "Pair a Bluetooth controller". Tenga en cuenta que para realizar este proceso, debes tener un mando o un teclado conectado por cable, para poder moverte por los menus.

La siguiente vez que reinicies, solo enciende el control/mando unos segundos antes de que termine de cargar EmuELEC y se deberá conectar automáticamente.

# Metodo Alternativo: Para emparejar mandos con EmuELEC

1. Nos conectamos a EmuELEC mediante SSH (podemos usar putty, si utilizamos Windows). Las credenciales para acceder son:
> Usuario: root

> Clave: emuelec

2. Cuando ya estemos conectados, introducimos el comando “`bluetoothctl`”. Esto debería cambiar, el prompt del sistema a “`[bluetooth]#`”. Indicándonos que ya esta en modo bluetoothctl.

3. Introducimos los siguientes comandos en el terminal:
```
default-agent
power on
discoverable on
pairable on
scan on
```

4. Cuando introduzcamos el comando “scan on”. Nuestro dispositivo, debería comenzar a detectar los dispositivos bluetooth cercanos. Por lo que ahora, encienda su mando y ponlo en modo emparejamiento.

5. Esperamos hasta que aparezca nuestro mando, listado en pantalla. Probablemente al principio, aparecerá como “[NEW]”. Pero dentro de un rato sacara una breve descripción de lo que es. Ejemplo:
```
[NEW] Device E4:17:D8:3E:3A:00 Pro Controller
```

6. Una vez, identificado cual es nuestro mando, copiamos y pegamos la MAC Bluetooth del dispositivo en un lugar seguro.
7. A continuación introducimos, el siguiente comando. Introduciendo la MAC que nos dio anteriormente el mando.
```
trust <BTMAC>
connect <BTMAC>
```

8. Si se ha emparejado correctamente, en pantalla se nos debería mostrar algo semejante a esto.
```
[bluetooth]# connect E4:17:D8:C5:FF:04
Attempting to connect to E4:17:D8:C5:FF:04
[CHG] Device E4:17:D8:C5:FF:04 Connected: yes
[CHG] Device E4:17:D8:C5:FF:04 Modalias: usb:v045Ep02E0d0903
[CHG] Device E4:17:D8:C5:FF:04 UUIDs: 00001124-0000-1000-8000-00805f9b34fb
[CHG] Device E4:17:D8:C5:FF:04 UUIDs: 00001200-0000-1000-8000-00805f9b34fb
[CHG] Device E4:17:D8:C5:FF:04 ServicesResolved: yes
[CHG] Device E4:17:D8:C5:FF:04 Paired: yes
Connection successful
```

9. Ya con el mando emparejado, podemos cerrar la conexión ssh y configurar nuestro mando a traves del asistente de configuración de EmuELEC.

Sino puede emparejar el mando, puedes probar lo siguiente:

1. Acercando el mando al adaptador bluetooth.
2. Intentar poner el dispositivo en un modo emparejamiento diferente si es posible.
3. Verificar nuevamente, si hemos escrito correctamente la MAC del mando.
4. Probar otro mando, por si es una incompatibilidad de nuestro mando con el adaptador bluetooth

