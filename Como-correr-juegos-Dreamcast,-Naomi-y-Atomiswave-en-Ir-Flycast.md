Este documento ha sido escrito por 6alileo de Retroarena y se han realizado algunas modificaciones por parte del equipo de EmuELEC. Entre ellas la traduccion de esta guia.

Usando Ir_flycast en EmuELEC
EmuELEC tiene Ir-flycast como emulador opcional para Dreamcast, Naomi y Atomiswave. A continuacion, os explicaremos que hace falta para hacerlo funcionar:

# Dreamcast
## Dreamcast BIOS
Las bios las tienes que meter en:

`/storage/roms/bios/dc`

Y los ficheros correspondientes de la BIOS se deben llamar:

* dc_boot.bin
* dc_flash.bin

[Para obtener mas información sobre las bios y roms de dreamcast. haga click aqui](https://github.com/RetroPie/RetroPie-Setup/wiki/Dreamcast)

| Archivo | Region | md5sum | CRC32 | Comentario |
| :--: | :--: | :--: | :--: | :--: |
| dc_boot.bin | World | e10c53c2f8b90bab96ead2d368858623 | 89f2b1a1 | |
| dc_flash.bin | USA | 0a93f7940c455905bea6e392dfde92a4 | c611b498 | |
| dc_flash.bin | Europe | 23df18aa53c8b30784cd9a84e061d008 | b7e5aeeb | |
| dc_flash.bin | Japan | 69c036adfca4ebea0b0c6fa4acfc8538 | 5f92bf76 | |
| naomi_boot.bin | Japan | 3bffafac42a7767d8dcecf771f5552ba | D2A1C6BF | NAOMI Bios - Optional/Required for NAOMI Games |
| dc_flash.bin | Clock Fixed | 2f818338f47701c606ade664a3e16a8a | | Recommended |
| dc_boot.bin | World | d552d8b577faa079e580659cd3517f86 | |
| dc_boot.bin | Free | d407fcf70b56acb84b8c77c93b0e5327 | 61d5613f | Hack |
| dc_flash.bin | Free | 93a9766f14159b403178ac77417c6b68 | e0d202a2 | Hack |
| dc_boot.bin | Free | d552d8b577faa079e580659cd3517f86 | 558f456e | atreyu187 Hack |
| dc_flash.bin | Free | 74e3f69c2bb92bc1fc5d9a53dcf6ffe2 | bda0e9aa | atreyu187 Hack |
* A MAME format BIOS file (naomi.zip) from a recent (post 0.154) MAME build can be used instead of naomi_boot.bin

## Dreamcast Roms
Las rom deben estar en formato `.cdi`, `.gdi`, or `.chd` y se deben guardar en:
`/storage/roms/dreamcast`

Para los ficheros .chd, transformados con chdman.exe de MAME. Tendrás que guardar los ficheros .chd y su .zip en su correspondiente carpeta. Por ejemplo: (`/storage/roms/dreamcast/ikaruga.zip` `/storage/roms/dreamcast/ikaruga/gdl-0010.chd`)

# Atomiswave/Naomi

## Atomiswave/Naomi BIOS

### Instrucciones BIOS
Descarga un pack de BIOS de Mame y guardas los ficheros en el directorio:
`/storage/roms/bios/dc`

* airlbios.zip
* awbios.zip
* f355bios.zip
* f355dlx.zip
* hod2bios.zip
* naomi.zip

### Selección de BIOS
El emulador permite seleccionar la BIOS apropiada mediante la interfaz de retroarch en `Options` -> `Region`. Por defecto esta en `USA`. Pedo puede seleccionar `Japan` o `Europe` de las bios exportadas.

Retroarch permite guardar las opciones por rom, selecionando el nombre de la ROM en el menu `Options` (La opcion se encuentra entre las primeras opciones)

Eso si, algunas Roms necesitaran usar la region `Japan` como pueden ser:
* ausfache
* azumanga
* bdrdown
* chocomk
* cvsgd
* derbyoc
* derbyoc2
* dybb99
* dybbnao
* ggram2
* ggxxac
* ggxxrl
* ggxxrlo
* ggxxsla
* ikaruga
* inunoos
* jingystm
* kurucham
* lupinsho
* luptype
* mamonoro
* marstv
* mbaa
* mbaao
* meltyb
* meltybld
* meltyblo
* meltybo
* moeru
* psyvar2
* qmegamis
* quizqgd
* radirgy
* radirgyn
* radirgyo
* rhytngk
* senko
* senkoo
* shangril
* shikgam2
* sl2007
* ss2005
* ss2005o
* starseek
* suchie3
* takoron
* tduno
* tetkiwam
* trgheart
* trghearto
* trizeal
* undefeat
* usagiym
* zunou

## Atomiswave/Naomi Roms

### Formato de Roms
Las roms de Mame (0.198 o superior) ahora son compatibles despues de actualizar el core. Permitiendo cargar ficheros BIN/DATA y usar la "Seleccion de BIOS, previamente comentada.

Los ficheros `.bin`, `.dat`, o `.zip` deben estar en el directorio:

`/storage/roms/naomi` para Naomi

o

`/storage/roms/atomiswave` para Atomiswave

Para ficheros .chd, en los que se haya usado chdman.exe de MAME. Se debe guardar el CHD con su zip en su correspondiente carpeta. Ejemplo (`/storage/roms/naomi/ikaruga.zip` `/storage/roms/naomi/ikaruga/gdl-0010.chd`)

En caso, de que no prefiera separar las ROMs de Naomi y Atomiswave en diferentes carpetas. Puedes usar el mismo directorio para ambas. Es decir, que puedes guardar roms de NAOMI en el directorio de Atomiswave y roms de Atomiswave en Naomi.

## Codigos de Errores
# PENDIENTE TRADUCIR

If you get an error code during boot, you will need to enter TEST mode. To do this, go to RetroArch RGUI then `Options` and enable `Allow Naomi service buttons`. You can enter TEST mode via L3 button and R3 to cycle thru menu items.

### ERROR 02

Display: THIS GAME IS NOT ACCEPTABLE BY MAIN BOARD.

Resolution: The game isn't compatible with the USA BIOS, Select `Japan` as the Region in RetroArch RGUI Options.

### CAUTION 51

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Cabinet Type` -> `1Player(s)`

### CAUTION 54

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Monitor Type` -> `Vertical`. This will cause the game to display sideways, set the Screen Orientation to `Vertical` in RetroArch RGUI Options menu.

## Atomiswave/Naomi Compatibility List

The spreadsheet has been updated with BIN and Mame tabs. The BIN tab is outdated. The Mame tab has a list of roms to stay away from as they have issues.

[Click here](https://docs.google.com/spreadsheets/d/1DAFY-dUV4UgJVQ7_f3c-xo9gKSroeOID-f6rQksi0p0)