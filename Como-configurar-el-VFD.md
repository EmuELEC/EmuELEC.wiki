# Configuración VFD
### ¿Que es el VFD?
El vfd es la pantallita, que tiene algunos tvbox en el frontal. Que suele indicarnos la hora.

### ¿Que funciones, podemos darle actualmente?
Por ahora en EmuELEC, solo podemos usarlo para visualizar la hora.

### ¿Funcionan los iconos del VFD?
No esta implementado, por ahora.

### ¿Como lo hacemos funcionar?
1. Nos vamos al repositorio de Arthur de VFDs (https://github.com/arthur-liberman/vfd-configurations)
2. Descargamos la configuración que concuerde con nuestro dispositivo y lo renombramos a vfd.conf.
3. Copiamos el vfd.conf a /storage/.config de nuestro dispositivo.
4. Reiniciamos el tvbox.

# Ajustar la hora
## Método 1. Desde EmulationStation
Desde la versión 3.8 de EmuELEC, se facilito la tarea de ajustar la franja horaria para nuestro pais, desde la interfaz grafica o EmulationStation. 
1. En la primera ventana que nos aparece en EmuELEC, pulsamos `Start` y se abrirá el `Menu Principal`.
2. Nos vamos a `Configuración Del Sistema` y tocamos a `TimeZone`.
3. Buscamos nuestra franja horaria y ya tendríamos configurada la zona horaria en nuestro EmuELEC.

## Metodo 2. Modificando ficheros
Este método se ha quedado anticuado por su complejidad. Por lo que recomendamos que se use el `Metodo 1. Desde EmulationStation`.

### Ajustar zona horaria
Tendremos que ajustar la zona de horaria de nuestro tvbox. Ya que por defecto, esta con la franja horaria de Mexico, por lo que tendremos la hora de ese país.

Para cambiar la zona horario, tendremos que modificar el fichero de configuración que encontraremos en la siguiente ruta: **"/storage/.config/emuelec/configs/emuelec.conf "**

A continuación, buscamos **"Language and keyboard"** y editamos la linea **"system.timezone=Mexico/General"**.

En mi caso, como soy de España(Península), la linea quedaría así:
**"system.timezone=Europe/Madrid"**.

Guardamos los cambios y reiniciamos. Y ya tendremos nuestro tvbox, con la hora correcta.

### ¿Como puedo saber que zona horaria debo meter?
Para ello,nos conectamos mediante ssh, introducimos el comando
> ls /usr/share/zoneinfo

y nos debería mostrar en pantalla los siguientes directorios(azul) y ficheros(blanco).

```
EmuELEC:~ #  ls /usr/share/zoneinfo
Africa        EST           HST           NZ            UTC
America       EST5EDT       Hongkong      NZ-CHAT       Universal
Antarctica    Egypt         Iceland       Navajo        W-SU
Arctic        Eire          Indian        PRC           WET
Asia          Etc           Iran          PST8PDT       Zulu
Atlantic      Europe        Israel        Pacific       iso3166.tab
Australia     Factory       Jamaica       Poland        leapseconds
Brazil        GB            Japan         Portugal      posixrules
CET           GB-Eire       Kwajalein     ROC           tzdata.zi
CST6CDT       GMT           Libya         ROK           zone.tab
Canada        GMT+0         MET           Singapore     zone1970.tab
Chile         GMT-0         MST           Turkey
Cuba          GMT0          MST7MDT       UCT
EET           Greenwich     Mexico        US
```

A continuación, encontraremos diferentes carpetas. Cada una de un país o continente. En este caso, usaremos como ejemplo España. Por lo que tendremos que buscar el directorio perteneciente a Europa (Europe), volvemos a introducir el comando, pero añadiendo el directorio de nuestro continente o país.

> "ls /usr/share/zoneinfo/Europe"

Obteniendo en pantalla:
```
EmuELEC:~ #  ls /usr/share/zoneinfo/Europe
Amsterdam    Busingen     Kiev         Moscow       Saratov      Vatican
Andorra      Chisinau     Kirov        Nicosia      Simferopol   Vienna
Astrakhan    Copenhagen   Lisbon       Oslo         Skopje       Vilnius
Athens       Dublin       Ljubljana    Paris        Sofia        Volgograd
Belfast      Gibraltar    London       Podgorica    Stockholm    Warsaw
Belgrade     Guernsey     Luxembourg   Prague       Tallinn      Zagreb
Berlin       Helsinki     Madrid       Riga         Tirane       Zaporozhye
Bratislava   Isle_of_Man  Malta        Rome         Tiraspol     Zurich
Brussels     Istanbul     Mariehamn    Samara       Ulyanovsk
Bucharest    Jersey       Minsk        San_Marino   Uzhgorod
Budapest     Kaliningrad  Monaco       Sarajevo     Vaduz
```
Ahora dentro de este directorio, buscaremos el fichero perteneciente a nuestro país. Por ejemplo, en España (Peninsula) seria Madrid. Así que la linea que tendríamos que meter en la guía anterior seria:
**"system.timezone=Europe/Madrid"**.