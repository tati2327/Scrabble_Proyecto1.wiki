Como requerimiento del proyecto, las estructuras de datos utilizadas **no podían ser las que trae hechas el lenguaje C++** (Listas) sino que éstas debían de ser desarrolladas por nosotros.
Se presenta una descripción de las estructuras implementadas para __"Scrabble"__:

# Node
Para el juego de Scrabble se maneja una "matriz" principal que representa al el tablero de juego, pero no es solo una lista simple. Se hizo la matriz de juego como una lista. Se aprovecho la posibilidad de que tienen los nodos de modificarse para poder asignarles varias variables de importancia para la logica del juego asi como poder asignar un "x" y un "y" a los nodos para poder interpretarlos luego como una matriz. 
```C++
class Node {

    private:
        int value;               
        char letter;             
        string word;
        Node* next;              
        int posX;                
        int posY;                
        int multiplierL;         
        int multiplierP;
```

# Linked List
La lista enlazada se implementó de modo que la lista tiene un **head** que apunta al primer elemento de la lista, un Tmp que sirve para almacenar nodos que se pueden usar luego y un curr que nos ayudará a recorrer la matriz. A parte se tiene un nodo puntero al inicio de cada fila, ya que de esta manera aunque tengamos una lista enlazada de 225 elementos, si vamos a recorrer la lista, lo máximo que vamos a hacer son 15 iteraciones.

```C++
class LinkedList {
    private:
        Node* Head; 
        Node* Tmp; 
        Node* Curr; 
        Node* N0;   
        Node* N1;
        Node* N2;
        Node* N3;
        Node* N4;
        Node* N5;
        Node* N6;
        Node* N7;
        Node* N8;
        Node* N9;
        Node* N10;
        Node* N11;
        Node* N12;
        Node* N13;
        Node* N14;
```
