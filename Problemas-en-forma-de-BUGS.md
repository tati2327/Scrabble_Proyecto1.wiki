Descripción de los problemas no solucionados en el programa
[Bugs y problemas encontrados](https://github.com/tati2327/Scrabble_Proyecto1/projects/6)

Problemas especificos:
         1. Problemas con la conexion de sockets: A la hora de conectar Qt con Clion el socket permite conectar pero no permite que se imprima la interfaz, por lo cual se intentan usar threads pero generan problemas con el cliente.
         2. Problemas con la funcion que retorna las fichas al rail si la posicion no es correcta: La lista que contiene las fichas usadas genera un error con el ultimo elemento de la lista que no se puede acceder pero se muestra de igual manera cuando se imprime dicha lista, esto no permite un buen funcionamiento del tablero
         3. Cola de clientes: Al no poder conectar de manera correcta los sockets la cola de clientes no es implementada hasta que se consiga una comunicacion eficiente
         4. SMS: No se logro concretar ninguna idea sobre el envio de SMS desde C++ de ninguna forma, muchas de ellas requieren interfaces fuera de Clion o Qt y no fueron contempladas en el proyecto    
