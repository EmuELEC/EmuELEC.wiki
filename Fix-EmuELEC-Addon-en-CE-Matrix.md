Desde la versión de **CoreELEC 19.2 Matrix** que se empezó a utilizar **Kodi 19 Matrix**, ya no permite instalar la versión actual del Addon de EmuELEC(la 3.6) por estar basado en una versión de python inferior a 3.0. Pero para solventarlo hay una sencilla solución:

### Instrucciones:
1. Descomprimimos el fichero .zip de `EmuELEC Addon` y buscamos el fichero `addon.xml`
2. Abrimos el fichero `addon.xml` mediante un editor de texto (Se recomienda usar notepad++ y evitar el blog de notas de Windows)
3. A continuación, buscamos la linea:

`<import addon="xbmc.python" version="2.1.0"/>`

Y la sustituimos por 

`<import addon="xbmc.python" version="3.0.0"/>`

4. Guardamos los cambios, volvemos a comprimir el addon y ya tendríamos el addon preparado para instalarlo en CoreELEC Matrix.