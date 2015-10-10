# Generador Angular Yeoman

Para iniciar el sitio web utilizamos el generador [angular](https://github.com/yeoman/generator-angular#readme) de  [Yeoman](http://yeoman.io/).

Utilizar un generador nos permite configurar de forma automática una
página web utilizando [grunt](http://gruntjs.com/) para automatizar las tareas repetitivas y
[bower](http://bower.io/) para la gestión de paquetes, teniendo en cuenta buenas
prácticas.

Primero creamos la carpeta donde vamos a guardar los archivos del sitio
y luego lo generamos

	$ mkdir admin.web
	$ cd admin.web
	$ yo angular

cuando generamos el sitio indicamos que se incluya la versión sass de bootstrap y algunos módulos angular (angular-animate.js, angular-cookies.js, angular-route.js, angular-sanitize.js, angular-touch.js).

Para probar en local utilizamos `grunt serve` y para correr los tests con karma `grunt test`.

Después de generar el sitio web realizamos unas modificaciones básicas
en el index y agregamos un favicon para irlo ajustando a las necesidades
específicas del proyecto.

# Repositorio Git

    commit ab2d86781363fe24ae13d20bbe2b627d4cfa7da8

Iniciamos un repositorio git y configuramos el usuario

    $ git init
    $ git config user.name "Vecino Programador"
    $ git config user.email "programador@vecino.com.co"
    $ git add -A
    $ git commit -m "Comienzo"

Luego creamos un repositorio remoto en Bitbucket y lo asociamos al repositorio local

    $ git remote add origin https://vprogramador@bitbucket.org/vecino/admin.web.git
    $ git push -u origin --all


# Producción

    commit aefc308eba5160c4a28cdbafe2c39199e30d9c62

Para subir la página a producción en Heroku tenemos que crear un archivo `Procfile`, crear el servidor en `web.js` y quitar el directorio `dist/` de `.gitignore` para que sea subido a heroku.

    $ echo "web: node web.js" > Procfile
    $ touch web.js

    // web.js
    var gzippo = require('gzippo');
    var express = require('express');
    var morgan = require('morgan');
    var app = express();

    app.use(morgan('dev'));
    app.use(gzippo.staticGzip("" + __dirname + "/dist"));
    app.listen(process.env.PORT || 5000);

Se deben instalar las dependencias del servidor

    $ npm install gzippo express morgan --save

El directorio `dist/` se genera con grunt

    $ grunt build

Luego hacemos el commit, iniciamos sesión en heroku, creamos el app y luego subimos el repositorio.

    $ git add -A
    $ git commit -m "Configura producción en Heroku"
    $ heroku login
    $ heroku create admin-vecino
    $ git push heroku

# Plantilla SB Admin 2

    commit 1744dd93dbcac33a6aa37d40cdfdf7395e9d6231

Instalamos en nuestro sitio web la plantilla de bootstrap [SB Admin 2](http://startbootstrap.com/template-overviews/sb-admin-2/).

    $ bower install startbootstrap-sb-admin-2 --save

**Es importante agregar `--save` para que los paquetes se agreguen a las dependencias y grunt los compile automáticamente**

## Personalización

### index

Quitamos el footer y cambiamos la barra de navegación, la metemos dentro de un wrapper y le modificamos un poco el estilo.

Cambiamos los elementos de la barra lateral y hacemos algunos ajustes de diseño.

### main

Agregamos unos páneles para acceder a los recursos.

**Siempre toca compilar el sitio antes de subirlo a heroku**

    $ grunt build
    $ git add -A
    $ git commit -m "texto commit"
    $ git push heroku

# BUG FIX - No carga estilos en producción (issues #1 y #2)

    commit d95a0179b403441ca91ebcc159ba820b84cf813f

Debido a que se había instalado la plantilla con `bower` pero sin la opción `--save`, `grunt` no sabía que tenía que agregar estos componentes a la hora de compilar los estilos.

Adicionalmente tocó modificar el `Gruntfile.js` para indicarle a `grunt` que debía copiar las fuentes awesome.

**Para probar cómo se ve el sitio web en producción utilizamos `foreman start`**

# BUG FIX - No funciona el dropdown del menú de usuario (issue #3)

    commit a5c6e9224b487570b0897724417fda9e72574537

El dropdown no funcionaba porque en el index estaba agregado dos veces bootstrap.js.

bootstrap.js estaba agregado dos veces porque estaba una vez como parte de bootstrap-sass-official y otra como parte de bootstrap, que es una dependencia de la plantilla.

Para que no se agregara dos veces, en el `Gruntfile.js` le dijimos a `wiredepp` que excluyera el bootstrap.js de bootstrap-sass-official.

# Refactorización Enrutamiento

    commit 38ca7cb5bc10154c5f023672b685e2326370600c

Vamos a implementar el enrutamiento por medio de estados utilizando `ui-router`. Lo instalamos con bower

    $ bower install --save angular-ui-router

Luego cambiamos los enrutamientos hechos con `ngRoute` en `app/scripts/app.js` por estados.

Primero creamos el estado `recursos`, que carga en la vista del index la plantilla `views/recursos/lista.html`. Como se le asigna la url `/` será el estado que se activará al cargar el index.

    // Recursos
   .state('recursos', {
      url: "/",
      templateUrl: "views/recursos/lista.html",
   })

Como ya no vamos a utilizar `ngRoute` tenemos que cambiar las etiquetas `<ng-view>` por `<ui-view>`.

Agregamos `ui.router` en las dependencias del módulo de la aplicación y quitamos `ngRoute`.

Finalmente desintalamos `ngRoute`

    $ bower uninstall --save angular-route


