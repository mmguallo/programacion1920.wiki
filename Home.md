Welcome to the programacion1920 wiki!
MÉTODOS DE ORDENAMIENTO DE LISTAS

 MÉTODO DE LA BURBUJA

El método de la burbuja es uno de los mas simples, es tan fácil como comparar todos
los elementos de una lista contra todos, si se cumple que uno es mayor o menor a
otro, entonces los intercambia de posición.
Por ejemplo, imaginemos que tenemos los siguientes valores:
                          5 6 1 0 3
Lo que haría una burbuja simple, seria comenzar recorriendo los valores de izq. a
derecha, comenzando por el 5. Lo compara con el 6, con el 1, con el 0 y con el 3, si
es mayor o menor (dependiendo si el orden es ascendiente o descendiente) se
intercambian de posición. Luego continua con el siguiente, con el 6, y lo compara con
todos los elementos de la lista, esperando ver si se cumple o no la misma condición
que con el primer elemento. Asi, sucesivamente, hasta el ultimo elemento de la lista.


 BURBUJA SIMPLE
Como lo describimos en el ítem anterior, la burbuja mas simple de todas es la que
compara todos con todos, generando comparaciones extras, por ejemplo, no tiene
sentido que se compare con sigo mismo o que se compare con los valores anteriores a
el, ya que supuestamente, ya están ordenados.
 for (i=1; i<LIMITE; i++)
      for j=0 ; j<LIMITE - 1; j++)
         if (vector[j] > vector[j+1])
            temp = vector[j];
               vector[j] = vector[j+1];
                vector[j+1] = temp;



 BURBUJA MEJORADA
Una nueva versión del método de la burbuja seria limitando el numero de
comparaciones, dijimos que era inútil que se compare consigo misma. Si tenemos una
lista de 10.000 elementos, entonces son 10.000 comparaciones que están sobrando.
Imaginemos si tenemos 1.000.000 de elementos. El método seria mucho mas optimo
con “n” comparaciones menos (n = total de elementos).