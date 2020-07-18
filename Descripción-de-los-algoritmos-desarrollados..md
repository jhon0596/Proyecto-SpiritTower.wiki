* Algoritmo A*:

Algoritmo de búsqueda que, encuentra la ruta de menor coste entre dos puntos siempre y cuando se cumplan una serie de condiciones. Este algoritmo será utilizado específicamente por los espectros que rondan el templo, pero no será usado en todo momento, sino que solo se usará cuando el jugador entre en la zona de visión de algún espectro, entonces el espectro le avisara a los demás la ubicación del jugador. Su función reside en que, cuando los espectros son avisados de la posición de jugador, cada espectro se dirigirá hacia el jugador aplicando el A*, esto para poder llegar a la zona donde se encuentre el jugador con el menor coste de avance posible, coste calculado basándose en el punto inicial que es donde se ubica el espectro, hasta el punto objetivo, que será la posición donde se encuentre el jugador.

* Algoritmo Backtracking:

Técnica de programación que consiste en hacer una búsqueda sistemática a través de todas las configuraciones posibles dentro de un espacio de búsqueda. Este algoritmo será utilizado específicamente, cuando el jugador salga de la zona de visión del espectro (entro a una zona segura). Su función reside en que, cuando el espectro pierde al jugador de vista, este debe de volver a su ruta asignada de patrullaje, para lograr esto, el espectro mediante backtracking, empezara a realizar una búsqueda a través de todas las zonas del campo, hasta encontrar el camino que le permita devolverse de nuevo a su ruta de patrullaje asignada.

* Algoritmo Genético: 

Algoritmos de optimización, búsqueda y aprendizaje que está inspirado en los procesos de Evolución Natural y Evolución Genética. Este algoritmo será utilizado cada vez que el jugador logre superar un nivel o piso del templo. Su función reside en que, a la hora de seleccionar los nuevos espectros para el siguiente nivel, se necesita un método para elegirlos, entonces, mediante un ciclo de algoritmos genéticos, para el cual se definen ciertos atributos y condiciones por parte de los programadores, se escoge a los nuevos espectros para cada uno de los niveles del juego.  

* Algoritmo Bresenham:

Algoritmo que determina los puntos en una grid de n-dimensiones, que deben ser trazados con el fin de formar una aproximación a una línea recta entre los puntos dados. Este es utilizado por el chuchu, el cual es un enemigo simple. Su función reside en que el chuchu siempre tiene que estar persiguiendo al jugador utilizando este algoritmo.

* Breadcrumbing:

Utilizado por los espectros al perseguir al jugador al entrar dentro de su rango de visión.
“El usuario necesita conocer su ubicación en la estructura jerárquica del programa para posiblemente volver a un nivel superior en la jerarquía.”
“Es una técnica de navegación usada en muchas interfaces gráficas de usuario, además de páginas web. Aunque su diseño puede adoptar infinidad de variantes, en términos generales consiste en una línea de texto en la que se indica el recorrido seguido y la forma de regresar. Permite que el usuario conozca la ruta de su ubicación en directorios y subdirectorios, y navegue a través de ella. Una "ruta de exploración" (o "sendero de exploración") es un tipo de esquema de navegación secundario que revela la ubicación del usuario en un sitio web o aplicación web.”