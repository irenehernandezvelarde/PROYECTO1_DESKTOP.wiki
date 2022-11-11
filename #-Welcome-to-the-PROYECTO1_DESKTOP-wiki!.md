## BASE DE DATOS SQLITE
* Para comenzar, usamos el comando _CREATE TABLE_ para crear una tabla. Usamos el comando de creación a continuación para crear una tabla y definimos un nombre de tabla como «_userCredentials_». Hemos especificado algunos campos con los tipos de datos dentro de la tabla de _userCredentials_. Los campos de la tabla de mascotas incluyen **id**, **name** y **password** con los diferentes tipos de datos según sus necesidades.

   ![creacion_tabla](https://github.com/irenehernandezvelarde/PROYECTO1_DESKTOP/blob/dev/Images/base_de_datos_creacion_tabla.png)

* En la primera columna **id** ponemos NOT NULL para asegura que el valor particular no se deja en blanco en un registro. PRIMARY KEY y AutoIncrement elaboran el atributo este id y por último especificamos que es de tipo _integer_.
* En la segunda columna **name** también especificamos que no puede ser un campo nulo y que este será de tipo _string_.
* Por último, en la tercera columna **password** tendremos las mismas especificaciones que con el campo **name** ya que ambos son campos que no pueden quedar vacíos y serán textos.
