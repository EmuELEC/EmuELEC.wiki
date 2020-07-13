Esta es una pequeña guía de ayuda para orientar al usuario en el funcionamiento básico de los sistemas arcade multiplataforma en EmuELEC. No es un tutorial. Vamos allá:

# **ARCADE**

El sistema "arcade" por defecto usa el emulador/core Libretro **Mame 2003 plus**, basado en **romset mixto 0.78**, que ofrece una gran compatibilidad de roms (95%), deben estar  en formato .zip , localizadas en carpeta compartida por red "EmuELEC"o dispositivo externo USB, en la ruta / **roms/arcade .**

EmuELEC incluye otros emuladores útiles en función del romset a usar, gustos y preferéncias; **puede cambiar el emulador/core desde el menú principal /configuración de juegos /configuración avanzada por sistema /arcade /emulador. También por juego, pulsando select en el juego que elijamos ,en la opción configuración de juego/emulador.** 

Emulador/core y (romset compatible):  Advancemame standalone(0.106)

                                                               Libretro Mame 2003/2003 Plus (0.78)**por defecto**

                                                               Libretro Mame 2010 (0.139)

                                                               Libretro Mame 2016 (0.174)

                                                               Libretro FbNeo (0.2.97.39-0.2.97.44)

                                                               Libretro MBA Mini (admite roms mixtas Mame 2010 (0.139)+ Final Burn Alpha (0.2.97.38)

# FB NEO (NEO GEO)

Final Burn Neo es un emulador arcade multiplataforma basado en Final Burn Alpha(FBA), que destaca junto con mame2003+por su buena **compatibilidad con Neo Geo.**

EmuELEC lo establece por defecto para el sistema SNK NEO GEO , admite roms en formato .zip en la carpeta compartida por red o dispositivo externo USB en las rutas: **"roms/fbneo"** o **"roms/neogeo".** 

Fb Neo funciona con **romset 0.2.97.39/44**, para los juegos  Neo Geo es **necesaria la bios "neogeo.zip" en carpeta roms/bios.**

Otros emuladores /cores compatibles:  Libretro Mame 2003+(0.78)

                                                               Fb Alpha 2012 (v0.2.97.29 )

# MAME

El sistema "mame" por defecto usa el emulador standalone **AdvanceMame,** basado en **romset (0.106)**,las roms deben estar  en formato .zip , localizadas en carpeta compartida por red "EmuELEC"o dispositivo externo USB, en la ruta / **roms/mame .**

EmuELEC incluye otros emuladores útiles en función del romset a usar, gustos y preferéncias; **puede cambiar el emulador/core desde el menú principal /configuración de juegos /configuración avanzada por sistema /Arcade mame /emulador. También por juego, pulsando select sobre el juego ,en la opción configuración de juego/emulador.** 

Emulador/core y (romset compatible):  Advancemame standalone(0.106)**por defecto**

                                                               Libretro Mame 2003/2003 Plus (0.78)

                                                               Libretro Mame 2010 (0.139)

                                                               Libretro Mame 2016 (0.174)

                                                               Libretro FbNeo (0.2.97.39-0.2.97.44)

                                                               Libretro MBA Mini (admite roms mixtas Mame 2010 (0.139)+ Final Burn Alpha (0.2.97.38)

Algunos usuarios pueden experimentar problemas , generalmente por usar un romset incompatible o mixto ,si la versión es desconocida se recomienda cambiar a emulador de Libretro Mame 2003+ o Fb Neo más compatibles ,o ir probando el que mejor funcione en cada caso. Para evitarlo La mejor opción sería buscar la versión que corresponde a cada emulador. Teniendo ésto en cuenta, **para revisar problemas se pueden usar/enviar  logs del sistema** desde el menú "scripts" de EmuELEC o carpeta compartida en red "logfiles"/**"emuelec.log".**

Ésto es todo amigos. Cualquiera es libre de editar el post para corregir,modificar o añadir información si lo desea.