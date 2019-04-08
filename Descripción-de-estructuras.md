Para el juego de Scrabble se maneja una "matriz" principal que representa al el tablero de juego, pero no es simplemente una lista simple. Se hizo la matriz de juego como una lista. Se aprovecho la posibilidad de que tienen los nodos de modificarse para poder asignarles varias variables de importancia para la logica del juego asi como poder asignar un "x" y un "y" a los nodos para poder interpretarlos luego como una matriz. 
´´´C++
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
´´´
Para la cantidad de letras que se puedan jugar tambien se representan por medio de una lista simple, esta sin embargo, no tiene en sus nodos variables "x" y "y". La capacidad que tenemos de usar listas con nodos iguales pero diferentes surge de tanto en las fichas jugables como en el tablero lo unico que tenemos son "fichas", aun que unas esten sin valores iniciales todas son iguales por lo que se explota al maximo la capacidad de las listas simplemente usando nodos con mas o menos informacion que otros. 