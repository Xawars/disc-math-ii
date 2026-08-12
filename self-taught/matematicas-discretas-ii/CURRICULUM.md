# Currículo — Matemáticas Discretas II

Currículo completo basado en el microcurrículo oficial de la Universidad de Antioquia (2554303).

---

## Unidad 1 — Aritmética Entera

**Objetivo:** Comprender y operar con números enteros, dominar la teoría de la divisibilidad y aplicar el Algoritmo de Euclides.

### Temas y Subtemas

1. **Números enteros y propiedades**
   - Definición de ℤ
   - Operaciones: suma, resta, multiplicación
   - Propiedades: cerradura, asociatividad, conmutatividad, elemento neutro, inverso aditivo
   - Propiedad del cero

2. **Teoría de la divisibilidad**
   - Definición de divisibilidad
   - Propiedades de la divisibilidad
   - Algoritmo de la división

3. **Máximo Común Divisor (MCD)**
   - Definición
   - Propiedades del MCD
   - MCD como combinación lineal

4. **Algoritmo de Euclides**
   - Algoritmo iterativo
   - Complejidad logarithmica
   - Ejemplos y práctica

5. **Algoritmo de Euclides Extendido**
   - Cálculo de coeficientes de Bézout
   - Aplicación: inverso modular

6. **Mínimo Común Múltiplo (MCM)**
   - Definición
   - Relación con MCD: MCM(a,b) = |a·b| / MCD(a,b)

7. **Conversión de números a diferentes bases**
   - Conversión decimal → binario/octal/hexadecimal
   - Conversión binario → decimal
   - Conversión entre bases arbitrarias

8. **Representación de números enteros y reales**
   - Notación estándar
   - Notación científica
   - Limitaciones de representación

9. **Números primos**
   - Definición
   - Primalidad
   - Infinitud de primos
   - Teorema de la distribución de primos (idea)

10. **Teorema Fundamental de la Aritmética**
    - Todo entero > 1 se factoriza únicamente en primos
    - Aplicación: MCD y MCM por factorización

11. **Ecuaciones Diofánticas**
    - Ecuaciones lineales diophánticas: ax + by = c
    - Condición de existencia: MCD(a,b) | c
    - Solución general
    - Ecuaciones Diofánticas no lineales (introducción)

### Habilidades
- Operar con números enteros
- Calcular MCD y MCM
- Factorizar números
- Resolver ecuaciones Diofánticas
- Convertir entre bases

### Criterio de Dominio
Puedo resolver cualquier problema de divisibilidad, factorización y ecuaciones Diofánticas sin ayuda, y explicar el procedimiento.

### Proyecto Relacionado
Proyecto 1: Number Theory Toolkit

---

## Unidad 2 — Aritmética Modular

**Objetivo:** Dominar las operaciones modulares, congruencias y teoremas fundamentales de la teoría de números.

### Temas y Subtemas

1. **Introducción y propiedades**
   - Definición de congruencia
   - Propiedades: reflexiva, simétrica, transitiva
   - Clases de residuos

2. **Congruencias módulo N**
   - Operaciones con congruencias
   - Resolver congruencias simples

3. **Aritmética en Zn**
   - Conjunto de residuos {0, 1, ..., n-1}
   - Tablas de operaciones
   - Elementos especiales

4. **Recíproco modular**
   - Definición de inverso modular
   - Condición de existencia
   - Cálculo con Euclides Extendido

5. **Elementos invertibles en Zn**
   - Qué elementos son invertibles
   - Relación con MCD
   - Grupo de unidades

6. **Función φ de Euler (Totient)**
   - Definición
   - Cálculo para primos y potencias de primos
   - Fórmula general
   - Propiedades

7. **Exponenciación modular**
   - Definición
   - Exponenciación rápida (binary exponentiation)
   - Aplicación en criptografía

8. **Congruencia lineal**
   - Forma: ax ≡ b (mod n)
   - Solución: multiplicar por inverso modular
   - Condición de solución única

9. **Ecuaciones de congruencia lineal en diferentes módulos**
   - Sistemas de congruencias
   - Compatibilidad

10. **Teorema Chino del Resto**
    - Enunciado y condiciones
    - Construcción de la solución
    - Algoritmo de construcción

11. **Pequeño Teorema de Fermat**
    - Enunciado: a^(p-1) ≡ 1 (mod p) para p primo
    - Demostración
    - Aplicaciones

12. **Teorema de Euler**
    - Enunciado: a^φ(n) ≡ 1 (mod n)
    - Generalización de Fermat
    - Aplicaciones

### Habilidades
- Resolver congruencias
- Calcular inversos modulares
- Usar exponenciación modular eficientemente
- Aplicar el Teorema Chino del Resto
- Aplicar los teoremas de Fermat y Euler

### Criterio de Dominio
Puedo resolver cualquier sistema de congruencias, calcular inversos y exponenciación modular, y aplicar los teoremas principales.

### Proyecto Relacionado
Proyecto 2: Modular Arithmetic Playground

---

## Unidad 3 — Técnicas de Conte

**Objetivo:** Dominar los principios de conteo y combinatoria para resolver problemas discretos.

### Temas y Subtemas

1. **Introducción**
   - ¿Qué es el conteo?
   - Por qué es importante

2. **Regla del Producto**
   - Enunciado
   - Aplicaciones

3. **Regla de la Suma**
   - Enunciado
   - Aplicaciones
   - Diferencia con el Producto

4. **Permutaciones de N en K**
   - Fórmula: P(n,k) = n! / (n-k)!
   - Cuándo usar

5. **Permutaciones con repetición**
   - Fórmula: n! / (n₁! · n₂! · ... · nₖ!)
   - Aplicaciones

6. **Permutaciones circulares**
   - Fórmula: (n-1)!
   - Diferencia con permutaciones lineales

7. **Combinaciones**
   - Fórmula: C(n,k) = n! / (k! · (n-k)!)
   - Propiedad: C(n,k) = C(n,n-k)
   - Identidades notables

8. **Combinaciones con repetición**
   - Fórmula: C(n+k-1, k)
   - Aplicaciones

9. **Principio del Palomar**
   - Enunciado
   - Variantes
   - Aplicaciones sorprendentes

10. **Principio de Inclusión-Exclusión**
    - Para 2 conjuntos
    - Para 3 conjuntos
    - Para n conjuntos
    - Aplicaciones

11. **Diagramas de Árbol**
    - Construcción
    - Uso para conteo
    - Relación con recursividad

### Habilidades
- Identificar la técnica de conteo apropiada
- Calcular permutaciones y combinaciones
- Aplicar Inclusión-Exclusión
- Usar diagramas de árbol

### Criterio de Dominio
Puedo resolver problemas complejos de conteo usando la técnica apropiada y justificar mi elección.

### Proyecto Relacionado
Proyecto 3: Combinatorics Toolkit

---

## Unidad 4 — Inducción Matemática

**Objetivo:** Dominar la inducción matemática como método de demostración y las relaciones de recurrencia.

### Temas y Subtemas

**Parte A: Inducción Matemática**

1. **Principio de Inducción Matemática**
   - Base inductiva
   - Paso inductivo
   - Hipótesis inductiva

2. **Inducción fuerte**
   - Diferencia con inducción débil
   - Cuándo usar

3. **Inducción por defecto**
   - Prueba de que funciona
   - Ejemplos

**Parte B: Relaciones de Recurrencia**

4. **Relaciones de recurrencia lineales con coeficientes constantes**
   - Definición
   - Estructura general

5. **ERLH de primer orden**
   - Forma: aₙ = c · aₙ₋₁
   - Solución: aₙ = a₀ · cⁿ
   - Ejemplos

6. **ERLH de segundo orden**
   - Ecuación característica
   - Caso 1: raíces distintas
   - Caso 2: raíces repetidas
   - Caso 3: raíces complejas

7. **ERLH de orden k**
   - Generalización
   - Ecuación característica de grado k

8. **Ecuaciones de recurrencia lineal no homogéneas**
   - Solución general = solución homogénea + solución particular
   - Método de coeficientes indeterminados
   - Métodos de aniquilación

### Habilidades
- Demostrar enunciados por inducción
- Establecer recurrencias a partir de problemas
- Resolver ERLH de cualquier orden
- Resolver recurrencias no homogéneas

### Criterio de Dominio
Puedo demostrar cualquier enunciado por inducción y resolver cualquier recurrencia lineal con coeficientes constantes.

### Proyecto Relacionado
Proyecto 4: Recurrence Explorer

---

## Unidad 5 — Teoría de Grafos

**Objetivo:** Dominar la teoría de grafos, algoritmos fundamentales y árboles.

### Temas y Subtemas

1. **Definición y terminología**
   - Grafo: vertices y aristas
   - Tipos: dirigido, no dirigido, pesado
   - Grado de un vértice
   - Walk, trail, path

2. **Representación de grafos**
   - Matriz de adyacencia
   - Lista de adyacencia
   - Comparación de eficiencia

3. **Isomorfismo de grafos**
   - Definición
   - Propiedades preservadas
   - Prueba de isomorfismo

4. **Caminos y caminos más cortos**
   - Camino más corto
   - Algoritmo de Dijkstra

5. **Ciclos**
   - Definición
   - Ciclo Hamiltoniano vs Euleriano

6. **Grafos conexos**
   - Definición
   - Componentes conexas
   - Prueba de conectividad

7. **Grafos Eulerianos**
   - Teorema de Euler
   - Caracterización
   - Algoritmo para encontrar circuitos eulerianos

8. **Grafos Hamiltonianos**
   - Definición
   - Condición de Dirac
   - Condición de Ore
   - NP-completo

9. **Grafos etiquetados**
   - Etiquetas en vértices
   - Etiquetas en aristas

10. **Algoritmo de Dijkstra**
    - Enunciado
    - Implementación
    - Complejidad: O(V²) o O(E log V)

11. **Árboles y propiedades**
    - Definición: grafo conexo sin ciclos
    - Propiedades equivalentes
    - Árboles enraizados

12. **Árboles de búsqueda binarios (BST)**
    - Definición
    - Operaciones: inserción, búsqueda, eliminación
    - Balanceo

13. **Árboles de expansión mínima**
    - Definición
    - Propiedad de corte

14. **Algoritmo de Prim**
    - Enunciado
    - Implementación
    - Complejidad

15. **Algoritmo de Kruskal**
    - Enunciado
    - Implementación
    - Complejidad

### Habilidades
- Representar grafos de múltiples formas
- Identificar propiedades de grafos
- Ejecutar algoritmos sobre grafos
- Construir árboles de expansión mínima

### Criterio de Dominio
Puedo representar grafos, ejecutar Dijkstra/Prim/Kruskal, y demostrar propiedades de grafos y árboles.

### Proyecto Relacionado
Proyecto 5: Graph Algorithms Visualizer

---

## Unidad 6 — Criptografía

**Objetivo:** Comprender los fundamentos de la criptografía y su conexión con la teoría de números.

### Temas y Subtemas

1. **Criptosistemas**
   - Definición general
   - Componentes: plaintext, ciphertext, key, encryption, decryption
   - Propiedades deseables

2. **Criptoanálisis**
   - Ataques comunes
   - Fuerza bruta
   - Análisis de frecuencia

3. **Criptosistemas simétricos (clave privada)**
   - Misma clave para cifrar y descifrar
   - Ejemplos: DES, AES (conceptual)
   - Ventajas y desventajas

4. **Criptosistemas asimétricos (clave pública)**
   - Clave pública y clave privada
   - RSA:
     - Generación de claves
     - Cifrado
     - Descifrado
     - Por qué funciona (basado en factorización)
   - Ventajas y desventajas

### Habilidades
- Explicar la diferencia entre criptosistemas
- Ejecutar RSA manualmente
- Implementar RSA en código
- Analizar la seguridad básica

### Criterio de Dominio
Puedo implementar RSA, explicar por qué funciona, y diferenciar criptosistemas simétricos y asimétricos.

### Proyecto Relacionado
Proyecto 6: Educational RSA

---

## Unidad 7 — Teoría de la Codificación

**Objetivo:** Comprender los códigos correctores de errores.

### Temas y Subtemas

1. **Definición**
   - ¿Qué es un código?
   - Código de bloque
   - Tasa del código

2. **Codificadores**
   - Función de codificación
   - Inyectividad

3. **Decodificadores**
   - Decodificación por maximum likelihood
   - Decodificación por distancia mínima

4. **Códigos de grupo**
   - Definición
   - Propiedades algebraicas
   - Generadores

5. **Códigos de Hamming**
   - Construcción
   - Propiedades: distancia Hamming 3
   - Capacidad: corrige 1 error

6. **Detección de errores**
   - Paridad
   - Checksum
   - CRC

7. **Corrección de errores**
   - Distancia Hamming
   - Relación: d ≥ 2t + 1 para corregir t errores
   - Decodificación

8. **Decodificación de códigos de grupo**
   - Síndrome
   - Decodificación práctica

### Habilidades
- Construir códigos de Hamming
- Detectar errores
- Corregir errores
- Explicar la relación entre distancia y corrección

### Criterio de Dominio
Puedo construir códigos de Hamming, detectar y corregir errores, y explicar la teoría detrás.

### Proyecto Relacionado
Proyecto 7: Hamming Code Simulator

---

## Competencias del Curso (oficiales)

Al completar este currículo, deberías ser capaz de:

1. Conocer conceptos y propiedades de estructuras matemáticas discretas
2. Conocer métodos para modelar fenómenos discretos
3. Construir modelos matemáticos discretos
4. Operar con números enteros
5. Operar en aritmética modular
6. Plantear y solucionar problemas discretos
7. Seleccionar técnicas de conteo apropiadas
8. Demostrar enunciados mediante inducción matemática
9. Establecer y resolver relaciones de recurrencia
10. Construir e interpretar modelos mediante grafos y árboles
11. Operar sobre grafos y árboles
12. Diferenciar tipos de criptosistemas
13. Codificar y decodificar mediante diferentes procedimientos
