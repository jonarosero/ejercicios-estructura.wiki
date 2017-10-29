# ESTRUCTURAS DE DATOS Y ALGORITMOS
Jonathan Rosero 
## EJERCICIOS CON ARREGLOS: El siguiente grupo de ejercicios deberá ser realizado en el lenguaje JAVA.
### 1. Leer una matriz de n X m elementos y calcular la suma de cada una de sus filas y
### columnas, dejando dichos resultados en dos vectores, uno de la suma de filas y otro de
### columnas.
```java
package ejercicio1;

public class Ejercicio1 {

    public static void main(String[] args) {
        Metodo_Ejercicio1 met = new Metodo_Ejercicio1();

        met.obtener_limites();
        met.obtener_matriz();
        met.calcular_columna();
        met.calcular_fila();
        met.presentar_matriz();
        met.presentar_resultados();

    }

}
```