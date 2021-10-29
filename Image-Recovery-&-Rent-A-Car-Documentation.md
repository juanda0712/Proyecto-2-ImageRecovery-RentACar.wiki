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

***

### _**Descripción de los algoritmos desarrollados**_

1. **Algoritmo genético**: El algoritmo genético utilizado en el programa sirve para obtener los posibles cuadros faltantes de la imagen. En su estructura radica la selección de los mejores posibles cuadros, luego la combinación de estos cuadros para obtener uno más cercano al diseño de la imagen, luego una alteración o mutación que cambia un poco los colores del cuadro para generar variedad entre ellos y mayor número de posibles cuadros. Los "individuos" son representados por los cuadros que completan la imagen, y el cromosoma de cada uno de ellos contiene el número de pixeles requeridos para la sección faltante (estos son los genes del individuo, 1 si el pixel es de un determinado color y 0 si no lo es).
    
***

### Integrantes:

* Eduardo Bolívar Minguet
* Juan Rodríguez Montero
* Diego Vega Mora
* Deylan Sandoval Sánchez