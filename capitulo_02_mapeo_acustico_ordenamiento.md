# Capítulo 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

El estudio de los temperamentos iguales no estándar ($N$-ET) requiere trascender la concepción tradicional del espacio tonal bidimensional (quintas/terceras) para adentrarse en geometrías interválicas parametrizadas por el número de divisiones de la octava. En este capítulo se formaliza el aparato analítico que rige el mapeo acústico de los microintervalos a partir de la **Cajita Central**, se define el ordenamiento escalar de los grados de paso bajo criterios de simetría cíclica, y se desglosan exhaustivamente las propiedades morfológicas y dinámicas de los sistemas $N = 9$ y $N = 11$, culminando en la formulación del **Acorde Transformante $T_N$** como motor de conducción parsimoniosa y modulación microtonal.

---

## 2.1. Morfología Interválica y Mapeo Acústico de la Cajita Central

En cualquier sistema $N$-ET, el espacio de alturas queda cuantizado en el grupo cíclico $\mathbb{Z}_N = \mathbb{Z} / N\mathbb{Z}$. La función de mapeo continuo a frecuencias audibles está normalizada por la función de afinación:

$$f(k) = f_0 \cdot 2^{k/N}, \quad k \in \mathbb{Z}_N$$

donde la amplitud angular o distancia interválica en el espacio logarítmico se expresa en cents mediante:

$$\text{cents}(k) = k \cdot \left(\frac{1200}{N}\right)$$

La **Cajita Central** $\mathbf{C}_N = [c_1, c_2, c_3, c_4]$ constituye un tensor vectorial de deformación estructural que articula la relación entre el **Pivote Modal** ($P_m$), el **Eje Acústico** ($A_N$), y sus respectivos residuos de ajuste armónico dentro del retículo periódico de octava. Específicamente, $\mathbf{C}_N$ encapsula los desplazamientos microtonales mínimos que absorben la inarmonía del sistema para cerrar el ciclo formal:

$$\mathbf{C}_N = [A_N, \; \delta_1, \; P_m, \; \delta_2]$$

donde $\delta_1, \delta_2 \in \mathbb{Z}$ representan las desviaciones diferenciales respecto a los armónicos o subarmónicos de referencia.

```
       [ Eje Acústico: A_N ] ------ δ1 (Compresión/Expansión)
                 |
                 | (Acoplamiento Vectorial)
                 v
       [ Pivote Modal: P_m ] ------ δ2 (Vector Residual)
```

El mapeo acústico de $\mathbf{C}_N$ proyecta los elementos de $\mathbb{Z}_N$ hacia intervalos límite puros (justos). Cuando un sistema aproxima un intervalo racional $p/q$, el error o desviación $\varepsilon(p/q)$ viene dado por:

$$\varepsilon(p/q) = 1200 \log_2(p/q) - k \left(\frac{1200}{N}\right)$$

La Cajita Central selecciona las componentes enteras $[c_1, c_2, c_3, c_4]$ que minimizan colectivamente la función de costo cuadrática del temperamento:

$$E(\mathbf{C}_N) = \sum_{i=1}^4 \omega_i \, |\varepsilon_i|^2$$

donde $\omega_i$ pondera la prominencia perceptual de los nodos espectrales implicados (v.g., la aproximación a los límites 3, 5, 7 u 11).

---

## 2.2. Ordenamiento Escalar, Grados de Paso y Simetría de la Cadena Tonal

La generación de una escala temperada se rige por la iteración de un generador interválico $g$. En los sistemas que nos ocupan, este generador es estructuralmente afín al pivote modal: $g \equiv P_m \pmod N$. La condición de coprimidad:

$$\gcd(P_m, N) = 1$$

es requisito indispensable para garantizar que el generador recorra exhaustivamente la totalidad del grupo $\mathbb{Z}_N$, produciendo una cadena tonal hamiltoniana cerrada.

### 2.2.1. El Algoritmo de Proyección Escalar

El conjunto generado secuencialmente se define como:

$$\mathcal{S}_{\text{cadena}} = \{ k \cdot P_m \pmod N \mid k = 0, 1, 2, \dots, N-1 \}$$

Para derivar la escala musical ejecutable, aplicamos la transformación de ordenamiento monótono creciente $\mathcal{O}$:

$$\mathcal{S}_{\text{escalar}} = \mathcal{O}(\mathcal{S}_{\text{cadena}}) = \{x_0, x_1, x_2, \dots, x_{N-1}\}$$

tal que $0 = x_0 < x_1 < x_2 < \dots < x_{N-1} < N$.

Los **grados de paso** $\Delta x_j$ representan las distancias microtonales consecutivas:

$$\Delta x_j = x_{j+1} - x_j \pmod N$$

En una división igual de la octava, la escala completa de $N$ notas presenta un tamaño de paso constante $\Delta x_j = 1$ en términos de grados de la escala matriz ($1200/N$ cents). No obstante, los subconjuntos generados por truncamiento tras $M < N$ pasos originan configuraciones de **Momento de Simetría (MOS)**, dividiendo el espacio en a lo sumo dos o tres clases de intervalos de paso (Teorema de los Tres Intervalos).

### 2.2.2. Simetría Inversional de la Cadena Tonal

La simetría intrínseca del sistema se evalúa mediante el operador de inversión centrada en un eje $\alpha$:

$$I_{\alpha}(x) = 2\alpha - x \pmod N$$

Una escala o subconjunto $\mathcal{X} \subset \mathbb{Z}_N$ es estrictamente simétrica si existe un $\alpha \in \frac{1}{2}\mathbb{Z}_N$ tal que:

$$I_{\alpha}(\mathcal{X}) = \mathcal{X}$$

La auto-dualidad de la cadena generada por $P_m$ asegura que toda estructura armónica posea un reflejo exacto respecto al eje acústico $A_N$, confiriendo a los sistemas macroscópicos una polaridad invertible sin degeneración enarmónica espuria.

---

## 2.3. Casos de Estudio Estructural: $N = 9$ y $N = 11$

### 2.3.1. Análisis Estructural de $N = 9$

*   **Paso elemental ($\mathbf{1\text{ grado}}$):** $\frac{1200}{9} = 133{,}33\text{ cents}$
*   **Parámetros fundamentales:**
    *   Cajita Central: $\mathbf{C}_9 = [3, -1, 4, 0]$
    *   Pivote Modal: $P_m = 4$
    *   Eje Acústico: $A_N = 3$

#### Mapeo Interválico y Acústico
Proyectando el vector $\mathbf{C}_9 = [3, -1, 4, 0]$:
1. $c_1 = 3 \implies 3 \times 133{,}33 = 400{,}00\text{ cents}$ (Tercera mayor pura pitagórica/justa: $5/4 \approx 386{,}31\text{ cents}$, error: $+13{,}69\text{ cents}$). Funciona como el **Eje Acústico** $A_N$.
2. $c_2 = -1 \implies -1 \times 133{,}33 \equiv 8\text{ grados} = 1066{,}67\text{ cents}$ (Séptima menor neutra / residuo de inversión).
3. $c_3 = 4 \implies 4 \times 133{,}33 = 533{,}33\text{ cents}$ (Cuarta mayor o "tercera mayor neutra ampliada", generador $P_m$).
4. $c_4 = 0 \implies 0\text{ cents}$ (Eje identitario / Unísono).

El valor de coprimidad es inmediato: $\gcd(4, 9) = 1$. La cadena tonal generada por el pivote $P_m = 4$ se despliega paso a paso:

$$\begin{aligned}
k=0 &\implies 0 \cdot 4 \equiv 0 \\
k=1 &\implies 1 \cdot 4 \equiv 4 \\
k=2 &\implies 2 \cdot 4 \equiv 8 \\
k=3 &\implies 3 \cdot 4 \equiv 3 \\
k=4 &\implies 4 \cdot 4 \equiv 7 \\
k=5 &\implies 5 \cdot 4 \equiv 2 \\
k=6 &\implies 6 \cdot 4 \equiv 6 \\
k=7 &\implies 7 \cdot 4 \equiv 1 \\
k=8 &\implies 8 \cdot 4 \equiv 5
\end{aligned}$$

$$\mathcal{S}_{\text{cadena}}^{(9)} = \{0, 4, 8, 3, 7, 2, 6, 1, 5\}$$

Al ordenar monótonamente:

$$\mathcal{S}_{\text{escalar}}^{(9)} = \{0, 1, 2, 3, 4, 5, 6, 7, 8\}$$

#### Espaciamiento en Cents y Grados de Paso
Todos los pasos adyacentes poseen un valor de $133{,}33\text{ cents}$. El sistema $N=9$ no aproxima con precisión la quinta justa ($3/2 \approx 701{,}95\text{ cents}$), ya que el grado 5 corresponde a $666{,}67\text{ cents}$ y el grado 6 a $800{,}00\text{ cents}$. Por consiguiente, la cadena generada por $P_m = 4$ no modela un ciclo de quintas, sino una **cadena tritónica-neutra** que divide la octava en tres ejes equiláteros modulados internamente por $A_N = 3$ ($400\text{ cents}$).

```
0 (0¢) ---- 1 (133¢) ---- 2 (267¢) ---- 3 (400¢) ---- 4 (533¢) ---- 5 (667¢) ---- 6 (800¢) ---- 7 (933¢) ---- 8 (1067¢) ---- [9=0]
|___________________ Eje Equilátero A_N (3) __________________|___________________ Eje Equilátero A_N (6) __________________|
```

---

### 2.3.2. Análisis Estructural de $N = 11$

*   **Paso elemental ($\mathbf{1\text{ grado}}$):** $\frac{1200}{11} = 109{,}09\text{ cents}$
*   **Parámetros fundamentales:**
    *   Cajita Central: $\mathbf{C}_{11} = [3, -2, 4, -1]$
    *   Pivote Modal: $P_m = 4$
    *   Eje Acústico: $A_N = 3$

#### Mapeo Interválico y Acústico
Proyectando el vector $\mathbf{C}_{11} = [3, -2, 4, -1]$:
1. $c_1 = 3 \implies 3 \times 109{,}09 = 327{,}27\text{ cents}$ (Tercera menor/neutra undecimal; aproxima el intervalo $11/9 \approx 347{,}4\text{ cents}$ con error de $-20{,}13\text{ cents}$ o $13/11 \approx 289\text{ cents}$). Funciona como $A_N$.
2. $c_2 = -2 \implies -2 \times 109{,}09 \equiv 9\text{ grados} = 981{,}82\text{ cents}$ (Séptima menor sub-armónica).
3. $c_3 = 4 \implies 4 \times 109{,}09 = 436{,}36\text{ cents}$ (Cuarta neutra undecimal o super-tercera mayor; aproxima armónicos undecimales como el $11/8 = 551{,}32\text{ cents}$ en su inversión o $9/7 \approx 435{,}08\text{ cents}$ con altísima precisión: $+1{,}28\text{ cents}$). Generador modal $P_m$.
4. $c_4 = -1 \implies -1 \times 109{,}09 \equiv 10\text{ grados} = 1090{,}91\text{ cents}$ (Séptima mayor undecimal amplia).

Al ser $N = 11$ un número primo, $\gcd(P_m, 11) = \gcd(4, 11) = 1$ de forma trivial. La órbita generada es:

$$\begin{aligned}
k=0 &\implies 0 \\
k=1 &\implies 4 \\
k=2 &\implies 8 \\
k=3 &\implies 12 \equiv 1 \\
k=4 &\implies 5 \\
k=5 &\implies 9 \\
k=6 &\implies 13 \equiv 2 \\
k=7 &\implies 6 \\
k=8 &\implies 10 \\
k=9 &\implies 14 \equiv 3 \\
k=10 &\implies 7
\end{aligned}$$

$$\mathcal{S}_{\text{cadena}}^{(11)} = \{0, 4, 8, 1, 5, 9, 2, 6, 10, 3, 7\}$$

Ordenamiento escalar estricto:

$$\mathcal{S}_{\text{escalar}}^{(11)} = \{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$$

#### Espaciamiento y Propiedades Microtonales
En $N = 11$, cada grado representa $109{,}09\text{ cents}$. La quinta se ubica en el grado 6 ($654{,}55\text{ cents}$) o grado 7 ($763{,}64\text{ cents}$), evitando el centro de 700 cents y creando un marco donde la consonancia se reconfigura en torno al armónico 11 ($11/8 \approx 551{,}3\text{ cents} \approx 5\text{ grados} = 545{,}45\text{ cents}$, error despreciable de $-5{,}87\text{ cents}$).

---

### 2.3.3. Cuadro Comparativo de Mapeo y Proyecciones

| Parámetro / Intervalo | Sistema $N = 9$ | Sistema $N = 11$ |
| :--- | :--- | :--- |
| **Tamaño de paso ($1\text{ grado}$)** | $133{,}33\text{ cents}$ | $109{,}09\text{ cents}$ |
| **Vector Cajita Central $\mathbf{C}_N$** | $[3, -1, 4, 0]$ | $[3, -2, 4, -1]$ |
| **Eje Acústico $A_N$ ($c_1$)** | $3\text{ gr.} \ (400{,}00\text{ cents})$ | $3\text{ gr.} \ (327{,}27\text{ cents})$ |
| **Pivote Modal $P_m$ ($c_3$)** | $4\text{ gr.} \ (533{,}33\text{ cents})$ | $4\text{ gr.} \ (436{,}36\text{ cents})$ |
| **Residuos $[\delta_1, \delta_2]$** | $[-1, 0]$ | $[-2, -1]$ |
| **Armónico Clave Optimizado** | Límite 5 ($5/4$, Tercera mayor) | Límite 11 ($11/8$, Cuarta neutra) |
| **Simetría Base** | Modular ternaria ($\mathbb{Z}_3 \subset \mathbb{Z}_9$) | Primitiva aperiódica ($\mathbb{Z}_{11}$) |

---

## 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Modulación Microtonal

### 2.4.1. Definición Formal de $T_N$
El **Acorde Transformante $T_N$** es un operador matricial y conjunto de clases de alturas (pitch-class set) derivado explícitamente de la Cajita Central $\mathbf{C}_N$. Actúa como una estructura conjuntista pivote diseñada para canalizar transformaciones parsimoniosas entre regiones armónicas polarizadas.

Formalmente, para un vector central $\mathbf{C}_N = [c_1, c_2, c_3, c_4]$, definimos el conjunto subyacente de $T_N$ como:

$$T_N = \{0, \; c_1, \; c_3, \; (c_1 + c_3 + \delta_1) \pmod N\}$$

Sustituyendo los valores estructurales:

*   **Para $N = 9$:**
    $$T_9 = \{0, \; 3, \; 4, \; (3 + 4 - 1) \pmod 9\} = \{0, 3, 4, 6\}$$
*   **Para $N = 11$:**
    $$T_{11} = \{0, \; 3, \; 4, \; (3 + 4 - 2) \pmod{11}\} = \{0, 3, 4, 5\}$$

### 2.4.2. Métrica de Desplazamiento y Conducción Parsimoniosa
La conducción de voces en el espacio microtonal abstracto se evalúa mediante la métrica de deformación en $\ell_1$ (distancia Manhattan en el toro de configuraciones $\mathbb{T}^N$):

$$\mathcal{D}_{\ell_1}(\mathbf{u}, \mathbf{v}) = \sum_{i=1}^{M} \|u_i - v_i\|_{\mathbb{Z}_N}$$

donde $\|x - y\|_{\mathbb{Z}_N} = \min(|x - y|, N - |x - y|)$ representa la distancia cíclica mínima entre alturas microtonales.

Una transformación armónica mediada por $T_N$ se considera **estrictamente parsimoniosa** si el movimiento total de voces satisface:

$$\mathcal{D}_{\ell_1}(\mathbf{u}, \mathbf{v}) \le 2\text{ grados}$$

#### Conducción de Voces en $N = 9$ mediante $T_9 = \{0, 3, 4, 6\}$
El acorde $T_9$ descompone el espacio en dos díadas disyuntas acopladas: $\{0, 4\}$ (generada por el pivote $P_m=4$) y $\{3, 6\}$ (el eje acústico simétrico $A_N=3$ y su duplicación, intervalo de tercera mayor exacta en $N=9$).

Consideremos la modulación desde un complejo armónico fundamental $\mathbf{K}_A = \{0, 3, 7\}$ (tríada neutra de noveno temperamento) hacia su transpositora remota $\mathbf{K}_B = \{1, 4, 8\}$:

1.  **Estado Inicial:** $\mathbf{K}_A = [0, 3, 7]$
2.  **Inflexión hacia el Acorde Transformante $T_9$:**
    *   La voz en $7$ desciende un microtono a $6$ ($\Delta = -1$).
    *   Se inserta el pivote modal $4$ como voz de paso.
    *   Configuración de paso: $[0, 3, 4, 6] \equiv T_9$. Desplazamiento: $\mathcal{D}_{\ell_1} = 1$.
3.  **Resolución hacia $\mathbf{K}_B$:**
    *   La voz en $0$ asciende un microtono a $1$ ($\Delta = +1$).
    *   La voz en $3$ asciende un microtono a $4$ ($\Delta = +1$).
    *   La voz en $6$ asciende a $8$ o resuelve en el contexto extendido mientras la voz suplementaria en $4$ retiene su posición común.
    *   El desplazamiento neto por paso no supera la unidad de paso ($\pm 133{,}33\text{ cents}$), logrando continuidad en la conducción sobre una discontinuidad modulatriz radical.

```
Complejo K_A:   0 ------- 0 (Sostén) -------> 1   (+1 grado)  [Complejo K_B]
                 3 ------- 3 (Sostén) -------> 4   (+1 grado)
                 7 --(-1)-> 6 --------(+2)----> 8
                              \
                 (Voz Libre)   4 (Inflexión) -> 4 (Retención)
                 
                 [Estado 1]    [Acorde T_9]    [Estado 2]
```

#### Conducción de Voces en $N = 11$ mediante $T_{11} = \{0, 3, 4, 5\}$
El acorde $T_{11}$ introduce un cúmulo ultra-estrecho de grados adyacentes en su polo superior ($\{3, 4, 5\}$), respaldado por el intervalo base neutro con el unísono ($0$). Esta morfología genera una "bisagra microtonal cromática":

*   La distancia entre los elementos internos es mínima: $\|4 - 3\|_{\mathbb{Z}_{11}} = 1$ ($109{,}09\text{ cents}$) y $\|5 - 4\|_{\mathbb{Z}_{11}} = 1$ ($109{,}09\text{ cents}$).
*   Cualquier tríada o tétrada undecimal puede acceder a $T_{11}$ contrayendo un solo intervalo por paso escalar.

Sea el complejo $\mathbf{H}_A = \{0, 4, 8\}$ (estructura basada en saltos simétricos de $P_m = 4$):
*   Paso 1: La voz en $8$ se desplaza parsimoniosamente: $8 \to 7 \to 6 \to 5$.
*   Al alcanzar $5$, eclosiona $T_{11} \supset \{0, 4, 5\}$ con la adición del grado $3$.
*   La aglomeración $\{3, 4, 5\}$ actúa dinámicamente como un resonador colapsado que puede resolver divergentemente por movimiento contrario: la voz 3 desciende a 2 ($218{,}18\text{ cents}$), mientras la voz 5 asciende a 7 ($763{,}64\text{ cents}$, aproximando una quinta neutra-alta).
*   Resultado: Se arriba al complejo modulado $\mathbf{H}_B = \{0, 2, 7\}$ habiendo navegado el núcleo denso de $T_{11}$.

### 2.4.3. Modulaciones Microtonales y Vectores de Conmutación
El operador transformante actúa formalmente como un funtor de conmutación entre clases modales. Si definimos la operación de transposición modal sobre $\mathbb{Z}_N$ como $\mathcal{T}_r(x) = x + r \pmod N$, la interacción con el operador $T_N$ genera un retículo de caminos modulatorios:

$$\mathcal{M}_{i \to j} = \mathbf{C}_N \circ \mathcal{T}_{P_m}^k$$

donde el número de iteraciones $k$ cuantifica la "distancia de pivote" en el hiperespacio armónico. En $N=9$, la modulación a través de $T_9$ explota la simetría de orden 3 inherente a $\gcd(3, 9) = 3$, permitiendo saltos instantáneos entre tres regiones modales isomórficas a una distancia de $400\text{ cents}$ ($A_N$). 

En contraposición, en $N=11$, al ser primo, no existen subgrupos propios no triviales; toda modulación asistida por $T_{11}$ es estrictamente asimétrica y lineal, requiriendo que la conducción parsimoniosa opere como el único ancla de coherencia perceptual frente a la entropía microinterválica del sistema.