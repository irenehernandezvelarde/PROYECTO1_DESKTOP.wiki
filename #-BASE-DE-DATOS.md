## CREACIÓN BASE DE DATOS EN SQLITE
1. Eliminar la tabla por si previamente existe:

    Para comenzar, usamos el comando "_DROP TABLE IF EXISTS_", para asegurarnos de que no tenemos creada la tabla, ya que sino nos daría un error al intentar crear la misma tabla dos veces.

   ![borrar_tabla](https://github.com/irenehernandezvelarde/PROYECTO1_DESKTOP/blob/dev/Images/eliminar_tabla_si_existe.png)

2. Crear la tabla:

   Continuamos usando el comando "_CREATE TABLE IF NOT EXISTS_", para crear una tabla en caso de que no exista previamente. Usamos el comando de creación a continuación para crear una tabla y definimos un nombre de tabla como «_userCredentials_». Hemos especificado algunos campos con los tipos de datos dentro de la tabla de _userCredentials_. Los campos de la tabla de mascotas incluyen **id**, **name** y **password** con los diferentes tipos de datos según sus necesidades.

   ![creacion_tabla](https://github.com/irenehernandezvelarde/PROYECTO1_DESKTOP/blob/dev/Images/crear_tabla.png)

* En la primera columna **id** ponemos NOT NULL para asegura que el valor particular no se deja en blanco en un registro. PRIMARY KEY y AutoIncrement elaboran el atributo este id y por último especificamos que es de tipo _integer_.
* En la segunda columna **name** también especificamos que no puede ser un campo nulo y que este será de tipo _string_.
* Por último, en la tercera columna **password** tendremos las mismas especificaciones que con el campo **name** ya que ambos son campos que no pueden quedar vacíos y serán textos.


