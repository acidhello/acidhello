# Lección 2 — Derivar productos (explicado como para niños)

> **Nivel:** desde cero, una idea por lección. Antes: lección 1, regla de la potencia.
> **Idea de hoy:** qué hacer cuando dos funciones se **multiplican**.

## 1. El problema: dos amigos que se mueven a la vez 👫

En la lección 1 los trozos se sumaban y cada uno iba por su lado.
Pero si dos funciones se **multiplican**, como en `x² · (x + 3)`, las dos están cambiando a la vez.
No vale derivar cada una y multiplicar los resultados. Hay que hacer turnos, como en un baile:

> **Regla del producto:** derivas el primero y dejas el segundo quieto,
> más dejas el primero quieto y derivas el segundo.
>
> Si `f(x) = u · v`, entonces **`f'(x) = u' · v + u · v'`**.

Frase para recordarla: **«el primero derivado por el segundo, más el primero por el segundo derivado»**.
O más corta: **«turno, turno»** 🔁.

## 2. Ejemplo despacito

`f(x) = x² · (x + 3)`

- Primer amigo: `u = x²` → su derivada `u' = 2x`
- Segundo amigo: `v = x + 3` → su derivada `v' = 1`

Turno 1: derivo el primero, el segundo quieto → `2x · (x + 3)`
Turno 2: el primero quieto, derivo el segundo → `x² · 1`

Sumamos los turnos:

```
f'(x) = 2x(x + 3) + x² = 2x² + 6x + x² = 3x² + 6x
```

Comprobación rápida: si primero multiplicamos, `x²(x + 3) = x³ + 3x²`, y derivando como en la lección 1 sale `3x² + 6x`. ¡Lo mismo! 🎉
La regla del producto sirve para cuando **no** puedes o no quieres multiplicar primero.

## 3. Dos amigos nuevos: seno y `eˣ` 👋

Para que los productos sean interesantes, presentamos dos funciones nuevas.
De momento solo memoriza su derivada, como una tabla de multiplicar:

| Función | Su derivada |
|---|---|
| `sen(x)` | `cos(x)` |
| `cos(x)` | `−sen(x)` |
| `eˣ` | `eˣ` (¡se deriva a sí misma, es mágica! ✨) |

Ejemplo: `f(x) = x² · sen(x)`

- `u = x²` → `u' = 2x`
- `v = sen(x)` → `v' = cos(x)`

```
f'(x) = 2x · sen(x) + x² · cos(x)
```

Ejemplo: `f(x) = x · eˣ`

- `u = x` → `u' = 1`
- `v = eˣ` → `v' = eˣ`

```
f'(x) = 1 · eˣ + x · eˣ = eˣ + x·eˣ
```

Guarda este último en la memoria: `x · eˣ` aparecerá otra vez cuando lleguemos a la **integración por partes**. 😉

## 4. Errores típicos ⚠️

- ❌ Derivar los dos a la vez y multiplicar: `x² · sen(x)` → `2x · cos(x)`. **Mal**: faltan los turnos.
- ❌ Olvidar el segundo turno. Siempre son **dos** sumandos.
- ❌ `cos(x)` deriva a `sen(x)` sin el menos. Es `−sen(x)`.

## 5. Ejercicios para ti ✏️

1. `f(x) = x³ · (x + 2)`
2. `f(x) = x · (x² + 1)`
3. `f(x) = x² · cos(x)`
4. `f(x) = 3x · sen(x)`
5. `f(x) = x³ · eˣ`
6. `f(x) = (x² + 1) · (x − 4)`
7. `f(x) = 5x² · eˣ`
8. `f(x) = x · cos(x)`

## 6. Soluciones (míralas solo al terminar) 👀

1. `3x²(x + 2) + x³ = 4x³ + 6x²`
2. `1·(x² + 1) + x·2x = 3x² + 1`
3. `2x·cos(x) − x²·sen(x)`
4. `3·sen(x) + 3x·cos(x)`
5. `3x²·eˣ + x³·eˣ`
6. `2x(x − 4) + (x² + 1) = 3x² − 8x + 1`
7. `10x·eˣ + 5x²·eˣ`
8. `cos(x) − x·sen(x)`

## 7. El camino

1. ✅ Qué es derivar + regla de la potencia
2. ✅ Derivar productos (+ seno, coseno y `eˣ`)
3. Derivar cocientes y regla de la cadena
4. ¿Qué es integrar? El camino de vuelta
5. Integrales fáciles
6. **Integración por partes**
7. Ejercicios mezclados

---

*Actividad 2 de Cálculo: derivar e integrar, paso a paso.*
