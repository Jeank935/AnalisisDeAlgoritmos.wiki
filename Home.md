# Análisis de Algoritmos  

## Índice  
- [¿Qué son los algoritmos?](#qué-son-los-algoritmos)  
- [Conceptos de algoritmia](#conceptos-de-algoritmia)  
- [Análisis Empírico](#análisis-empírico)  
- [Análisis Teórico](#análisis-teórico)  

---

## ¿Qué son los algoritmos?  
En resumidas palabras es un **PROCESO**, pero en un lenguaje técnico:  
Un Algoritmo es un conjunto de reglas para efectuar algún cálculo, bien sea a mano o, más frecuentemente, en una máquina.  

![image](https://github.com/user-attachments/assets/49ab0a44-641d-4176-956d-d6fd28010701)  

### EJEMPLO  
Un ejemplo cuando se necesita calcular una secuencia de números en orden creciente:  
![image](https://github.com/user-attachments/assets/c523828f-facc-4446-b3db-dc6a6cc53d5d)  

## ¿Qué es una instancia?  
Una instancia de un problema consiste en la entrada (que satisface las restricciones impuestas en el enunciado del problema) necesaria para calcular una solución al problema.  

---

## Conceptos de algoritmia  
La algoritmia estudia las propiedades de los algoritmos y nos ayuda a elegir la solución más adecuada en cada situación.  
- En muchos casos, una buena elección ahorra tiempo y dinero.  
- En algunos casos, una buena elección marca la diferencia entre poder resolver un problema y no poder hacerlo.  

Por ejemplo, dentro de otros países existen diferentes tipos de resolución al momento de multiplicar dos números enteros. En **Ecuador** las realizamos de la siguiente manera:  
![image](https://github.com/user-attachments/assets/e180ba8d-0e23-45a2-9fde-12c7ef6be197)  

**Sin embargo, en Inglaterra:**  
![image](https://github.com/user-attachments/assets/17fc467c-5861-40c0-aa2d-2a4f5b9bbee6)  

### El proceso cambia, pero el resultado es **el mismo**  
Ahora, bajo este ejemplo, podemos llegar a decir que para problemas básicos pueden haber o crearse **MUCHAS SOLUCIONES**.  

---

## Análisis Empírico  
El análisis empírico evalúa el rendimiento de un algoritmo ejecutándolo en datos reales (en lugar de solo análisis teórico).  

### Ejemplo  
```java
public static long Suma(long n) {
    long Inicio = System.currentTimeMillis();
    long Resultado = 0;
    for (long i = 1; i < n; i++) {
        Resultado += i;
    }
    long Final = System.currentTimeMillis();
    long Total = Final - Inicio;
    System.out.println("Tiempo: " + Total + " ms");
    return Resultado;
}