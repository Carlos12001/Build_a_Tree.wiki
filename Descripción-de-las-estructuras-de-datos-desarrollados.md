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

`Ilustración 4.1: AbstractTree`


## Descripción del AbstractTree y TreeNode
Todos lo árboles tienen un atributo "root" de tipo TreeNode, que en cada una de las clases hija este se se le realiza un cast para manejar el tipo de nodo de cada árbol. Además, tienen los atributos, del id del árbol "treeID", "current", "arrayCurrent", estos atributos son necesarios para la comunicación en jackson ya que estos envía el token que el árbol necesita para completarse. Ejemplo si soy TreeB, que no tiene nodos este le setea en el current que no tiene nodos, que mande token para que algún recolecte el nodo y pueda avanzar en el árbol, hasta llegar a los 5 nodos. Los atributos de "treeID", "current", "arrayCurrent", todos tienen sus metodos getters y setters

El TreeNode es una clase muy simple, que contiene el valor almaceno "token", el nodo de la izquierda "left" y el nodo de la derecha "right". Todos estos atributos tienen su metodos getters y setters.


### Métodos Importantes en otras clase:

* "append(--param--)": inserta trata de insertar un nuevo nodo, si es que el nodo es del tipo del árbol.

* "abstract appendAux(--param--)": ejecuta las acciones para insertar el numero de nodo en el arbol.

* "defeaultTree()": reinicia el árbol.



Por último antes de proceder a explicar todo los métodos únicos de cada árbol, se recalca que todos los árboles tiene una clase Node"--TIPOARBOL--", que heredan todos los atributos y métodos de TreeNode.

Ahora se explicará los métodos especiales de los árboles:


***

***


## BTS

![BTS](https://user-images.githubusercontent.com/62664256/101059494-f42bc900-3553-11eb-8ad3-b1974262e1e2.png)

`Ilustración 4.2: TreeBTS`

### Descripción del árbol
Los métodos desarrollados en este árbol son:

* "append(--param--)": inserta trata de insertar un nuevo nodo, si es que el nodo es del tipo del árbol.

* "abstract appendAux(--param--)": ejecuta las acciones para insertar el numero de nodo en el arbol.

* "defeaultTree()": reinicia el árbol.

## AVL



![AVL](https://user-images.githubusercontent.com/62664256/101059555-04dc3f00-3554-11eb-8028-dcea63ba65c5.png)


`Ilustración 4.3: TreeAVL`

### Descripción del árbol

Los métodos desarrollados en este árbol son:

* "append(--param--)": inserta trata de insertar un nuevo nodo, si es que el nodo es del tipo del árbol.

* "abstract appendAux(--param--)": ejecuta las acciones para insertar el numero de nodo en el arbol.

* "defeaultTree()": reinicia el árbol.


## B


![B](https://user-images.githubusercontent.com/62664256/101059583-0efe3d80-3554-11eb-80e2-10280dd94f3f.png)

`Ilustración 4.4: TreeB`

### Descripción del árbol

Los métodos desarrollados en este árbol son:

* "append(--param--)": inserta trata de insertar un nuevo nodo, si es que el nodo es del tipo del árbol.

* "abstract appendAux(--param--)": ejecuta las acciones para insertar el numero de nodo en el arbol.

* "defeaultTree()": reinicia el árbol.

## Splay

![Splay](https://user-images.githubusercontent.com/62664256/101059619-1887a580-3554-11eb-8bad-16522db228d8.png)

`Ilustración 4.5: TreeSplay`

### Descripción del árbol

Los métodos desarrollados en este árbol son:

* "append(--param--)": inserta trata de insertar un nuevo nodo, si es que el nodo es del tipo del árbol.

* "abstract appendAux(--param--)": ejecuta las acciones para insertar el numero de nodo en el arbol.

* "defeaultTree()": reinicia el árbol.
