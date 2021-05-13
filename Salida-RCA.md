# ¿Que es RCA?
* Mas información en: https://es.wikipedia.org/wiki/Conector_RCA

# ¿Que podemos hacer con el?
Podemos utilizarlo para conectar nuestros tvbox en televisores que no tienen HDMI, como pueden ser la mayoría de CRTs. Ya que este método nos permitirá conectar nuestro tvbox, mediante la salida AV, a televisores con entrada RCA o SCART(mediante un conector). 

# ¿Que resoluciones soporta?
* 480cvbs (NTSC 60Hz)
* 576cvbs (PAL 50Hz)

# ¿Que tengo que hacer?
Existen 2 métodos actualmente para usar la salida RCA de nuestro tvbox.
## Método 1
Requisitos:
- Tener una tv con HDMI

**Instrucciones**
1. Conectamos el dispositivo con EmuELEC a una pantalla con HDMI.
2. Cuando haya encendido. Pulsamos `Start` en el menu de Emulastation y nos saldrá una ventana emergente llamada `Menú Principal`.
2. Nos vamos a `EmuELEC Setting` y presionamos a `Video Mode`.
3. Aquí seleccionamos `576CVBS` si nuestra pantalla es `PAL de 50HZ` y sino `480CVBS`, si es `NTSC de 60Hz`.
4. Volvemos a `Menu Principal` y se nos advertirá si estamos seguros del cambio que hemos realizado, presionamos `Si`.
5. Después de presionar `Si`. En la parte superior, nos saldra un bocadillo advirtiéndonos que el cambio se realizara cuando reiniciemos.
6. Apagamos el Tvbox y la conectamos a nuestro televisor con entrada RCA/AV.
7. Encendemos el tvbox y la tele. Y comprobaremos que ya se visualiza correctamente en nuestro televisor CRT o con entrada AV/RCA.


## Método 2
**Requisitos:**
- Un ordenador

**Instrucciones:**
1. Conectados el pendrive/SD donde tengamos EMUELEC instalado a nuestro ordenador.
2. Creamos un fichero llamado `EE_VIDEO_MODE`, que no tenga ninguna extensión en la raíz de la tarjeta. Es decir, que no se llame ni EE_VIDEO_MODE.txt, ni EE_VIDEO_MODE.mp4. **SE TIENE QUE LLAMAR SI O SI "EE_VIDEO_MODE"**.
3. En el interior del fichero, escribe `480cvbs` o `576cvbs` y guarda los cambios. (480 se suele utilizar en televisores NTSC, mientras que 576 en PAL)
4. Metemos la SD en nuestro tvbox, conectamos el cable RCA a la salida AV de nuestro tvbox y a nuestra televisión.
5. Encendemos el tvbox y comprobamos si se visualiza correctamente.


# Adaptar Crystal Theme
El tema por defecto de EmuELEC es Crystal. Se puede adaptar para que se muestre correctamente en las pantallas CRT que tienen una relación de aspecto 4.3. 
**Instrucciones:**
1. Pulsamos `Start` en el menú de selección de sistema y nos aparecerá un menú emergente, llamado `Menú Principal`. 
2. Nos vamos a `Configuración de la interfaz` y luego a `Configuración del tema`.
3. Posteriormente buscamos `Relación de Pantalla` y la ponemos en `4:3 (CRT)`.

**Agradecimientos a:**
Dim, creador del tema Crystal. Por ofrecernos esta posibilidad en su tema.

# No tengo imagen
Algunos cables, vienen invertidos el cable de color blanco con el de color amarillo, cambiando la posición se suele resolver el problema.

# La imagen se ve en blanco y negro
La resolución que has puesto no la soporta tu televisión. Así que si has puesto 480cvbs, cámbiala por 576cvb y vuelve a probar si ya se visualiza correctamente.

# No tengo audio
Para ello, nos vamos al `Menú Principal` -> `EmuELEC Setting` -> `Dispositivo de Audio`. Cambiamos de `AUTO` a `0,1` y reiniciamos. Y ya deberíamos tener sonido.

**P.D:** 0,1 es la salida Analógica y la 0,0 el HDMI





