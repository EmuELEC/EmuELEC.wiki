# ¿Por qué forzar RGB?
Se suele forzar RGB en televisores Sony y Philip del 2010 mas o menos, ya que estos no soportan el espacio de color por defecto que viene en EmuELEC, `YUV444`. Provocando errores en la imagen como ponerse el televisor en verde, parpadeos y otras cosas raras.

# ¿Cómo lo solvento?
1. Nos conectamos mediante SSH a nuestro tvbox. (**Usuario:** root,**Contraseña:** emuelec)
2. Introducimos el comando:
`nano /storage/.config/custom_start.sh`
3. Se nos abrirá un editor de texto y pegamos una de estas líneas, dependiendo de si usamos **Amlogic** o **Amlogic-NG**:

**Amlogic**
```
(
echo 1 > /sys/class/amhdmitx/amhdmitx0/output_rgb
)&
```
**Amlogic-ng**
```
(
echo "rgb,now" > /sys/class/amhdmitx/amhdmitx0/attr
)&
```
4. Guardamos los cambios, pulsando `Ctrl+X`, después `"Y"` y por ultimo pulsamos el botón enter/intro del teclado.
5. Reiniciamos el tvbox (podemos usar el comando `reboot`) y ya debería estar solventado.

# ¿Cómo podemos comprobar que se a efectuado el cambio?
1. Conectamos mediante ssh y introducimos el siguiente comando. `cat /sys/devices/virtual/amhdmitx/amhdmitx0/config`
2. El comando nos debería devolver un mensaje como el siguiente:
```
cur_VIC: 16
cur_video_param->VIC=16
VIC: 16 1920x1080p60hz
Colour depth: 10-bit
Colourspace: RGB
Colour range: default
EOTF: SDR
YCC colour range: limited
Colourimetry: BT.709
PLL clock: 0xdb14049a, Vid clock div 0x000b0000
audio config: on
audio on/off: on
audio source: SPDIF
audio type: L-PCM
audio channel num: 2 channels
audio sample rate: 44.1kHz
audio sample size: 16bit
3D config: off
```
3. Buscamos la linea `Colourspace:`. Si pone al lado `RGB`, es que el cambio se ha realizado correctamente. Pero si sale `YUV444`, algo ha salido mal.

# Agradecimientos a:
**Lekand** (usuario de discord), por encontrar la linea para forzar el RGB en Amlogic-ng