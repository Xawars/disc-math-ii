# Clase 2 - Matemáticas Discretas II

**Fecha:** 06 de agosto de 2026
**Profesor:** Ocean Roldán Correa

---

## Recordatorios

- Toda la información está en **Ude@**
- El curso se gana haciendo **todos los ejercicios propuestos y talleres**
- Fechas de parciales:
  - Parcial 1: 27 de agosto
  - Parcial 2: 24 de septiembre
  - Parcial 3: 29 de octubre
  - Parcial 4 (proyecto integrador): 26 de noviembre
- Cada parcial vale **25%**
- Antes de cada parcial se hará un **taller de repaso**
- El profesor comparte **PDFs con los ejercicios** resueltos en clase

---

## Unidad 1: Aritmética Entera

### Números Naturales (ℕ)

- Son los números de contar: {1, 2, 3, ...}
- **Operaciones definidas:**
  - Suma: A + B ∈ ℕ (cerrado bajo suma)
  - Multiplicación: A × B ∈ ℕ (cerrado bajo producto)
- **Operación NO definida:**
  - Resta: A - B ∉ ℕ (no siempre es natural)
  - Ejemplo: 1 - 3 = -2 ∉ ℕ

### Números Enteros (ℤ)

- Conjunto de los naturales negativos ∪ {0} ∪ naturales positivos
- Notación: ℤ = {..., -2, -1, 0, 1, 2, ...}

---

## Propiedades de los Números Enteros

| # | Propiedad | Descripción |
|---|---|---|
| 1 | Cerradura bajo suma | A + B ∈ ℤ |
| 2 | Cerradura bajo producto | A × B ∈ ℤ |
| 3 | Inverso aditivo | Para todo A ∈ ℤ, existe B ∈ ℤ tal que A + B = 0 (donde B = -A) |
| 4 | Propiedad del cero | Si A × B = 0, entonces A = 0 o B = 0 |

### Notación importante
- ∀ = "para todo"
- ∃ = "existe"

---

## Observaciones Importantes

### 1. Los enteros NO son cerrados bajo división
- A, B ∈ ℤ **no implica** que A/B ∈ ℤ
- Ejemplo: 3/4 = 0.75 ∉ ℤ
- Excepción: cuando el divisor es 1 (ej: 2/1 = 2 ∈ ℤ)

### 2. NO existe inverso multiplicativo garantizado
- A × B = 1 **no siempre** tiene solución en ℤ
- Ejemplo: Si A = 2, entonces B = 1/2 ∉ ℤ
- No para todo A ∈ ℤ existe B ∈ ℤ tal que A × B = 1

---

## Números Pares e Impares

Los enteros se pueden clasificar en:

### Impares
- Forma general: **2n + 1** o **2n - 1**, donde n ∈ ℤ
- Ejemplos: ..., -5, -3, -1, 1, 3, 5, ...

### Pares
- Forma general: **2n**, donde n ∈ ℤ
- Ejemplos: ..., -4, -2, 0, 2, 4, ...

---

## Operaciones con Pares e Impares

| Operación | Resultado |
|---|---|
| Par + Par | **Par** |
| Par + Impar | **Impar** |
| Impar + Impar | **Par** |
| Par × Par | **Par** |
| Par × Impar | **Par** |
| Impar × Impar | **Impar** |

---

## Demostración: Par + Par = Par

**Enunciado:** La suma de dos números pares es par.

**Demostración:**

1. Sean P₁ y P₂ dos números pares
2. Por definición: P₁ = 2n₁ y P₂ = 2n₂, donde n₁, n₂ ∈ ℤ
3. Entonces: P₁ + P₂ = 2n₁ + 2n₂
4. Factor común: P₁ + P₂ = 2(n₁ + n₂)
5. Como n₁ + n₂ ∈ ℤ (por cerradura de enteros bajo suma), llamémoslo n₃
6. Entonces: P₁ + P₂ = 2n₃
7. **Conclusión:** P₁ + P₂ es par ∎

---

## Ejercicio Propuesto

Demostrar que la suma de dos números impares es par.

**Pista:** Si A = 2n₁ + 1 y B = 2n₂ + 1, entonces:
- A + B = 2n₁ + 1 + 2n₂ + 1 = 2n₁ + 2n₂ + 2 = 2(n₁ + n₂ + 1)

---

## Información sobre Ude@

- Los ejercicios están en la sección **"Material Fundamental"** dentro de cada unidad
- La sección de "Actividades" puede estar vacía o no ser visible aún
- El profesor irá mostrando y compartiendo los ejercicios en clase

---

## Próxima Clase

**Martes 11 de agosto de 2026** — Continuación de Aritmética Entera (Propiedades y ejercicios)
