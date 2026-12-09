# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Mapeo Acústico e Intervalos Microtonales desde la Cajita Central

En la teoría de temperamentos iguales generalizados ($N$-ET), la **Cajita Central** $\mathbf{C}_N$ se define como una matriz o tupla vectorial generatriz en el espacio de clases de altura $\mathbb{Z}_N$:

$$\mathbf{C}_N = [c_1,\, c_2,\, c_3,\, c_4]$$

cuyos componentes parametrizan los vectores de proyección de consonancia y disonancia estructural respecto a un centro tímbrico o armónico. Esta configuración geométrica condensa las relaciones de primera aproximación hacia la serie armónica (específicamente respecto a los armónicos 3, 5 y 7), calibrada según el valor de corte del sistema.

Para proyectar acústicamente cualquier clase residual $k \in \mathbb{Z}_N$ al dominio continuo de la frecuencia, se utiliza la función isomórfica de afinación $\Phi_N$:

$$\Phi_N(k) = 1200 \cdot \frac{k}{N} \quad (\text{cents})$$

$$\psi_N(k) = f_0 \cdot 2^{k / N} \quad (\text{Hz})$$

donde $f_0$ denota la frecuencia fundamental de anclaje.

```
       Eje Modal Superior (c3)
                 ▲
                 │
   (c2) ◄────────┼────────► (c1)  Eje Interválico Principal
                 │
                 ▼
       Eje Modal Inferior (c4)
```

La Cajita Central actúa como el núcleo funcional del sistema; su cuadrante horizontal $[c_1, c_2]$ establece las proyecciones de las casi-quintas y casi-terceras, mientras que el vector vertical $[c_3, c_4]$ introduce las tensiones microtonales constitutivas (sub-cuartas, sobre-segundas o tonos neutros). La deformación que sufre este retículo elemental es directamente proporcional a la compresión o distorsión periódica implícita en la cardinalidad $N$.

---

## 2.2 Ordenamiento Escalar, Grados de Paso y Simetría Tonal en Sistemas $N$-ET

A partir de un intervalo generador modal $P_m$ y del parámetro de anchura/alteración $A_N$, el espacio latente se despliega linealmente mediante una cadena de clases generadas:

$$\mathcal{K}_{(m)} = \{m \cdot P_m \pmod N \mid m \in \{0, 1, \dots, N-1\}\}$$

Dado que el sistema requiere biyectividad para la clausura cíclica, la condición de coherencia estructural impone que:

$$\gcd(P_m, N) = 1$$

El despliegue de $\mathcal{K}_{(m)}$ conforma la cadena tonal cíclica. Al proyectar este conjunto sobre el intervalo de octava $[0, N)$ y aplicar un operador de ordenamiento monótono estricto:

$$\operatorname{Sort}(\mathcal{K}_{(m)}) = \langle s_0, s_1, s_2, \dots, s_{N-1} \rangle \quad \text{donde } s_0 < s_1 < \dots < s_{N-1}$$

emergen los **grados de paso** $\Delta s_j = s_{j+1} - s_j$. 

En un sistema plenamente coherente, la simetría de la cadena tonal se conserva mediante la reciprocidad de complementos respecto a la mitad de la octava ($N/2$). Si la cardinalidad $N$ es par, existe un eje de reflexión directo; si $N$ es impar, el eje es oblicuo, generando una bipartición casi-simétrica que propicia la formación de escalas bien formadas (*Moment of Symmetry* o MOS) cuando se truncan subconjuntos propios de la cadena.

---

## 2.3 Análisis Estructural Exhaustivo: Casos $N = 9$ y $N = 11$

```
                   COMPARATIVA ESTRUCTURAL
                   
        N = 9 ET                          N = 11 ET
   (Paso: ~133.33 cents)             (Paso: ~109.09 cents)
   
        [3, -1, 4, 0]                     [3, -2, 4, -1]
     ┌───┬───┬───┬───┐                 ┌───┬───┬───┬───┐
     │ 3 │ 8 │ 4 │ 0 │                 │ 3 │ 9 │ 4 │10 │
     └───┴───┴───┴───┘                 └───┴───┴───┴───┘
   Pm = 4      AN = 3                Pm = 4      AN = 3
   gcd(4,9) = 1                      gcd(4,11) = 1
```

### 2.3.1 Sistema 9-ET

#### Parámetros Fundamentales
* **Tamaño del paso elemental:** $\Delta_9 = \frac{1200}{9} \approx 133.33\text{ cents}$.
* **Cajita Central:** $\mathbf{C}_9 = [3,\, -1,\, 4,\, 0] \equiv [3,\, 8,\, 4,\, 0] \pmod 9$.
* **Generador modal principal:** $P_m = 4$.
* **Factor estructural:** $A_N = 3$.

#### Análisis Acústico de la Cajita Central $\mathbf{C}_9$
* $c_1 = 3 \implies 3 \times 133.33 = 400.00\text{ cents}$ (Tercera mayor pura pitagórica/justa exacta: aproximación $5/4$).
* $c_2 = -1 \equiv 8 \implies 8 \times 133.33 = 1066.67\text{ cents}$ (Séptima menor armónica baja: aproximación $9/5$ o $7/4$ extendida).
* $c_3 = 4 \implies 4 \times 133.33 = 533.33\text{ cents}$ (Cuarta aumentada o cuarta hiper-aguda; en 9-ET no existe la cuarta justa estándar de $500\text{ cents}$, lo que obliga a polarizar el reposo armónico).
* $c_4 = 0 \implies 0.00\text{ cents}$ (Centro modal/unísono).

#### Despliegue de la Cadena Tonal y Ordenamiento
Al verificar $\gcd(4, 9) = 1$, la órbita generada por $P_m = 4$ recorre la totalidad de $\mathbb{Z}_9$:

$$\mathcal{O}_9(m) = (m \cdot 4) \pmod 9$$

| $m$ | $m \cdot 4$ | Reducción $\pmod 9$ | Cents acumulados |
|:---:|:---:|:---:|:---:|
| 0 | 0 | **0** | $0.00$ |
| 1 | 4 | **4** | $533.33$ |
| 2 | 8 | **8** | $1066.67$ |
| 3 | 12 | **3** | $400.00$ |
| 4 | 16 | **7** | $933.33$ |
| 5 | 20 | **2** | $266.67$ |
| 6 | 24 | **6** | $800.00$ |
| 7 | 28 | **1** | $133.33$ |
| 8 | 32 | **5** | $666.67$ |

El ordenamiento escalar $\operatorname{Sort}(\mathcal{K}_{(4)})$ restituye el conjunto $\mathbb{Z}_9$ completo:

$$\langle 0,\, 1,\, 2,\, 3,\, 4,\, 5,\, 6,\, 7,\, 8 \rangle$$

La escala divide el espectro en 3 macro-regiones de paso equivalentes gobernadas por $A_N = 3$: el tricordio simétrico $\{0, 3, 6\}$, que genera una división proporcional de trítonos aumentados perfectos a $400\text{ cents}$ ($400 + 400 + 400 = 1200$). El sistema 9-ET está fundamentado sobre una matriz simétrica afín a la división de la tercera mayor, sirviendo como una estructura de "segundas neutras expandidas" de $133.33\text{ cents}$ y "terceras neutrales menores" de $266.67\text{ cents}$.

---

### 2.3.2 Sistema 11-ET

#### Parámetros Fundamentales
* **Tamaño del paso elemental:** $\Delta_{11} = \frac{1200}{11} \approx 109.09\text{ cents}$.
* **Cajita Central:** $\mathbf{C}_{11} = [3,\, -2,\, 4,\, -1] \equiv [3,\, 9,\, 4,\, 10] \pmod{11}$.
* **Generador modal principal:** $P_m = 4$.
* **Factor estructural:** $A_N = 3$.

#### Análisis Acústico de la Cajita Central $\mathbf{C}_{11}$
* $c_1 = 3 \implies 3 \times 109.09 = 327.27\text{ cents}$ (Tercera sub-menor o tercera neutra; intervalo situado casi equidistante entre una tercera menor justa y una menor pitagórica).
* $c_2 = -2 \equiv 9 \implies 9 \times 109.09 = 981.82\text{ cents}$ (Sexta mayor neutra / séptima disminuida extendida).
* $c_3 = 4 \implies 4 \times 109.09 = 436.36\text{ cents}$ (Tercera super-mayor / cuarta sub-disminuida; aproxima el intervalo noarmónico $11/9$ o $14/11$).
* $c_4 = -1 \equiv 10 \implies 10 \times 109.09 = 1090.91\text{ cents}$ (Séptima mayor neutra).

#### Despliegue de la Cadena Tonal y Ordenamiento
Dado que 11 es un número primo, $\gcd(P_m, 11) = 1$ para cualquier $P_m \in \{1, \dots, 10\}$. Para $P_m = 4$:

$$\mathcal{O}_{11}(m) = (m \cdot 4) \pmod{11}$$

| $m$ | $m \cdot 4$ | Reducción $\pmod{11}$ | Cents acumulados |
|:---:|:---:|:---:|:---:|
| 0 | 0 | **0** | $0.00$ |
| 1 | 4 | **4** | $436.36$ |
| 2 | 8 | **8** | $872.73$ |
| 3 | 12 | **1** | $109.09$ |
| 4 | 16 | **5** | $545.45$ |
| 5 | 20 | **9** | $981.82$ |
| 6 | 24 | **2** | $218.18$ |
| 7 | 28 | **6** | $654.55$ |
| 8 | 32 | **10** | $1090.91$ |
| 9 | 36 | **3** | $327.27$ |
| 10 | 40 | **7** | $763.64$ |

El ordenamiento escalar $\operatorname{Sort}(\mathcal{K}_{(4)})$ genera el continuo cromático de 11 peldaños:

$$\langle 0,\, 1,\, 2,\, 3,\, 4,\, 5,\, 6,\, 7,\, 8,\, 9,\, 10 \rangle$$

La estructura de 11-ET carece absolutamente de consonancias diatónicas estándar; su "quinta" más cercana sería la clase 6 ($654.55\text{ cents}$, defectiva por $-47.4\text{ cents}$) o la clase 7 ($763.64\text{ cents}$, excesiva por $+61.6\text{ cents}$). Por ende, la cohesión tonal se apoya en la resonancia endógena de los armónicos $11$ y sus sub-intervalos: el generador $P_m = 4$ ($436.36\text{ cents}$) opera de facto como un análogo distorsionado de la quinta modal.

---

## 2.4 El Acorde Transformante $T_N$: Conducción de Voces y Dinámica Modulatoria

### 2.4.1 Definición y Formalización de $T_N$

El **Acorde Transformante** $T_N$ se formaliza como un operador endomórfico sobre el conjunto potencia de $\mathbb{Z}_N$. No es simplemente una sonoridad estática, sino una clase de equivalencia interválica diseñada a partir de los elementos no nulos de la Cajita Central combinados con el factor de anchura $A_N$:

$$T_N \equiv \{0,\, c_1,\, c_3,\, c_1 + A_N\} \pmod N$$

Esta estructura concentra vectores interválicos que enlazan regiones disjuntas del retículo microtonal, actuando como un conector de fase (*phase-shifter*) para la conducción armónica.

```
                  RETÍCULO DE CONDUCCIÓN DE VOCES
                  
      Voz I   :   x₀ ──────── (desplazamiento mínimo) ───────► y₀
      Voz II  :   x₁ ────────────────────────────────────────► y₁
      Voz III :   x₂ ──────────── (pivote T_N) ──────────────► y₂
      
                Distancia métrica total:  d_L1(X, Y) < 2
```

### 2.4.2 Construcción y Función de $T_N$ en $N = 9$

Aplicando los valores $\mathbf{C}_9 = [3, -1, 4, 0]$ y $A_9 = 3$:

$$T_9 = \{0,\, 3,\, 4,\, 3 + 3\} = \{0,\, 3,\, 4,\, 6\} \pmod 9$$

Analizando su contenido interválico interno en $\mathbb{Z}_9$:
* Intervalo $0 \to 3$: Clase 3 ($400\text{ cents}$, tercera mayor exacta).
* Intervalo $3 \to 4$: Clase 1 ($133.33\text{ cents}$, segunda de paso mínima).
* Intervalo $4 \to 6$: Clase 2 ($266.67\text{ cents}$, tercera neutra).
* Intervalo $6 \to 0$: Clase 3 ($400\text{ cents}$, clausura armónica).

#### Conducción de Voces Parsimoniosa y Modulación en 9-ET
La presencia de la díada $\{3, 4\}$ confiere a $T_9$ una tensión motriz crítica: un choque de semitono expandido de $133.33\text{ cents}$. 

Para modular de un centro de reposo $\mathcal{H}_A = \{0, 3, 6\}$ (la tríada aumentada simétrica pura) a un centro transposicional $\mathcal{H}_B$, $T_9$ opera como pivote mediante la contracción/expansión de mínima distancia en norma $L_1$:

$$\mathcal{H}_A = \{0,\, 3,\, 6\} \xrightarrow{\text{expansión}} T_9 = \{0,\, 3,\, 4,\, 6\} \xrightarrow{\text{resolución}} \mathcal{H}_{A'} = \{1,\, 4,\, 7\}$$

Matriz de conducción de voces:

$$\begin{pmatrix} 0 \\ 3 \\ 6 \end{pmatrix} \xrightarrow{\text{inyección}} \begin{pmatrix} 0 \\ 3 \\ 4 \\ 6 \end{pmatrix} \xrightarrow{\text{resolución}} \begin{pmatrix} 1 \\ 4 \\ 7 \end{pmatrix}$$

En este movimiento, la voz en $0$ asciende a $1$ ($\Delta = +1$), la voz en $3$ asciende a $4$ ($\Delta = +1$), y la voz en $6$ asciende a $7$ ($\Delta = +1$). La inclusión transitoria del elemento transformante $4$ en $T_9$ actúa como una guía anticipatoria del centro emergente, facilitando un cambio de eje modal con una distancia acumulada de $3$ pasos elementales ($400\text{ cents}$ en total distribuido en 3 voces, equivalente al costo métrico de un solo grado del sistema).

---

### 2.4.3 Construcción y Función de $T_N$ en $N = 11$

Aplicando los valores $\mathbf{C}_{11} = [3, -2, 4, -1]$ y $A_{11} = 3$:

$$T_{11} = \{0,\, 3,\, 4,\, 3 + 3\} = \{0,\, 3,\, 4,\, 6\} \pmod{11}$$

Aunque las clases numéricas resultantes en la expresión elemental coinciden superficialmente con las de 9-ET, su interpretación física y dimensional en $\mathbb{Z}_{11}$ es radicalmente distinta:
* Intervalo $0 \to 3$: Clase 3 ($327.27\text{ cents}$, tercera sub-menor).
* Intervalo $3 \to 4$: Clase 1 ($109.09\text{ cents}$, grado de paso mínimo cromático).
* Intervalo $4 \to 6$: Clase 2 ($218.18\text{ cents}$, tono entero extendido).
* Intervalo $6 \to 0$: Clase 5 ($545.45\text{ cents}$, tritono hiper-agudo / cuarta aumentada profunda).

#### Modulaciones Microtonales Asimétricas en 11-ET
Debido a la ausencia de divisores propios en $\mathbb{Z}_{11}$, las órbitas no pueden resolverse en ciclos aumentados simétricos como en 9-ET. El acorde transformante $T_{11}$ actúa como una singularidad direccional.

Consideremos la modulación desde un complejo resonante basado en armónicos impares $\{0, 4, 7\}$ (acorde cuasi-diatónico) hacia una región remota centrada en la clase $2$:

```
Voz 1: 0 ──────────────► 0 (pivote) ──────────────► 2   (Δ = +2)
Voz 2: 4 ──────────────► 3 (contracción) ────────► 2   (Δ = -1)
Voz 3: 7 ──────────────► 6 (descenso) ───────────► 6   (estática)
(Ext): Ø ──────────────► 4 (aparición TN) ────────► 5   (Δ = +1)
```

$$\begin{pmatrix} 0 \\ 4 \\ 7 \end{pmatrix} \implies T_{11} = \begin{pmatrix} 0 \\ 3 \\ 4 \\ 6 \end{pmatrix} \implies \mathcal{M}_{Target} = \begin{pmatrix} 2 \\ 5 \\ 6 \end{pmatrix}$$

El vector de desplazamiento para esta transición es:

$$\vec{\delta} = \mathcal{M}_{Target} - \mathcal{M}_{Source} = \begin{pmatrix} 2 - 0 \\ 5 - 4 \\ 6 - 7 \end{pmatrix} = \begin{pmatrix} +2 \\ +1 \\ -1 \end{pmatrix}$$

La norma de deformación métrica viene dada por:

$$\|\vec{\delta}\|_1 = |2| + |1| + |-1| = 4 \text{ grados de paso} = 436.36\text{ cents}$$

El acorde $T_{11}$ canaliza esta energía dispersiva absorbiendo la discrepancia a través del semitono central $\{3, 4\}$. Al deslizarse la clase 4 a 3 y la clase 7 a 6, se proyecta una tensión direccional que fuerza el colapso del sistema hacia el nuevo centro tonal $\{2, 5, 6\}$. 

De esta manera, el Acorde Transformante $T_N$ opera como una lente de refracción escalar: en sistemas regulares o compuestos (como $N=9$), restablece simetrías periódicas; en sistemas atómicos o primos (como $N=11$), rompe la entropía interválica para vehicular vectores modulatorios continuos a través del continuo microtonal.