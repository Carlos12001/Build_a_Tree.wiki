# ¿De qué trata?

Build a Tree es juego de retos, basado en Super Smash Bros, pero a diferencia de Smash este juego no es juego de peleas si no juego de retos  o "challenge", gana el jugador quede en pie o tenga más puntos gana el juego. 


# ¿Cómo funciona el gameplay?

Los jugadores iniciarán con 0 puntos, cada cierto tiempo se activara un evento de "challenge", en ese momento los jugadores se les asigna un árbol el cual tienen que construir con sus nodos respectivos, cada árbol consta de 5 nodos. 

Los nodos de los árboles caen durante el "challenge" en un tiempo aleatorio. Si un jugador toma los nodos de otro árbol, este pierde el progreso que tiene hasta ahora. El  "challenge" termina cuando se acaba el tiempo o bien cuando un jugador complete su árbol.

Si el challenge termina por el jugador el jugador que tiene más avance en su árbol y gana los puntos de la suma todos de la cantidad de nodos que tiene. Ejemplo: hay dos jugadores y el primero tiene 3 nodos de su árbol y el segundo tiene 4 nodos. El segundo cuando termine el tiempo de "challenge", ganaría un total de 400 puntos. Si dos jugadores empatan, se escoge a uno aleatoriamente, los puntos.

Con el fin derrotar a otros jugadores estos pueden, empujarlo para que caigan de la plataforma y sean el único en la plataforma y ganen el juego debido a que es el último en quedar de pie.


También existen los poderes que se encarga de darle mejoras al jugador estos son:
* push: permite empujar al otro jugador más con fuerza
* shield: es un escudo que repele los empujes
* jumper: permite tener 4 saltos extra.


***



# Aspectos técnicos del proyecto

El lenguaje que se utiliza para desarrollar el proyecto es Java y Python, además se utiliza la biblioteca  por defecto de Java y de Python, además de importar las bibliotecas externas:

* Jackson
* Pygame



La comunicación todos los eventos del juego, se realiza por una comunicación de Sockets de Java y Python. Los eventos los envía de son enviados desde un Servidor echo en Java. Pyhton el cliente interpreta los datos y realiza todo el despliegue gráfico del juego mediante Pygame.

# Implantación de elementos del curso CE1103

Para el desarrollo del proyecto se utiliza las prácticas de programación de:

* Programación Orientada a Objetos
* Diagramas de Clase
* Planificación y Modelización 
* Patrones de Diseño
* Estructuras de Datos Abstractas ("áborles")

Por último para la planificación y modelización del proyecto se realiza con AzureDevops.