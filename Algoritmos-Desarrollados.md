> "Scrabble es un juego de mesa en el cual cada jugador intenta ganar más puntos mediante la
construcción de palabras sobre un tablero de 15x15 casillas. Las palabras pueden formarse horizontal
o verticalmente y se pueden cruzar siempre y cuando aparezcan en el diccionario estándar."<br> **Especificación Proyecto 1 - Scrabble (CE 2103)**

# Validate Words
Para desarrollar el algoritmo de detectar las palabras que pueden formarse en el tablero, primero realizaron algunas funciones para preparar todo para que el algoritmo funcionara, primero se enviaban nodos uno por uno desde el cliente, cada cual almacenando un char con su respectivo(x,y).

Lo siguiente es que cuando recibimos los nodos en el servidor,los vamos añadiendo a un **board** temporal. 
```C++
   //Asi de añaden los nodos al board temporal
    board.putletter('a',1,1);
    board.putletter('e',1,2);
    board.putletter('u',1,3);
```
Luego también se almacenan todos los nodos en una lista simple que luego es lo que le va entrar a nuestra función como parámetro.

A partir de lo anterior ya todo esta preparado para que la función **validateWords(LinkedList toValidate)** se implemente correctamente.
Lo primero es ir iterando la lista enlazada con un while, después con otros dos while se va a recorrer toda la fila y columna, según sea el X,Y que presente el nodo, esto se comprueba con la función rowColumn(), la cual lo que hace es verificar si en mi lista todos mis nodos tienen igual X, y a partir de eso en la función principal se va a recorrer una vez en el board la fila de los X y la respectiva columna donde está colocadas cada letra de la lista enlazada, o al revés en caso de que la función rowColumn() sea falsa.
```C++
     //Función para comparar la posición X de cada Nodo y verificar si son iguales
     bool Game::rowscolums(LinkedList temp) {
         int posx=temp.bringNode(0)->getPosX();

         for(int i=1;i<temp.size();i++){
            if(temp.bringNode(i)->getPosX()!=posx){
            return true;
            }
        }
         return false;
     }   
```
Lo siguiente es que cuando se va revisando la fila o columna se compara si el nodo en esa posición almacena alguma dato o el char está en cero. En caso de ser diferente a cero este se añade a una variable local word. Si lo que encuentra es cero lo que hace es preguntar si el nodo en la siguiente posición es cero y si lo fuera, en ese caso añade a **word** a una lista temporal que va almacenar posibles palabras encontradas la cual nos va servir para realizar la busqueda en el diccionario y verificar si la palabra es válida.

# searchWord
Este algoritmo surge ante la necesidad de encotrar una palabra en un archivo de texto. Para ello se utilizó **std::fstream** encabezado que proporciona clases de flujo de archivos, esto permite abrir el archivo y realizar la busqueda.
Lo que se hace es pasarle por parámetro la lista temporal que se crea en la función validateWord() y se empieza a iterar y a partir de ahi se toma el string que tiene cada nodo como atributo y realiza la busqueda en el diccionario.
```C++
bool Dictionary::searchWord(LinkedList listTemp) {

    //Se abre el archivo de texto
    dictionary.open("/home/pablo/Documentos/GIT/P1/SERVER/dictionary.txt");

    if (dictionary.fail()) {
        cerr << "Error: " << strerror(errno) << endl;
        cout << "El archivo no se puede abrir" << endl;
        exit(1);
    }
    Node* current = listTemp.bringNode(0);
    while (current != nullptr) {
        string word = current->getWord();

        //Se busca la palabra entre el diccionario
        string temp;
        while (!dictionary.eof() || !found) {
            getline(dictionary, temp);
            if (temp==""){

                found= false;
                break;
            }

            if (temp == word) {
                cout << "La palabra "<<temp<<" se encuentra en el diccionario" << endl;
                found = true;
            }
        }
        dictionary.close(); 

        if (!found) {
            cout << "La palabra "<<word<<" NO esta en el diccionario" << endl;
        }
        current = current->getNext();
    }

        return found;

}
```

# putLetter


