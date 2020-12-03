# Distribución de Paquetes
La estructuración de los paquetes que se realizó en este proyecto se basó en la división del proyecto en dos lenguajes diferentes, siendo Python y Java los utilizados respectivamente. Por su lado cada uno de los sub paquetes dedicados a cada lenguaje tienen su estructura interna, dividiendose en paquetes para la comunicación interna, interfaz y manejo de infromación. Se tienen también paqutes paquetes como data e images. Se porcederá entonces a mencionar la función de cada uno de estos packetes dentro del proyecto:

* data

El paquete tiene datos JSON como la información que se transmite entre el cliente y el servidor.

* images

El paquete tiene todas la imágenes que se utilizan el programa.

* javas

Este paquete contiene todos los sub paquetes relacionados con java.

  * conection

    Este paquete 


  * time

  * trees

* python

En este paquete es donde verdaderamente se encuentra el lógica del programa, ya que aqui por ejemplo se encuentran las listas enlazadas, las conexiones por sockets, el singleton, entre otros.

![Paquetes](https://user-images.githubusercontent.com/62664256/101081515-c8b6d780-356f-11eb-87d9-4d2a37580cdc.png)



`Ilustración 5.1: Paquetes del Proyecto`




# Clases destacables y métodos

A continuación se dará una explicación clases más importantes y métodos del proyecto.

## CreateConnection

Al iniciar el juego es necesario tener una interfaz que permita al jugador escoger el tipo de conectividad que se desea. Para ello se realiza un menú que permita ingresar el nombre del jugador y escoger el tipo de conectividad que se quiera. 


### Funcionamiento de la clase

* Mover el current de las listas

Los métodos de handlePreCard (), handleNextCard ()

## SceneGame
Aquí donde se encuentra la lógica para mostrar en pantalla la información del servidor,
 contiene todos los sprites del juego, además de manejarse todos los eventos de colisiones.

### Funcionamiento de la clase

* Montajes de SceneGame
Los métodos de __game_view() y __menu_view(), aquí se encuentra los bucles infinitos que se basa actualización del de los sprites, comprobaciones del estado actual del servidor.

*   Colisiones
El método de __collision(), aquí revisa cuál Sprite chocan además ejecuta las acciones de cada Sprite dependiendo de la colisión.

*  Tiempo de Challenge
El metodo de __is_time_challange() revisa si es tiempo del challenge, si es correcto ejecuta acciones necesarias para preparar el challenge.

*  Teclas
Son los metodos de __key_down y __key_up, se encarga llamar a todos los players y decir que ejecute las acciones necesarias para realizar una acción con esa Tecla.

*  Point
Realiza la lógica de agregar los puntos al jugador que terminó el árbol o que tiene más nodos en el árbol.


## TimeJava

Para manejar los eventos de tokens y challenges es necesario tener un temporizador que indique cuando comienza un challenge o cuando enviar un token. Es por ello que esta clase maneja el tiempo de los eventos indicándole al Singleton de UpdateInfo que acción debe realizar en el cliente.

### Funcionamiento de la clase

*  Crea un hilo donde lleva un contador de segundos y uno de minutos.

Para ello se llaman alguno de los siguientes métodos: timeStart(minMax), timeToken(segMax), timeChallenge(segMax). Los cuales son contadores con características diferentes

* Crear un delay que permita simular un segundo.

Se llama al método delaySeg() el cual se encarga de pausar el hilo durante 1000 milisegundos. Esto con el fin de simular un segundo de la vida real.

* Avanzar el contador del segundo después de cada delay y avanzar el contador de minuto cuando los segundos son iguales a 60.

Finalmente, después de ejecutar el segundo punto, el contador creado en el primer punto se incrementa en una unidad 


