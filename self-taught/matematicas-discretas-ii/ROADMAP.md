# Roadmap de Aprendizaje

Mapa principal de aprendizaje para Matemáticas Discretas II.

---

## Progresión General

```
Phase 0: Fundamentos ──→ Phase 1: Aritmética Entera ──→ Phase 2: Aritmética Modular
                                                                │
Phase 4: Inducción Matemática ←── Phase 3: Técnicas de Conte
         │
         ▼
Phase 5: Relaciones de Recurrencia ──→ Phase 6: Teoría de Grafos
                                              │
Phase 8: Teoría de Codificación ←── Phase 7: Criptografía
         │
         ▼
Phase 9: Integración ──→ Phase 10: Dominio
```

---

## Phase 0 — Fundamentos [PREREQUISITE]

**Objetivo:** Asegurar que las bases matemáticas necesarias estén sólidas.

**Duración estimada:** 1 semana

**Prerrequisitos:** Ninguno

**Temas:**
- Números naturales (ℕ) y enteros (ℤ)
- Operaciones básicas con enteros
- Propiedades de los enteros (cerradura, asociatividad, conmutatividad, identidad, inverso)
- Números pares e impares
- Demostración directa básica

**Entregables:**
- Tabla de propiedades de enteros memorizada
- 3 demostraciones directas completadas

**Checkpoint:**
- [ ] Puedo definir ℕ y ℤ
- [ ] Puedo explicar cada propiedad de los enteros con ejemplos
- [ ] Puedo demostrar que par + par = par
- [ ] Puedo demostrar que impar + impar = par

**Criterio para avanzar:** Dominio 3/5 en todos los subtemas del TRACKER para esta fase.

---

## Phase 1 — Aritmética Entera (Unidad 1)

**Objetivo:** Dominar la teoría de números enteros, divisibilidad y sus aplicaciones.

**Duración estimada:** 3 semanas

**Prerrequisitos:** Phase 0

**Temas:**
- Teoría de la divisibilidad
- Algoritmo de la división
- Máximo Común Divisor (MCD)
- Algoritmo de Euclides
- Algoritmo de Euclides Extendido
- Mínimo Común Múltiplo (MCM)
- Números primos
- Teorema Fundamental de la Aritmética
- Conversión entre bases numéricas
- Ecuaciones Diofánticas lineales

**Entregables:**
- Implementación del Algoritmo de Euclides en código
- Implementación del Algoritmo de Euclides Extendido
- Resolver 10 ecuaciones Diofánticas
- Conversor de bases numéricas

**Checkpoint:**
- [ ] Puedo calcular MCD y MCM de cualquier par de números
- [ ] Puedo factorizar números en sus primos
- [ ] Puedo resolver ecuaciones Diofánticas ax + by = c
- [ ] Puedo convertir números entre bases
- [ ] Puedo explicar y usar Euclides Extendido

**Criterio para avanzar:** Dominio 4/5 en todos los subtemas + Proyecto 1 completado.

---

## Phase 2 — Aritmética Modular (Unidad 2)

**Objetivo:** Dominar las operaciones modulares y sus teoremas fundamentales.

**Duración estimada:** 4 semanas

**Prerrequisitos:** Phase 1

**Temas:**
- Congruencias módulo N
- Propiedades de las congruencias
- Aritmética en Zn
- Recíproco modular
- Elementos invertibles en Zn
- Función φ de Euler
- Exponenciación modular
- Congruencia lineal
- Ecuaciones de congruencia lineal en diferentes módulos
- Teorema Chino del Resto
- Pequeño Teorema de Fermat
- Teorema de Euler

**Entregables:**
- Calculadora modular (suma, resta, multiplicación)
- Algoritmo de exponenciación modular
- Calculadora de inverso modular
- Implementación del Teorema Chino del Resto
- Implementación de la función φ de Euler

**Checkpoint:**
- [ ] Puedo resolver congruencias lineales
- [ ] Puedo calcular inversos modulares
- [ ] Puedo usar exponenciación modular eficientemente
- [ ] Puedo aplicar el Teorema Chino del Resto
- [ ] Puedo demostrar y aplicar el Teorema de Fermat
- [ ] Puedo demostrar y aplicar el Teorema de Euler

**Criterio para avanzar:** Dominio 4/5 en todos los subtemas + Proyecto 2 completado.

---

## Phase 3 — Técnicas de Conte (Unidad 3)

**Objetivo:** Dominar los principios de conteo y combinatoria.

**Duración estimada:** 3 semanas

**Prerrequisitos:** Phase 0

**Temas:**
- Regla del Producto
- Regla de la Suma
- Permutaciones de N en K
- Permutaciones con repetición
- Permutaciones circulares
- Combinaciones
- Combinaciones con repetición
- Principio del Palomar
- Principio de Inclusión-Exclusión
- Diagramas de Árbol

**Entregables:**
- Calculadora de permutaciones y combinaciones
- Resolución de 15 problemas de conteo variados
- Implementación del Principio del Palomar

**Checkpoint:**
- [ ] Puedo identificar cuándo usar cada técnica de conteo
- [ ] Puedo calcular permutaciones y combinaciones
- [ ] Puedo resolver problemas con repetición
- [ ] Puedo aplicar Inclusión-Exclusión
- [ ] Puedo usar diagramas de árbol para conteo

**Criterio para avanzar:** Dominio 4/5 en todos los subtemas + Proyecto 3 completado.

---

## Phase 4 — Inducción Matemática (Unidad 4, parte 1)

**Objetivo:** Dominar el principio de inducción matemática como herramienta de demostración.

**Duración estimada:** 2 semanas

**Prerrequisitos:** Phase 0

**Temas:**
- Principio de Inducción Matemática (débil)
- Inducción fuerte
- Inducción por defecto
- Demostraciones por inducción

**Entregables:**
- 10 demostraciones por inducción completadas
- Explicación escrita del principio de inducción

**Checkpoint:**
- [ ] Puedo identificar cuándo usar inducción
- [ ] Puedo formular la base inductiva
- [ ] Puedo formular el paso inductivo
- [ ] Puedo completar demostraciones por inducción correctamente

**Criterio para avanzar:** Dominio 4/5 + al menos 8 demostraciones correctas.

---

## Phase 5 — Relaciones de Recurrencia (Unidad 4, parte 2)

**Objetivo:** Dominar la formulación y resolución de recurrencias.

**Duración estimada:** 3 semanas

**Prerrequisitos:** Phase 4

**Temas:**
- Relaciones de recurrencia lineales con coeficientes constantes
- ERLH de primer orden
- ERLH de segundo orden
- ERLH de orden k
- Ecuaciones de recurrencia lineal no homogéneas

**Entregables:**
- Resolvedor de recurrencias
- Resolver 10 recurrencias de cada tipo
- Conexión con algoritmos divide y vencerás

**Checkpoint:**
- [ ] Puedo establecer recurrencias a partir de problemas
- [ ] Puedo resolver ERLH de primer orden
- [ ] Puedo resolver ERLH de segundo orden
- [ ] Puedo resolver ERLH de orden k
- [ ] Puedo resolver recurrencias no homogéneas

**Criterio para avanzar:** Dominio 4/5 en todos los subtemas + Proyecto 4 completado.

---

## Phase 6 — Teoría de Grafos (Unidad 5)

**Objetivo:** Dominar la teoría de grafos, algoritmos fundamentales y sus aplicaciones.

**Duración estimada:** 4 semanas

**Prerrequisitos:** Phase 0

**Temas:**
- Definición y terminología de grafos
- Representación de grafos (matriz de adyacencia, lista de adyacencia)
- Isomorfismo de grafos
- Caminos y caminos más cortos
- Ciclos
- Grafos conexos
- Grafos Eulerianos
- Grafos Hamiltonianos
- Grafos etiquetados
- Algoritmo de Dijkstra
- Árboles y propiedades
- Árboles de búsqueda binarios (BST)
- Árboles de expansión mínima
- Algoritmo de Prim
- Algoritmo de Kruskal

**Entregables:**
- Implementación de representación de grafos
- Implementación de Dijkstra
- Implementación de Prim y Kruskal
- Visualización de grafos

**Checkpoint:**
- [ ] Puedo representar grafos de múltiples formas
- [ ] Puedo identificar grafos Eulerianos y Hamiltonianos
- [ ] Puedo ejecutar Dijkstra manualmente y en código
- [ ] Puedo ejecutar Prim y Kruskal
- [ ] Puedo demostrar propiedades de árboles

**Criterio para avanzar:** Dominio 4/5 en todos los subtemas + Proyecto 5 completado.

---

## Phase 7 — Criptografía (Unidad 6)

**Objetivo:** Comprender los fundamentos de la criptografía moderna.

**Duración estimada:** 2 semanas

**Prerrequisitos:** Phase 2 (Aritmética Modular)

**Temas:**
- Criptosistemas
- Criptoanálisis
- Criptosistemas simétricos (clave privada)
- Criptosistemas asimétricos (clave pública)
- RSA (conceptual y operacional)

**Entregables:**
- Implementación educativa de RSA
- Ejemplos de cifrado/descifrado
- Análisis de seguridad básico

**Checkpoint:**
- [ ] Puedo explicar la diferencia entre criptosistemas simétricos y asimétricos
- [ ] Puedo ejecutar el algoritmo RSA manualmente
- [ ] Puedo implementar RSA en código
- [ ] Puedo explicar por qué RSA funciona

**Criterio para avanzar:** Dominio 4/5 + Proyecto 6 completado.

---

## Phase 8 — Teoría de la Codificación (Unidad 7)

**Objetivo:** Comprender los códigos correctores de errores.

**Duración estimada:** 1.5 semanas

**Prerrequisitos:** Phase 0

**Temas:**
- Definición de códigos
- Codificadores y decodificadores
- Códigos de grupo
- Códigos de Hamming
- Detección de errores
- Corrección de errores
- Decodificación de códigos de grupo

**Entregables:**
- Implementación de códigos de Hamming
- Simulador de detección y corrección de errores

**Checkpoint:**
- [ ] Puedo construir códigos de Hamming
- [ ] Puedo detectar y corregir errores
- [ ] Puedo explicar la relación entre distancia Hamming y capacidad de corrección

**Criterio para avanzar:** Dominio 4/5 + Proyecto 7 completado.

---

## Phase 9 — Integración

**Objetivo:** Conectar todas las áreas de la materia en un proyecto integrador.

**Duración estimada:** 3 semanas

**Prerrequisitos:** Phase 1-8

**Temas:**
- Conexiones entre unidades
- Aplicaciones combinadas
- Proyecto final integrador

**Entregables:**
- Proyecto "Discrete Mathematics Playground"
- Documentación de conexiones entre áreas
- Presentación o escritos de las conexiones

**Checkpoint:**
- [ ] Puedo explicar cómo se conectan las 7 unidades
- [ ] Puedo resolver problemas que requieren múltiples áreas
- [ ] El proyecto integrador está completo

---

## Phase 10 — Dominio

**Objetivo:** Consolidar todo el conocimiento y demostrar dominio completo.

**Duración estimada:** 2 semanas

**Prerrequisitos:** Phase 1-9

**Actividades:**
- Revisión general de todas las unidades
- Problemas integrares que combinan múltiples temas
- Autoevaluación final
- Repaso de áreas débiles

**Checkpoint:**
- [ ] Todos los temas en TRACKER.md están en nivel 4/5 o 5/5
- [ ] Puedo resolver problemas integrales
- [ ] Puedo explicar cualquier tema sin preparación previa
- [ ] Todos los proyectos están completados

---

## Resumen de Duraciones

| Fase | Tema | Duración Estimada |
|---|---|---|
| 0 | Fundamentos | 1 semana |
| 1 | Aritmética Entera | 3 semanas |
| 2 | Aritmética Modular | 4 semanas |
| 3 | Técnicas de Conte | 3 semanas |
| 4 | Inducción Matemática | 2 semanas |
| 5 | Relaciones de Recurrencia | 3 semanas |
| 6 | Teoría de Grafos | 4 semanas |
| 7 | Criptografía | 2 semanas |
| 8 | Teoría de la Codificación | 1.5 semanas |
| 9 | Integración | 3 semanas |
| 10 | Dominio | 2 semanas |
| **Total** | | **~28.5 semanas** |

> **Nota:** Las semanas oficiales del curso son 16. Este roadmap usa una progresión más realista para dominio autodidacta. Puedes ajustar según tu ritmo.
