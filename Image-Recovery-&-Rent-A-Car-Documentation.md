# Algoritmos y Estructuras de Datos II
# Proyecto II - Image Recovery & Rent a Car

***

### _**Descripción del problema**_

**Image Recovery**: el problema inicia con una imagen simple, de color sólido o un patrón sencillo, a la cual le hace falta una sección, la cual se representa como un cuadro blanco o faltante. Se necesita recuperar la parte faltante de la imagen de forma aproximada debido al uso de un algoritmo heurístico, el cual es el algoritmo genético. Se requiere una aplicación que brinde una interfaz con la cual el usuario pueda interactuar y que ejecute un algoritmo genético para crear una sección que más se asemeje a la parte faltante de la imagen. 

El algoritmo se llevará a cabo partiendo de una generación inicial, en la que sus individuos serán cuadros con todos los posibles colores de la imagen, y a partir de los individuos iniciales, el algoritmo realizará los cruces, mutaciones e inversiones requeridos para adaptarse mejor al patrón de la imagen incompleta.  

La interfaz de la aplicación debe permitir la visualización de los individuos con mejor fitness de cada generación a medida que avanza el algoritmo. El usuario puede visualizar el individuo de la siguiente generación por medio de un botón "Siguiente" hasta llegar al individuo de la generación final, es decir, el más óptimo según el algoritmo. 
***

### _**Diagrama de clases**_

***

### **_Descripción de las estructuras de datos desarrolladas_**

1. **Vector**: El vector se utilizó en el proyecto de Image Recovery para guardar los individuos de una población y acceder a cada uno de ellos mediante índices; para guardar los genes (en este caso colores) de cada individuo y acceder a ellos más fácilmente. Se utilizó el vector porque es una estructuras de datos incluida en C++ y de fácil manejo de los datos, además de ser dinámica y no especificar un tamaño de arreglo inicial.  
***

### _**Descripción de los algoritmos desarrollados**_

1. **Algoritmo genético**: El algoritmo genético utilizado en el programa sirve para obtener los posibles cuadros faltantes de la imagen. En su estructura radica la selección de los mejores posibles cuadros, luego la combinación de estos cuadros para obtener uno más cercano al diseño de la imagen, luego una alteración o mutación que cambia un poco los colores del cuadro para generar variedad entre ellos y mayor número de posibles cuadros. Los "individuos" son representados por los cuadros que completan la imagen, y el cromosoma de cada uno de ellos contiene el número de pixeles requeridos para la sección faltante (estos son los genes del individuo, los cuales están representados por los colores que completarían la parte faltante).

2. **Detección de colores de la imagen**: El algoritmo funciona como una búsqueda secuencial anidada dentro de otra búsqueda secuencial. Su función es recorrer la imagen cargada como una matriz, donde cada celda (y,x) representa un pixel de un determinado color, el algoritmo guarda los colores encontrados en un vector y descarta el color blanco (ya que esta es la parte faltante de la imagen). Los colores se representan como un vector de tres posiciones que contiene valores enteros de la escala BGR.

3. **Función fitness**: 
    
***
### _Bugs_:
1. Dentro del backtracking, si la diferencia de entre las variables de la arista (la gasolina usada) tienen un gran margen no realiza el recorrido completo de esa ruta, pero si es un margen menor si lo realiza.
### Integrantes:

* Eduardo Bolívar Minguet
* Juan Rodríguez Montero
* Diego Vega Mora
* Deylan Sandoval Sánchez