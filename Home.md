***
![](https://i.imgur.com/9NtsTNP.png)
***
# **Proyecto #1**

Ingeniería en Computadores 

CE-1103: Algoritmos y Estructuras de Datos 

Profesor: Jose Isaac Ramírez
 
Integrantes:
Jose Antonio Retana Corrales 2020144743
 
Mariana Navarro Jiménez 2020103902  
 
Grupo: 2 

06 Noviembre 2020

***


### **Descripción del Problema**

Se debe desarrollar un juego de cartas de invocación de monstruos, el cual va a tener una modalidad 1v1 donde cada jugador va a tener un deck de cartas que puede invocar para pelear contra el deck del contrincante, ganando el que logre bajar la vida del oponente en su totalidad.
Para que ocurra una batalla deben existir dos instancias de la aplicación, donde se conecten por medio de sockets y usando el protocolo json con Jackson para compartir información entre ellos.
Al iniciar, se tiene la opción para ser el host, o para unirse a un host. El jugador que se une debe especificar el socket y la ip del host.
Los jugadores deben esperar a que sea su turno de jugar, donde se deshabilitará la interface.
Ambos jugadores empiezan con 1000 puntos de vida y con 250 de mana. El mana sirve para invocar las cartas que se quieren usar. Si no se tiene el mana necesario para invocar una carta, no es posible usarla. Debe existir un historial de jugadas donde se almacene cada acción tomada en el juego.

Deben haber tres tipo de cartas:
* Cartas de Esbirros: Tienen una puntuación de ataque y de costo de mana.
* Cartas de Secretos: Esperan a que cierto evento se active para que tomen efecto.
* Hechizos: Cartas que causan efectos especiales. Entre estos deben estar las cartas: congelar, curar, poder supremo y robar carta.


***

### **Diagrama de Clases**


![](https://cdn.discordapp.com/attachments/685192648839004220/774472824357912606/Diagrama_MOnster.png)


***

### **Estructuras de Datos Desarrolladas:**

*  **SingleList**:
El SingleList es una lista enlazada, la cual consiste de una secuencia de nodos, las cuales guardan la referencia al nodo siguiente y el valor que se desea guardar en él. Los nodos son implementados en la clase SingleNode. SingleList y SingleNode implementan la función de java de Generics para que cualquier tipo de clase que se le ingrese se pueda guardar en él.
Se realizan funciones que: se fijan si la lista está vacía, que devuelve el largo de la lista, que agrega, elimina, o retorna el primer o ultimo valor de la lista, que devuelva, ingrese o elimine un valor en una posición determinada y que despliegan la lista en la consola.

*  **DoubleList**:
El DoubleList es una lista doblemente enlazada, la cual es muy similar en funcionamiento que la SingleList, solo que ahora los nodos que se utilizan no solo tienen la referencia al nodo siguiente de la lista, sino que también lo tienen para la referencia previa. Para implementar estos nuevos nodos se creó la clase DoubleNode. De igual manera que en SingleList, se utilizan Generics para poder almacenar cualquier tipo de datos en la lista.
Las funciones implementadas son iguales a las de SingleList en funcionamiento, pero con una diferente implementación para tomar en cuenta los valores previos que ahora tienen los nodos. Esta lista es utilizada principalmente para que se almacenen los Strings del log de movimientos y jugadas.

*  **DoubleCircularList**:
El DoubleCircularList es una lista circular doblemente enlazada. Al ser ahora la lista circular, el primer valor de la lista tiene como referencia previa al último valor de la lista, y este mismo último valor, tiene como referencia siguiente al primer elemento, efectivamente uniendo ambos finales de la lista, lo cual nos permite tener un acceso rápido al final de esta. Ya que los nodos son virtualmente los mismos solo que con un cambio de implementación, se utilizan los mismos nodos que en DoubleList, los DoubleNodes. Esta clase implementa varios nuevos métodos, los cuales verifican o eliminan un valor de la lista, si es que lo logra encontrar. Esta lista fue la más utilizada por su versatilidad y por estos métodos extra creados, los cuales fueron muy útiles. Este método es utilizado principalmente para guardar las manos de los jugadores y sus respectivas cartas.

*  **Stack**:
El Stack es una implementación de la estructura de datos llamado Pila, en el cual sea almacenan los datos de manera que los últimos en entrar en esta, son los primeros en salir. Las principales que esta ejecuta son, devolver, eliminar y devolver, o meter un valor en la última posición de la lista.Esta estructura se implementa principalmente para los deck de los jugadores, ya que las cartas de los deck pueden ser recuperadas y eliminadas por esta, para que sean almacenadas en la mano del jugador.


***
### **Algoritmos Desarrollados**
**Main**

La clase Main, como su nombre indica, es la clase principal que inicia el programa. Esta clase al ser ejecutada, por medio del método main, crea un JPanel principal que contiene dos botones, uno para crear una partida y otro para unirse a una partida creada. 
El funcionamiento de ambos botones se da a partir de dos subclases que se crean dentro del método main, ambas subclases implementan el ActionListener y se le añaden a los botones. 
Al presionar el  botón que crea la partida, llamado hostGameButton, este activa el action listener implementado y crea una nueva instancia de la clase HostMenu y despliega en la pantalla del jugador dos JLabel con el texto “ip” y  “socket”.  
Por otra parte,al  presionar el botón de unirse a la partida, este crea una nueva instancia de la clase JoinMenu y despliega en la pantalla del jugador un JLabel con dos textfields. Los textfields le permiten al jugador ingresar el ip y el socket requerido para iniciar el juego.
Además, al presionar el botón también se crea otro JButton que al ser presionado verifica que la información ingresada concuerde con la información del “host” del juego, si se cumple estos requisitos, se le asigna un socket al jugador y un ip, en conjunto con el flag que indica si es el jugador o el host. 

**HosMenu**

Cuando el usuario presiona el botón hostGameButton, la clase HostMenu se ejecuta, al activarse, esta clase muestra en la pantalla del jugador el ip y el socket del jugador host. 
La clase emplea dos métodos: HostMenu y setListenSocket.
A través de setListenSocket, se verifica el que el socket que se va a implementar no existe previamente, si esto sucede entonces se devuelve el socket del host, si esto no sucede se le agrega uno al número y se le asigna nuevamente. 
HostMenu es el método constructor y crea un thread que está a la espera de que otro jugador se una a la partida.Cuando esto sucede se activa la clase GamePlayMenu. 

**GameplayMenu**

Al ejecutar esta clase, se crea un nuevo JPanel donde suceden los eventos principales del juego. El panel contiene esencialmente dos botones, uno que se utiliza para enviar la información al otro jugador y otro que se emplea para observar los eventos sucedidos durante la partida. Además, al inicio de la partida se despliegan cuatro cartas que conforman la mano del jugador. Estas cartas también son botones. 
La información de las cartas que se muestran en el panel están almacenadas en formato de Jsons por lo que se emplea la librera scanner, ya que, por medio de esta, es posible leer los Jsons linea por linea y con un ObjectMapper de Jackson es posible pasarlos a objetos. Estas cartas se añaden a una lista con todas las cartas del jugador, luego se añaden al deck y por último se emplea el método displayMyHand para agregar las  últimas cuatro cartas del deck a la mano del jugador.

A cada carta se le implementa un actionlistener, que al ser presionado despliegan la imagen grande de la carta y crea otros dos botones más, “useButton” y “back”. Al presionar useButton se envía un mensaje Json con los eventos sucedidos durante la partida. Este mensaje será luego recibido por la clase WatingState.  Además, se muestra en el panel del juego las acciones realizadas por el jugador. En el caso de que se presione back, se oculta la imagen grande de la carta presionada y se esconden los botones back y useButton. 

Para finalizar el turno se presiona el botón FinishTurn, el cual, al ser presionado se crea una nueva instancia de waiting state y se envía el socket del jugador y el mensaje a la clase WatingState. 

**WatingState**

Al ser creada la instancia de esta clase, se crea un thread que está a la espera de recibir un mensaje Json del oponente. Si esto sucede, identifica que tipo de mensaje es y de acuerdo con esto despliega en la pantalla del jugador las cartas que se utilizaron y el efecto que tienen. El efecto y el tipo de carta no se muestra en el caso de que sea una trap Card. 

**Bar**

Está clase se emplea principalmente para desplegar las barras de vida y mana, presentes en el menú principal. El constructor de la clase recibe dos flags y un objeto de tipo GamepayMenu. De acuerdo con la flag de tipo, se crean barras de mana o de vida y de acuerdo con my, se definen si las barras son del jugador o del contrincante. 

Además, esta clase también contiene los métodos que afectan la apariencia y las características de la barra. Por lo que existen cuatro métodos, para reducir la vida, para reducir el maná, para aumentar la vida y para aumentar el maná. 

El método de disminuir vida siempre valida que el daño hecho sea menor a la vida que tiene el jugador, si el daño efectuado es mayor a la vida del jugador el jugador afectado pierde y el que no es afectado gana. Cuando sucede lo anterior se le envía un mensaje a la clase WatingState, y se crea una nueva instancia de WatingState. Además, se despliega un nuevo label sobre el panel.El nuevo label creado porta un mensaje de ganar o perder dependiendo del jugador que haya ganado o perdido. Al desplegarse este Label, también se crea un botón, que al ser presionado cierra el juego. 

**Card**

Card es una clase abstracta,la cual es implementada por todas las cartas del juego, con el propósito de que todas  formen parte de la misma clase. Ya que muchas de estas cartas comparten rasgos similares, como la implementación de imagenes y maná. Como es el caso de MonsterCard, SpellCard y TrapCard. 

Además, esta clase se extiende del Jbutton,por lo que todas las cartas que se crean a partir de Card van a ser jButtons, con el propósito de poder implementar el jButton. 


***

### **Lecciones Aprendidas**

* Se tuvo dificultad inicialmente implementando la comunicación inicial y el sistema de turnos en el programa, ya que no se tenía muy claro la forma correcta en la que se debía implementar los sockets en combinación con Jackson, lo cual llevó a múltiples errores que causaron un retraso en los planes de implementación planteados. Se recomienda que en un futuro se investigue mejor el funcionamiento de lo que se quiere implementar antes de empezar, ya que a veces es más difícil arreglar un error, que hacerlo bien desde el principio.

* Se presentaron varios probleman relacionados a la organización de las cartas que se querian implementar en el juego. Ya que era dificil coordinar todos los tipos de cartas que se querían implementar y los efectos que se iban a dar. Por lo que se recomienda crear un documeto excel para colocar la informacion de lo que se quiere realizar, con el rpoposito de que todos los integrantes del equipo sepan los requesitos establecidos. 

* Se recomienda utilizar clases abstractas para delimitar familias de objetos que se ocupan almacenar juntas, como lo son las cartas, de las cuales hay muchos tipo con distintos parámetros y condiciones, pero ya que estas son extensiones de un ismo tipo de objeto, es posible almacenarlos todos juntos en las estructuras de datos desarrolladas. Estos también facilitan el acceso parámetros y métodos que todos estos tipos de objetos tienen en común.

* Se tuvo problemas tratando de serializar algunos objetos utilizando la biblioteca Jackson, lo cual llevó a que se crearan objetos específicos los cuales sí se sabían serializar para que se pudieran transmitir y almacenar. Este proceso demoró la implementación de múltiples features, por lo que se recomienda saber utilizar la librería Jackson bien, investigando más sobre cómo es que se utiliza esta librería, para saber serializar bien los objetos y reducir la probabilidad de que ocurran errores.

* Ocurrieron varios errores generados al hacer merge con GitHub de dos versiones que ambos integrantes crearon, donde no se lidió correctamente con los conflictos generados, lo cual llevó a que varias veces grandes pedazos de código dejaran de funcionar de maneras muy sutiles, lo cual hizo que se tomara una gran cantidad de tiempo en arreglar para que funcione correctamente. Se recomienda siempre tener cuidado al combinar distintas instancias del código en GitHub y tomarse su tiempo en solucionar los conflictos correctamente para evitar futuros errores.

* Al implementar las trap cards (cartas secreto), se notó que varias de estas no se pensaron a futuro en cómo implementarlas, ya que los sistemas creados para la comunicación entre instancias no eran muy viables para que funcionen efectos ambiciosos que estas cartas efectuaban, lo cual llevó a que algunas de estas tomaran una gran cantidad de tiempo en implementarse, atrasando el avance del proyecto. Por esto se recomienda siempre pensar a futuro todas las clases y métodos que se crean, ya que esto puede llevar a problemas imprevistos en el futuro.

* Falta de comunicación en el funcionamiento de varias clases, funciones o métodos creadas por personas distintas puede llevar a confusiones y errores generados por no saber como funcionan estos bien. Por esto se recomienda que siempre exista una red de comunicación entre los integrantes, donde se informe constantemente entre todos el funcionamiento de todo lo implementado. También se recomienda que lo implementado sea lo más legible y ordenado posible, esto para que si ocurra que se tiene que utilizar un método o clase de otra persona, que esta pueda deducir fácilmente como este funciona.

* Se recomienda siempre hacer un plan de implementación del proyecto, en donde se plantea todo lo que se va a hacer desde antes, así como los roles principales de los integrantes y lo que se van a dedicar principalmente. Esto ayuda a la organización y a la agilización del desarrollo del trabajo, ya que si no se organiza, puede llevar a malentendidos donde algunos integrantes creen que algo se va a hacer de una manera, la cual la otra persona no la está haciendo, por lo que lleva a incompatibilidades y que, en algunos casos, pedazos grandes de código se tengan que volver a hacer para que sean servibles.



***

### **Anexos**:

* [Azure DevOps Link](https://dev.azure.com/JoseAntonioInc/AED1-P1-MonsterTECG/_sprints/backlog/AED1-P1-MonsterTECG%20Team/AED1-P1-MonsterTECG/Build%203)