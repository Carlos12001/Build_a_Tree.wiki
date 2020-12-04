# Distribución de Paquetes
La estructuración de los paquetes que se realizó en este proyecto se basó en la división del proyecto en dos lenguajes diferentes, siendo Python y Java los utilizados respectivamente. Por su lado cada uno de los sub paquetes dedicados a cada lenguaje tienen su estructura interna, dividiendose en paquetes para la comunicación interna, interfaz y manejo de infromación. Se tienen también paqutes paquetes como data e images. Se porcederá entonces a mencionar la función de cada uno de estos packetes dentro del proyecto:

1. data

El paquete tiene datos JSON como la información que se transmite entre el cliente y el servidor.

2. images

El paquete tiene todas la imágenes que se utilizan el programa.

3. javas

Este paquete contiene todos los sub paquetes relacionados con java.


  * conection

    Este paquete contiene las clases necesarias para el servidor y el manejo de la info dentro del mismo

  * time

    Este paquete contiene las clases para el manejo del tiempo en servidor y enviado al cliente

  * trees

    Este paquete contiene las clases relacionadas a la construcción y manejo apropiado de árboles

4. python

Dentro de este paquete podemos encontrar todos los sub paquetes relacionados con la lógica creada en python para creación del cliente e interfaz gráfica.

  * basicgui

    Este paquete contiene las clases básicas para la creación de la interfaz gráfica para el cliente.

  * connection

    Este paquete contiene las clases necesarias para la lógica de la conexión, creación de un socket cliente.

  * json

    En este paquete se encuentran las clases para el manejo de información transformación entre string-json.

  * screen

    Este paquete contiene algunas imagenes presentadas en la interfaz. 

  * sprites

    Este paquete contiene la lógica necesaria para el manejo y moviento de los sprites del jugador.
 
![Paquetes](https://user-images.githubusercontent.com/62664256/101081515-c8b6d780-356f-11eb-87d9-4d2a37580cdc.png)



`Ilustración 5.1: Paquetes del Proyecto`




# Clases destacables y métodos

A continuación se dará una explicación clases más importantes y métodos del proyecto.

## Clases Server y Build a Tree

Cabe destacar estas clases, ya que son las clases principales del programa que llaman tanto al servidor como al cliente e interfaz

## CreateConnection

Esta es la clase donde se crea el servidor, se generan los atributos e hilos necesarios para mantener la conexión y poder escuchar peticiones del cliente y manejarlas debidamente. E l servidor escucha, decodifica, actualiza y responde.

### Funcionamiento de la clase

* Iniciar la Esucha

El método iniciarEscuchar()es el que se encarga de correr el hilo que siempre se mantiene a la escucha de nuevas peticiones del cliente.

* Recibir mensaje y comprobaciones

Acá el hilo creado en el método run, se encarga de manejar la conexión del cliente, recibir el mensaje y pasarlo a un objeto UpdateInfo, también se compueba si es momento de iniciar un reto o si ya este finalizó esto por medio del método ChallengeManager.

* Actualizar info y enviar

El método run también se encarga de cerrar el mensaje, codificarlo nuevamente en formato de string y enviarle la información respectiva de vuelta al cliente.

## SocketClientClass

Para mantener un flujo de comunicación con el servidor, es necesario una clase que escuche y escriba mediante un socket. Es por ello, que se crea esta clase con el fin de manejar toda la logica relacionada con los sockts, json y jackson.

### Funcionamiento de la clase

 Con respecto a la funcionalidad se destacan los siguientes métodos:

* send(): Este método crea un socket al puerto en el cual el servidor esta escuchando. Luego codifica el json mediante codificación utf-8 y lo envía.

* listen(): Mediante el mismo socket creado en el método anterior, lee el jackson y lo decodifica para actualizar la informacion en el juego. 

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


