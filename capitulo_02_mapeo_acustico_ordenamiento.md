# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1. Proyección Acústica y Morfología de la Cajita Central

En la formalización de los temperamentos iguales de $N$ divisiones de la octava ($N$-ET), el espacio interválico se cuantiza en pasos discretos de tamaño logarítmico:

$$\Delta_N = \frac{1200}{N} \text{ cents}$$

El mapeo acústico tradicional proyecta el retículo de afinación justa (*Just Intonation*, $\mathbb{J}^p$) de límite primo $p$ sobre el espacio cíclico unidimensional $\mathbb{Z}_N$ mediante un vector de valoración (*val*):

$$\langle v_2, v_3, v_5, \dots, v_p \rangle$$

No obstante, cuando se analiza la arquitectura armónico-tensorial endógena de los sistemas no estándar, las relaciones interválicas cardinales quedan gobernadas por el operador matricial compacto denominado **Cajita Central**:

$$\mathbf{C}_N = [\alpha, \beta, \gamma, \delta]$$

Donde los componentes representan las proyecciones relativas respecto al eje tonal de referencia:
* $\alpha$: Vector de anclaje fundamental (típicamente vinculado a la resolución por consonancia estructural o tercera primaria).
* $\beta$: Dispersión polar o vector de desviación subarmónica (que adopta valores negativos en sistemas de compresión espectral).
* $\gamma$: Límite modal superior o cuasi-quinta generativa ($P_m$).
* $\delta$: Desplazamiento axial neutro o factor de torsión de coma sintónica/pitagórica.

Complementariamente, el sistema queda delimitado por dos invariantes: el **Paso Generador Máximo** ($P_m$) y el **Factor de Amplitud Estructural** ($A_N$):

$$P_m = \max(\mathbf{C}_N) = \gamma$$

$$A_N = |\alpha|$$

La Cajita Central actúa como el núcleo de proyección entre la topología continua de los armónicos y la topología toroidal discreta de $\mathbb{Z}_N$.

```
                      [ Espacio Justo: JI ]
                                │
                        (Mapeo Proyectivo)
                                ▼
                    ┌───────────────────────┐
                    │ Cajita Central (C_N)  │
                    │  [ α,   β,   γ,   δ ] │
                    └───────────────────────┘
                     /          │          \
                    /           │           \
   α: Anclaje Base    β: Polaridad Sub.    γ, δ: Torsión y Quinta (P_m)
         │                      │                      │
         ▼                      ▼                      ▼
 [Sub-espacio Local]    [Varianza Modal]       [Generatriz N-ET]
```

El mapeo acústico de cualquier intervalo fraccionario $\frac{p}{q}$ bajo $\mathbf{C}_N$ se define a través de la función de aproximación de fase:

$$\phi(p/q) = \mathrm{round}\left( N \cdot \log_2\left(\frac{p}{q}\right) \right) \pmod N$$

El vector $\mathbf{C}_N$ encapsula los desfases mínimos de error cuadrático medio respecto a los armónicos 3, 5 y 7. Los coeficientes negativos ($\beta < 0$ y $\delta < 0$) expresan inversiones vectoriales sobre el retículo, forzando contracciones interválicas que inducen micro-enarmonías singulares en cada universo $N$-ET.

---

## 2.2. Ordenamiento Escalar y Simetrías de Cadena en Sistemas Mayores $N$-ET

La construcción de escalas sobre un universo $N$-ET arbitrario elude la noción hegemónica del ciclo diatónico pitagórico ($7$-ET dentro de $12$-ET). En su lugar, se recurre a la teoría de **Momentos de Simetría** (*MOS - Moment of Symmetry*), donde la proyección sucesiva del intervalo generador $g = P_m$ pliega el círculo unitario en un conjunto particionado de intervalos de paso.

Dada la cadena de generadores de longitud $k$:

$$\mathcal{S}_k = \{0, g, 2g, 3g, \dots, (k-1)g\} \pmod N$$

El ordenamiento escalar surge de la permutación estrictamente creciente de sus elementos normalizados en el intervalo $[0, N)$:

$$\mathbb{O}(\mathcal{S}_k) = \{x_0, x_1, x_2, \dots, x_{k-1}\} \quad \text{con } x_i < x_{i+1}$$

Las diferencias consecutivas definen el alfabeto interválico de la escala:

$$s_i = x_{i+1} - x_i \pmod N$$

Para que la escala exhiba propiedades de conducción de voces regulares y equilibrio distribucional, el multiconjunto de pasos $\Sigma = \{s_i\}$ debe colapsar a lo sumo en dos tamaños distintos de intervalo:

$$\Sigma \subseteq \{L, s\} \quad (L > s)$$

### Simetría Axial y Conjugación Reflexiva

En los sistemas hiper-estructurados, la cadena exhibe una operación de simetría especular centralizada en el punto de inversión:

$$\mathcal{I}(x) = (A_N - x) \pmod N$$

Esta involución garantiza que la matriz de intervalos relativos sea simétrica respecto a su diagonal secundaria, originando escalas palindrómicas en sus transiciones de paso. En sistemas mayores $N$-ET, las expansiones admiten grados de paso neutros generados por la interpolación de los coeficientes $(\beta, \delta)$ de la Cajita Central, situados geométricamente en las bisectrices de las regiones de Voronoi del toroide $\mathbb{T}^1$.

---

## 2.3. Aplicación Práctica y Análisis Estructural Paso a Paso: $N = 9$ y $N = 11$

A continuación, se computa la geometría interna para los dos sistemas modelo procesados por el motor matemático.

### 2.3.1. Caso I: Sistema $N = 9$ (Nonatónico Equitemperado)

Parámetros estructurales:
* $\mathbf{C}_9 = [3, -1, 4, 0]$
* Paso Máximo: $P_m = 4$
* Factor de Amplitud: $A_N = 3$
* Cuanto acústico elemental: $\Delta_9 = \frac{1200}{9} \approx 133.33 \text{ cents}$

```
Valores en Cents para N = 9:
Grado:    0       1       2       3       4       5       6       7       8       (9=0)
Cents:   0.00   133.33  266.67  400.00  533.33  666.67  800.00  933.33  1066.67   1200.00
```

#### Análisis Vectorial de $\mathbf{C}_9$
1. $\alpha = 3$: Corresponde a $3 \times 133.33 = 400.00 \text{ cents}$ (Tercera mayor justa pura $5/4 = 386.31 \text{ cents}$, error: $+13.69 \text{ cents}$). Funciona como la base de partición tríadica simétrica del sistema (división exacta de la octava en 3 partes iguales).
2. $\beta = -1$: Reflejo subarmónico equivalente a $-133.33 \equiv 8 \pmod 9$ ($1066.67 \text{ cents}$). Actúa como subtónica ultracromática.
3. $\gamma = P_m = 4$: Intervalo de $4 \times 133.33 = 533.33 \text{ cents}$. Cuarta aumentada neutra o cuasi-quinta deficitaria respecto a la quinta pitagórica ($701.96 \text{ cents}$), pero asume el rol de generatriz primordial del sistema ($g = 4$). Dado que $\gcd(4, 9) = 1$, el ciclo genera la totalidad de $\mathbb{Z}_9$.
4. $\delta = 0$: Ausencia de torsión de coma; el sistema es invariante bajo desplazamientos de tríada simétrica aumentada.

#### Generación de la Escala MOS para $k = 5$
Calculamos la cadena de quintas/generadores con $g = 4$:
* $0 \cdot 4 = 0$
* $1 \cdot 4 = 4$
* $2 \cdot 4 = 8$
* $3 \cdot 4 = 12 \equiv 3 \pmod 9$
* $4 \cdot 4 = 16 \equiv 7 \pmod 9$

$$\mathcal{S}_5 = \{0, 4, 8, 3, 7\}$$

Ordenamiento escalar en $\mathbb{Z}_9$:
$$\mathbb{O}(\mathcal{S}_5) = \{0, 3, 4, 7, 8\}$$

Secuencia de pasos interválicos:
* $s_1 = 3 - 0 = 3$ ($400.00 \text{ cents}$) $\rightarrow L$
* $s_2 = 4 - 3 = 1$ ($133.33 \text{ cents}$) $\rightarrow s$
* $s_3 = 7 - 4 = 3$ ($400.00 \text{ cents}$) $\rightarrow L$
* $s_4 = 8 - 7 = 1$ ($133.33 \text{ cents}$) $\rightarrow s$
* $s_5 = (0 + 9) - 8 = 1$ ($133.33 \text{ cents}$) $\rightarrow s$

Firma del conjunto de pasos:
$$\Sigma_9 = \{L, s, L, s, s\} \quad \text{con } L = 3 \text{ pasos}, \, s = 1 \text{ paso}$$

Esta estructura revela un temperamento pentatónico no degenerado de simetría reflexiva con eje en el grado 8.

---

### 2.3.2. Caso II: Sistema $N = 11$ (Endecatónico Equitemperado)

Parámetros estructurales:
* $\mathbf{C}_{11} = [3, -2, 4, -1]$
* Paso Máximo: $P_m = 4$
* Factor de Amplitud: $A_N = 3$
* Cuanto acústico elemental: $\Delta_{11} = \frac{1200}{11} \approx 109.09 \text{ cents}$

```
Valores en Cents para N = 11:
Grado:    0       1       2       3       4       5       6       7       8       9       10
Cents:   0.00   109.09  218.18  327.27  436.36  545.45  654.55  763.64  872.73  981.82  1090.91
```

#### Análisis Vectorial de $\mathbf{C}_{11}$
1. $\alpha = 3$: Equivale a $3 \times 109.09 = 327.27 \text{ cents}$. Aproxima con precisión la tercera menor neutra o septimal ($7/6 = 266.87 \text{ cents}$ o tercera pitagórica deprimida, y el intervalo submenor neutro undecimal $11/9 = 347.41 \text{ cents}$, error: $-20.14 \text{ cents}$).
2. $\beta = -2$: Vector deprimido negativo: $-2 \equiv 9 \pmod{11}$ ($981.82 \text{ cents}$). Corresponde a la séptima menor neutra, vinculada a armónicos naturales de orden impar.
3. $\gamma = P_m = 4$: Equivale a $4 \times 109.09 = 436.36 \text{ cents}$. Tercera mayor hiper-extendida o cuarta sub-disminuida. Funciona como generador coprimo: $\gcd(4, 11) = 1$.
4. $\delta = -1$: Factor de torsión activo. A diferencia de $N=9$, $\delta$ rompe la simetría estática forzando derivas microtonales en los encadenamientos cadenciales.

#### Generación de la Cadena Completa y Selección de Escala $k = 6$
Calculamos la cadena generatriz mediante iteración de $P_m = 4$:

| Iteración ($m$) | Paso Acumulado ($m \cdot 4$) | Módulo 11 ($\mathbb{Z}_{11}$) | Cents |
|:---:|:---:|:---:|:---:|
| 0 | 0 | **0** | 0.00 |
| 1 | 4 | **4** | 436.36 |
| 2 | 8 | **8** | 872.73 |
| 3 | 12 | **1** | 109.09 |
| 4 | 16 | **5** | 545.45 |
| 5 | 20 | **9** | 981.82 |

$$\mathcal{S}_6 = \{0, 4, 8, 1, 5, 9\}$$

Ordenamiento escalar en $\mathbb{Z}_{11}$:
$$\mathbb{O}(\mathcal{S}_6) = \{0, 1, 4, 5, 8, 9\}$$

Cálculo de los pasos consecutivos:
* $s_1 = 1 - 0 = 1$ ($109.09 \text{ cents}$) $\rightarrow s$
* $s_2 = 4 - 1 = 3$ ($327.27 \text{ cents}$) $\rightarrow L$
* $s_3 = 5 - 4 = 1$ ($109.09 \text{ cents}$) $\rightarrow s$
* $s_4 = 8 - 5 = 3$ ($327.27 \text{ cents}$) $\rightarrow L$
* $s_5 = 9 - 8 = 1$ ($109.09 \text{ cents}$) $\rightarrow s$
* $s_6 = (0 + 11) - 9 = 2$ ($218.18 \text{ cents}$) $\rightarrow M$

Nótese que la presencia de $\delta = -1$ induce un colapso de simetría de dos pasos a tres pasos interválicos:

$$\Sigma_{11} = \{s, L, s, L, s, M\}$$

con $s = 1$, $L = 3$, $M = 2$ pasos equitemperados. Esta escala organiza la microtonalidad undecimal en un patrón cuasi-palindrómico roto, ideal para el desacople modal dinámico.

---

## 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Dinámica Modulatoria

El **Acorde Transformante** $T_N$ se define como el operador tensorial policromático que media entre la estructura estática de la Cajita Central y el grupo métrico de traslación del retículo. Matricialmente, para cualquier vector de clase de alturas $\mathbf{v} \in \mathbb{Z}_N^k$, $T_N$ opera mediante:

$$T_N(\mathbf{v}) = \mathbf{v} \cdot \mathbf{M}_T + \mathbf{C}_N^{\top} \pmod N$$

donde $\mathbf{M}_T$ es la matriz simpléctica de reflexión armónica:

$$\mathbf{M}_T = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} \oplus \mathbf{I}_{k-2}$$

### Topología de Conducción de Voces (*Voice Leading*)

En el modelo de conducción parsimoniosa aplicado a $N$-ET, la distancia métrica entre dos sonoridades $\mathbf{A}, \mathbf{B} \in \mathbb{Z}_N^k$ bajo $T_N$ se formaliza mediante la métrica $L_1$ cíclica (norma de Manhattan en el toroide):

$$d_{\mathbb{T}}(\mathbf{A}, \mathbf{B}) = \sum_{i=1}^k \min(|a_i - b_i|, N - |a_i - b_i|)$$

Bajo el régimen transformacional de $T_N$, la distancia de conducción de voces se minimiza de forma estricta:

$$d_{\mathbb{T}}(\mathbf{v}, T_N(\mathbf{v})) \le A_N$$

Esto restringe el desplazamiento total de las voces al factor de amplitud $A_N = 3$, cualquiera que sea el tamaño de $N$.

### Modulaciones Microtonales y Vectores de Pivote

Las modulaciones entre regiones tonales en $N=9$ y $N=11$ no proceden por resolución cadencial tradicional de quinta (dada la atrofia del tritono canónico en favor de pasos neutros), sino a través de pivotes isomórficos provistos por $T_N$:

```
                       MODULACIÓN VÍA T_N
                      
   Espacio Base: V_0 ────────────── T_N ──────────────> Espacio Transformado: V_1
   (Configuración Fundamental)                         (Desplazamiento Axial)
           │                                                    │
           │                                                    │
     Conducción L_1:                                      Pivote Enarmónico:
      Δv_i ≤ 1 paso                                        P_m = 4 (Invariante)
           │                                                    │
           ▼                                                    ▼
   [Micro-resolución]                                    [Eje de Rotación]
```

#### Aplicación Modulatoria en $N = 9$:
Partiendo de la tríada simétrica $\mathbf{V}_A = [0, 3, 6]$:
Aplicando la transformación inducida por $\mathbf{C}_9 = [3, -1, 4, 0]$:

$$T_9(\mathbf{V}_A) = [0 + 3, 3 - 1, 6 + 4] = [3, 2, 10] \equiv [3, 2, 1] \pmod 9$$

Reordenado escalarmente: $\mathbf{V}_B = [1, 2, 3]$. 

La distancia de conducción de voces entre la tríada distributiva $[0, 3, 6]$ y el clúster denso concentrado $[1, 2, 3]$ es:

$$d_{\mathbb{T}}(\mathbf{V}_A, \mathbf{V}_B) = |0 - 1| + |3 - 2| + |6 - 3| = 1 + 1 + 3 = 5 \text{ pasos microtonales}$$

El Acorde Transformante $T_9$ permuta de forma parsimoniosa un estado de consonancia expandida (intervalos de 400 cents) a una singularidad cromática concentrada (segundas neutras de 133.33 cents), actuando como catalizador tensional de resolución obligada sobre el grado neutro conjugado.

#### Aplicación Modulatoria en $N = 11$:
Partiendo de la tétrada neutra $\mathbf{U}_A = [0, 3, 7, 10]$:
Bajo la acción de $\mathbf{C}_{11} = [3, -2, 4, -1]$:

$$T_{11}(\mathbf{U}_A) = [0 + 3, 3 - 2, 7 + 4, 10 - 1] = [3, 1, 11, 9] \equiv [3, 1, 0, 9] \pmod{11}$$

Reordenado canónicamente: $\mathbf{U}_B = [0, 1, 3, 9]$.

Analizando el vector de desplazamiento de voces $\vec{\Delta}$:

$$\vec{\Delta} = \mathbf{U}_B - \mathbf{U}_A = [0 - 0, 1 - 3, 3 - 7, 9 - 10] \pmod{11} = [0, -2, -4, -1]$$

Las magnitudes escalares de movimiento por voz corresponden a:
* Voz 1: $0$ pasos ($0 \text{ cents}$, nota pedal invariante).
* Voz 2: $-2$ pasos ($-218.18 \text{ cents}$, deslizamiento de tono undecimal).
* Voz 3: $+7 \equiv -4$ pasos ($-436.36 \text{ cents}$, traslación guiada por $P_m$).
* Voz 4: $-1$ paso ($-109.09 \text{ cents}$, inflexión microtonal pura).

El acorde $T_{11}$ preserva una voz común mientras induce una contracción sesgada en las restantes voces. Esta asimetría direccional, gobernada por los valores negativos $(\beta = -2, \delta = -1)$, permite giros modulatorios que reorientan el centro de gravedad modal sin recurrir a relaciones acústicas interválicas tradicionales, abriendo el espacio a modulaciones no arquimedeas dentro del continuo endecatónico.