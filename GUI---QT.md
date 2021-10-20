# QT
Hemos utilizado la herramienta gráfica QT para realizar una interfaz de usuario donde se podra acceder a ambos métodos de organización de archivos.

## Ventana principal
Como se puede observar en la imagen de abajo, tenemos nuestra ventana principal de usuario que contiene tres secciones las tablas disponibles, la caja de entrada para el query principal, los botones correspondientes para las funciones y el espacio donde se mostraran nuestros ```datafile.dat```.

![test](https://media.discordapp.net/attachments/900153196129955860/900274997770194954/unknown.png?width=582&height=459)

## Sequential File
### Carga de la tabla y muestra de los datos
En este caso, insertamos en el query a obtener que viene a ser ```INSER INTO TABLE ORDER from ('../EduData.csv') using INDEX SEQUENTIAL;``` donde se obtendra la ruta del archivo y este sera cargado e insertado a través del método de organización de SequentialFile. 

![](https://media.discordapp.net/attachments/900153196129955860/900275350913810513/unknown.png?width=582&height=459)

Una vez presionado el boton de enviar, se cargara la tabla con todos los registros guardados, los registrados mostrados son cargados con el método elegido y del archivo de donde se inserto la tabla inicialmente.

![](https://media.discordapp.net/attachments/900153196129955860/900275439099072582/unknown.png?width=583&height=459)

Por otra parte, una vez insertada la tabla a través del Sequential File, tenemos las opciones de ejecutar comandos CRUD 