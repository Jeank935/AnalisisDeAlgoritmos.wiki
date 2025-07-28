# Unidad 5 - Algoritmos Divide y Vencerás
En este modulo aprendí sobre el paradigma de diseño divide y vencerás, aplicado a problemas clásicos como búsqueda, ordenación, mediana, multiplicación de matrices y exponenciación.

### 1. Paradigma Divide y Vencerás
Este enfoque consiste en dividir un problema en subproblemas más pequeños del mismo tipo, resolverlos recursivamente y combinar sus soluciones.

Ejemplo ilustrativo: descomposición del producto 981 × 1234 utilizando propiedades algebraicas para reducir el número de multiplicaciones, optimizando el cálculo.  
<img width="650" height="390" alt="image" src="https://github.com/user-attachments/assets/713f29f6-8583-4ef5-8b4a-9417a5f2f4bd" />
    

### 2. Búsqueda Binaria
Algoritmo eficiente para encontrar un elemento en una secuencia ordenada.

Divide la lista a la mitad en cada paso.

Complejidad: Θ(log n).

Requiere que los datos estén ordenados.
  
  
<img width="384" height="117" alt="image" src="https://github.com/user-attachments/assets/8424dadc-8a16-47e0-9c02-996ff3dc8a0e" />
  
### 3. Ordenación
3.1 Ordenación por Fusión (Merge Sort)
Divide la lista en mitades recursivamente.

Fusiona las sublistas ordenadas.

Complejidad: Θ(n log n).

### 3.2 Ordenación Rápida (Quicksort)
Selecciona un pivote.

Divide la lista en sublistas menores y mayores al pivote.

Aplica recursión a cada sublista.

En el mejor y caso promedio: O(n log n).

En el peor caso: O(n²).

Ambos algoritmos son analizados mediante diagramas, trazas y ejercicios de codificación.
  
<img width="505" height="260" alt="image" src="https://github.com/user-attachments/assets/a6c80e1d-4a5f-4b92-8052-eb3b32bf4aa6" />
  
### 4. Búsqueda de la Mediana
Se presenta el problema de encontrar la mediana de un conjunto de datos en tiempo eficiente, como parte de la estrategia de dividir y conquistar. Se analiza su aplicación a algoritmos de selección óptimos.

### 5. Multiplicación de Matrices
Se describe el algoritmo clásico de multiplicación de matrices con complejidad O(n³), y se introduce el algoritmo de Strassen para mejorar la eficiencia:

Reduce la cantidad de multiplicaciones necesarias.

Aplica técnicas de divide y vencerás para combinar submatrices.
  
<img width="403" height="139" alt="image" src="https://github.com/user-attachments/assets/aaeeccea-d338-43b1-b4ec-2ce6c53e9e4a" />
  
### 6. Exponenciación
Aplicación del paradigma divide y vencerás al problema de calcular potencias de manera eficiente. Se muestra cómo reducir el número de multiplicaciones mediante exponenciación binaria:

Exponenciación rápida con complejidad O(log n).