# GUIA EN PROCESO

Esta guía esta basada en la de MistPhoenix, que nos explica como usar los Wiimotes (o los mandos de la Wii) en EmuELEC: https://github.com/EmuELEC/EmuELEC/wiki/Wiimote-Lightgun-Guide 

## ¿Qué necesitamos?
- El Sensor Dolphin Mayflash W010: https://www.amazon.com/Mayflash-W010-Wireless-Sensor-DolphinBar/dp/B00HZWEB74
- 1 o 2 Mandos de Wii. **Nota:** Los nunchuk no son necesarios. Además necesitaras una DolphinBar por Wiimote. Pero en esta guía no se explicara como usar múltiples sensores Dolphin, aunque se supone que la configuración será la misma.
- Un mando ya configurado en EmulationStation.
- **Opcional**: Carcasa de pistola para los Wiimote, para que nos sea mas sencillo el control: https://www.amazon.com/s?k=wii+gun+controller&i=electronics&ref=nb_sb_noss_2

## Configuración del sensor Dolphin y Wiimote (Sincronización)
1. Conectamos el sensor Dolphin al puerto USB de nuestro dispositivo y posteriormente lo colocamos en la parte superior o inferior de nuestro televisor. Y después en el interruptor trasero del sensor Dolphin lo ponemos en TOP (Superior) o Botton (inferior), dependiendo de donde lo hayamos puesto. 
2. Encademos el dispositivo con EmuELEC y entonces en el DolphinBar se tendrá que encender un LED azul indicadnos que esta encendido (y normalmente que esta en modo 1)
3. Abrimos la tapadera de las pilas del Wiimote o mando de Wii y introducimos las pilas o la batería si no lo hemos hecho. Y después presionamos el botón "Sync" de su interior.
4. Configuramos la Dolphin en modo 2 presionando el boton Mode, si es necesario.
5. Presionamos el botón Sync tanto en la DolphinBar como en el Wiimote y entonces ambos dispositivos comenzaran a parpadear mientras se sincronizan.
6. Si ambos dispositivos se han sincronizado correctamente, dejaran de parpadear. Sino lo hace, tendrás que repetir el paso 4.
7. En el Wiimote, presionamos el botón home (el de la casita) y en el DPAD para abajo, para configurar el LED de Wiimote en 1 y 4.

## Configuración de los Wiimote en EmulationStation
1. Con el mando que tenemos configurado, presionamos Start y nos vamos a Configuración de Controles -> Configurar un control.
2. Nos vamos al Wiimote y presionamos el botón HOME (El de la casita). Entonces en EmuELEC nos detectara el mando como "Keyboard"
3. Configuramos el D-PAD Arriba, abajo, izquierda y derecha con los botones del DPAD del Wiimote.
4. Configuramos el START con el botón + y el SELECT con el botón -
5. Configuramos el botón A como el botón HOME (El de la casita)
6. Ignoramos los siguientes configuraciones de los botones menos HOTKEY ENABLE, manteniendo el botón home (Nos indicara "Sin definir")
7. Seleccionamos como HOTKEY el botón -
8. Usamos el mando configurado, para presionar OK y terminar la configuración del Wiimote.

## Configuración del WiiMote como pistola de luz en Retroarch (La primera vez)
1. Mientras estamos en EmulationStation, utilizamos el mando de juego que tenemos configurado y presionamos **SELECT->Iniciar Retroarch o START->Salir->Iniciar Retroarch.**
2. En retroarch, nos vamos a `Setting` -> `Input`.
3. Selecciona el `Port Control`, en el que esta configurando su LightGun (Yo lo configure en el Port 1 Control)
4. Asegúrate de que `Device Type = Retropad` y `Device Index = (Tu mando de juego)`
5. Desplázate hacia abajo y en la seccion de `Gun` de `Input Control`
6. Con tu Wiimote, haz la siguiente configuración.
```
Gun Trigger = Boton B del Wiimote(Aparece como:Mouse 1)
Gun Aux A = Boton A del Wiimote (Aparece como: Mouse 2)
Gun Start = Boton + del Wiimote (Aparece como: enter)
Gun Select = Boton - del Wiimote (Aparece como: escape)
Gun Up, Down, Left, Right = Boton Arriba, Abajo, Izquierda, Derecha del Wiimote (Debería aparecer como: up, down, left, right respectivamente) 
```

7. Muévete hacia arriba y presiona a `Save Controller Profile`, para que se configure el mando automáticamente para cada vez que queramos jugar.
8. Vuelve al Menú principal y selecciona `Quit Retroarch`, para iniciar EmulationStation. Tu Wiimote, ya debería tener los botones vinculados para su uso.

# Configuracion especifica para los emuladores.
Cada consola o emulador requiere una configuración diferente para funcionar correctamente con el Wiimote. Para ello deberemos entrar en el menu de retroarch, mientras jugamos (R3 y L3 al mismo tiempo)

A continuación, os dejamos una guía especifica para cada emulador o consola.

### Playstation - PCSX ReARMed
1. Abre el Menú de Retroarch
2. Ve a `Quick Menú` -> `Options` -> `Show other input settings = On`
3. Cierra el menú de Retroarch y vuelve a abrirlo  `Quick Menu` -> `Options` y ahora aparecerán nuevas opciones.
4. En `Emulated Mouse Sensitivity` pon la sensibilidad entre 0.50 y 1.00
5. Pon `Pad 1 Type` en `Guncon`
6. Configura el `GunCon Adjust X and Adjust Y` en 25 (Posiblemente deba configurar esto mas adelante, si notas los disparos desalineados)
7. Configura `Guncon Adjust Ratio X and Adjust Ratio Y` en 1.25 (Posiblemente deba configurar esto mas adelante, si notas los disparos desalineados)
8. Muévete hacia y presiona `Save Game Options File`
9. Cierra el menú de Retroarch y  reinicia el juego para comprueba si los cambios han surgido efecto en el.

### Dreamcast - Flycast
GUIA EN PROCESO

### NES - FCEUmm
GUIA EN PROCESO

### SNES - Snes9x
GUIA EN PROCESO

### MAME/Arcade - AdvanceMame
GUIA EN PROCESO





