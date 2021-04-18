¿Qué es una wiki?

Una wiki en github es la parte de un projecto de github donde se encuentra toda la documentación respecto al mismo.

¿Para que suele usarse?

Suele usarse para brindar información del correcto uso del proyecto, una recapitulación de los cambios que sufrió el mismo, etc.

Explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática.

Memoria estática es referido a una parte de memoria resevada para una determinada variable la cual no puede ser modificada durante el tiempo de ejecución, por otra parte la memoria dinámica a pesar de de ser también un espacio de memoria reservado para una variable, esta puede ser modificada durante el tiempo de ejecución (por ejemplo, incrementando).

¿Cuáles son las características de cada una? 

Dinámica:
* Utiliza una parte de la memoria principal denominada heap.
* Apoya el uso eficiente de la memoria durante la ejecución.
* Requiere de apuntadores que almacenen direcciones de memoria real.
* Cada vez que se este reservando memoria esta debe ser liberada antes de salir del programa.

Estática:
* Se define explícitamente al declarar una variable, ya sea global o local.
* El compilador genera automáticamente el espacio de memoria.
* Se mantiene fija durante toda la vida de la variable.

¿En qué casos se debe usar cada una?

Se usa memoria estática cuando se tiene la información sobre el tamaño de la variable a crear en cambio cuando no se posee información sobre la característica antes mencionada se recurre a uso de memoria dinámica.
