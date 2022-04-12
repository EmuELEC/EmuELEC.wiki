# NOTA: Despues de la version 4.4 esto ya no es posible. 

Antes que nada, **no damos soporte a las instalaciones de EmuELEC en la memoria interna**. Ya que dependiendo del tvbox se puede comportar mal, incluso provocando brikeos. Por ello, se recomienda utilizarlo desde un medio externo (tarjetas USB, SD o HDD). Igualmente se mostrara como se hace la instalación en la memoria interna, ya que varios usuarios solicitáis como se realiza. 

**AVISO: Ni el equipo de EmuELEC ni el que ha escrito este hilo. No nos hacemos responsables, si brikeas tu tvbox utilizando este método.**

## Instalación en S905/S905X/S905W/S905D/S912

**Requisitos:**
- Un dispositivo para conectarte mediante SSH al TvBox (Si usamos windows, podemos utilizar putty)
- Tener ambos dispositivos, conectados al mismo punto de acceso (router). No importa si es por wifi o mediante cable ethernet
- Una SD o USB con EmuELEC

**Proceso:**
1. Iniciamos nuestro TvBox con la SD/USB de EmuELEC.
2. Comprobamos la IP de nuestro tvbox, desde EmulationStation. Ya que posteriormente, la necesitaremos para conectarnos mediante SSH.
3. Nos conectamos mediante ssh, a nuestro tvbox (Usuario: "root" y contraseña "emueelec")
4. Introducimos el comando "installtointernal"
5. Se nos hará una serie de preguntas para su instalación. Escribiendo "y" las confirmaremos y con la "n" la negaremos.
6. Cuando termine el proceso de instalación, se nos reiniciara el tvbox y cuando lo haga lo apagamos desde EmulationStation.
7. Quitamos la SD/USB y volvemos a encender el tvbox. A continuación, comprobaremos si el tvbox arranca correctamente de la memoria interna. Si lo hace, ya habremos finalizado la instalación

P.D: En algunos tvbox, hay que realizar dos veces el "installtointernal", para que se instale correctamente.

## Instalación en S905x2/S905x3/S922x (Dispositivos NG)

**Requisitos:**
- Un dispositivo para conectarte mediante SSH al TvBox (Si usamos windows, podemos utilizar putty)
- Tener ambos dispositivos, conectados al mismo punto de acceso (router). No importa si es por wifi o mediante cable ethernet
- Una SD o USB con EmuELEC

**Proceso:**
1. Iniciamos nuestro TvBox con la SD/USB de EmuELEC y comprobamos la IP de nuestro tvbox, desde EmulationStation. Ya que posteriormente, la necesitaremos para conectarnos mediante SSH.
2. Nos conectamos mediante ssh, a nuestro tvbox (Usuario: "root" y contraseña "emueelec")
3. Introducimos el comando "ceemmc -x" y nos pedirá confirmación que si queremos seguir con el proceso, avisándonos que nuestro dispositivo no esta oficialmente soportado. ("y" para confirmar y "n" para cancelar)
``` EmuELEC:~ # ceemmc -x

Starting CoreELEC eMMC installation tool...

System is not supported: g12b_s922x_beelink_gt_king!

There is NO official support by Team CoreELEC
if you continue to run this tool!
Continue? [y]:
```

4. Posteriormente, se nos ofrecerá varias opciones. Dualboot con android ("1") o singleboot ("3"). Las opciones "2" y "4", por ahora, no se recomiendan utilizar, al menos en EmuELEC.
``` [No CoreELEC installation on eMMC]

   Install in dual boot mode, CoreELEC and Android on eMMC
     Use CoreELEC data from
       [1] current used SD or USB device
           Install CoreELEC on eMMC without removing Android from the device.
           Dual boot of Android and CoreELEC is possible.
           Not all memory of the eMMC can be used because of Android.

       [2] existing backup on current used SD or USB device
           Install CoreELEC on eMMC without removing Android from the device.
           Dual boot of Android and CoreELEC is possible.
           Not all memory of the eMMC can be used because of Android.
           An existing backup of the CoreELEC data on on current
           used SD or USB device will be used for installation.


   Install in single boot mode, only CoreELEC on eMMC
     Use CoreELEC data from
       [3] current used SD or USB device
           Install CoreELEC on eMMC and remove Android from the device.
           Only boot of CoreELEC is possible.
           The maximum of memory of the eMMC is used.

       [4] existing backup on current used SD or USB device
           Install CoreELEC on eMMC and remove Android from the device.
           Only boot of CoreELEC is possible.
           The maximum of memory of the eMMC is used.
           An existing backup of the CoreELEC data on on current
           used SD or USB device will be used for installation.
```

5. Elegimos la opción que deseamos de las dos que recomendamos anteriormente. Y nos volverá advertir si estamos seguro de ello. Le decimos que si "y" o "n", para cancelar la instalación.
6. Cuando termine, apagamos el tvbox y quitamos la SD/USB. Para comprobar que la instalación, se ha realizado correctamente.
