Para la creacion del tablero de juego se necesitan ciertas cosas iniciales, lo primero es que crear una lista simple con 225 posiciones vacias y posiciones "x" y "y". Para esto se usa en un while la construccion de la lista que va poniendo uno tras otro las posiciones del tablero con un valor de 0, en representacion de que no debe de haber nada en esos puntos. La idea es usar el while para agregar los nodos de manera consecutiva e ir variando su x, y cuando x sea igual a 15 vuelve a empezar en 0 y se le suma una posicion a la y. Luego de que esta ya esta hecha se le corre la funcion multipliers() que es una funcion que le asigna a ciertas posiciones de la matriz un multiplicador de palabra o de letra para a la hora de jugar tener variantes de jugabilidad. Estas posiciones no respectan un algoritmo por lo cual muchas se hacer a mano. 
Para la creacion de un juego se debe de crear un tablero y una lista de fichas, como una bolsa, donde van a estar las 100 fichas con las que se van a jugar, esta lista se crea a partir de un char array donde se metieron una a una las fichas, por lo cual la funcion moveletters(letters) convierte un array tomando posicion por posicion y agarrando el char que tienen en ella y convirtiendolos en nodos y pasandolos a una lista. Con la bolsa y el tablero se puede llevar a cabo un juego. 
Para los jugadores se pueden instanciar enviandoles el tablero y la bolsa de letras. Esto se hace por dos cosas, para que todos tengan la misma bolsa que, en caso de que alguien tome una ficha, se quite auntomaticamente de todas, por que es la misma, y asi no tener choques entre letras, y si les envia el tablero para que lo puedan "editar" podiendo poner letras en el en su turno. Tambien tienen la bolsa para que cuando se ponga una letra automaticamente reciba otra para que siempre se tenga la misma cantidad de letras en el rail. El rail es la lista de letras que se tiene para jugar y se escoge al azar. Se usa la funcion makeitplay() ya que los jugadores se instancian pero no se les reparte letras hasta que se corra esta funcion. Ahi se corre la clase Tokens que reparte las fichas a cada jugador pasandole por parametro la bolsa de fichas. Por medio de un contador que va del uno al 8 se escoge un numero random que representa la posicion en la lista de la bolsa y se retorna esa letra y se agrega en el rail del jugador mientras se elimina la misma de la lista de la bolsa. El numero random es calculado entre 0 y la cantidad de letras que queden menos 1 para que nunca se salga del rango.
El jugador puede poner letras en el rail simplemente pasando las posiciones en "x" y en "y" del tabl\ero donde se quiera poner la letra y la posicion del nodo de la letra de su rail que quiera jugar para que asi se tome ese nodo, se agarre el valor de char y se le asigne a nodo de la matriz que por cierto solo puede ser editado si tiene un 0, y luego se borra del rail para poder crear otro cuando se saque una nueva ficha de la bolsa. 
En la lista se pueden acceder a cualquier posicion de la matriz de una manera eficiente, como son tantas posiciones se asignaron punteros a los primeros nodos de cada fila para que cuando se tenga que implementar una funcion de busqueda primero se pregunte en cual fila esta y en vez de empezar a buscar desde el inicio se empieze desde el inicio de la fila donde esta. 
Cabe comentar que para la creacion de nodos las funciones new y delete estan sobrecargas para hacer malloc cuando se vaya a necesitar un nuevo nodo y las referencias que ya no se usan se borran. Ademas en la lista simple se tienen diferentes constructores segun el tipo de lista que se vaya a crear. La matriz va a tener posiciones en "x" y "y" asi como multiplicadores, en cambio el rail simplemente va a a s er una simple lista de chars. 

# Validate Words
Para desarrollar el algoritmo de encontrar palabras, primero realizaron algunas funciones para preparar todo para que el algoritmo funcionara, primero se enviaban nodos uno por uno desde el cliente, cada cual almacenando un char con su respectivo(x,y).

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

