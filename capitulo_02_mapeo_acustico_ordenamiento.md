# Capítulo 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1. Formalización de la Cajita Central y Mapeo Acústico Microtonal

El comportamiento armónico y escalar de un sistema de temperamento igual de $N$ divisiones ($N$-ET) no depende exclusivamente de su capacidad para aproximar la serie armónica tradicional (límites 3, 5 o 7), sino de la topología interválica interna inducida por sus generadores cíclicos y atractores estructurales. Definimos formalmente la **Cajita Central** $\mathbf{C}_N$ como un 4-vector ordenado en el anillo modular de clases de alturas $\mathbb{Z}_N$:

$$\mathbf{C}_N = [\kappa_1, \kappa_2, \kappa_3, \kappa_4] \in \mathbb{Z}_N^4$$

Este vector condensa las tensiones axiales y las polaridades mínimas del sistema, donde:
* $\kappa_1$ opera como el eje de articulación armónica (frecuentemente ligado al atractor estructural $A_N$).
* $\kappa_2$ describe la inflexión sub-básica o desviación micrométrica negativa.
* $\kappa_3$ formaliza la proyección del generador primario ($P_m$).
* $\kappa_4$ actúa como ancla o punto de reposo referencial (frecuentemente el unísono funcional $\mathbf{0}$ o la subtónica microtonal modular).

### 2.1.1. Función de Mapeo Acústico Continuo

Para evaluar el impacto psicoacústico de $\mathbf{C}_N$, establecemos el homomorfismo de proyección de alturas $\Phi_N: \mathbb{Z}_N \to \mathbb{R}^+$ que mapea el índice modal $k \in \mathbb{Z}_N$ al continuo de frecuencias audibles (en Hertz), anclado a una frecuencia base $f_0$:

$$\Phi_N(k) = f_0 \cdot 2^{\frac{k}{N}}$$

Equivalentemente, la amplitud interválica en el espacio logarítmico de cents viene dada por:

$$\cent(k) = k \cdot \left(\frac{1200}{N}\right)$$

La correspondencia armónica de la Cajita Central se explicita proyectando cada componente $\kappa_i$ sobre el espectro de cocientes de números primos mediante la métrica de Tenney o la divergencia de Benedetti. La Cajita Central codifica un conjunto canónico de vectores interválicos que minimizan el error de aproximación para una combinación particular de armónicos impares (e.g., 3, 5, 7, 11).

```
          [ κ₁: Atractor A_N ] ────── (Eje Estructural)
                   │
                   │  Vector Interválico Δ = [κ₃ - κ₁, κ₁ - κ₂, ...]
                   ▼
          [ κ₃: Generador P_m ] ───── (Eje Proyectivo Dinámico)
                   │
    ┌──────────────┴──────────────┐
    ▼                             ▼
[ κ₂: Contrapeso Negativo ]   [ κ₄: Nodo Cero / Cierre ]
```

A partir del tensor de diferencias $\Delta_{ij} = (\kappa_i - \kappa_j) \pmod N$, se derivan los intervalos generadores del espacio sonoro. Si $\gcd(P_m, N) = 1$, la proyección iterada de $\kappa_3$ genera la totalidad del espacio $\mathbb{Z}_N$, pero su interacción con $\kappa_1$ y $\kappa_2$ fija los umbrales de disonancia sensorial y rugosidad espectral intrínsecos al sistema.

---

## 2.2. Generación y Ordenamiento Escalar: Grados de Paso y Simetría de la Cadena Tonal

La transición de una estructura interválica pura (representada por $\mathbf{C}_N$) a una escala practicable exige un algoritmo de despliegue y ordenamiento. Este proceso se descompone en dos fases: la **propagación del generador primario** y el **ordenamiento proyectivo escalar**.

### 2.2.1. Cadena de Proyección Cíclica

Dada la unidad primaria $P_m \in \mathbb{Z}_N$, la órbita de proyección $\mathcal{O}_N(P_m)$ generada a partir del elemento neutro $0$ viene determinada por el conjunto ordenado de clases laterales:

$$\mathcal{O}_N(P_m) = \{ x_m \in \mathbb{Z}_N \mid x_m = (m \cdot P_m) \pmod N, \quad m \in \{0, 1, \dots, N-1\} \}$$

Dado que $\gcd(P_m, N) = 1$, el mapeo $m \mapsto (m \cdot P_m) \pmod N$ es un automorfismo del grupo aditivo modular $(\mathbb{Z}_N, +)$. Esta secuencia ordenada de proyección conforma la **cadena tonal**.

### 2.2.2. Grados de Paso y Ordenamiento en el Dominio Periódico

Para obtener la escala escalar concreta $\mathcal{S}_N \subset [0, 1200)$ cents, se aplica la función de ordenación monotónica estrictamente creciente $\operatorname{Sort}(\cdot)$ sobre las clases proyectadas:

$$\mathcal{S}_N = \operatorname{Sort}(\mathcal{O}_N(P_m)) = \{0, 1, 2, \dots, N-1\}$$

Los intervalos adyacentes en el ordenamiento escalar conforman los **grados de paso** (step sizes) $s_i$:

$$s_i = \left( \mathcal{S}_N(i+1) - \mathcal{S}_N(i) \right) \cdot \left(\frac{1200}{N}\right) \equiv \frac{1200}{N} \text{ cents} \quad (\forall i)$$

A nivel de subescalas de orden $K < N$ seleccionadas mediante ventanas convexas de la cadena de proyección $\mathcal{W}_K = \{ (m \cdot P_m) \pmod N \}_{m=0}^{K-1}$, la distribución de grados de paso se organiza bajo el **Teorema de Tres Longitudes** (Three-Gap Theorem / Simetría de Steinhaus), generando como máximo tres clases de intervalos de paso:

$$\Sigma(\mathcal{W}_K) = \{ \alpha, \beta, \gamma \}$$

Cuando $\Sigma$ colapsa a exactamente dos tamaños interválicos, el sistema engendra un conjunto con la propiedad de **Momento de Simetría (MOS)**, equilibrando simetría interválica y polaridad funcional.

### 2.2.3. Simetría Involutiva y Conjugación

La cadena tonal manifiesta simetría bilateral si existe un automorfismo de inversión $I: \mathbb{Z}_N \to \mathbb{Z}_N$ dado por $I(x) = (-x) \pmod N$ que preserva invariante el sistema de adyacencias de $\mathbf{C}_N$. La acción coordinada de traslación e inversión articula el grupo diédrico $D_{2N}$, el cual gobierna las homotopías de la conducción de voces dentro del sistema.

---

## 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

Analizamos a continuación las propiedades algebraicas, el ordenamiento espectral y los perfiles interválicos de los datos calculados para $N=9$ y $N=11$.

```
Comparativa Espectral de Grados Generadores:

N=9  ET:  |--- 133.3 ---|--- 133.3 ---|--- 133.3 ---|  ==> P_m = 4 (533.3¢), A_N = 3 (400.0¢)
                                                        [Tercera Mayor Pura = 400.0¢ exacta]

N=11 ET:  |-- 109.1 --|-- 109.1 --|-- 109.1 --|-- 109.1 --| ==> P_m = 4 (436.4¢), A_N = 3 (327.3¢)
                                                        [Modo Undecimal / Cuarto de tono natural]
```

---

### 2.3.1. Caso $N = 9$: Análisis del Sistema Eneatónico

* Parámetros fundamentales:
  $$\mathbf{C}_9 = [3, -1, 4, 0] \equiv [3, 8, 4, 0] \pmod 9$$
  $$P_m = 4, \quad A_N = 3$$
* Magnitud del grado elemental:
  $$\delta_9 = \frac{1200}{9} = 133.\overline{3} \text{ cents}$$

#### A. Mapeo Acústico de la Cajita Central $\mathbf{C}_9$

| Componente $\kappa_i$ | Valor $\pmod 9$ | Cents exactos | Proyección Acústica Más Cercana | Razón Justa | Desviación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $\kappa_1$ ($A_N$) | $3$ | $400.00\,\cent$ | Tercera mayor pura | $5/4$ ($386.31\,\cent$) | $+13.69\,\cent$ |
| $\kappa_2$ | $-1 \equiv 8$ | $1066.67\,\cent$ | Séptima armónica menor | $9/5$ ($1017.60\,\cent$) | $+49.07\,\cent$ |
| $\kappa_3$ ($P_m$) | $4$ | $533.33\,\cent$ | Cuarta hiper-aumentada | $27/20$ ($519.55\,\cent$) | $+13.78\,\cent$ |
| $\kappa_4$ | $0$ | $0.00\,\cent$ | Unísono fundamental | $1/1$ ($0.00\,\cent$) | $0.00\,\cent$ |

*Propiedad Singular de $N=9$:* El atractor $A_9 = 3$ genera una división perfectamente simétrica del espacio sonoro en tres partes iguales ($3 \times 400\,\cent = 1200\,\cent$), reproduciendo algebraicamente el grupo cíclico de orden tres $\mathbb{Z}_3 \subset \mathbb{Z}_9$. La Cajita Central sitúa como polos fundamentales la tercera mayor euclídea ($400\,\cent$) frente a la sub-cuarta generadora ($P_m = 4 \to 533.33\,\cent$).

#### B. Generación y Despliegue de la Cadena Tonal

Dado que $\gcd(4, 9) = 1$, $P_m = 4$ es un generador admisible de $\mathbb{Z}_9$. El despliegue de la cadena iterada $\mathcal{O}_9(4)$ resulta en:

$$m = 0 \implies 0 \cdot 4 \equiv 0$$
$$m = 1 \implies 1 \cdot 4 \equiv 4$$
$$m = 2 \implies 2 \cdot 4 \equiv 8$$
$$m = 3 \implies 3 \cdot 4 \equiv 3 \quad (\text{Colapso en } A_9)$$
$$m = 4 \implies 4 \cdot 4 \equiv 7$$
$$m = 5 \implies 5 \cdot 4 \equiv 2$$
$$m = 6 \implies 6 \cdot 4 \equiv 6$$
$$m = 7 \implies 7 \cdot 4 \equiv 1$$
$$m = 8 \implies 8 \cdot 4 \equiv 5$$

Ordenando por clases de altura:
$$\mathcal{S}_9 = \{0, 1, 2, 3, 4, 5, 6, 7, 8\}$$

#### C. Estructura de Subescalas y Simetría
Si seleccionamos los primeros 6 elementos de la proyección $\mathcal{W}_6 = \{0, 4, 8, 3, 7, 2\}$, su ordenación da $\{0, 2, 3, 4, 7, 8\}$. Las diferencias interválicas consecutivas (en pasos) son:

$$[2, 1, 1, 3, 1, 1]$$

La escala exhibe una distribución MOS de dos pasos básicos: pasos de $133.33\,\cent$ y saltos de $266.67\,\cent$ o $400.00\,\cent$, altamente articulada alrededor del eje de simetría $A_9 = 3$.

---

### 2.3.2. Caso $N = 11$: Análisis del Sistema Hendecatónico

* Parámetros fundamentales:
  $$\mathbf{C}_{11} = [3, -2, 4, -1] \equiv [3, 9, 4, 10] \pmod{11}$$
  $$P_m = 4, \quad A_N = 3$$
* Magnitud del grado elemental:
  $$\delta_{11} = \frac{1200}{11} \approx 109.09 \text{ cents}$$

#### A. Mapeo Acústico de la Cajita Central $\mathbf{C}_{11}$

| Componente $\kappa_i$ | Valor $\pmod{11}$ | Cents exactos | Proyección Acústica Más Cercana | Razón Justa | Desviación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $\kappa_1$ ($A_N$) | $3$ | $327.27\,\cent$ | Tercera neutra undecimal menor | $13/11$ ($289.21\,\cent$) o $7/6$ ($266.87\,\cent$) | Intermedio |
| $\kappa_2$ | $-2 \equiv 9$ | $981.82\,\cent$ | Séptima menor pitagórica neutra | $7/4$ ($968.83\,\cent$) | $+12.99\,\cent$ |
| $\kappa_3$ ($P_m$) | $4$ | $436.36\,\cent$ | Tercera neutra / Cuarta deficiente | $11/8$ ($551.32\,\cent$) / $9/7$ ($435.08\,\cent$) | **$+1.28\,\cent$** |
| $\kappa_4$ | $-1 \equiv 10$ | $1090.91\,\cent$ | Séptima mayor sub-temperada | $15/8$ ($1088.27\,\cent$) | $+2.64\,\cent$ |

*Propiedad Singular de $N=11$:* $N=11$ es un sistema primo; carece de subgrupos no triviales. No contiene quintas ni terceras justas convencionales, pero aproxima con altísima fidelidad los armónicos del límite 11 (intervalos neutros). Nótese que $\kappa_3 = 4$ ($436.36\,\cent$) coincide casi exactamente con la tercera septimal mayor $9/7$ ($435.08\,\cent$, error de $1.28\,\cent$) y con el cuarto de tono neutral undecimal fundamental.

#### B. Generación y Despliegue de la Cadena Tonal

Al ser $11$ un número primo, $\gcd(P_m, 11) = 1$ para todo $P_m \in \{1, \dots, 10\}$. Con $P_m = 4$, la secuencia cíclica $\mathcal{O}_{11}(4)$ se despliega según:

$$0 \to 4 \to 8 \to 1 \to 5 \to 9 \to 2 \to 6 \to 10 \to 3 \to 7 \to (0)$$

Nótese la trayectoria: el atractor $A_{11} = 3$ aparece tardíamente en la posición $m=9$, generando una tensión estructural extendida dentro de la cadena.

```
Cadena de paso iterativa (módulo 11):
[0] ─(+4)─> [4] ─(+4)─> [8] ─(+4)─> [1] ─(+4)─> [5] ─(+4)─> [9]
                                                               │ (+4)
[0] <─(+4)─ [7] <─(+4)─ [3] <─(+4)─ [10] <─(+4)─ [6] <─(+4)─ [2]
```

Ordenamiento escalar final:
$$\mathcal{S}_{11} = \{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$$

La regularidad de la diferencia escalar de paso uniforme ($\approx 109.09\,\cent$) en conjunción con los saltos neutros de $436.36\,\cent$ permite diseñar estructuras armónicas no centradas en tríadas consonantes, sino en agregados de neutralidad tensorial constante.

---

## 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Dinámicas Modulatorias

El **Acorde Transformante** $T_N$ se formaliza como el conjunto de clases de alturas formado a partir del contenido de la Cajita Central:

$$T_N = \{ \kappa_1, \kappa_2, \kappa_3, \kappa_4 \} \subset \mathbb{Z}_N$$

Para los dos sistemas bajo estudio, definimos los conjuntos canónicos primarios:
* **$T_9$**: $\{3, 8, 4, 0\} \equiv \{0, 3, 4, 8\}$
* **$T_{11}$**: $\{3, 9, 4, 10\} \equiv \{3, 4, 9, 10\}$

### 2.4.1. Análisis Morfológico del Acorde Transformante

1. **Topología de $T_9 = \{0, 3, 4, 8\}$:**
   * Contiene una tercera menor pura/sub-cuarta ($3-0 = 3$), una tercera mayor diatónica pura ($4-0 = 4$), y un bicordio aumentado complementario ($8-4 = 4$, $8-0 = 8$).
   * Este acorde sintetiza simultáneamente la sonoridad menor, mayor y aumentada:
     $$\{0, 3\} \text{ (tercera menor en 9-ET: } 400\,\cent\text{)}, \quad \{0, 4\} \text{ (cuarta neutra: } 533.3\,\cent\text{)}$$
   * Actúa como un macro-operador de split modal.

2. **Topología de $T_{11} = \{3, 4, 9, 10\}$:**
   * Estructura simétrica de pares cromáticos dobles separados por un trítono aproximado:
     $$\{3, 4\} \quad \text{y} \quad \{9, 10\}$$
   * Distancia entre centros de pares: $9 - 3 = 6$ pasos ($654.54\,\cent$), un tritono neutral.
   * La estructura de intervalos internos es $[1, 5, 1, 4]$. Es un conjunto altamente concentrado y disonante, concebido expresamente para la conducción de voces hiper-cromática.

### 2.4.2. Métrica de Conducción de Voces de Desplazamiento Mínimo

La conducción de voces parsimoniosa entre $T_N$ y una transposición o inversión $T_N' = f(T_N)$ se rige por la minimización de la norma de Manhattan (distancia $L_1$) o norma euclídea sobre el toro $N$-dimensional $\mathbb{T}^k$.

Sean dos acordes transformantes $X = (x_1, \dots, x_k)$ e $Y = (y_1, \dots, y_k)$, la distancia de desplazamiento microtonal $\mathcal{D}(X, Y)$ viene dada por:

$$\mathcal{D}(X, Y) = \min_{\sigma \in S_k} \sum_{i=1}^k d_N(x_i, y_{\sigma(i)})$$

Donde $d_N(a, b) = \min(|a - b|, N - |a - b|)$ define la distancia modular geodésica en el círculo $\mathbb{Z}_N$.

#### Demostración Práctica de Modulación en 9-ET:

Consideremos la traslación de $T_9$ por un paso escalar microtonal: $T_9^{(+1)} = T_9 + 1 = \{1, 4, 5, 9\} \equiv \{1, 4, 5, 0\}$.

```
Transición Parsimoniosa T₉ ──> T₉^(+1):
  Voz 1:  0  ──────>  0    (Retención / Paso nulo = 0)
  Voz 2:  4  ──────>  4    (Retención / Paso nulo = 0)
  Voz 3:  3  ──────>  1    (Desplazamiento geodésico = 2 pasos = 266.7¢)
  Voz 4:  8  ──────>  5    (Desplazamiento geodésico = 3 pasos = 400.0¢)
```

La retención simultánea de las clases $\{0, 4\}$ (intersección $T_9 \cap T_9^{(+1)} = \{0, 4\}$) garantiza un anclaje auditivo de dos notas fijas mientras las dos voces restantes modulan por intervalos de la Cajita Central hacia un nuevo centro de tonalidad espectral.

#### Demostración Práctica de Modulación en 11-ET:

Evaluamos la involución reflexiva de $T_{11}$: $I(T_{11}) = -T_{11} \pmod{11}$.

$$-T_{11} = \{-3, -4, -9, -10\} \equiv \{8, 7, 2, 1\} = \{1, 2, 7, 8\}$$

Emparejamiento parsimonioso entre $T_{11} = \{3, 4, 9, 10\}$ y su inversión $I(T_{11}) = \{1, 2, 7, 8\}$:
* $3 \to 2$ (Desplazamiento: $-1$ paso $\approx -109.09\,\cent$)
* $4 \to 7$ (Desplazamiento: $+3$ pasos $\approx +327.27\,\cent$, atractor $A_{11}$)
* $9 \to 8$ (Desplazamiento: $-1$ paso $\approx -109.09\,\cent$)
* $10 \to 1$ (Desplazamiento: $+2$ pasos $\approx +218.18\,\cent$)

El esfuerzo contrapuntístico total (costo de transporte métrico) es:

$$\mathcal{D}(T_{11}, I(T_{11})) = 1 + 3 + 1 + 2 = 7 \text{ pasos de retículo}$$

Esta economía en la conducción de voces formaliza modulaciones directas entre regiones microtonales antípodas sin recurrir a cadencias diatónicas o progresiones de quintas, explotando la simetría intrínseca del Acorde Transformante como pivote vectorial de la textura compositiva. Con ello se establece la interacción dinámica fundamental entre afinación abstracta, orden escalar y modulación multidireccional que define formalmente los sistemas $N$-ET avanzados.