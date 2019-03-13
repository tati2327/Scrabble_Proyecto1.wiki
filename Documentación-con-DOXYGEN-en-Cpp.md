# Reglas para comentarios:

[Documentación en Doxygen](http://www.doxygen.nl/manual/docblocks.html#specialblock)

## ¿Cuándo colocar un comentario?
Por obligación:
1. Al principio de cada clase
2. Al principio de cada método
3. Ante cada variable de clase

Por conveniencia (una línea):
1. Al principio de fragmento de código no evidente
2. A lo largo de los bucles

Y por si acaso (una línea):
1. Siempre que hagamos algo raro
2. Siempre que el código no sea evidente

Es decir, que los comentarios más vale que sobren que que falten.

## Algunas etiquetas que utilizaremos
Las etiquetas mas comunes son:

* **brief:** Indica que lo que sigue a continuación, es el resumen de la función/clase/estrucura/enumerado/etc documentado.
* **param:** Parámetro de una función. Debe estar seguido del nombre de la variable a la que nos referimos. Por ejemplo:

> **@param** explicacion de la variable 

> **return:** Lo que devuelve la función

> **note:** Una anotacion.

> **see:** Referencia a una función.

***

Tambien podemos documentar algo en otra parte del código indicando a qué hace referencia con las directivas:

* struct para documentar una estructura
* union para documentar una union
* enum para documentar un enumerado
* fn para documentar una función
* var para documentar una variable, typedef o enum
* def para documentar un #define
* typedef para documentar un typedef
* file para documentar un archivo
* namespace para documentar un namespace
* class para documentar una clase c++ o Java
* package para documentar un paquete Java
* interface para documentar una interfaz

## Ejemplo:
![Ejemplo](https://github.com/tati2327/Scrabble_Proyecto1/blob/master/Captura%20de%20pantalla%20de%202019-03-11%2020-20-25.png).