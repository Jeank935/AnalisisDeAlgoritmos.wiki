# Unidad 4 - Algoritmos Voraces  
Este módulo corresponde a la Unidad 4 de la asignatura "Análisis de Algoritmos" de la UTPL. Se enfoca en el estudio y aplicación de los algoritmos voraces,  
 particularmente en el contexto de grafos dirigidos y no dirigidos.  
**1. Algoritmos Voraces**
Los algoritmos voraces son métodos que toman decisiones óptimas locales en cada paso, con la esperanza de alcanzar una solución óptima global. Son comunes en problemas de optimización.

### Características:

Rápidos y fáciles de implementar.

Aplicables a ciertos problemas de optimización.

No garantizan una solución global óptima.

Utilizan una heurística de decisión local.

Ejemplo: Problema de dar cambio utilizando la menor cantidad de monedas.
  
### Ventajas:

Simples de implementar.

Generalmente eficientes.

En algunos casos encuentran soluciones óptimas.

### Desventajas:

No aplicables a todos los problemas de optimización.

La elección óptima local puede no conducir a una solución global óptima.

Es difícil definir una función de selección que garantice decisiones correctas.
# 2. Grafos No Dirigidos
Árbol de Recubrimiento Mínimo (Minimum Spanning Tree - MST)
Un árbol de recubrimiento es un subgrafo que conecta todos los vértices de un grafo no dirigido, sin formar ciclos, utilizando el menor peso total posible.

Aplicaciones: Diseño de redes de comunicación y distribución.

## Algoritmos Principales:
### Algoritmo de Kruskal: Selecciona las aristas de menor peso en orden creciente, evitando ciclos hasta conectar todos los vértices.

### Algoritmo de Prim: Parte desde un vértice y expande el árbol incluyendo la arista de menor peso que conecta un nuevo vértice.

Se incluye una demostración de Kruskal con implementación en Java y ejercicios prácticos para aplicar ambos algoritmos.

# 3. Grafos Dirigidos
Un grafo dirigido está compuesto por un conjunto de vértices y un conjunto de arcos (pares ordenados de vértices). En cada arco, uno de los vértices actúa como origen (cola) y el otro como destino (cabeza).

Se presentan distintas formas de representación de grafos dirigidos y ejercicios prácticos para su análisis.
  
<img width="478" height="215" alt="image" src="https://github.com/user-attachments/assets/a071a784-d45d-488e-995a-a94487f0743f" />



