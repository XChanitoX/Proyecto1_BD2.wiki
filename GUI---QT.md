# QT
Hemos utilizado la herramienta gráfica QT para realizar una interfaz de usuario donde se podra acceder a ambos métodos de organización de archivos.

## Ventana principal
Como se puede observar en la imagen de abajo, tenemos nuestra ventana principal de usuario que contiene tres secciones las tablas disponibles, la caja de entrada para el query principal, los botones correspondientes para las funciones y el espacio donde se mostraran nuestros ```datafile.dat```.

![test](https://media.discordapp.net/attachments/900153196129955860/900274997770194954/unknown.png?width=582&height=459)

## Sequential File
### Carga de la tabla y muestra de los datos
En este caso, insertamos en el query a obtener que viene a ser ```INSER INTO TABLE ORDER from ('../EduData.csv') using INDEX SEQUENTIAL;``` donde se obtendra la ruta del archivo y este sera cargado e insertado a través del método de organización de SequentialFile. 

![](https://media.discordapp.net/attachments/900153196129955860/900275350913810513/unknown.png?width=582&height=459)

### CRUD
Una vez presionado el boton de enviar, se cargara la tabla con todos los registros guardados, los registrados mostrados son cargados con el método elegido y del archivo de donde se inserto la tabla inicialmente.

![](https://media.discordapp.net/attachments/900153196129955860/900275439099072582/unknown.png?width=583&height=459)

Por otra parte, una vez insertada la tabla a través del Sequential File, tenemos las opciones de ejecutar comandos CRUD. Comenzaremos con una inserción, en este caso el campo encima del botón a insertar recibe los parametros de la tabla ```EduData.csv``` separados por comas y los inserta al ```datafile.dat```. En este caso insertamos lo siguiente: ```16,M,KW,KuwaIT,MiddleSchool,G-01,A,IT,F,Father,30,40,22,66,Yes,Good,Above-7,M``` y se puede observar instantanemente debido a que la tabla se actualiza a posteriori.

![](https://media.discordapp.net/attachments/900153196129955860/900275853647290399/unknown.png?width=581&height=459)

A su vez, podemos realizar la función de busqueda secuencial dónde insertaremos la llave principal de nuestra tabla (```GradeID```) en el campo que se encuentra encima del boton de "Search" que una vez presionado actualizara la tabla mostrando el o los campos con la llave primaria.

![](https://media.discordapp.net/attachments/900153196129955860/900276151853912085/unknown.png?width=583&height=459)

Además, podemos realizar la busqueda por rango de la misma forma llenando el campo de texto que se encuentra encima del botón dónde el mismo recibira dos llaves primarios de la tabla(```GradeID```) separados por una coma. Una vez accionado el botón se mostraran los registros que se encuentren en el rango dado en la tabla inferior.

![](https://media.discordapp.net/attachments/900153196129955860/900276471745089586/unknown.png?width=582&height=459)

Por último, tenemos la función de eliminar que recibira, en el campo de texto que se encuentra encima del botón, la llave primaria de la tabla (```GradeID```) y el registro o primer registro encontrado con la misma sera eliminado. Finalmente como en las demás funciones, la tabla se actualizara con los cambios realizados.

![](https://media.discordapp.net/attachments/900153196129955860/900276667463909376/unknown.png?width=584&height=459)