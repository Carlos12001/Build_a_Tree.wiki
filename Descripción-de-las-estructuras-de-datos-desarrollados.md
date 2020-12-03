# Estrucutras
Las estructuras de datos abstractas desarrolladas son:
* Árboles 
  * BTS
  * AVL
  * Splay
  * B

A continuación se explica como se utilizan dichas estructuras, para el desarrollo del videojuego.


# AbstractTree y TreeNode

## ¿Dónde y por qué? se utilizan
AbstractTree es el árbol que padre de todos los tipos de árboles de clase. Esto se realizó así para tener una mayor comodidad para el server de manejar los árboles. Además, que hay varios métodos que se repiten, por lo cuál se decidió crear una clase abstracta que contenga dichos métodos. También se creo una clase abstracta de los nodos que maneja todos lo árboles que se llama TreeNode.

![AbstractTree](https://user-images.githubusercontent.com/62664256/101060089-9fd51900-3554-11eb-914a-a344f2e076f4.png)

`Ilustración 2.1: Matriz de JSON`
## Descripción del AbstractTree y TreeNode
Todos lo árboles tienen un atributo "root" de tipo TreeNode, que en cada una de las clases hija este se se le realiza un cast para manejar el tipo de nodo de cada árbol. Además, tienen los atributos, del id del árbol "treeID", "current", "arrayCurrent", estos atributos son necesarios para la comunicación en jackson ya que estos envía el token que el árbol necesita para completarse. Ejemplo si soy TreeB, que no tiene nodos este le setea en el current que no tiene nodos, que mande token para que algún recolecte el nodo y pueda avanzar en el árbol, hasta llegar a los 5 nodos.

.  El TreeNode es una clase muy simple, que contiene el valor almaceno, el nodo de la izquierda y el nodo de la derecha. Todos estos atributos tienen su metodos 

Aquí se encontrará 



Los árboles que heredan estos atributos y métodos son:


## BTS

![BTS](https://user-images.githubusercontent.com/62664256/101059494-f42bc900-3553-11eb-8ad3-b1974262e1e2.png)

`Ilustración 2.1: Matriz de JSON`

### Descripción del árbol
.Los métodos desarrollados en la lista son:
* "insertLast(--param--)": agrega en el último campo un nuevo nodo.

## AVL



![AVL](https://user-images.githubusercontent.com/62664256/101059555-04dc3f00-3554-11eb-8028-dcea63ba65c5.png)


`Ilustración 2.2: HistoryList`

### Descripción del árbol
.Los métodos desarrollados en la lista son:

* "HistoryList()": crea la lista.
* "isEmpty()": revisa si la lista está vacía.
* "setCurrent": setea en la ultima posición el current.
* "getSize()": obtener el tamaño de la posición
* "insertLast(--param--)": agrega en el último campo un nuevo nodo. 
* "displayHistory(--param--)": mueve el current, aun nodo "previous" o "next".


## B


![B](https://user-images.githubusercontent.com/62664256/101059583-0efe3d80-3554-11eb-80e2-10280dd94f3f.png)

`Ilustración 2.3: HandCardList`

### Descripción del árbol
Los métodos desarrollados en la lista son:

* "HandCardNode()": crea la lista.
* "isEmpty()": revisa si la lista está vacía.
* "setCurrent": setea en la ultima posición el current.
* "getSize()": obtener el tamaño de la posición
* "insertLast(--param--)": agrega en el último campo un nuevo nodo. 
* "deleteCard(--param--)": recibe el codigo de la carta que se desea borrar de la lista, y la borra.
* "displayListPrint(--param--)": imrpime en consola todos los códigos de la cartas que contiene.
* "setCurrentDisplayTail()": setea el current en la cola si existe.
* "displayCard(--param--)": mueve el current, aun nodo "previous" o "next".
* "getHead()": regresa la carta que esta en la cabeza.
* "getTail()": regresa la carta que esta en la cola.

## Splay

![Splay](https://user-images.githubusercontent.com/62664256/101059619-1887a580-3554-11eb-8bad-16522db228d8.png)

`Ilustración 2.4: DeckStack`

### Descripción del árbol
El nombre de la pila es "DeckStack", la pila está formada por un arreglo de tamaño 16, esto a que la pila no puede crecer más que eso, ya que son las caracteríticas del juego. 
Por su lado la pila tienen los atributos básicos de una pila que utliza arreglos, como "stackArray" (el array de Cartas), "maxSize" (tamaño de la pila), "top" (posición actual de la pila). Los métodos desarrollados en la lista son:

* "DeckStack(--param--)": crea una pila.
* "push(-param--)": agrega una carta en la úlltima posición si hay espacio.
* "pop()": elimina y retorna la última carta.
* "peek()": retorna la última carta.
* "getTop()": regresa la posición del arreglo.
* "getMaxSize()": regresa el tamaño máximo del arreglo.



# Porqué se crearon dichos métodos

Todos los métodos de las cartas son utilizados para el funcionamiento del servidor, ... PUEDA AGREGAR NODOS ALOS ARBOLES