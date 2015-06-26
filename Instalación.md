# Guia de configuración

La presente guía esta orientada para servidores apache alojados en Windows (concretamente WAMP Server).

Se instala la aplicación, una vez ejecutada habilitamos el mod rewrite engine de la siguiente forma
![WAMP Rewrite Mod](http://i60.tinypic.com/5wwayq.png)

Una vez habilitado el módulo ingresamos a phpMyadmin por medio de [http://localhost/phpmyadmin](http://localhost/phpmyadmin). Allí crearemos una nueva base de datos a la que pondremos un nombre cualquiera (en el ejemplo la llamamos **gestionmk**) y asignaremos privilegios sobre esta base de datos a un usuario nuevo (en el ejemplo el usuario es **usuariodb**) con la contraseña que deseemos, finalmente importamos las tablas del archivo gestionmk.sql dentro de la carpeta includes y tendremos ya listo el entorno.

Se puede ver el proceso aquí descrito en imágenes:
![](http://i60.tinypic.com/rrvbzd.jpg)
![](http://i57.tinypic.com/16l0102.jpg)
![](http://i59.tinypic.com/2rdbu6g.jpg)
![](http://i59.tinypic.com/11m9dkz.jpg)
![](http://i59.tinypic.com/ibvznp.jpg)
![](http://i58.tinypic.com/2ijnh8h.jpg)

Ahora ya se habrán importado las tablas usuarios y mikrotiks, en usuarios estarán los parámetros de cada usuario asignado y en mikrotiks podremos establecer distintos equipos con diversos usuarios para su única consulta.
Configuramos nuestro primer mikrotik, para ello vamos a la tabla usuarios y damos click en insertar, donde llenaremos con los campos nombre, usuario, contraseña e ip.
![](http://i60.tinypic.com/2ic5dtd.jpg)

Ahora copiaremos toda la carpeta includes al directorio raíz de wamp en C:\Wamp
![](http://i57.tinypic.com/2079ufb.jpg)
Abriremos el archivo variables.php y cambiaremos la contraseña de la base de datos por la que hayamos asignado
![](http://i59.tinypic.com/2d6tdt0.jpg)
Una vez insertados iremos a [http://localhost/mikrotik](http://localhost/mikrotik) e ingresaremos sesión con usuario admin y contraseña admin y escogeremos de la lista nuestro mikrotik.