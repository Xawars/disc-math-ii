# Glosario — Matemáticas Discretas II

---

## A

**Algoritmo de Euclides**
Método iterativo para calcular el MCD de dos números. Basado en la propiedad: MCD(a,b) = MCD(b, a mod b).

**Algoritmo de Dijkstra**
Algoritmo voraz para encontrar el camino más corto desde un vértice origen a todos los demás vértices en un grafo con pesos no negativos.

**Algoritmo de Prim**
Algoritmo voraz para construir un árbol de expansión mínima, comenzando desde un vértice y agregando siempre la arista de menor peso.

**Algoritmo de Kruskal**
Algoritmo voraz para construir un árbol de expansión mínima, ordenando todas las aristas por peso y agregando las que no formen ciclos.

**Aritmética Modular**
Sistema de aritmética donde los números "envuelven" después de alcanzar un valor módulo n. Trabaja con clases de residuos.

---

## B

**Base Numérica**
Sistema de representación de números. Base 10 (decimal), base 2 (binario), base 16 (hexadecimal), etc.

**BST (Binary Search Tree)**
Árbol binario de búsqueda donde para cada nodo, todos los elementos del subárbol izquierdo son menores y los del derecho son mayores.

---

## C

**Camino (Path)**
Secuencia de vértices donde cada par adyacente está conectado por una arista, sin repetir vértices.

**Ciclo (Cycle)**
Camino que comienza y termina en el mismo vértice.

**Clase de Residuos**
Conjunto de enteros que tienen el mismo residuo al dividir por n. Se denota [a]ₙ o a (mod n).

**Combinación**
Selección de k elementos de un conjunto de n elementos donde el orden NO importa. C(n,k) = n! / (k!(n-k)!).

**Conjunto de Unidades**
Grupo de elementos invertibles en Zn. Se denota Zn*.

**Congruencia**
Relación: a ≡ b (mod n) significa que n divide a (a-b). Equivale a decir que a y b tienen el mismo residuo módulo n.

---

## D

**Demostración por Inducción**
Método de demostración que verifica un caso base y luego demuestra que si vale para k, vale para k+1.

**Detección de Errores**
Capacidad de un código para identificar que ha ocurrido un error en la transmisión.

---

## E

**Elemento Neutro**
Elemento que no cambia a otro al operar. En enteros: 0 para suma, 1 para multiplicación.

**ERLH (Ecuación de Recurrencia Lineal Homogénea)**
Recurrencia de la forma aₙ = c₁aₙ₋₁ + c₂aₙ₋₂ + ... + cₖaₙ₋ₖ.

**Euler, Función φ (Totient)**
φ(n) = cantidad de enteros menores que n y coprimos con n. φ(p) = p-1 para primo p.

**Euler, Teorema de**
Si MCD(a,n) = 1, entonces a^φ(n) ≡ 1 (mod n).

**Euclides, Algoritmo de**
Método para calcular MCD(a,b) usando divisiones sucesivas.

**Euclides Extendido**
Extensión del algoritmo de Euclides que encuentra coeficientes de Bézout: ax + by = MCD(a,b).

**Exponenciación Modular**
Cálculo eficiente de a^b (mod n) usando exponenciación binaria.

---

## F

**Fermat, Pequeño Teorema de**
Si p es primo y a no es múltiplo de p, entonces a^(p-1) ≡ 1 (mod p).

---

## G

**Grafo**
Estructura formada por vértices y aristas. Se denota G = (V, E).

**Grafo Conexo**
Grafo donde existe un camino entre cualquier par de vértices.

**Grafo Euleriano**
Grafo que contiene un circuito que recorre cada arista exactamente una vez.

**Grafo Hamiltoniano**
Grafo que contiene un ciclo que visita cada vértice exactamente una vez.

---

## H

**Hamming, Código de**
Código lineal que corrige errores de un solo bit. Distancia Hamming mínima = 3.

---

## I

**Inclusión-Exclusión**
Principio para contar la unión de conjuntos: |A∪B| = |A| + |B| - |A∩B].

**Inducción Matemática**
Técnica de demostración que prueba un caso base y demuestra la transición de k a k+1.

**Inverso Aditivo**
Para a, su inverso es -a tal que a + (-a) = 0.

**Inverso Modular**
Para a módulo n, su inverso es b tal que a·b ≡ 1 (mod n). Existe si MCD(a,n) = 1.

**Isomorfismo de Grafos**
Biyección entre vértices que preserva la relación de adyacencia.

---

## L

**LCM (Least Common Multiple)**
Ver MCM.

---

## M

**Máximo Común Divisor (MCD)**
Mayor entero que divide a ambos números. Se calcula con el Algoritmo de Euclides.

**Mínimo Común Múltiplo (MCM)**
Menor entero que es múltiplo de ambos números. MCM(a,b) = |a·b| / MCD(a,b).

---

## N

**Número Primo**
Entero mayor que 1 cuyos únicos divisores son 1 y él mismo.

---

## P

**Palomar, Principio del**
Si n+1 objetos se colocan en n cajones, al menos un cajón contiene 2 o más objetos.

**Paridad**
Propiedad de ser par o impar.

**Permutación**
Ordenamiento de k elementos de un conjunto de n. P(n,k) = n! / (n-k)!.

**Prim, Algoritmo de**
Ver Algoritmo de Prim.

---

## R

**Recurrencia**
Ecuación que define un término usando términos anteriores de la secuencia.

**Residuo**
Resultado de la división entera: a = qn + r, donde 0 ≤ r < n.

---

## T

**Teorema Chino del Resto**
Si los módulos son pairwise coprimos, un sistema de congruencias tiene solución única módulo el producto de los módulos.

**Teorema Fundamental de la Aritmética**
Todo entero mayor que 1 puede expresarse como producto de primos de forma única (salvo orden).

---

## U

**Unidades (Zn)** — Ver Conjunto de Unidades.
