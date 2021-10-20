# Formato del registro
Nuestros registros a ser utilizados para esta implementación deben poseer los siguientes campos de manera pública:
```c++
int nextDel;
char ref;
```

# Métodos Utilidad
En este apartado listaremos los principales metodos que fueron de utilidad para el desarrollo de las funciones principales requeridas.
```c++
void write_record(AddressType pos, fstream& file, Record& record, FileID FileID);
void read_record(AddressType pos, fstream&file, Record& record, FileID FileID);
void insert_all(vector<Record>& record);
```

# Métodos implementados
## Inserción de registros
```c++
void add_record(Record record);
```
Para la implementación de la siguiente función se siguio el siguiente "train of thoughts".

 - En caso el archivo se encuentre vacio, se escribe la información del primer registro recibido, en caso de que se intente insertar un bloque de registros. A su vez se le coloca el estado de eliminación/eliminado en falso y el archivo es escrito.

- Una vez verificado el estado del archivo, se procede a revisar el estado del archivo auxiliar con la función ```is_full()``` verificando que no supere la capicidad máxima definida. De ser así, se reconstruye el archivo.

- Consiguientemente, revisamos el estado de los archivos eliminados que se encuentran guardados en el archivo de datos ```datafile.dat```, en caso sea falso se debe utilizar busqueda bineria. De caso contrario se utiliza la busqueda secuencial para encontrar el registro nuevo al que apuntaría.

- Por último, procedemos a actualizar los atributos ```int nextDel``` y ```char ref``` del registro en función del nuevo registro a insertar y del registro nuevo a ser apuntado. Cabe recordar que todas las actualizaciones de los atributos de un registro se debe escribir  otra vez en su archivo correspondiente. Para ello se tiene que analizar dos posibles casos:
    - Por un lado, cuando intentamos insertar un registro que posee una llave menor a la del primer registro almacenado en el archivo ```datafile.dat``` se debe actualizar los campos de utilidad del primer registro para ser escrito en el archivo ```auxfile.dat```.

    - Por otra parte, vendria a ser cuando tenemos un archivo con todos los registros con su estado de eliminación ```true```. En este, caso el nuevo registro a ser insertado pasa a ser el HEAD del ```datafile.dat``` escribiendo su posición y referencia en el mismo y el registro se almacena en el auxiliar.

## Busqueda de registros
```c++
void search(Key key);
```

