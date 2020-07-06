# ¿Que es RCA?
* Mas información en: https://es.wikipedia.org/wiki/Conector_RCA

# ¿Que podemos hacer con el?
Podemos utilizarlo para conectar nuestros tvbox en televisores que no tienen HDMI, como pueden ser la mayoría de CRTs. Ya que este método nos permitirá conectar nuestro tvbox, mediante la salida AV que tienen, a televisores con entrada RCA o SCART(mediante un conector). 

# ¿Que resoluciones soporta?
* 480cvbs (ntsc)
* 576cvbs (pal)

# ¿Que tengo que hacer?
1. Nos vamos a la raíz de nuestra tarjeta SD o pendrive, donde tengamos EmuELEC instalado
2. Creamos un fichero llamado "EE_VIDEO_MODE", que no tenga extensión ninguna. Es decir, que no se llame ni EE_VIDEO_MODE.txt, ni EE_VIDEO_MODE.mp4. **SE TIENE QUE LLAMAR SI O SI "EE_VIDEO_MODE"**.
3. En el interior del fichero, escribe "480cvbs" o "576cvbs" y guarda los cambios. (480 se suele utilizar en televisores NTSC, mientras que 576 en PAL)
4. Metemos la SD en nuestro tvbox, conectamos el cable RCA a la salida AV de nuestro tvbox y a nuestra televisión.
5. Encendemos el tvbox y comprobamos si se visualiza correctamente.


# No tengo imagen
Algunos cables, vienen invertidos el cable de color blanco con el de color amarillo, cambiando la posición se suele resolver el problema.

# La imagen se ve en blanco y negro
La resolución que has puesto no la soporta tu televisión. Así que si has puesto 480cvbs, cámbiala por 576cvb y vuelve a probar si ya se visualiza correctamente.

# No tengo audio
Para ello, nos vamos al menú principal -> EmuELEC Setting -> Dispositivo de Audio. Cambiamos de AUTO a 0,1 y reiniciamos. Y ya deberíamos tener sonido.

**P.D:** 0,1 es la salida Analogica y la 0,0 el HDMI

