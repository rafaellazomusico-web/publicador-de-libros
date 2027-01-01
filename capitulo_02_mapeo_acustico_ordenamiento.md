# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Fundamentos del Mapeo Acústico desde la Cajita Central

El análisis armónico en temperamentos iguales no estándar ($N$-ET) requiere trascender la concepción interválica euclidiana tradicional de doce tonos. La **Cajita Central** actúa como un operador tensorial y formal, condensando en un vector de cuatro dimensiones $\mathbf{C}_N = [c_1, c_2, c_3, c_4]$ las directrices de dispersión interválica, tensiones espectrales y anclajes microtonales de un sistema $N$-ET respecto al continuo físico armónico.

### 2.1.1 Proyección y Espacio Frecuencial

En un sistema $N$-ET, el factor generador de paso elemental está determinado por el operador de frecuencia:

$$f(k) = f_0 \cdot 2^{k/N}, \quad k \in \mathbb{Z}_N$$

El valor en cents de cada paso elemental se formula como:

$$I_{\text{step}}(N) = \frac{1200}{N}$$

La Cajita Central proyecta este espacio unidimensional $\mathbb{Z}_N$ hacia un retículo interválico multidimensional donde convergen las aproximaciones a las razones racionales puras (especialmente $\frac{3}{2}$, $\frac{5}{4}$, $\frac{7}{4}$ y $\frac{11}{8}$). El vector cuádruple se estructura canónicamente como:

$$\mathbf{C}_N = [\alpha, \beta, \gamma, \delta]$$

Donde:
*   $\alpha$: Coordenada de consonancia primaria o generador de anclaje (vinculado estrechamente al submúltiplo del centro de gravedad armónico, $A_N$).
*   $\beta$: Desviación de acoplamiento espectral (vector de dispersión microtonal, usualmente negativo o nulo, que cuantifica la desintonización relativa a consonancias justas).
*   $\gamma$: Vector modal o generador principal de paso ($P_m$).
*   $\delta$: Coeficiente de cierre perimetral o residuo cíclico de fase.

### 2.1.2 Topología Interválica de la Cajita

A partir de $\mathbf{C}_N$, se define el mapa de intervalos proyectados $\mathcal{M}(\mathbf{C}_N)$ evaluando las combinaciones lineales de sus términos sobre el módulo $N$:

$$\mathcal{M}(\mathbf{C}_N) = \{ (\lambda_1 \alpha + \lambda_2 \beta + \lambda_3 \gamma + \lambda_4 \delta) \pmod N \mid \lambda_i \in \{-1, 0, 1\} \}$$

Este conjunto genera una sub-red de clases de alturas orientadas. Los intervalos microtonales no emergen aleatoriamente; son proyecciones vectoriales de $\mathbf{C}_N$ que determinan zonas de atracción auditiva en torno a razones del límite primo 3, 5, 7 y 11.

---

## 2.2 Ordenamiento Escalar y Simetría Estructural en Sistemas $N$-ET

La construcción de una jerarquía escalar en $N$-ET exige articular los grados de paso resultantes no como sucesiones cromáticas amorfas, sino mediante cadenas cíclicas dotadas de simetría y balance de momentos (*Moments of Symmetry* generalizados).

### 2.2.1 El Generador Principal $P_m$ y el Ancla $A_N$

La relación entre el generador principal de paso $P_m$ y el ancla $A_N$ rige la polaridad interválica del sistema:

*   **Generador Principal ($P_m$):** Opera como el intervalo estructural motriz. Su iteración sistemática sobre el grupo cíclico $(\mathbb{Z}_N, +)$ genera la cadena tonal del temperamento:
    
    $$\mathcal{G}(P_m) = \{ k \cdot P_m \pmod N \mid k = 0, 1, \dots, N-1 \}$$

    Si $\gcd(P_m, N) = 1$, el generador recorre la totalidad del espacio cromático $\mathbb{Z}_N$ sin degeneración.
*   **Ancla ($A_N$):** Define el salto cuántico estructural de estabilización modal. Actúa como el contrapeso armónico frente a la fuerza expansiva de $P_m$.

### 2.2.2 Simetría Axial y Reducción Escalar

El ordenamiento de los grados de paso se formaliza ordenando ascendentemente los elementos de un subconjunto selecto de la cadena generadora:

$$\mathcal{S} = \{ s_0, s_1, s_2, \dots, s_{M-1} \} \subset \mathbb{Z}_N, \quad s_0 < s_1 < \dots < s_{M-1}$$

Para que la escala exhiba estabilidad armónica, su espectro de pasos $\Delta s_j = s_{j+1} - s_j$ debe satisfacer una propiedad de simetría reflexiva:

$$\Delta s_j = \Delta s_{M - 1 - j}$$

La interacción entre $P_m$ y $A_N$ modula la distribución espectral de estos intervalos constitutivos, permitiendo intercalar pasos neutros (microtonales) y diatónicos ampliados con coherencia formal.

---

## 2.3 Aplicación Práctica y Análisis Estructural para $N = 9$ y $N = 11$

Se procede a la descomposición analítica de los sistemas calibrados por el motor matemático:

```
+---------------------------------------------------------------+
|                      MATRIZ DE REFERENCIA                     |
+---+----------------------+---------+-------+------------------+
| N | Cajita Central       |   P_m   |  A_N  | Tamaño Paso (¢)  |
+---+----------------------+---------+-------+------------------+
| 9 | [ 3, -1,  4,  0 ]    |    4    |   3   |  133.33 cents    |
|11 | [ 3, -2,  4, -1 ]    |    4    |   3   |  109.09 cents    |
+---+----------------------+---------+-------+------------------+
```

### 2.3.1 Análisis Estructural para $N = 9$

En $N = 9$, la octava se divide en partes de $I_{\text{step}}(9) = \frac{1200}{9} = 133.33 \text{ cents}$. 

#### Vector Operativo
$$\mathbf{C}_9 = [3, -1, 4, 0], \quad P_m = 4, \quad A_N = 3$$

#### Desglose Interválico de la Cajita Central
*   $c_1 = 3 \implies 3 \times 133.33 = 400.00 \text{ cents}$ (Tercera mayor pura euclidiana, $5/4 \approx 386.31 \text{ cents}$, error: $+13.69 \text{ cents}$).
*   $c_2 = -1 \implies -1 \times 133.33 = -133.33 \equiv 8 \pmod 9 \implies 1066.67 \text{ cents}$. Actúa como deflector correctivo hacia abajo.
*   $c_3 = 4 \implies 4 \times 133.33 = 533.33 \text{ cents}$ (Cuarta neutra alargada/quinta sub-disminuida).
*   $c_4 = 0 \implies$ Grado nulo de dispersión de fase (sistema altamente simétrico y compacto).

#### Proyección Cíclica
Dado que $\gcd(P_m, N) = \gcd(4, 9) = 1$, la proyección de $P_m = 4$ genera el ciclo completo de clases de alturas:

$$\begin{aligned}
k=0 &\implies 0 \pmod 9 = 0 \quad (0.00 \text{ ¢}) \\
k=1 &\implies 4 \pmod 9 = 4 \quad (533.33 \text{ ¢}) \\
k=2 &\implies 8 \pmod 9 = 8 \quad (1066.67 \text{ ¢}) \\
k=3 &\implies 12 \equiv 3 \pmod 9 = 3 \quad (400.00 \text{ ¢}) \\
k=4 &\implies 16 \equiv 7 \pmod 9 = 7 \quad (933.33 \text{ ¢}) \\
k=5 &\implies 20 \equiv 2 \pmod 9 = 2 \quad (266.67 \text{ ¢}) \\
k=6 &\implies 24 \equiv 6 \pmod 9 = 6 \quad (800.00 \text{ ¢}) \\
k=7 &\implies 28 \equiv 1 \pmod 9 = 1 \quad (133.33 \text{ ¢}) \\
k=8 &\implies 32 \equiv 5 \pmod 9 = 5 \quad (666.67 \text{ ¢})
\end{aligned}$$

Nótese que en $k=3$, el generador produce exactamente $A_9 = 3$, validando la interacción de resonancia interna $3 \cdot P_m \equiv A_N \pmod 9$.

#### Ordenamiento Escalar y Grados de Paso
Al seleccionar el hexacordo modal de mínima dispersión derivado de la cadena $\{0, 4, 8, 3, 7, 2\}$, ordenamos sus clases:

$$\mathcal{S}_9 = \{0, 2, 3, 4, 7, 8\}$$

Matriz de distancias interválicas (grados de paso):
$$\Delta \mathcal{S}_9 = [2, 1, 1, 3, 1, 1]$$

Los pasos son:
*   $\text{Paso microtonal simple (1)} = 133.33 \text{ cents}$ (tono neutro mínimo).
*   $\text{Paso compuesto (2)} = 266.67 \text{ cents}$ (tercera menor neutra / supersegunda).
*   $\text{Salto polar } A_N (3) = 400.00 \text{ cents}$ (tercera mayor).

La estructura interna de la escala manifiesta simetría alrededor del eje que cruza entre el grado 3 y 4.

---

### 2.3.2 Análisis Estructural para $N = 11$

En $N = 11$, la octava se fragmenta en magnitudes de $I_{\text{step}}(11) = \frac{1200}{11} = 109.09 \text{ cents}$.

#### Vector Operativo
$$\mathbf{C}_{11} = [3, -2, 4, -1], \quad P_m = 4, \quad A_N = 3$$

#### Desglose Interválico de la Cajita Central
*   $c_1 = 3 \implies 3 \times 109.09 = 327.27 \text{ cents}$ (Tercera neutra, posición intermedia equidistante entre menor y mayor).
*   $c_2 = -2 \implies -2 \times 109.09 = -218.18 \equiv 9 \pmod{11} \implies 981.82 \text{ cents}$ (Corrección por séptima menor subarmónica).
*   $c_3 = 4 \implies 4 \times 109.09 = 436.36 \text{ cents}$ (Tercera mayor neutra o cuarta disminuida aproximada a $11/8 \approx 551.32 \text{ cents}$ por inversión relativa).
*   $c_4 = -1 \implies -1 \times 109.09 = -109.09 \equiv 10 \pmod{11} \implies 1090.91 \text{ cents}$. Desplazador de microfase activa.

#### Proyección Cíclica
$\gcd(P_m, N) = \gcd(4, 11) = 1$. La iteración sobre $\mathbb{Z}_{11}$ produce la siguiente cadena generatriz:

$$\begin{aligned}
k=0 &\implies 0 \pmod{11} = 0 \quad (0.00 \text{ ¢}) \\
k=1 &\implies 4 \pmod{11} = 4 \quad (436.36 \text{ ¢}) \\
k=2 &\implies 8 \pmod{11} = 8 \quad (872.73 \text{ ¢}) \\
k=3 &\implies 12 \equiv 1 \pmod{11} = 1 \quad (109.09 \text{ ¢}) \\
k=4 &\implies 16 \equiv 5 \pmod{11} = 5 \quad (545.45 \text{ ¢}) \\
k=5 &\implies 20 \equiv 9 \pmod{11} = 9 \quad (981.82 \text{ ¢}) \\
k=6 &\implies 24 \equiv 2 \pmod{11} = 2 \quad (218.18 \text{ ¢}) \\
k=7 &\implies 28 \equiv 6 \pmod{11} = 6 \quad (654.55 \text{ ¢}) \\
k=8 &\implies 32 \equiv 10 \pmod{11} = 10 \quad (1090.91 \text{ ¢}) \\
k=9 &\implies 36 \equiv 3 \pmod{11} = 3 \quad (327.27 \text{ ¢}) \\
k=10 &\implies 40 \equiv 7 \pmod{11} = 7 \quad (763.64 \text{ ¢})
\end{aligned}$$

Nótese cómo $A_{11} = 3$ se obtiene mediante el acoplamiento tardío en $k=9$. Los valores de compensación de la Cajita Central ($c_2=-2, c_4=-1$) balancean los intervalos neutros singulares de este temperamento, donde la quinta justa estándar ($700 \text{ ¢}$) se bifurca entre el grado 6 ($654.55 \text{ cents}$) y el grado 7 ($763.64 \text{ cents}$).

#### Ordenamiento Escalar
Extrayendo el heptacordo primario derivado de los primeros 7 términos del ciclo $\{0, 4, 8, 1, 5, 9, 2\}$ y reordenando:

$$\mathcal{S}_{11} = \{0, 1, 2, 4, 5, 8, 9\}$$

Diferencial interválico consecutivo:
$$\Delta \mathcal{S}_{11} = [1, 1, 2, 1, 3, 1, 2]$$

Este ordenamiento introduce tensiones asimétricas que permiten una modulación dinámica de paso continuo hacia microtonos adyacentes de $109.09 \text{ cents}$.

---

## 2.4 Dinámica del Acorde Transformante $T_N$: Conducción de Voces y Modulaciones Microtonales

El **Acorde Transformante $T_N$** es un operador morfológico sonoro diseñado para habilitar el movimiento parsimonioso (*voice leading*) entre regiones tonales disjuntas dentro de geometrías microtonales.

### 2.4.1 Definición y Composición de $T_N$

$T_N$ se define algebraicamente como el policorde construido a partir del solapamiento del vector de consonancia de la Cajita Central y el generador principal:

$$T_N = \{0, A_N, P_m, (P_m - \beta) \pmod N\}$$

Sustituyendo los parámetros empíricos:

*   **Para $N = 9$:**
    $$T_9 = \{0, 3, 4, (4 - (-1)) \pmod 9\} = \{0, 3, 4, 5\}$$
    *Contenido interválico:* Un núcleo denso de segunda neutra bicelular envuelto por la tercera mayor $[0, 3]$ y la cuarta extendida $[0, 4]$.

*   **Para $N = 11$:**
    $$T_{11} = \{0, 3, 4, (4 - (-2)) \pmod{11}\} = \{0, 3, 4, 6\}$$
    *Contenido interválico:* Estructura de cuarta neutra suspendida con tritono subarmónico balanceado $[0, 3, 4, 6]$.

### 2.4.2 Conducción de Voces Parsimoniosa (Micro-PLR)

El modelo de conducción de voces para $T_N$ generaliza los movimientos de la teoría Neo-Riemanniana aplicándolos a $N$-ET mediante desplazamientos unitarios mínimos ($\pm 1$ paso del temperamento).

Consideremos un tricordo consonante representativo $K \subset \mathbb{Z}_N$ y su acoplamiento con $T_N$. La transición parsimoniosa $\mathcal{P}(X \to Y)$ entre dos acordes $X, Y$ se optimiza mediante la minimización de la métrica de Manhattan en el espacio de alturas temperadas:

$$d_1(X, Y) = \sum_{i=1}^{m} |x_i - y_i|$$

#### Demostración de Transición para $N = 9$
Partiendo del acorde base $X = \{0, 3, 7\}$ (Triada simétrica de $N=9$):

1.  **Inserción de $T_9$:** El acorde pivote intermedio asume la configuración $T_9 = \{0, 3, 4, 7\}$ (absorbiendo $P_m = 4$).
2.  **Voz conductora:**
    $$\begin{matrix}
    X:   & 0 & 3 & - & 7 \\
         & \downarrow 0 & \downarrow 0 & \text{ingreso} & \downarrow 0 \\
    T_9: & 0 & 3 & 4 & 7 \\
         & \downarrow +1 & \downarrow 0 & \downarrow 0 & \downarrow -1 \\
    Y:   & 1 & 3 & 4 & 6
    \end{matrix}$$
3.  **Cálculo de Desplazamiento:**
    $$d_1(T_9, Y) = |0 - 1| + |3 - 3| + |4 - 4| + |7 - 6| = 1 + 0 + 0 + 1 = 2 \text{ pasos}$$
    Un costo energético de apenas $266.67 \text{ cents}$ en total, reorientando el eje tonal desde el centro $0$ al centro modal alterno $4$.

```
Diagrama de Flujo Tonal (N = 9):
[Centro 0] ---> {0, 3, 7}
                   │
                   ▼ (Fusión)
               {0, 3, 4, 7}  <--- Operador Transformante T_9
                   │
                   ▼ (Micro-desplazamiento: d_1 = 2)
[Centro 4] <--- {1, 3, 4, 6}
```

#### Demostración de Transición para $N = 11$
En $N = 11$, $T_{11} = \{0, 3, 4, 6\}$ actúa como un atractor gravitatorio interválico hacia la región del polo opuesto de la octava.

1.  Sea el estado inicial $A = \{0, 4, 8\}$ (Triada aumentada expandida en $N=11$).
2.  Aplicación del operador transformante $T_{11}$ transmutado a la transposición $t_4(T_{11}) = \{4, 7, 8, 10\}$:
    $$\begin{matrix}
    A:            & 0 & 4 & 8 \\
    \text{Pivote:}& 10 & 4 & 8 & (\text{desplazamiento de } 0 \to 10 \equiv -1 \text{ paso}) \\
    t_4(T_{11}):  & 10 & 4 & 8 & 7 \quad (\text{resolución interna directa})
    \end{matrix}$$
3.  Desde $t_4(T_{11})$, la resolución hacia la región modulada $B = \{2, 5, 9\}$ se alcanza mediante:
    $$\begin{aligned}
    10 &\to 9 \quad (-1) \\
    8  &\to 9 \quad (+1) \\
    7  &\to 5 \quad (-2) \\
    4  &\to 2 \quad (-2)
    \end{aligned}$$

Este mecanismo viabiliza una modulación fluida sin saltos disjuntos, navegando el campo no temperado bajo una estricta conservación del esfuerzo interválico transversal.

---

## 2.5 Resumen Matemático del Capítulo

Como síntesis operativa del comportamiento de la **Cajita Central** en los casos analizados:

$$\begin{aligned}
\mathbf{C}_9 &= [3, -1, 4, 0] \xrightarrow{\quad\mathcal{F}\quad} T_9 = \{0, 3, 4, 5\} \subset \mathbb{Z}_9 \\
\mathbf{C}_{11} &= [3, -2, 4, -1] \xrightarrow{\quad\mathcal{F}\quad} T_{11} = \{0, 3, 4, 6\} \subset \mathbb{Z}_{11}
\end{aligned}$$

Ambos sistemas demuestran que, a pesar de carecer de quintas o terceras puras tradicionales, la articulación entre $P_m = 4$ y $A_N = 3$ genera matrices escalares y operadores de transformación funcional capaces de preservar la coherencia estructural y la fluidez contrapuntística en la composición microtonal avanzada.