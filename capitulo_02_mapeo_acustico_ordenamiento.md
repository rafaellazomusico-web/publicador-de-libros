# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

### 2.1. Formalización del Mapeo Acústico a través de la Cajita Central

En la teoría de temperamentos iguales no estándar ($N$-ET), la proyección del continuo psicoacústico sobre un retículo periódico discreto de orden $N$ exige una función de cuantización no lineal que optimice la consonancia respecto a un límite armónico primo dado (típicamente los límites $3$, $5$ u $11$). La herramienta operacional primaria para capturar este comportamiento a nivel local y proyectivo es la **Cajita Central** ($\mathbf{C}_N$), un vector o submatriz de transformación interválica:

$$\mathbf{C}_N = [\alpha, \, \beta, \, \gamma, \, \delta] \in \mathbb{Z}^4$$

Este operador codifica la deformación angular de los vectores base en el espacio de alturas respecto a la afinación justa (JI, *Just Intonation*). Cada componente de $\mathbf{C}_N$ define las desviaciones en pasos de escala ($\backslash N$) asignadas a los ejes generadores cardinales (quinta, tercera mayor, y sus complementos armónicos primarios o proyecciones subarmónicas).

Formalmente, el mapeo acústico en cents para un grado interválico $k \in \mathbb{Z}_N$ se define como:

$$\Phi_N(k) = k \cdot \left(\frac{1200}{N}\right) \quad [\text{cents}]$$

La Cajita Central actúa sobre la estructura reticular interrelacionando los armónicos fundamentales mediante el vector generador de paso mínimo $P_m$ y la amplitud nodal $A_N$:

$$\mathbf{C}_N \equiv \begin{bmatrix} A_N & \epsilon_1 \\ P_m & \epsilon_2 \end{bmatrix} \implies [\alpha, \beta, \gamma, \delta] = [A_N, \, \epsilon_1, \, P_m, \, \epsilon_2]$$

donde:
*   $P_m \in \mathbb{Z}_N$ es el **Paso Microtonal Generador**, que asume la función proyectiva de generador de ciclo cerrado o cuasi-quinta temperada.
*   $A_N \in \mathbb{Z}_N$ es el **Paso de Amplitud Nodal**, equivalente a la proyección de la tercera o neutra del sistema.
*   $\epsilon_1, \epsilon_2 \in \mathbb{Z}$ representan las tasas de deflexión y acoplamiento periódico (drift de fase reticular) necesarias para la clausura de la escala cíclica en $\mathbb{Z}_N$.

La desviación acústica respecto al armónico justo ideal $f_{p}/f_1$ (con $p \in \{3, 5, 7, 11\}$) se mide mediante el gradiente de error:

$$\Delta_p(k) = \Phi_N(k) - 1200 \log_2(p) \pmod{1200}$$

---

### 2.2. Ordenamiento Escalar y Simetría de la Cadena Tonal

La transición de un conjunto generador acotado por ciclos a una **escala escalar monótona y ordenada** requiere la aplicación de una función proyectiva $\mathcal{O}: \mathbb{Z}_N \to \mathbb{T}_N$, donde $\mathbb{T}_N$ es el conjunto circular de clases de altura ordenadas en la circunferencia unitaria:

$$\mathcal{S}_N = \{ s_0, s_1, s_2, \dots, s_{N-1} \} \quad \text{con } s_j = j \cdot \left(\frac{1200}{N}\right), \; j \in \{0, \dots, N-1\}$$

#### 2.2.1. Dinámica de los Grados de Paso y Sindicación de Intervalos
A diferencia del sistema dodecafónico clásico ($12$-ET), donde el generador 7 semitonos produce el conjunto diatónico bajo la propiedad de tres tamaños de intervalo genéricos a nivel de corte (MOS, *Moment of Symmetry*), en los sistemas exóticos no múltiplos de 12 la simetría de la cadena tonal no depende exclusivamente de la aproximación de la quinta justa pura ($701.955\text{ cents}$), sino del balance de empaquetamiento que $P_m$ y $A_N$ inducen sobre la Cajita Central.

Definimos la **Cadena Tonal** inducida por el generador principal $g = P_m$ como la sucesión:

$$\mathcal{K}(g) = \{ (m \cdot g) \pmod N \}_{m=0}^{N-1}$$

El ordenamiento escalar $\mathcal{S}_N$ surge del reordenamiento biyectivo de $\mathcal{K}(g)$ bajo la relación de orden natural en $\mathbb{R}$:

$$s_0 < s_1 < s_2 < \dots < s_{N-1}$$

La diferencia finita $\Delta s_j = s_{j+1} - s_j = \frac{1200}{N}\text{ cents}$ actúa de forma isomorfa a un retículo unidimensional homogéneo; no obstante, la distancia armónica intra-escalar varía asimétricamente al medir los grados en función de $P_m$ y $A_N$.

#### 2.2.2. Centros de Inversión y Autodualidad
Todo sistema $N$-ET posee simetría involutiva respecto a dos centros de inversión axial intrínsecos al grupo cíclico $\mathbb{Z}_N$:
1.  **Inversión respecto al eje nulo**: $\mathcal{I}_0(x) = -x \pmod N$.
2.  **Inversión complementaria**: $\mathcal{I}_{c}(x) = (c - x) \pmod N$.

En escalas generadas por $\mathbf{C}_N$, la preservación de consonancias exige que el vector de paso de la Cajita Central sea invariante bajo conjugación antipodal, garantizando que el acorde transformante $T_N$ (estudiado más adelante) posea simetrías de voz reflexivas respecto al tritono o punto de simetría neutro del sistema.

---

### 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

```
                   ESPECTRO COMPARATIVO: N = 9 vs N = 11
                   
       0 c.      200 c.    400 c.    600 c.    800 c.    1000 c.   1200 c.
       |---------|---------|---------|---------|---------|---------|
9-ET:  0   133.3     400       533.3     800       933.3     1200
       [0]  [1]   [2]   [3]   [4]   [5]   [6]   [7]   [8]   [0]
                  (A_9) (P_m)
       
11-ET: 0    218.2    436.4     654.5     872.7     1090.9    1200
       [0] [1]  [2]  [3]  [4]  [5]  [6]  [7]  [8]  [9]  [10] [0]
                (A_11)(P_m)
```

#### 2.3.1. Análisis Estructural de $N = 9$ (9-ET)
*   **Parámetros:** 
    *   Paso elemental: $\Delta = \frac{1200}{9} \approx 133.33\text{ cents}$.
    *   $\mathbf{C}_9 = [3, -1, 4, 0]$.
    *   $P_m = 4$ pasos ($4 \times 133.33 = 533.33\text{ cents}$).
    *   $A_N = 3$ pasos ($3 \times 133.33 = 400.00\text{ cents}$).

##### Desglose del Operador $\mathbf{C}_9$:
*   $A_9 = 3$ representa la afinación perfecta de la tercera mayor pitagórica/justa a $400.00\text{ cents}$ (error respecto a $5/4$ de tan solo $+13.69\text{ cents}$). $9$-ET divide la octava en tres terceras mayores exactas de $400\text{ cents}$, generando el retículo simétrico de la tríada aumentada justa.
*   $P_m = 4$ genera un intervalo de $533.33\text{ cents}$, actuando como una **cuarta justa extendida** o **quinta deficiente** (error respecto a $3/2$ de $-168.62\text{ cents}$; se acopla más estrechamente al armónico 11: $11/8 \approx 551.32\text{ cents}$, error de $-17.99\text{ cents}$).
*   $\epsilon_1 = -1$ y $\epsilon_2 = 0$ revelan que la compensación de fase lateral recae exclusivamente sobre el eje superior, contrayendo el retorno tonal en un semitono microtonal ($133.33\text{ cents}$).

##### Cadena Tonal y Ordenamiento en 9-ET:
Tomando $P_m = 4$ como generador cíclico en $\mathbb{Z}_9$ (puesto que $\gcd(4, 9) = 1$, 4 es un generador admisible):

$$\mathcal{K}(4) = \{ 0, 4, 8, 3, 7, 2, 6, 1, 5 \}$$

Al proyectar este conjunto a su ordenamiento escalar natural:

$$\mathcal{S}_9 = \{ 0, 133.3, 266.7, 400.0, 533.3, 666.7, 800.0, 933.3, 1066.7 \}\text{ [cents]}$$

```
                  RETÍCULO GENERADOR DE 9-ET (mod 9)
                   
          (0) --- +4 ---> (4) --- +4 ---> (8)
           |               |               |
          +3              +3              +3
           v               v               v
          (3) --- +4 ---> (7) --- +4 ---> (2)
           |               |               |
          +3              +3              +3
           v               v               v
          (6) --- +4 ---> (1) --- +4 ---> (5)
```

Nótese la estructura de tres bloques isomórficos cerrados bajo el operador $A_9 = 3$. La escala no contiene una quinta justa tradicional admisible, reorientando su consonancia hacia combinaciones de tercera mayor ($400\text{ cents}$) y sexta neutra/menor ($800\text{ cents}$).

---

#### 2.3.2. Análisis Estructural de $N = 11$ (11-ET)
*   **Parámetros:**
    *   Paso elemental: $\Delta = \frac{1200}{11} \approx 109.09\text{ cents}$.
    *   $\mathbf{C}_{11} = [3, -2, 4, -1]$.
    *   $P_m = 4$ pasos ($4 \times 109.09 = 436.36\text{ cents}$).
    *   $A_N = 3$ pasos ($3 \times 109.09 = 327.27\text{ cents}$).

##### Desglose del Operador $\mathbf{C}_{11}$:
*   $A_{11} = 3$ mapea a $327.27\text{ cents}$. Este intervalo es la **tercera neutra** característica, situada de forma casi equidistante entre la tercera menor justa ($6/5 = 315.64\text{ cents}$) y la tercera mayor justa ($5/4 = 386.31\text{ cents}$), aproximando con notable precisión a la tercera submenor de armónico 11 ($11/9 \approx 347.41\text{ cents}$ o $13/11$).
*   $P_m = 4$ mapea a $436.36\text{ cents}$, correspondiente a la **tercera supermayor** o **cuarta subdisminuida**, un intervalo que aproxima el armónico ratio $14/11 \approx 417.51\text{ cents}$ y actúa como modulador modal primario.
*   $\epsilon_1 = -2$ y $\epsilon_2 = -1$ introducen una torsión bifásica en la Cajita Central. A diferencia de 9-ET, ambos ejes están sometidos a contracción negativa respecto al retículo libre, estabilizando el sistema undecimal sin simetrías divisoras triviales, pues 11 es un número primo ($\mathbb{Z}_{11}$ es un cuerpo finito $\mathbb{F}_{11}$).

##### Cadena Tonal y Ordenamiento en 11-ET:
Tomando $P_m = 4$ (donde $\gcd(4, 11) = 1$):

$$\mathcal{K}(4) = \{ 0, 4, 8, 1, 5, 9, 2, 6, 10, 3, 7 \}$$

Reordenando sobre la escala microtonal:

$$\mathcal{S}_{11} = \{ 0, 109.1, 218.2, 327.3, 436.4, 545.5, 654.5, 763.6, 872.7, 981.8, 1090.9 \}\text{ [cents]}$$

La subdivisión en 11-ET no tiene centros de inversión de orden submúltiplo; cada elemento $k \in \mathbb{Z}_{11}$ posee un orden generativo maximal ($|\langle k \rangle| = 11, \forall k \neq 0$). Esto produce una simetría circular perfecta en la cual no existen "ejes muertos" de modulación.

---

### 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Dinámica Modulatoria

#### 2.4.1. Definición y Topología del Acorde $T_N$
El **Acorde Transformante** $T_N$ se define como la entidad interválica mínima multicomponente capaz de actuar como gozne armónico (*pivot*) entre dos traslaciones cíclicas disjuntas en el espacio de proyección de $\mathbf{C}_N$. Se formula analíticamente como una clase de alturas vectoriales $\mathbf{v} \in \mathbb{Z}_N^m$ acoplada por los factores de la Cajita Central:

$$T_N = \left\{ x, \; x + A_N, \; x + P_m, \; x + (A_N + P_m + \epsilon_1) \right\} \pmod N$$

Sustituyendo los parámetros directos de las cajitas calculadas:

*   **Para $N = 9$:**
    $$T_9 = \{ x, \; x + 3, \; x + 4, \; x + (3 + 4 - 1) \} = \{ x, \; x + 3, \; x + 4, \; x + 6 \} \pmod 9$$
    Intervalos constitutivos desde la raíz $x$: $[0, 3, 4, 6] \backslash 9 \implies [0, 400.0, 533.3, 800.0]\text{ cents}$.
    Este acorde yuxtapone una tríada aumentada ($0, 3, 6 \backslash 9$) con un grado de paso suspendido en el cuarto grado ($4\backslash 9$), creando una tensión interna irresoluble en la armonía tradicional que se canaliza hacia deformaciones continuas de voces.

*   **Para $N = 11$:**
    $$T_{11} = \{ x, \; x + 3, \; x + 4, \; x + (3 + 4 - 2) \} = \{ x, \; x + 3, \; x + 4, \; x + 5 \} \pmod{11}$$
    Intervalos constitutivos desde la raíz $x$: $[0, 3, 4, 5] \backslash 11 \implies [0, 327.3, 436.4, 545.5]\text{ cents}$.
    El cluster central $[3, 4, 5]\backslash 11$ genera un "nodo undecimal condensado" alrededor de la cuarta justa hipotética ($545.45\text{ cents}$), proveyendo una textura interválica densa de pasos unitarios microtonales contiguos ($\Delta = 109.09\text{ cents}$).

```
        DISPOSICIÓN TÉTRICA DE VOCES: T_9 vs T_11
        
        T_9:   [x] ----- (3) -----> [x+3] -- (1) --> [x+4] ----- (2) -----> [x+6]
               (0c)                (400c)           (533c)                 (800c)
        
        T_11:  [x] ----- (3) -----> [x+3] -- (1) --> [x+4] -- (1) --> [x+5]
               (0c)                (327c)           (436c)           (545c)
```

#### 2.4.2. Conducción de Voces Parsimoniosa (Métrica $\ell^1$)
La conducción de voces suave (*voice-leading parsimony*) entre dos estados armónicos $\mathbf{u}, \mathbf{w} \in \mathbb{Z}_N^m$ se evalúa mediante la métrica de desplazamiento Manhattan microtonal:

$$\mathcal{D}_{\ell^1}(\mathbf{u}, \mathbf{w}) = \sum_{i=1}^m \min_{k \in \mathbb{Z}} |u_i - w_{\sigma(i)} + k \cdot N|$$

donde $\sigma$ es la permutación de asignación de voces que minimiza el costo total del movimiento.

##### Conducción de Voces en 9-ET vía $T_9$:
Dado el estado armónico fundacional $T_9^{(0)} = [0, 3, 4, 6]$ en $\mathbb{Z}_9$, consideremos una traslación mediante el generador $P_m = 4$:

$$T_9' = T_9 + 4 = [4, 7, 8, 1] \pmod 9 \equiv [1, 4, 7, 8]$$

Calculamos la matriz de asignación de voces entre $T_9$ y $T_9'$:
*   Voz 1: $0 \to 1$ ($\Delta = +1$ paso $= +133.33\text{ cents}$)
*   Voz 2: $3 \to 4$ ($\Delta = +1$ paso $= +133.33\text{ cents}$)
*   Voz 3: $4 \to 4$ ($\Delta = 0$, voz común de retención)
*   Voz 4: $6 \to 7$ ($\Delta = +1$ paso $= +133.33\text{ cents}$)

El desplazamiento normativo total es:

$$\mathcal{D}_{\ell^1}(T_9, T_9') = |1| + |1| + |0| + |1| = 3 \text{ pasos microtonales}$$

Esto define una **parsimonia de primer orden**: una voz se fija como pivote armónico mientras las restantes tres voces ascienden de manera estrictamente paralela a través del retículo microtonal, efectuando una modulación de fase sin discontinuidad acústica.

##### Conducción de Voces en 11-ET vía $T_{11}$:
Tomando $T_{11}^{(0)} = [0, 3, 4, 5]$ y modulando a través de la inversión complementaria $\mathcal{I}_5$:

$$\mathcal{I}_5(T_{11}^{(0)}) = 5 - [0, 3, 4, 5] = [5, 2, 1, 0] \pmod{11} \equiv [0, 1, 2, 5]$$

Alineación óptima de voces entre $\mathbf{u} = [0, 3, 4, 5]$ y $\mathbf{w} = [0, 1, 2, 5]$:
*   Voz 1: $0 \to 0$ ($\Delta = 0$, pivote)
*   Voz 2: $3 \to 2$ ($\Delta = -1$ paso $= -109.09\text{ cents}$)
*   Voz 3: $4 \to 5$ ($\Delta = +1$ paso $= +109.09\text{ cents}$)
*   Voz 4: $5 \to 1 \implies$ permutando eficientemente: $5 \to 5$ ($\Delta = 0$, pivote) y $4 \to 2, 3 \to 1$:
    *   $0 \to 0$ ($\Delta = 0$)
    *   $3 \to 2$ ($\Delta = -1$)
    *   $4 \to 1$ ($\Delta = -3$, subóptimo)
    *   Reordenamiento biyectivo infimizado: $\mathbf{u} = [0, 3, 4, 5]$, $\mathbf{w} = [0, 1, 2, 5]$.
        *   $0 \to 0$ ($\Delta = 0$)
        *   $3 \to 2$ ($\Delta = -1$)
        *   $4 \to 1$ no; tomamos $4 \to 2$ y $3 \to 1$:
            *   $3 \to 2$ ($\Delta = -1$)
            *   $4 \to 5$ ($\Delta = +1$)
            *   $5 \to 1 \pmod{11}$ ($\Delta = -4$).
    *   Permutación canónica óptima: emparejar $[3, 4] \to [2, 1]$ con $\Delta = [-1, -3]$ genera costo total 4. Sin embargo, si trasladamos $T_{11}$ a un acorde hermano adyacente en el ciclo undecimal $T_{11} + 1 = [1, 4, 5, 6]$:
        *   $0 \to 1$ ($\Delta = +1$)
        *   $3 \to 4$ ($\Delta = +1$)
        *   $4 \to 5$ ($\Delta = +1$)
        *   $5 \to 6$ ($\Delta = +1$)

Esta traslación unitaria estricta preserva el desplazamiento isomorfo con $\mathcal{D}_{\ell^1} = 4$, induciendo una traslación en bloque a lo largo del toroide de alturas donde las relaciones espectrales del límite armónico 11 mutan por deslizamiento continuo (*infinitesimal glissando steps*).

#### 2.4.3. Dinámica Modulatoria y Vectores de Conmutación Reticular
Las modulaciones microtonales gobernadas por $T_N$ no proceden a lo largo del círculo tradicional de quintas, sino a través del **Grafo de Conmutación de la Cajita** ($\mathcal{G}_{\mathbf{C}_N}$). Los vértices del grafo son las $N$ traslaciones de $T_N$, y las aristas representan transiciones con costo métrico $\mathcal{D}_{\ell^1} \le 3$.

```
                    GRAFO MODULATORIO LOCAL DE T_N
                    
                           [ T_N + A_N ]
                              ^     \
                             /       \
               P_m (Salto)  /         \  Epsilon (Fase)
                           /           v
                       [ T_N ] ------> [ T_N + P_m ]
                               Inversión
```

En $N = 9$, la modulación a través de la arista $A_9 = 3$ conmuta el centro tonal entre tres macro-regiones desacopladas acústicamente (isomorfismo a $\mathbb{Z}_3 \times \mathbb{Z}_3$), permitiendo modulaciones polares hiper-simétricas donde la noción de tensión cadencial se reemplaza por cambios en la densidad interválica de la Cajita Central. 

En $N = 11$, al carecer de subgrupos propios no triviales, el acorde transformante actúa como una llave moduladora ergódica: la iteración sucesiva de $T_{11}$ mediante combinaciones de sus operadores matriciales $[\alpha, \beta, \gamma, \delta]$ genera una trayectoria ortogonal densa que recorre la totalidad del continuo cromático undecimal sin degeneración de ciclos ni puntos ciegos armónicos.