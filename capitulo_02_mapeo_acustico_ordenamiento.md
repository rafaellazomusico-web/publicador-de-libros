# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Fundamentación del Mapeo Acústico y la Cajita Central

El mapeo acústico en un sistema de temperamento igual de $N$ divisiones de la octava ($N$-ET) consiste en proyectar una base vectorial de razones de frecuencia racionales del límite primo $\mathcal{P} = \{p_1, p_2, p_3, \dots, p_k\}$ sobre el grupo cíclico discreto $\mathbb{Z}_N$. En un espacio tonal de afinación justa, un intervalo se representa por un vector de exponentes $\mathbf{v} = [e_1, e_2, \dots, e_k]^T \in \mathbb{Q}^k$, cuya razón de frecuencia es:

$$r(\mathbf{v}) = \prod_{i=1}^k p_i^{e_i}$$

Bajo el homomorfismo del temperamento $N$-ET, el mapeo logarithmic-acústico hacia las clases de alturas discretas $\mathbb{Z}_N$ se rige por la matriz o vector de Val:

$$\left[\![\mathbf{val}_N]\!\right] = \left[ \left\lfloor N \log_2(p_1) \right\rceil, \left\lfloor N \log_2(p_2) \right\rceil, \dots, \left\lfloor N \log_2(p_k) \right\rceil \right]$$

La **Cajita Central** constituye el núcleo de transformación estructural del sistema: una matriz o bloque vectorial cuadridimensional $\mathbf{C}_N = [c_1, c_2, c_3, c_4]$ que codifica los generadores de subespacio interválico para la resolución de quintas, terceras y sus correspondientes comas de compromiso microtonal dentro de la red reticular (tuning lattice).

Formalmente, el vector de la Cajita Central desglosa la curvatura interna del retículo en cuatro componentes:

$$\mathbf{C}_N = [g_{\text{diag}}, \delta_1, g_{\text{lat}}, \delta_2]$$

Donde:
- $g_{\text{diag}}$ y $g_{\text{lat}}$ definen las proyecciones de los generadores primario y secundario en unidades escalares de $N$-ET.
- $\delta_1$ y $\delta_2$ parametrizan la desviación comática orientada (inflexión microtonal) necesaria para cerrar ciclos armónicos locales.

```
       [c_1] (Generador Primario)
      ↗     ↘
[c_2]         [c_3] (Generador Secundario)
      ↖     ↗
       [c_4] (Cierre Comático)
```

Cada paso discreto $k \in \mathbb{Z}_N$ representa un tamaño interválico en centésimas de semitono (cents):

$$I(k) = k \cdot \left(\frac{1200}{N}\right) \quad [\text{cents}]$$

La Cajita Central define el campo tensorial local que determina cuáles razones de justa entonación ($3/2, 5/4, 7/4$) son absorbidas por cada escalón microtonal $k$, fijando la dispersión del error de temperamento $\varepsilon(r)$:

$$\varepsilon(r) = I(k) - 1200 \log_2(r)$$

---

## 2.2 Ordenamiento Escalar, Grados de Paso y Simetría Tonal

La expansión de un sistema $N$-ET requiere transformar una cadena generada (usualmente mediante adición iterativa de un intervalo generador $g \in \mathbb{Z}_N$) en una escala monotónica ordenada dentro del intervalo de octava $[0, N)$. 

Sea el conjunto generado de $M$ clases de alturas:

$$\mathcal{S}_{\text{gen}} = \{ m \cdot g \pmod N \mid m \in \{0, 1, \dots, M-1\} \}$$

Para que $\mathcal{S}_{\text{gen}}$ proyecte una simetría armónica coherente, se aplica un operador de ordenamiento $\mathcal{O}$ que mapea el conjunto no ordenado a un vector escalar estrictamente creciente:

$$\mathcal{O}(\mathcal{S}_{\text{gen}}) = \langle s_0, s_1, s_2, \dots, s_{M-1} \rangle, \quad \text{donde } 0 = s_0 < s_1 < \dots < s_{M-1} < N$$

El espectro de pasos consecutivos define la naturaleza de los **grados de paso** (step sizes) $\Delta_j = s_{j+1} - s_j$ (con $s_M = N$). De acuerdo con el Teorema de los Tres Pasos (Three-Gap Theorem), la secuencia de diferencias $\{\Delta_j\}$ adopta a lo sumo tres valores distintos, reduciéndose a dos en sistemas de Momento de Simetría (MOS):

$$\Delta_j \in \{L, s\} \quad \text{o bien} \quad \Delta_j \in \{L, M, s\}$$

### Simetría Inversional y Palíndromos Estructurales

En los sistemas $N$-ET mayores, la cadena tonal $\mathcal{C}$ exhibe un automorfismo de inversión espectral $\mathcal{I}$ respecto a un centro simétrico $c \in \mathbb{Z}_N$:

$$\mathcal{I}(x) = (2c - x) \pmod N$$

La secuencia de intervalos $\langle \Delta_0, \Delta_1, \dots, \Delta_{M-1} \rangle$ manifiesta una simetría cíclica palindrómica:

$$\Delta_j = \Delta_{M-1-j}$$

Esta invariancia garantiza que el sistema posea ejes neutros de modulación, donde las funciones armónicas se reflejan de forma idéntica en sentido horario (polaridad superior/brillante) y antihorario (polaridad inferior/oscura) en el grafo de Cayley asociado.

---

## 2.3 Análisis Estructural Exhaustivo: $N = 9$ y $N = 11$

Se evalúa la parametrización canónica provista por el motor analítico para dos sistemas no estándar con características ultra- y microtonales:

$$\begin{aligned}
N = 9:  &\quad \mathbf{C}_9 = [3, -1, 4, 0],  &&P_m = 4, &&A_N = 3 \\
N = 11: &\quad \mathbf{C}_{11} = [3, -2, 4, -1], &&P_m = 4, &&A_N = 3
\end{aligned}$$

Donde $P_m$ denota el **Paso modal** o generador de proyección modular, y $A_N$ es el **Ancho armónico** estructural.

---

### 2.3.1 Caso $N = 9$ (Sistema Eneatónico no octatónico)

El sistema 9-ET divide la octava en escalones cuánticos de:

$$\Delta_{\text{step}} = \frac{1200}{9} \approx 133.33 \text{ cents}$$

#### Decodificación de la Cajita Central $[3, -1, 4, 0]$
- $c_1 = 3$: Salto interválico primario de $3 \times 133.33 = 400.00$ cents. Corresponde con exactitud a la tercera mayor pitagórica pura temperada (escala de tonos enteros: $9/3 = 3$ divisiones simétricas).
- $c_2 = -1$: Corrección microtonal negativa de $-133.33$ cents; actúa como deflexión subsemitonal.
- $c_3 = 4$: Paso modal $P_m = 4$, equivalente a $4 \times 133.33 = 533.33$ cents (cuarta aumentada / quinta disminuida neutra).
- $c_4 = 0$: Invariancia del cierre comático; el subsistema de acoplamiento es cerrado sin deriva residual dentro del límite armónico local.

#### Cadena Tonal y Ordenamiento
Tomando el generador $P_m = 4$:

$$\mathcal{S}_{\text{gen}}(9) = \{0 \cdot 4, 1 \cdot 4, 2 \cdot 4, 3 \cdot 4, 4 \cdot 4, 5 \cdot 4, 6 \cdot 4, 7 \cdot 4, 8 \cdot 4\} \pmod 9$$

$$\mathcal{S}_{\text{gen}}(9) = \{0, 4, 8, 3, 7, 2, 6, 1, 5\}$$

Al aplicar el operador de ordenamiento $\mathcal{O}$:

$$\mathcal{O}(\mathcal{S}_{\text{gen}}(9)) = \langle 0, 1, 2, 3, 4, 5, 6, 7, 8 \rangle$$

La secuencia de diferencias continuas es uniforme:

$$\Delta_j = 1 \quad (\forall j), \quad \text{con } \Delta_j = 133.33 \text{ cents}$$

```
                0 (0c)
         8 (1067c)   1 (133c)
      7 (933c)           2 (267c)
       6 (800c)         3 (400c)
          5 (667c)   4 (533c)
```

#### Propiedades Acústicas
- **Aproximación de Tercera Mayor:** La clase $3$ ($400.00$ cents) tempera la tercera mayor ($5/4 \approx 386.31$ cents) con un error comático de $+13.69$ cents.
- **Aproximación de Quinta:** La quinta justa ($3/2 \approx 701.96$ cents) se ubica entre el grado $5$ ($666.67$ cents, $-35.29$ cents de error) y el grado $6$ ($800.00$ cents). En consecuencia, 9-ET carece de eje diatónico tradicional y maximiza la simetría neutra con tríadas aumentadas puras ($A_N = 3 \Rightarrow \{0, 3, 6\}$ correspondientes a $0, 400, 800$ cents).

---

### 2.3.2 Caso $N = 11$ (Sistema Endecatónico)

El sistema 11-ET divide la octava en escalones de:

$$\Delta_{\text{step}} = \frac{1200}{11} \approx 109.09 \text{ cents}$$

Un tamaño de paso intermedio entre el semitono temperado (100 cents) y el tono entero menor.

#### Decodificación de la Cajita Central $[3, -2, 4, -1]$
- $c_1 = 3$: Generador fundamental de $3 \times 109.09 = 327.27$ cents (tercera menor neutra / semidiatónica).
- $c_2 = -2$: Corrección microtonal de $-218.18$ cents; introduce una traslación bicameral de grados de paso.
- $c_3 = 4$: Paso modal $P_m = 4$, con magnitud $4 \times 109.09 = 436.36$ cents (tercera mayor sobredimensionada / cuarta superdisminuida).
- $c_4 = -1$: Cierre cíclico con desfase de $-109.09$ cents; genera una traslación elíptica en el toro interválico, evitando degeneraciones por factores coprimos ($\gcd(4, 11) = 1$).

#### Cadena Tonal y Ordenamiento
Generando mediante $P_m = 4$ a partir de la tónica:

$$\mathcal{S}_{\text{gen}}(11) = \{m \cdot 4 \pmod{11} \mid m \in [0, 10]\}$$

$$\mathcal{S}_{\text{gen}}(11) = \{0, 4, 8, 1, 5, 9, 2, 6, 10, 3, 7\}$$

Ordenamiento escalar $\mathcal{O}$:

$$\mathcal{O}(\mathcal{S}_{\text{gen}}(11)) = \langle 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 \rangle$$

Subestructura con el Ancho Armónico $A_N = 3$:
Si formamos una subcadena pentatónica de paso tomando las primeras 5 proyecciones del generador $P_m=4$:

$$\mathcal{S}_5 = \{0, 4, 8, 1, 5\} \xrightarrow{\mathcal{O}} \langle 0, 1, 4, 5, 8 \rangle$$

Cálculo de los pasos $(\Delta_j)$:
- $1 - 0 = 1$ ($109.09$ cents) $\rightarrow s$
- $4 - 1 = 3$ ($327.27$ cents) $\rightarrow L$
- $5 - 4 = 1$ ($109.09$ cents) $\rightarrow s$
- $8 - 5 = 3$ ($327.27$ cents) $\rightarrow L$
- $11 - 8 = 3$ ($327.27$ cents) $\rightarrow L$

Espectro de pasos: $\langle s, L, s, L, L \rangle$. Esta escala manifiesta la condición MOS con dos tamaños de intervalo ($s = 109.09$ cents, $L = 327.27$ cents), donde $c_1 = 3$ funge directamente como el intervalo largo $L$.

```
               0 (0c)
       10 (1091c)   1 (109c)
      9 (982c)        2 (218c)
     8 (873c)          3 (327c)
      7 (764c)        4 (436c)
        6 (655c)    5 (545c)
```

---

## 2.4 Dinámica del Acorde Transformante $T_N$: Conducción de Voces y Modulación Microtonal

El **Acorde Transformante** $T_N$ se define algebraicamente como un endomorfismo afín sobre el espacio vectorial de clases de alturas $\mathbb{Z}_N^k$:

$$T_N(\mathbf{x}) = \mathbf{A} \mathbf{x} + \mathbf{b} \pmod N$$

Donde $\mathbf{A}$ es una matriz circulante de automorfismo y $\mathbf{b} \in \mathbb{Z}_N^k$ es el vector de transmutación modal. $T_N$ conecta conjuntos de clases armónicas (pc-sets) no equivalentes bajo transposiciones diatónicas usuales, operando como un **pivote microtonal interdimensional**.

### Matriz del Operador y Métrica de Conducción de Voces

Para evaluar la eficiencia en la conducción de voces (Voice-Leading Efficiency), empleamos la norma $L_1$ sobre el toro microtonal $\mathbb{T}_N = \mathbb{R} / N\mathbb{Z}$. Dadas dos estructuras cordales $\mathbf{X} = [x_1, x_2, \dots, x_k]^T$ y $\mathbf{Y} = [y_1, y_2, \dots, y_k]^T$:

$$\mathcal{D}_{L_1}(\mathbf{X}, \mathbf{Y}) = \sum_{i=1}^k \min \left( |x_i - y_i|, N - |x_i - y_i| \right) \cdot \left(\frac{1200}{N}\right)$$

El Acorde Transformante minimiza $\mathcal{D}_{L_1}$, permitiendo modulaciones suaves mediante desplazamientos parsimoniosos (conducción de voces cercana a cero en centésimas).

```
        Acorde Alfa              Acorde Transformante T_N            Acorde Beta
     [x_1, x_2, ..., x_k]   -->     [A x + b] (Pivote)     -->  [y_1, y_2, ..., y_k]
              \                     /                \                     /
               \--- Desplazamiento -/                 \--- Desplazamiento -/
                    d_1 <= 1 paso                          d_2 <= 1 paso
```

---

### Aplicación Funcional del Acorde Transformante en $N = 9$ y $N = 11$

#### 1. Sistema 9-ET
- **Estructura Transformante:** Tomando $A_N = 3$, el acorde simétrico base es $\mathbf{X} = \{0, 3, 6\}$.
- **Acción de $T_9$:** Se aplica el vector de perturbación derivado de la Cajita Central $[3, -1, 4, 0]$, eligiendo $\mathbf{b} = [0, 0, -1]^T$:

$$T_9(\{0, 3, 6\}) = \{0, 3, 5\}$$

- **Conducción de Voces:** El vector de desplazamiento es $\mathbf{v} = [0, 0, -1]$. 
- La distancia microtonal es:

$$\mathcal{D}_{L_1} = 0 + 0 + |-1| \times \left(\frac{1200}{9}\right) = 133.33 \text{ cents}$$

- **Efecto Modulatorio:** La clase armónica $\{0, 3, 5\}$ quiebra la simetría de la tríada aumentada en 9-ET, habilitando la modulación desde el ciclo hiper-simétrico de terceras hacia el dominio del paso modal $P_m = 4$. Así, $\{0, 3, 5\}$ enlaza directamente con $\{1, 5, 8\}$ (rotación modulada a distancia de $P_m$).

#### 2. Sistema 11-ET
- **Estructura Transformante:** Seleccionando la tríada neutra estructurada por el ancho $A_N = 3$ y el paso modal $P_m = 4$: $\mathbf{Y} = \{0, 3, 7\}$. 
  - Intervalos internos: $3$ pasos ($327.27$ cents) y $4$ pasos ($436.36$ cents).
- **Acción de $T_{11}$:** La Cajita Central $[3, -2, 4, -1]$ define el vector de transformación por acoplamiento comático $\mathbf{b} = [0, -1, -1]^T$:

$$T_{11}(\{0, 3, 7\}) = \{0, 2, 6\}$$

- **Conducción de Voces:** El vector diferencial es $\Delta \mathbf{y} = [0, -1, -1]$.
- La distancia total de conducción de voces es:

$$\mathcal{D}_{L_1} = \left(0 + 1 + 1\right) \times \left(\frac{1200}{11}\right) = 2 \times 109.09 = 218.18 \text{ cents}$$

Distribuida entre dos voces a razón de tan solo un paso microtonal por voz ($109.09$ cents).

- **Efecto Modulatorio:** El acorde $\{0, 2, 6\}$ contiene el tritono endecatónico ($6$ pasos $\approx 654.55$ cents, aproximación al intervalo armónico $11/7$ u $11$-límite). $T_{11}$ transfiere la masa armónica desde una consonancia neutra regular ($\{0, 3, 7\}$) hacia un complejo de atracción polar centrado en la resonancia endecatónica fundamental, facilitando modulaciones microtonales fuera del alcance de los sistemas tradicionales de raíz comática regular.