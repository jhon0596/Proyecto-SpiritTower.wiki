##  Nodo
* Se utiliza en la lista (se habla de sus usos más adelante).
* Guardar la posición del enemigo en todo momento.
* Guardar la última posición del jugador que se detectó mediante el campo de visión del enemigo.

##  Lista 
* Se hace uso de las listas para almacenar en nodos los espectros que se obtienen en cada iteracion del algoritmo genético, para poder ordenarlos  del mejor al peor y así obtener los mejores espectro para cada nivel.
* Se hace uso para guardar la ruta más corta generada por pathfinding.
* El guardado de las rutas de patrullaje de los espectros.
* Almacenar la ruta a seguir para perseguir al jugador, de los enemigos.

## Matriz 
Se desarrolla una matriz que representa el nivel perteneciente al templo, para cuando se ocupe calcular la ruta más corta para llegar al jugador, cuando un espectro lo encuentre, así también se usa para cuando el espectro pierda la jugador vuelva a su ruta predeterminada.