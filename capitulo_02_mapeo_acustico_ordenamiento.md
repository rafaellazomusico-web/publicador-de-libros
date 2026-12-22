# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

El temperamento igual de $N$ divisiones de la octava ($N$-ET) suspende las restricciones impuestas por la afinación mesotónica y pitagórica tradicional, sustituyéndolas por una geometría discreta y cíclica en el espacio cociente $\mathbb{Z}_N$. En este capítulo, formalizamos la transición analítica entre la proyección físico-acústica del espectro armónico y la cristalización de redes modales discretas. A través de la **Cajita Central** ($\mathcal{C}_N$), el **Paso Modal** ($P_m$), el **Ancho Armónico** ($A_N$) y el **Acorde Transformante** ($T_N$), se establece un marco teórico riguroso para la conducción de voces y la modulación microtonal en sistemas que desafían la afinación estándar de 12-ET, enfocándonos detalladamente en los sistemas $N = 9$ y $N = 11$.

---

## 2.1. El Mapeo Acústico de la Cajita Central y Morfología Interválica

La representación formal de las alturas en un sistema $N$-ET define que la distancia en *cents* entre dos clases de alturas adyacentes $k, k+1 \in \mathbb{Z}_N$ está dada por el cuanto interválico fundamental:

$$\delta_N = \frac{1200}{N} \text{ cents}$$

El mapeo acústico proyecta intervalos de entonación justa (JI) definidos por cocientes de números enteros racionales $p/q$ sobre este retículo discreto mediante la función de aproximación logarítmica:

$$\kappa_N(p/q) = \left\lfloor \frac{N}{\log_2(2)} \log_2\left(\frac{p}{q}\right) \right\rceil = \left\lfloor N \log_2\left(\frac{p}{q}\right) \right\rceil \pmod N$$

La **Cajita Central** $\mathcal{C}_N$ se define como una tupla vectorial cuatridimensional de desplazamientos y compensaciones interválicas:

$$\mathcal{C}_N = [c_1, c_2, c_3, c_4] \in \mathbb{Z}^4$$

donde sus componentes representan los vectores de acoplamiento microtonal que compensan las anomalías del coma sintónico y pitagórico en el ordenamiento primario. Estos vectores gobiernan la distorsión respecto a los límites armónicos fundamentales (impar 3, 5, 7 y 11).

1. **$c_1$ y $c_3$:** Operan como desfases axiales que articulan el núcleo armónico de consonancia estructural.
2. **$c_2$ y $c_4$:** Manifiestan desviaciones correctivas (desvíos de afinación acumulativos) inducidas al cerrar el ciclo de quintas/cuartas o terceras sobre un tamaño de ciclo $N$.

En sistemas microtonales donde la quinta justa estándar ($701.955 \text{ c}$) no encuentra una aproximación exacta de $7/12$ de octava, la Cajita Central redistribuye la energía disonante transformando batimientos acústicos no deseados en identidades modales estables.

---

## 2.2. Generación y Ordenamiento Escalar: De la Cadena Generatriz al Continuo Discreto

El despliegue de una escala en $N$-ET se obtiene proyectando una cadena de paso modal iterada $k \cdot P_m \pmod N$ sujeta a la modulación de escala impuesta por $A_N$. 

*   **Paso Modal ($P_m$):** El generador interválico cíclico fundamental de la escala (análogo a la quinta o cuarta en la escala pitagórica heptatónica).
*   **Ancho Armónico ($A_N$):** La cota o distancia de salto simultáneo que delimita la extensión de las agrupaciones de grados conjuntos y disjuntos.

### Condición de Clausura y Coprimalidad

Para que una cadena generatriz basada en $P_m$ recorra exhaustivamente todas las clases de alturas de $\mathbb{Z}_N$ sin colapsar en subgrupos propios, se exige algebraicamente que:

$$\gcd(P_m, N) = 1$$

Cuando $\gcd(P_m, N) = d > 1$, el espacio $\mathbb{Z}_N$ se particiona en $d$ órbitas disjuntas, generando sistemas multifónicos simétricos (escalas disminuidas, aumentadas o de tonos enteros generalizadas).

### Ordenamiento Escalar de Grados de Paso

Dado un subconjunto de clases de altura generadas por $M \subset \mathbb{Z}_N$, el ordenamiento escalar lineal se formaliza mediante la función biyectiva monótona creciente:

$$\mathcal{O}: M \to \{0, 1, \dots, |M|-1\}$$

Los intervalos generados entre clases contiguas definen el espectro de pasos:

$$\Delta_i = x_{i+1} - x_i \pmod N, \quad \text{con } x_i \in M$$

La simetría modal de la cadena tonal exige que la secuencia de pasos exhiba simetría palindrómica o inversión traslacional:

$$\Delta_i = \Delta_{|M|-1-i}$$

Esto garantiza la equivalencia enantiomórfica de la escala, fundamental para una conducción de voces equilibrada en sistemas no temperados tradicionales.

---

## 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

### Caso 1: Sistema 9-ET ($N = 9$)

*   **Parámetros:** $\mathcal{C}_9 = [3, -1, 4, 0]$, $P_m = 4$, $A_N = 3$.
*   **Cuanto interválico:** $\delta_9 = \frac{1200}{9} = 133.333 \text{ cents}$.

```
Grados 9-ET:
0      1        2        3        4        5        6        7        8        (0)
|------|--------|--------|--------|--------|--------|--------|--------|--------|
0c   133.3c   266.7c   400.0c   533.3c   666.7c   800.0c   933.3c  1066.7c  1200c
```

#### Análisis Estructural y Acústico

1. **Aproximación de Intervalos Justos:**
   * Grado $3$ ($3 \times 133.333 = 400.00 \text{ cents}$): Tercera mayor pura perfecta (exactamente $5/4$, pues $1200 \times \log_2(5/4) \approx 386.31 \text{ c}$, error de $+13.69 \text{ c}$).
   * Grado $4$ ($4 \times 133.333 = 533.33 \text{ cents}$): Cuarta aumentada o sub-quinta. La quinta tradicional (702 c) no existe; los grados más cercanos son el $5$ ($666.67 \text{ c}$) y el $6$ ($800.00 \text{ c}$). El sistema carece de consonancia de quinta pitagórica, pero genera una triada aumentada perfecta dividida en tres partes iguales: $\{0, 3, 6\}$.
2. **Decodificación de la Cajita Central $[3, -1, 4, 0]$:**
   * $c_1 = 3$: Define el anclaje axial de tercera mayor (intervalo de $400.00 \text{ c}$).
   * $c_2 = -1$: Compensación de coma microtonal hacia abajo ($\equiv 8 \pmod 9$). Actúa como el grado resolutivo por fricción de paso modal ($133.33 \text{ c}$).
   * $c_3 = 4$: El paso primario $P_m = 4$.
   * $c_4 = 0$: Neutro axial armónico; indica convergencia de retorno de ciclo.
3. **Generación de la Escala con $P_m = 4$ y $A_N = 3$:**
   Como $\gcd(4, 9) = 1$, la órbita de $P_m$ es cíclica completa:
   $$\text{Órbita: } 0 \to 4 \to 8 \to 3 \to 7 \to 2 \to 6 \to 1 \to 5 \to 0$$
   Si extraemos un hexacordo modal de cardinalidad inducida por $A_N=3$ tomando las primeras 6 iteraciones: $\{0, 4, 8, 3, 7, 2\}$.
   Ordenando en el continuo escalar ascendente:
   $$\mathcal{S}_9 = \{0, 2, 3, 4, 7, 8\}$$
   Diferencias de pasos $\Delta$:
   $$(2 - 0) = 2, \quad (3 - 2) = 1, \quad (4 - 3) = 1, \quad (7 - 4) = 3, \quad (8 - 7) = 1, \quad (0 - 8 \equiv 1)$$
   Secuencia de intervalos de paso: $\langle 2, 1, 1, 3, 1, 1 \rangle$.
   Se observa una profunda simetría reflexiva respecto al centro armónico alrededor del intervalo ancho $A_N = 3$.

---

### Caso 2: Sistema 11-ET ($N = 11$)

*   **Parámetros:** $\mathcal{C}_{11} = [3, -2, 4, -1]$, $P_m = 4$, $A_N = 3$.
*   **Cuanto interválico:** $\delta_{11} = \frac{1200}{11} \approx 109.091 \text{ cents}$.

```
Grados 11-ET:
0      1        2        3        4        5        6        7        8        9        10       (0)
|------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|---|
0c   109.1c   218.2c   327.3c   436.4c   545.5c   654.5c   763.6c   872.7c   981.8c  1090.9c 1200c
```

#### Análisis Estructural y Acústico

1. **Aproximación de Intervalos Justos:**
   * 11-ET es el sistema paradigmático de la serie armónica undecimal (relativa al armónico 11).
   * Grado $5$ ($545.45 \text{ c}$): Trítono undecimal casi puro ($11/8 = 551.318 \text{ c}$, desviación de sólo $-5.86 \text{ c}$).
   * Grado $3$ ($327.27 \text{ c}$): Tercera neutral undecimal ($11/9 = 347.4 \text{ c}$ o sub-tercera menor).
   * Grado $4$ ($436.36 \text{ c}$): Super-tercera mayor ($14/11 = 417.5 \text{ c}$ o aproximación a $9/7 = 435.08 \text{ c}$ con error de apenas $+1.28 \text{ c}$).
2. **Decodificación de la Cajita Central $[3, -2, 4, -1]$:**
   * $c_1 = 3$: Ancho acústico $A_{11} = 3$ ($327.27 \text{ c}$), operando como intervalo mediador central (tercera neutra).
   * $c_2 = -2$: Salto descendente compensatorio ($\equiv 9 \pmod{11}$, $218.18 \text{ c}$), equivalente a un tono entero grande undecimal ($8/7$).
   * $c_3 = 4$: Paso Modal $P_m = 4$ ($436.36 \text{ c}$), el generador estructural por intervalos de super-tercera mayor.
   * $c_4 = -1$: Fricción de cierre escalonado ($\equiv 10 \pmod{11}$).
3. **Generación de la Escala con $P_m = 4$ y $A_N = 3$:**
   Dado que $\gcd(4, 11) = 1$, genera el total cromático undecimal:
   $$\text{Órbita: } 0 \to 4 \to 8 \to 1 \to 5 \to 9 \to 2 \to 6 \to 10 \to 3 \to 7 \to 0$$
   Seleccionando un conjunto modal de 7 notas derivado de la cadena: $\{0, 4, 8, 1, 5, 9, 2\}$.
   Ordenamiento escalar:
   $$\mathcal{S}_{11} = \{0, 1, 2, 4, 5, 8, 9\}$$
   Diferencias de pasos $\Delta$:
   $$(1 - 0) = 1, \quad (2 - 1) = 1, \quad (4 - 2) = 2, \quad (5 - 4) = 1, \quad (8 - 5) = 3, \quad (9 - 8) = 1, \quad (0 - 9 \equiv 2)$$
   Secuencia de pasos interválicos: $\langle 1, 1, 2, 1, 3, 1, 2 \rangle$.
   El intervalo $A_N = 3$ ($327.3 \text{ c}$) emerge asimétricamente como un punto de inflexión modulante dentro del continuo de pasos de 1 y 2 unidades cromáticas.

---

## 2.4. El Acorde Transformante $T_N$: Cinemática de Voces y Modulación Microtonal

El **Acorde Transformante** $T_N$ se formaliza como un operador poliédrico sobre el espacio métrico $(\mathbb{Z}_N, d)$ que vincula la configuración armónica basal generada por la Cajita Central $\mathcal{C}_N$ con sus variantes dinámicas de conducción de voces.

### Definición Algebraica de $T_N$

Sea un conjunto de alturas $X = \{x_1, x_2, \dots, x_k\} \subset \mathbb{Z}_N$. El Acorde Transformante $T_N$ se define como una función endomórfica en $\mathbb{Z}_N$:

$$T_N(X) = X + \vec{v}_T \pmod N$$

donde el vector de traslación/desplazamiento de voces $\vec{v}_T$ está unívocamente acoplado a los parámetros de la Cajita Central mediante la combinación lineal:

$$\vec{v}_T = \alpha \cdot P_m + \beta \cdot A_N \pmod N, \quad \text{con } \alpha, \beta \in \{-1, 0, 1\}$$

Alternativamente, bajo conducción de voces parsimoniosa (mínimo esfuerzo o *voice leading* estricto), $T_N$ se expresa como una deformación continua local donde una única voz migra a través de los componentes no nulos de $\mathcal{C}_N$:

$$T_N: \{x_1, x_2, \dots, x_k\} \mapsto \{x_1 + c_i, x_2, \dots, x_k\} \pmod N$$

### Espacio Métrico y Conducción de Voces

Para evaluar la eficiencia cinemática de la conducción de voces inducida por $T_N$, se define la métrica de desplazamiento total de voces (métrica $\ell_1$ o distancia Manhattan en $\mathbb{Z}_N$):

$$D(X, Y) = \min_{\sigma \in S_k} \sum_{i=1}^k d_{\mathbb{Z}_N}(x_i, y_{\sigma(i)})$$

donde $d_{\mathbb{Z}_N}(a, b) = \min(|a - b|, N - |a - b|)$.

#### Dinámica de $T_N$ en 9-ET
*   **Tríada Neutra:** Seleccionamos la tríada generadora a partir de la Cajita Central $[3, -1, 4, 0]$: $X = \{0, 3, 4\}$.
    *   Intervalos internos: $3 - 0 = 3$ ($400 \text{ c}$), $4 - 3 = 1$ ($133.3 \text{ c}$), $0 - 4 \equiv 5$ ($666.7 \text{ c}$).
*   **Transformación mediante $T_9$ activando $c_2 = -1$:**
    $$T_9(X) = \{0, 3, 4 + (-1)\} = \{0, 3, 3\} \to \text{colapso (foco armónico)}$$
    O aplicando la traslación parsimoniosa a la primera voz a través de $c_1 = 3$:
    $$T_9(X) = \{0 + 3, 3, 4\} = \{3, 3, 4\} \equiv \{3, 4, 7\} \pmod 9 \quad (\text{traslación modal})$$
*   **Vector de Conducción:** El vector de desplazamiento mínimo es $\vec{\delta} = (0, 0, 3)$, resultando en una distancia $D(X, T_9(X)) = 3$ pasos en $\mathbb{Z}_9$ ($400 \text{ c}$ de desplazamiento total distribuido).

#### Dinámica de $T_N$ en 11-ET
*   **Tetracordo Característico:** $Y = \{0, 3, 4, 8\}$ construido a partir de $A_{11} = 3$ y $P_m = 4$.
*   **Activación del Acorde Transformante $T_{11}$:**
    Aplicando el vector diferencial guiado por el coeficiente $c_2 = -2$ y $c_4 = -1$:
    $$\vec{v}_T = [0, -1, 0, 2] \pmod{11}$$
    $$Y' = T_{11}(Y) = \{0+0, 3-1, 4+0, 8+2\} = \{0, 2, 4, 10\}$$
*   **Cinemática Interválica:**
    *   Voz 1: $0 \to 0$ (Retención, nota pedal).
    *   Voz 2: $3 \to 2$ (Paso descendente de $109.09 \text{ c}$).
    *   Voz 3: $4 \to 4$ (Retención del generador $P_m$).
    *   Voz 4: $8 \to 10$ (Salto microtonal de 2 grados $= 218.18 \text{ c}$).
    *   Desplazamiento total: $D(Y, Y') = 0 + 1 + 0 + 2 = 3$ unidades cromáticas de 11-ET ($327.27 \text{ cents}$).

```
Conducción de voces parsimoniosa (11-ET):
Voz 4:  (8)  ==========(+2)===========> (10)  [+218.2 cents]
Voz 3:  (4)  =========================>  (4)  [estacionaria]
Voz 2:  (3)  ----------(-1)----------->  (2)  [-109.1 cents]
Voz 1:  (0)  =========================>  (0)  [estacionaria]
Distancia total Manhattan D(Y, Y') = 3 unidades
```

### Modulaciones Microtonales y Traslación en el Retículo

El acorde $T_N$ funciona cinemáticamente como un modulador torsional sobre el toroide espectral $\mathbb{T}^2 \approx \mathbb{Z}_N \times \mathbb{Z}_N$. Al reinterpretar una clase de altura estacionaria a través del sesgo de afinación contenido en $\mathcal{C}_N$, el acorde pivote abre rutas modulatorias hacia regiones escalares inalcanzables en los ciclos simétricos estándar:

1. **Eje de Mutación de Polaridad:** Al transitar por $P_m$, el centro gravitatorio rota por quintas/cuartas aberrantes; al transitar por $A_N$, el centro bascula entre áreas de densidad de paso impar o neutro (micro-terceras).
2. **Cierre de Ciclos Moduladores:** La aplicación recurrente del operador transformante, $T_N^k(X)$, no colapsa en un círculo cerrado trivial hasta completar $k = N / \gcd(N, \|\vec{v}_T\|)$ pasos, posibilitando modulaciones espirales a través de gradientes armónicos microtonales sin pérdida de coherencia escalar interna.