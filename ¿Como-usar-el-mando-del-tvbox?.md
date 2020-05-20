## ¿Para que podemos utilizar el mando de nuestro tvbox en EmuELEC?
El mando de nuestro tvbox, lo podemos utilizar para movernos entre los menús de EmuELEC o para ayudarnos a obtener un mejor control del contenido multimedia (Play, pause, rebobinar).

## Instalación
**Requisitos:**
- EmuELEC 3.6 o posterior (En versiones anteriores, esto no esta implementado)
- Un remote.conf (Amlogic remote) o una configuración Meson-IR (Ambos no pueden convivir a la vez)

**Instrucciones:**
1. Tendremos que buscar, una configuración para nuestro mando compatible. Actualmente el mejor repositorio que podemos encontrar para nuestros tvbox, es el siguiente: https://mega.nz/folder/HskzhZRY#lyIxBd51cCMbbwZMNXkmuA 
2. Luego de descargarnos el fichero correspondiente a nuestro mando.Tenemos que pasarlo a nuestro tvbox,pero dependiendo de si hemos elegido usar los Amlogic Remote o si hemos elegido el Meson-IR el método varia:

**Meson-IR:**

```
Copiar el KEYFILE en /storage/.config/rc_keymaps
Copiar rc_maps.cfg en /storage/.config
 ```

**Amlogic Remote:**

```
Copiar remote.conf en /storage/.config
```

**Agradecimiento:**
Al CoreELEC Team y a sus usuarios, por el gran repositorio de mando que tienen (https://discourse.coreelec.org/t/repository-for-amlogic-meson-ir-remote-controllers/11023)