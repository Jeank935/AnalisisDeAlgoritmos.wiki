## INDICE
- [Notaciones](#notaciones)  
- [TALLER CLASE](#taller-clase)  
---
## Notaciones
---
# Notacion Asintotica  
La notación asintótica describe cómo crece el tiempo o espacio que usa un algoritmo según el tamaño de la entrada, usando símbolos como O (peor caso), Ω (mejor caso) y Θ (caso promedio o exacto).
Sirve para comparar la eficiencia de algoritmos al aumentar los datos.  

### DEPENDE DE:  
La velocidad (pc)  

El lenguaje de programación, copilador, etc.  

### TIEMPO DE EJECUCIÓN.  
¿Cuánto tiempo se tarda el algoritmo en terminos de uso de entrada?  

¿Qué tan rápido crece una función con el tamaño de su entrada? (tasa de crecimiento)  
### EJEMPLO VISTO EN CLASE    
![image](https://github.com/user-attachments/assets/3cc57c41-b55e-4eed-a012-0b3dd1550100)  
![image](https://github.com/user-attachments/assets/4352c40e-d150-4f53-a60c-bf837b7a10ce)   
## TALLER CLASE  
![WhatsApp Image 2025-05-25 at 23 27 04](https://github.com/user-attachments/assets/7a628c80-7316-46f9-9dc4-226ff828a3e7)
<html>
<body>
<!--StartFragment--><h3 data-start="196" data-end="236">🧠 <strong data-start="203" data-end="236">Unidad 2: Notación Asintótica</strong></h3>
<p data-start="238" data-end="434">La notación asintótica se usa para describir el <strong data-start="286" data-end="363">comportamiento de funciones cuando el tamaño de entrada tiende a infinito</strong>. Es muy útil en análisis de algoritmos para saber cuán eficientes son.</p>
<hr data-start="436" data-end="439">
<h2 data-start="441" data-end="510">🔹 2.1 Notación para el "orden de" — <strong data-start="481" data-end="510">Notación Big-O (O grande)</strong></h2>
<p data-start="512" data-end="569">Se usa para representar el <strong data-start="539" data-end="552">peor caso</strong> de un algoritmo.</p>
<p data-start="571" data-end="686">📌 <strong data-start="574" data-end="586">Ejemplo:</strong><br data-start="586" data-end="589">
Un algoritmo que recorre una lista de <code data-start="627" data-end="630">n</code> elementos tiene un tiempo de ejecución de orden <code data-start="679" data-end="685">O(n)</code>.</p>
<p data-start="688" data-end="912">📷 <strong data-start="691" data-end="711">Ejemplo gráfico:</strong><br>
<br data-start="791" data-end="794">
<em data-start="794" data-end="912">(Esta imagen muestra varias curvas de crecimiento, representando diferentes órdenes como O(1), O(log n), O(n), etc.)</em></p>
<hr data-start="914" data-end="917">
<h2 data-start="919" data-end="947">🔹 2.2 Notación Omega (Ω)</h2>
<p data-start="949" data-end="1050">Se utiliza para describir el <strong data-start="978" data-end="992">mejor caso</strong> posible de un algoritmo, es decir, el crecimiento mínimo.</p>
<p data-start="1052" data-end="1195">📌 <strong data-start="1055" data-end="1067">Ejemplo:</strong><br data-start="1067" data-end="1070">
Una búsqueda en una lista ordenada con búsqueda binaria tiene un mejor caso de <code data-start="1149" data-end="1155">Ω(1)</code> si el elemento está justo en el centro.</p>
<hr data-start="1197" data-end="1200">
<h2 data-start="1202" data-end="1230">🔹 2.3 Notación Theta (Θ)</h2>
<p data-start="1232" data-end="1343">Representa el <strong data-start="1246" data-end="1268">crecimiento exacto</strong>: cuando tanto el mejor como el peor caso son iguales en orden de magnitud.</p>
<p data-start="1345" data-end="1455">📌 <strong data-start="1348" data-end="1360">Ejemplo:</strong><br data-start="1360" data-end="1363">
Si un algoritmo siempre tarda exactamente <code data-start="1405" data-end="1413">3n + 2</code> operaciones, entonces es de orden <code data-start="1448" data-end="1454">Θ(n)</code>.</p>
<hr data-start="1457" data-end="1460">
<h2 data-start="1462" data-end="1503">🔹 2.4 Notación Asintótica Condicional</h2>
<p data-start="1505" data-end="1610">Se refiere a analizar el orden de complejidad <strong data-start="1551" data-end="1579">bajo ciertas condiciones</strong>, como restricciones del input.</p>
<p data-start="1612" data-end="1751">📌 <strong data-start="1615" data-end="1627">Ejemplo:</strong><br data-start="1627" data-end="1630">
Un algoritmo puede comportarse como <code data-start="1666" data-end="1678">O(n log n)</code> si los datos están desordenados, pero como <code data-start="1722" data-end="1728">O(n)</code> si ya están ordenados.</p>
<hr data-start="1753" data-end="1756">
<h3 data-start="1758" data-end="1811">📈 Comparación gráfica de órdenes de crecimiento:</h3>
<p data-start="1813" data-end="1879">Aquí tienes una comparación típica de distintas funciones comunes:</p>
<p data-start="1881" data-end="2005"><img alt="Gráfica de funciones comunes de complejidad" data-start="1881" data-end="2005" src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Big-O_notation_chart.svg"></p>
<hr data-start="2007" data-end="2010">
<h3 data-start="2012" data-end="2033">📝 Resumen final:</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Notación | Qué indica | Ejemplo clásico
-- | -- | --
O | Peor caso | Búsqueda lineal: O(n)
Ω | Mejor caso | Búsqueda binaria: Ω(1)
Θ | Caso exacto | Algoritmo fijo: Θ(n)
Condicional | Bajo ciertas condiciones | Ordenado vs desordenado

</div></div><!--EndFragment-->
</body>
</html>
