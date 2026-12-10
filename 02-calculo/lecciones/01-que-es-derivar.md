# Lección 1 — ¿Qué es derivar? (explicado como para niños)

> **Nivel:** desde cero, sin prisa. Una idea por lección.
> **Meta final del camino:** derivar, integrar y llegar a la **integración por partes** sin miedo.

## 1. La idea con una bici 🚲

Imagina que vas en bici y una app dibuja tu viaje:

- La **función** `f(x)` es el dibujo de tu viaje: en cada momento `x`, dice dónde estás `f(x)`.
- La **derivada** `f'(x)` es el **velocímetro**: en cada momento, dice **a qué velocidad vas** y si estás acelerando o frenando.

Eso es derivar: pasar de «dónde estoy» a «cómo de rápido cambia».

Otra imagen: una **montaña rusa** 🎢.

- Si la vía sube mucho, la derivada es **grande y positiva** (subes rápido).
- Si la vía baja, la derivada es **negativa**.
- Si la vía está plana, la derivada es **0** (ni sube ni baja).

> **Frase para recordar:** derivar = medir la pendiente, lo inclinado que está el dibujo en cada punto.

## 2. La primera regla: la potencia (la más usada)

Cuando veas una `x` con un numerito arriba, haz este truco en 2 pasos:

1. El numerito de arriba **baja delante** multiplicando.
2. Al numerito de arriba le **restas 1**.

```
f(x) = xⁿ    →    f'(x) = n · xⁿ⁻¹
```

Ejemplos despacito:

| Función | Paso 1: baja el exponente | Paso 2: exponente − 1 | Derivada |
|---|---|---|---|
| `x²` | `2 · x²` | `2 · x¹` | **`2x`** |
| `x³` | `3 · x³` | `3 · x²` | **`3x²`** |
| `x⁵` | `5 · x⁵` | `5 · x⁴` | **`5x⁴`** |
| `x` (es `x¹`) | `1 · x¹` | `1 · x⁰ = 1` | **`1`** |

¿Y un número solo, sin `x`? Como `f(x) = 7`. Es una calle totalmente plana: no sube ni baja.

```
f(x) = 7    →    f'(x) = 0
```

> **Frase para recordar:** un número solo deriva a **0**. La `x` sola deriva a **1**.

## 3. Con un número delante y sumas

Si hay un número multiplicando, se queda quieto mirando:

- `f(x) = 4x²` → el 4 se queda, derivas `x²` → `4 · 2x = ` **`8x`**
- `f(x) = 3x³` → `3 · 3x² = ` **`9x²`**

Si hay sumas, derivas **cada trozo por separado**, como repartir caramelos uno a uno:

- `f(x) = x² + 3x + 5`
  - `x²` → `2x`
  - `3x` → `3`
  - `5` → `0`
  - Resultado: **`f'(x) = 2x + 3`**

## 4. Ejercicios para ti ✏️

Hazlos en papel, sin mirar las soluciones. Son 10, de menos a más:

1. `f(x) = x⁴`
2. `f(x) = x⁶`
3. `f(x) = 9`
4. `f(x) = x`
5. `f(x) = 5x²`
6. `f(x) = 2x³`
7. `f(x) = x² + 4x`
8. `f(x) = 3x² + 2x + 1`
9. `f(x) = x⁵ − 2x² + 7x − 3`
10. `f(x) = 4x³ − 5x² + x − 8`

## 5. Soluciones (míralas solo al terminar) 👀

1. `4x³`
2. `6x⁵`
3. `0`
4. `1`
5. `10x`
6. `6x²`
7. `2x + 4`
8. `6x + 2`
9. `5x⁴ − 4x + 7`
10. `12x² − 10x + 1`

Si fallas alguno, no pasa nada: dime el número y lo hacemos juntos paso a paso.

## 6. El camino que viene (poco a poco)

1. ✅ Qué es derivar + regla de la potencia
2. Derivar productos y cocientes (cuando dos funciones se multiplican)
3. Derivar funciones «dentro de otras» (regla de la cadena), seno, coseno y `eˣ`
4. ¿Qué es integrar? El camino de vuelta (deshacer la derivada)
5. Integrales fáciles con la regla de la potencia al revés
6. **Integración por partes**: el truco para productos, explicado despacito
7. Ejercicios mezclados, como un examen pero sin examen

---

*Actividad 1 de Cálculo: derivar e integrar, paso a paso.*
