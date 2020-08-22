Recientemente, se nos ha comunicado, que ha habido varios casos de TVbox con RAMs falseadas. Es decir, que el tvbox tenga una RAM inferior a la indicada por el sistema operativo. Esto nos puede traer un gran dolor de cabeza, para buscar el dtb compatible con nuestro tvbox. Ya que si usamos un dtb de 4GB y nuestro dispositivo realmente tiene 2GB, no arrancara. Para ver la RAM que tiene nuestro tvbox, tenemos diferentes formas de hacerlo.

**Recomendación: Si detectáis que vuestro tvbox tiene la rom falseada, os recomendamos que se lo reclaméis a vuestro vendedor. Ya que os han vendido algo que no cumple con la características anunciadas.**

# Metodo 1 (Mediante APP) MAS EFICIENTE
1. Nos descargamos "Fill RAM memory" de la PlayStore (https://play.google.com/store/apps/details?id=me.empirical.android.application.fillmemory)
2. La ejecutamos y pulsamos a "Fill Full Ram"
3. Comenzara a hacer un test. Si llega al 50% o antes. Y crashea, es que la ram esta falseada.

# Metodo 2 (Mediante terminal)
Actualmente, ya no se recomienda. Ya que en los tvbox recientes, han encontrado la manera para que no lea el valor real, por lo que este método no nos serviría. Pero si tenemos un tvbox de la época de los s905 y s905x, posiblemente nos funcione.

1. Nos descargamos "Terminal Emulator for Android" de la PlayStore (https://play.google.com/store/apps/details?id=jackpal.androidterm)
2. Lo ejecutamos y escribimos "free -m"
3. Y nos dará la capacidad real de nuestra memoria ram.