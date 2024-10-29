# Funciones anónimas  

Las funciones anónimas también conocidas como funciones sin nombre o funciones lambda, son bloques de código que pueden se creados y utilizados sin la necesidad  de asignarles un nombre. A diferencias de las funciones con nombre, las funciones anónimas no tienen identificador y no pueden ser llamadas directamente.
Las funciones anónimas son útiles cuando se necesita un bloque de código para realizar una tarea específica, pero sin que sea necesario reutilizarlo en otras partes del programa. Al carecer de un nombre, estas funciones no se almacenan en memoria después de su ejecución, lo cual contribuye a optimizar el rendimiento del programa.

## En Scala 

En Scala, son muy útiles para operaciones rápidas y sencillas, como pasar una función como argumento a otro método o trabajar con colecciones.

### Características de funciones anónimas en Scala 

* Sintaxis: Se pueden escribir de manera muy compacta.
* Uso en Métodos de Colección: Son frecuentemente utilizadas con métodos como map, filter, y foreach.
* Flexibilidad: Pueden ser definidas en línea donde se necesiten.

 La siguiente expresión crea una función incrementador para números enteros:
 ```scala
(x: Int) => x + 1
´´´
## Bibliografía
* Anonymous functions. (s. f.). Scala Documentation. https://docs.scala-lang.org/scala3/book/fun-anonymous-functions.html
* Sintaxis de funciones anónimas - Scala Documentation. (s. f.). https://scalajp.github.io/scala.github.com/es/tutorials/tour/anonymous-function-syntax.html 




