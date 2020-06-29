Los bezels/marcos solo funcionan en los emuladores que pertenecen a Libretro/Retroarch.

Para activar los bezels/marcos, nos tendremos que ir al menú principal y irnos a:

```
EmuELEC Setting
--- Habilitar marcos en RA
```
Con esta opción activada la próxima vez que iniciemos un juego que use Libretro/Retroarch, se iniciara el bezel por defecto.

Si quisiéramos descargar algunos bezels (Necesitaremos tener una conexión a internet), tendremos que irnos al menú principal y irnos a:
```
Actualizaciones y Descargas
-- Proyecto Bisel
--- Instalar Bisel
```

Buscamos el bezel de la plataforma que nos interesa. Esperamos a que se descargue y instale. Y a continuación comprobamos si funciona correctamente.

**IMPORTANTE:** EL bezel compara el nombre de tu ROM actual. Es decir que si su nombre no coincide con el bezel, no se instalara. Los nombres están basado en el de las ROMS No-Intro.

Si quieres instalar bezels o las pantallas splash manualmente, los tendrías que meter en el directorio `Bezels` o `Splash` (Para ello, podremos usar Samba o algún gestor ssh como puede ser filezilla o winscp en lo que su directorio seria `/storage/roms/bezels` y `/storage/roms/splash` ), dentro de este directorio creamos la carpeta de plataforma que nos interese (Por ejemplo, /storage/roms/bezels/nes) y en su interior guardamos los bezels, con el nombre de la ROM. Solo soporta ficheros .png y .cfg.
