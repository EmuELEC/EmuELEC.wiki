# ¿Para que podemos utilizar el mando de nuestro tvbox en EmuELEC?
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
Al CoreELEC Team y a sus usuarios, por el gran repositorio de mandos que tienen (https://discourse.coreelec.org/t/repository-for-amlogic-meson-ir-remote-controllers/11023)

# ¿Como puedo mapear el mando? (Meson-IR)
En caso, de que no encontremos un archivo de configuración adecuado para nuestro tvbox. Nos tocara mapear el mando manualmente.

1. Nos conectamos mediante SSH y escribimos:
```
systemctl stop eventlircd
```
2. A continuación, ejecutamos el siguiente comando que iniciara el ir-keytable.
```
ir-keytable -p NEC,RC-5,RC-6,JVC,SONY -t
```
3. Vamos presionando los botones y anotamos los códigos de cada botón con su supuesta función. Para posteriormente, preparar el fichero de configuración.
4. Descargamos un fichero de ejemplo, para crear nuestra configuración fácilmente. Por ejemplo [ESTE](https://raw.githubusercontent.com/CoreELEC/CoreELEC/coreelec-9.0/packages/sysutils/v4l-utils/keymaps/mecool).

**Aviso: NO ELIMINAR LA PRIMERA LINEA DEL FICHERO.**

5. Vamos sustituyendo los códigos por los nuestros, si faltara alguna función. [AQUI tienes una lista de funciones disponibles](http://ix.io/19sO).

6. Luego de terminar de crear nuestro fichero  de configuración, lo tendremos que guardar en:
```
/storage/.config/rc_keymaps/NOMBREDELBOX
```
7. Creamos un fichero el fichero "/storage/.config/rc_maps.cfg", que tenga la siguiente linea en su interior.
```
meson-ir * NOMBREDELBOX
```
8. Ahora tenemos que carga el fichero de configuración y posteriormente reiniciamos.
```
ir-keytable -a /storage/.config/rc_maps.cfg -s rc0
reboot
```
9. Si todo ha salido correctamente y estamos satisfechos con el resultado. Ya habremos terminado y podemos disfrutar de este.
