Primero agradecer a Dewen por documentarlo en Discord

Para habilitarlo es necesario añadir o modificar las siguientes entradas en /storage/.config/emuelec/configs/advmame/advmame.rc

* device_keyboard sdl
* device_mouse sdl
* device_video sdl
* device_video_output overlay

Los siguientes son opcioanles, pero podeis configurarlo por si hubiera problemas de velocidad

* display_vsync yes
* display_mode sdl_1920x1080

El siguieten setting es también sugerido y opcional

* display_expand 1

Para más información sobre advmame por favor revisar [Documentación Oficial ADVMame](https://www.advancemame.it/doc-advmame)
