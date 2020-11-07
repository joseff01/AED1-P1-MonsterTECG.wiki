![](https://i.imgur.com/9NtsTNP.png)
***
**Proyecto #1**
Ingeniería en Computadores 
CE-1103: Algoritmos y Estructuras de Datos 
Profesor: Jose Isaac Ramirez
 
Integrantes:
Jose Antonio Retana Corrales 2020144743
 
Mariana Navarro Jiménez 2020103902  
 
Grupo: 2 

06 Noviembre 2020

***


**Descripción del Problema**

Se debe desarrollar un juego de cartas de invocación de monstruos, el cual va a tener una modalidad 1v1 donde cada jugador va a tener un deck de cartas que puede invocar para pelear contra el deck del contrincante, ganando el que logre bajar la vida del oponente en su totalidad.
Para que ocurra una batalla deben existir dos instancias de la aplicación, donde se conecten por medio de sockets y usando el protocolo json con Jackson para compartir información entre ellos.
Al iniciar, se tiene la opción para ser el host, o para unirse a un host. El jugador que se une debe especificar el socket y la ip del host.
Los jugadores deben esperar a que sea su turno de jugar, donde se deshabilitará la interface.
Ambos jugadores empiezan con 1000 puntos de vida y con 250 de mana. El mana sirve para invocar las cartas que se quieren usar. Si no se tiene el mana necesario para invocar una carta, no es posible usarla. Debe existir un historial de jugadas donde se almacene cada acción tomada en el juego.

Deben haber tres tipo de cartas:
* Cartas de Esbirros: Tienen una puntuación de ataque y de costo de mana.
* Cartas de Secretos: Esperan a que cierto evento se active para que tomen efecto.
* Hechizos: Cartas que causan efectos especiales. Entre estos deben estar las cartas: congelar, curar, poder supremo, robar carta, 


![](https://cdn.discordapp.com/attachments/685192648839004220/774472824357912606/Diagrama_MOnster.png)

