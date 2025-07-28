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

# JAVA ALGORITMO KRUSTAL

``` java  
   
package zztareaarbolrecubrimiento;
import java.util.*;

public class Main {

    // Clase interna para representar una arista
    static class Edge {
        int src, dest, weight;

        public Edge(int s, int d, int w) {
            this.src = s;   //ORIGEN
            this.dest = d;  //DESTINO
            this.weight = w;    // PESO
        }

        @Override
        public String toString() {
            return String.format("(%d -- %d) peso: %d", src, dest, weight);
        }
    }

    // Clase interna para manejo de conjuntos disjuntos (Union-Find)
    static class UnionFind {
        private int[] parent, rank;

        public UnionFind(int size) {
            parent = new int[size];
            rank = new int[size];
            for (int i = 0; i < size; i++) parent[i] = i;
        }

        public int find(int i) {
            if (i != parent[i])
                parent[i] = find(parent[i]);
            return parent[i];
        }

        public boolean union(int a, int b) {
            int rootA = find(a);
            int rootB = find(b);
            if (rootA == rootB) return false;

            if (rank[rootA] < rank[rootB]) {
                parent[rootA] = rootB;
            } else if (rank[rootB] < rank[rootA]) {
                parent[rootB] = rootA;
            } else {
                parent[rootB] = rootA;
                rank[rootA]++;
            }
            return true;
        }
    }

    // Método principal
    public static void main(String[] args) {
        int numVertices = 6;
        // AGREGAR VERTICES
        List<Edge> edges = new ArrayList<>();
        edges.add(new Edge(0, 1, 4));
        edges.add(new Edge(0, 2, 4));
        edges.add(new Edge(1, 2, 2));
        edges.add(new Edge(1, 3, 5));
        edges.add(new Edge(2, 3, 5));
        edges.add(new Edge(2, 4, 11));
        edges.add(new Edge(3, 4, 2));
        edges.add(new Edge(4, 5, 1));

        edges.sort(Comparator.comparingInt(e -> e.weight)); // ordenar por peso

        UnionFind uf = new UnionFind(numVertices);
        List<Edge> mst = new ArrayList<>(); // arbol recubirmiento minimo MIMIMUN SPANNIG TREE

        System.out.println("Aristas ordenadas por peso:");
        for (Edge e : edges) System.out.println(e);

        System.out.println("\n--- Proceso de Kruskal (Prueba de escritorio) ---");
        for (Edge edge : edges) {
            int rootSrc = uf.find(edge.src);
            int rootDest = uf.find(edge.dest);

            System.out.printf("Evaluando %s: raíz(%d) = %d, raíz(%d) = %d\n",
                    edge, edge.src, rootSrc, edge.dest, rootDest);

            if (uf.union(edge.src, edge.dest)) {
                mst.add(edge);
                System.out.println("✅ Arista agregada al MST");
            } else {
                System.out.println("⛔ Crea ciclo, se descarta");
            }

            if (mst.size() == numVertices - 1)
                break;
        }

        System.out.println("\n--- Árbol de recubrimiento mínimo (MST) ---");
        int totalWeight = 0;
        for (Edge e : mst) {
            System.out.println(e);
            totalWeight += e.weight;
        }
        System.out.println("Peso total del MST: " + totalWeight);
    }
}
/*
PPRUEBA DE ESCRITORIO
Aristas ordenadas por peso:
(4 -- 5) peso: 1
(1 -- 2) peso: 2
(3 -- 4) peso: 2
(0 -- 1) peso: 4
(0 -- 2) peso: 4
(1 -- 3) peso: 5
(2 -- 3) peso: 5
(2 -- 4) peso: 11

--- Proceso de Kruskal (Prueba de escritorio) ---
Evaluando (4 -- 5) peso: 1: ra�z(4) = 4, ra�z(5) = 5
? Arista agregada al MST
Evaluando (1 -- 2) peso: 2: ra�z(1) = 1, ra�z(2) = 2
? Arista agregada al MST
Evaluando (3 -- 4) peso: 2: ra�z(3) = 3, ra�z(4) = 4
? Arista agregada al MST
Evaluando (0 -- 1) peso: 4: ra�z(0) = 0, ra�z(1) = 1
? Arista agregada al MST
Evaluando (0 -- 2) peso: 4: ra�z(0) = 1, ra�z(2) = 1
? Crea ciclo, se descarta
Evaluando (1 -- 3) peso: 5: ra�z(1) = 1, ra�z(3) = 4
? Arista agregada al MST

--- �rbol de recubrimiento m�nimo (MST) ---
(4 -- 5) peso: 1
(1 -- 2) peso: 2
(3 -- 4) peso: 2
(0 -- 1) peso: 4
(1 -- 3) peso: 5
Peso total del MST: 14
*/
```




