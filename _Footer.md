# PROYECTO FINAL DE ESTRUCTURAS DE DATOS

## CÓDIGO DE HUFFMAN

**OBJETIVO**

Implementar en lenguaje C el algoritmo de Huffman para la comprensión de la información mediante el uso de una estructura de datos de un árbol binario

**OBJETIVOS ESPECÍFICOS**

Para el desarrollo de este proyecto se realizarán los siguientes objetivos específicos:
1. Implementar una estructura de datos de un árbol binario, así como sus operaciones básicas como:
borrar,insertar y realizar recorridos en profundidad.
2. Usar la estructura de árbol binario para la compresión de información de archivos de texto plano.
3. Implementar las funciones de escritura y lectura de textos binarios en lenguaje C.

**IMPLEMENTACIÓN DEL CÓDIGO DE HUFFMAN**

El código consta de diferentes parte, a continuación las vamos a describir:

1. Se tendrá que declarar una cadena u oración.

2. Se le va a contar las veces que se repite cada carácter en la oración.

3. Los caracteres se van a acomodar de menor a mayor.

4. Los datos ordenador se van a empezar a meter en un árbol binario.

5. Después de meter los datos en el árbol binario se sacará una codificación recorriendo las ramas del árbol hasta llegar a la letra, cabe decir que las ramas en a la izquierda tendrán el valor de 0 y a la derecha un 1.

6. Con estos códigos obtenidos para cada letra se sustituirán en la oración original y asi sera
la codificación de Huffman.

**ESTRUCTURAS DE DATOS:**

**Lista contigua**

Esta estructura no la implementaremos en este proyecto, bien sabemos que es un tipo de array y debe tener un número definido de caracteres y a partir de que se va llenando este array va aumentando en potencia de 2.
Veo una gran desventaja usar este tipo de lista porque no sabemos de qué tamaño va a ser la cadena u oración que va a ser ingresada y al momento de que se duplique puede ser que sobre memoria y seria un desperdicio de memoria. 

**Lista simplemente enlazada**

El acceso es secuencial,es decir,para llegar a una posición deberemos pasar por todas las anteriores, ya que solo va en un solo sentido el recorrido y esto significa lentitud. Si buscamos un carácter en una lista ordenada también tardaremos más.

**Lista circular simplemente enlazada**

Una lista circular simplemente enlazada es una lista lineal en la que el último elemento se enlaza con el primero. Cada nodo tiene un enlace similar al de las listas simplemente enlazadas, excepto que el siguiente nodo del último apunta al primero. Una aplicacion mas comun de este TDA es el más usado para dirigir buffers, para "ingerir" datos y para visitar todos los nodos de una lista a partir de uno dado. En este proyecto se necesita una lista lineal, ya que requerimos de un fin y un inicio, necesitamos que el último apunte a NULL para poder tener una referencia y también cuando la programemos no tengamos bucles infinitos; otra desventaja de usarlo es que solo el recorrido es de un sentido.

**Lista doblemente ligada:**

Las listas doblemente enlazadas permiten recorridos en ambos sentidos gracias al almacenamiento de dos referencias por nodo. Una referencia al siguiente nodo de la lista y  otro al anterior, es decir, a la hora de meter la frecuencia de los datos y de ordenarlos va a ser más eficaz y más rápido el ordenamiento.

**Lista circular doblemente ligada**

Las listas circulares son más útiles para describir estructuras circulares y tienen la ventaja de poder recorrer la lista desde cualquier punto. También permiten el acceso rápido al primer y último elemento por medio de un puntero simple.

**Pila**

La pila es una lista ordenada de elementos en la que todas las inserciones y eliminaciones se realiza por mismo extremo que es denominado como tope, su forma de funcionamiento es FILO “primero en entrar, último en salir”, por esta simple razón no la puedo ocupar, ya que los datos serán ingresados al azar y después ordenados de forma ascendente y no necesariamente el primero que este es el último en salir.

**Cola**

La cola es algo parecido a la pila, la diferencia es que su funcionamiento es FIFO “primero en entrar, primero en salir”, como mencione en el texto anterior no tenemos una forma ordenada de salida y no necesariamente el primero en entrar es el primero en salir.

**Cola de prioridad**

La cola de prioridad es una estructura de datos en la que los elementos se atienden en el orden indicado por una prioridad asociada a cada una. Esta TDA es incompetente porque solo debe ser una lista, y las colas de prioridad debe de tener varias listas. Las colas de prioridad se aplican cuando las solicitudes deben procesarse en el orden de prioridad y no en el orden de llegada.

**Tabla hash abierta y cerrada**

Es una estructura de datos que está formada por las combinaciones de llaves o claves con valores organizados en "sectores de almacenamiento", para permitir realizar una búsqueda rápida. Estas dos opciones se descartan por el simple hecho que no vamos a utilizar muchos datos y no es de búsqueda este proyecto.

**Árbol binario**

El interés de los árboles binarios de búsqueda (abb) radica en que su recorrido en in orden proporciona los elementos ordenados de forma ascendente y en que la búsqueda de algún elemento suele ser muy eficiente. La búsqueda consiste acceder a la raíz del árbol, si el elemento a localizar coincide con éste la búsqueda ha concluido con éxito, si el elemento es menor se busca en el subárbol izquierdo y si es mayor en el derecho. Si se alcanza un nodo hoja y el elemento no ha sido encontrado se supone que no existe en el árbol. Este proyecto se necesita estar acomodado de forma ascendente para poder así facilitar el encontrar el carácter y su respectivo código que lo reemplazará.

**Árbol AVL**

Su principal desventaja es que este árbol es autobalanceable y esto quiere decir que no encontraremos un orden como en el árbol binario su diferencia de altura entre árbol derecho e izquierdo debe ser menor a 2. 

**Árbol B**

Puede tener N hijos y esto dificultará encontrar los respectivos códigos de cada carácter y no vamos a trabajar con muchos datos, hay que recordar que este árbol se ocupa para muchos datos y se usa más para un SGBD.



 


