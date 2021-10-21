# Consideraciones
Para la construcción del **Extendible Hashing** se implementó con la idea de una árbol binario con una altura máxima. Para utilizar esta clase _ExtendibleHash_ se debe definir el tipo de registro y el tipo de dato de su _key_. En esta ocasión, estamos utilizando un dataset de datos de una institución educativa en el cual tiene campos como _id_ que será su llave primaria, _gender_, entre otros que especificaremos a continuación.

# Descripcion del Codigo 
Para la implementación de esta estructura de indexación se han utilizado las siguientes clases:
* _class Bucket_
* _class FreeList_
* _class ExtendibleHash_

## class Bucket
Un bucket generalmente corresponde a un bloque de memoria en donde se almacena uno o más registros. Los datos para la extructura de indexación en archivos Hash-based Index se almacenarán en los Buckets que tendrá un factor de bloque = 0.

###Atributos
```cpp
Record arrayRecords[BLOCKFACTOR];```: En este arreglo de registros se guardarán todos los datos y tendrá una longitud máxima que se define en el _factor de bloque_

```int nextBucket```: 
### Metodos
```
void insert(Record record);
```

### Complejidad
