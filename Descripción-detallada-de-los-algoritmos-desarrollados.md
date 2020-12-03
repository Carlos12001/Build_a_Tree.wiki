# Distribución de Paquetes
La estructura del proyecto esta basado en el modelo de MVC(model-view-controller), además cuenta con otros paquetes como el data, images, y main. A continuación se explicará cada uno de los paquetes principales.

* data

El paquete tiene datos JSON como la información que se transmite y la información básicas de las cartas.

* images

El paquete tiene todas la imágenes que se utilizan el programa.

* javathings
El paquete solo almacena la clase que se ejecuta para correr el programa.

  * connection

  * connection

* python

En este paquete es donde verdaderamente se encuentra el lógica del programa, ya que aqui por ejemplo se encuentran las listas enlazadas, las conexiones por sockets, el singleton, entre otros.

![Paquetes](https://user-images.githubusercontent.com/62664256/101081515-c8b6d780-356f-11eb-87d9-4d2a37580cdc.png)



`Ilustración 3.1: Paquetes del Proyecto`




# Clases destacables y métodos

A continuación se dará una explicación clases más importantes y métodos del proyecto.

## CreateConnection

Al iniciar el juego es necesario tener una interfaz que permita al jugador escoger el tipo de conectividad que se desea. Para ello se realiza un menú que permita ingresar el nombre del jugador y escoger el tipo de conectividad que se quiera. 


### Funcionamiento de la clase

* Mover el current de las listas

Los métodos de handlePreCard (), handleNextCard ()

## SceneGame
Antes de comenzar es importante recordar aquí sólo llama a los métodos de otras clases, y obtiene la información necesaria para mostrarlo en pantalla. Por lo no confundir las acciones que realizan dichos métodos con las operaciones las estructuras de datos, ya que las operaciones de las estructuras de datos se encuentran en sus respectivas clases.

### Funcionamiento de la clase

* Mover el current de las listas

Los métodos de handlePreCard (), handleNextCard ()

## TimeJava


### Funcionamiento de la clase



