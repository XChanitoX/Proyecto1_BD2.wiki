# Consideraciones
Para la construcción del **Extendible Hashing** se implementó con la idea de una árbol binario con una altura máxima. Para utilizar esta clase _ExtendibleHash_ se debe definir el tipo de registro y el tipo de dato de su _key_. En esta ocasión, estamos utilizando un dataset de datos de una institución educativa en el cual tiene campos como _id_ que será su llave primaria, _gender_, entre otros que especificaremos a continuación.

# Descripcion del Codigo 
Para la implementación de este método de organización de archivos se han utilizado las siguientes clases:
* _class_ Bucket
* _class_ FreeList
* _class_ ExtendibleHash

### Metodos
```
void insert(Record record);
```

### Complejidad
