# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

### 2.1 Fundamentación del Mapeo Acústico desde la Cajita Central ($C_N$)

El espacio de temperamento igual de $N$ divisiones de la octava ($N$-ET) define un dominio cíclico $\mathbb{Z}_N$, donde cada grado entero $k \in \mathbb{Z}_N$ se proyecta al continuo de frecuencias mediante el homomorfismo acústico:

$$f(k) = f_0 \cdot 2^{\frac{k}{N}}, \quad k \in \{0, 1, \dots, N-1\}$$

La distancia interválica en este espacio se mide en cents mediante la función de dispersión logarítmica:

$$I_N(k) = k \cdot \left(\frac{1200}{N}\right) \text{ cents}$$

Dentro de este continuum discreto, la **Cajita Central** ($C_N$) se formaliza como un tensor vectorial de cuatro dimensiones:

$$C_N = [c_1, c_2, c_3, c_4] \in \mathbb{Z}_N^4$$

Este vector opera como el núcleo proyectivo del sistema microtonal. Cada uno de sus componentes parametriza desviaciones específicas y anclajes funcionales:

*   $c_1$ y $c_3$ determinan los **vértices de soporte estructural**, vinculados a los generadores de consonancia relativa y sub-octava en el retículo armónico.
*   $c_2$ y $c_4$ actúan como **vectores de desvío dinámico**, absorbiendo la distorsión interválica inducida por la cardinalidad finita de $N$.

La proyección interválica de $C_N$ hacia el espacio lineal continuo $\mathbb{R}$ se define como:

$$\vec{\Phi}_N(C_N) = \left[ c_1 \cdot \frac{1200}{N}, \; c_2 \cdot \frac{1200}{N}, \; c_3 \cdot \frac{1200}{N}, \; c_4 \cdot \frac{1200}{N} \right] \pmod{1200}$$

Esta parametrización permite aislar las micro-discrepancias entre las razones de sobretonos del límite primo $\{3, 5, 7, 11\}$ y sus mejores aproximaciones en $\mathbb{Z}_N$. Así, el vector $C_N$ no es una mera descripción empírica, sino una base generatriz a partir de la cual emergen los grados de afinación, los intervalos neutros (como la tercera neutra o el tritono septimal) y las microtensiones electromodales.

---

### 2.2 Ordenamiento Escalar, Grados de Paso y Simetría de la Cadena Tonal

La transición desde el vector concentrado $C_N$ hacia una escala jerarquizada requiere un operador de despliegue escalar. Definimos el **Pedal Modal** ($P_m$) como el salto generador principal a través del círculo de pasos modulados en $\mathbb{Z}_N$, y el **Eje Estructural** ($A_N$) como el pivote de partición de la escala.

La cadena tonal primaria $\mathcal{K}_N$ se genera recursivamente mediante la convolución modular de la Cajita Central con el generador modal:

$$\mathcal{K}_N(m) = \left( m \cdot P_m + \sum_{i=1}^{4} c_i \cdot \delta(m - i) \right) \pmod N, \quad m \in \{0, 1, \dots, N-1\}$$

donde $\delta$ denota la delta de Kronecker. 

Para derivar un conjunto de escala ordenado monotónicamente sobre el intervalo $[0, 1200)$ cents, el conjunto no ordenado $\mathcal{K}_N$ se somete a una función de ordenamiento biyectiva $\mathcal{O}: \mathbb{Z}_N \to \mathbb{Z}_N$ tal que:

$$k_0 < k_1 < k_2 < \dots < k_{N-1}, \quad \text{con } k_j \in \mathcal{K}_N$$

Los **grados de paso** (step intervals) representan las diferencias primeras del conjunto ordenado:

$$\Delta s_j = (k_{j+1} - k_j) \pmod N$$

La **simetría de la cadena tonal** se evalúa a través de la involución canónica $I_{A_N}$:

$$I_{A_N}(x) = (2 A_N - x) \pmod N$$

Un sistema microtonal posee simetría quiral reflexiva si el espectro de intervalos escalares satisface la condición palindrómica:

$$\Delta s_j = \Delta s_{N - 1 - j}, \quad \forall j \in \{0, \dots, N-1\}$$

En los sistemas $N$-ET superiores, esta simetría garantiza la reversibilidad de los campos armónicos y la existencia de centros de gravedad acústica invariantes ante inversiones interválicas.

---

### 2.3 Estudio de Casos Estructurales: $N = 9$ y $N = 11$

```
                   DESPLIEGUE VECTORIAL COMPARATIVO
                   
      Sistema 9-ET (Paso = 133.33 cents)
      C_9 = [ 3, -1, 4, 0 ]       P_m = 4, A_N = 3
        0       133.3   266.7   400.0   533.3   666.7   800.0   933.3  1066.7  (1200)
       [0] ---- [1] --- [2] --- [3] --- [4] --- [5] --- [6] --- [7] --- [8] -- [0]
                                 ^       ^
                                A_9     P_m
                                
      Vector de deformación: Δ = [0, -1, 0, -1]
      
      Sistema 11-ET (Paso = 109.09 cents)
      C_11 = [ 3, -2, 4, -1 ]     P_m = 4, A_N = 3
        0     109.1   218.2   327.3   436.4   545.5   654.5   763.6   872.7   981.8  1090.9
       [0] -- [1] --- [2] --- [3] --- [4] --- [5] --- [6] --- [7] --- [8] --- [9] -- [10]
                               ^       ^
                              A_11    P_m
```

#### 2.3.1 Análisis de $N = 9$

*   **Parámetros:** $C_9 = [3, -1, 4, 0]$, $P_m = 4$, $A_N = 3$.
*   **Amplitud de paso unitario:** $\mu_9 = \frac{1200}{9} = 133.33\bar{3} \text{ cents}$.

##### Descomposición de la Cajita Central

$$C_9 \equiv [3, 8, 4, 0] \pmod 9$$

*   $c_1 = 3 \implies 3 \times 133.33 = 400.00\text{ cents}$ (Tercera mayor pura 5:4 perfecta en el temperamento).
*   $c_2 = -1 \equiv 8 \implies 8 \times 133.33 = 1066.67\text{ cents}$ (Séptima menor neutra/suave).
*   $c_3 = 4 \implies 4 \times 133.33 = 533.33\text{ cents}$ (Cuarta justa distendida, $+35.33$ cents sobre la cuarta perfecta 4:3).
*   $c_4 = 0 \implies 0\text{ cents}$ (Nodo unísono/eje de referencia).

##### Mapeo de la Escala

Aplicando el generador $P_m = 4$ y estructurando respecto al eje $A_9 = 3$:

| Grado ($k$) | Cents Exactos | Identificación Intervalar Microtonal | Función Acústica |
|:---:|:---:|:--- |:--- |
| **0** | $0.00$ | Unísono | Tónica fundamental |
| **1** | $133.33$ | Semitono ultra-amplio | Grado de paso cromático |
| **2** | $266.67$ | Tercera neutra sub-menor | Tensión intermedia |
| **3** | $400.00$ | Tercera mayor pura ($5/4$) | Eje de Simetría $A_9$ |
| **4** | $533.33$ | Cuarta distendida | Generador $P_m$ |
| **5** | $666.67$ | Quinta comprimida | Polar de $P_m$ (Inversión modal) |
| **6** | $800.00$ | Sexta menor pura ($8/5$) | Complemento de $A_9$ |
| **7** | $933.33$ | Sexta neutra ampliada | Grado de paso modulante |
| **8** | $1066.67$ | Séptima sub-doble bemol | Componente $c_2$ ($C_9$) |

En $9$-ET, la tercera mayor (400 cents) es completamente homogénea al dividir el tritono en mitades exactas ($3 + 3 + 3 = 9$), lo que anula la jerarquía pitagórica habitual y confiere al sistema una topología de simetría ternaria cerrada.

---

#### 2.3.2 Análisis de $N = 11$

*   **Parámetros:** $C_{11} = [3, -2, 4, -1]$, $P_m = 4$, $A_N = 3$.
*   **Amplitud de paso unitario:** $\mu_{11} = \frac{1200}{11} \approx 109.091 \text{ cents}$.

##### Descomposición de la Cajita Central

$$C_{11} \equiv [3, 9, 4, 10] \pmod{11}$$

*   $c_1 = 3 \implies 3 \times 109.091 = 327.27\text{ cents}$ (Tercera sub-neutra).
*   $c_2 = -2 \equiv 9 \implies 9 \times 109.091 = 981.82\text{ cents}$ (Sexta mayor ultra-neutra).
*   $c_3 = 4 \implies 4 \times 109.091 = 436.36\text{ cents}$ (Tercera super-mayor).
*   $c_4 = -1 \equiv 10 \implies 10 \times 109.091 = 1090.91\text{ cents}$ (Séptima mayor sub-octava).

##### Relación de Deformación Estructural

Al contrastar $C_{11}$ con $C_9$, se evidencia la conservación del marco principal $[c_1, c_3] = [3, 4]$ y un desplazamiento negativo uniforme en los grados dinámicos:

$$\Delta C = C_{11} - C_9 = [3-3, \; -2-(-1), \; 4-4, \; -1-0] = [0, -1, 0, -1]$$

Este vector de deformación $\vec{\Delta} = [0, -1, 0, -1]$ compensa el estrechamiento del cuanto angular del sistema:

$$\mu_{11} - \mu_9 \approx 109.09 - 133.33 = -24.24 \text{ cents}$$

##### Mapeo de la Escala

| Grado ($k$) | Cents Exactos | Razón Límite-11 Próxima | Desvío Acústico |
|:---:|:---:|:---:|:---:|
| **0** | $0.00$ | $1/1$ ($0.00$) | $0.00\text{ c}$ |
| **1** | $109.09$ | $12/11$ ($150.64$) | $-41.55\text{ c}$ |
| **2** | $218.18$ | $8/7$ ($231.17$) | $-12.99\text{ c}$ |
| **3** | $327.27$ | $11/9$ ($347.41$) | $-20.14\text{ c}$ |
| **4** | $436.36$ | $5/4$ ($386.31$) | $+50.05\text{ c}$ |
| **5** | $545.45$ | $11/8$ ($551.32$) | $\mathbf{-5.87\text{ c}}$ |
| **6** | $654.55$ | $16/11$ ($648.68$) | $\mathbf{+5.87\text{ c}}$ |
| **7** | $763.64$ | $8/5$ ($813.69$) | $-50.05\text{ c}$ |
| **8** | $872.73$ | $18/11$ ($852.59$) | $+20.14\text{ c}$ |
| **9** | $981.82$ | $7/4$ ($968.83$) | $+12.99\text{ c}$ |
| **10** | $1090.91$ | $11/6$ ($1049.36$) | $+41.55\text{ c}$ |

El comportamiento resonante de $11$-ET muestra su mayor fidelidad acústica en los grados $k = 5$ y $k = 6$, que aproximan el **undécimo armónico** ($11/8$) y su inversión ($16/11$) con un error residual inferior a $6$ cents. Esta relación convierte a $11$-ET en el entorno algebraico mínimo para desplegar consonancias de cuarto de tono no temperadas basadas en el límite armónico 11.

---

### 2.4 Dinámica del Acorde Transformante ($T_N$): Conducción de Voces y Modulaciones Microtonales

El **Acorde Transformante** $T_N$ se define formalmente como una estructura matricial unitaria sobre $\mathbb{Z}_N$ articulada a partir de los elementos del vector $C_N$ y controlada por el eje $A_N$:

$$T_N = \begin{pmatrix} 0 & c_1 \\ c_4 & c_3 \end{pmatrix}_{A_N} \implies T_N = \left\{ 0, \; c_1, \; c_3, \; (c_1 + c_3 - c_4) \pmod N \right\}$$

Evaluando las realizaciones específicas de $T_N$:

*   **Para $N = 9$:**
    $$T_9 = \{0, 3, 4, (3 + 4 - 0) \pmod 9\} = \{0, 3, 4, 7\} \subset \mathbb{Z}_9$$
*   **Para $N = 11$:**
    $$T_{11} = \{0, 3, 4, (3 + 4 - (-1)) \pmod{11}\} = \{0, 3, 4, 8\} \subset \mathbb{Z}_{11}$$

```
                CONDUCCIÓN DE VOCES POR PARSIMONIA CINEMÁTICA
                
        Región Base X_0                         Región Modulada X_1
        (Vértices de T_N)                       (Desplazamiento)
             [ 0 ]  ===========================>  [ 0 ]   (Voz fija / Pivote)
             [ 3 ]  --------------(+1)--------->  [ 4 ]   (Micro-desvío)
             [ 4 ]  --------------(-1)--------->  [ 3 ]   (Cruce modal)
             [ c_k] ==============(+Pm)========>  [ c_k + 4 ] (Vector motriz)
```

#### 2.4.1 Conducción de Voces y Cinemática en el Retículo

$T_N$ funciona como un atractor gravitacional dentro del politopo modal. En la conducción de voces dentro de $\mathbb{Z}_N$, el desplazamiento relativo entre dos agrupamientos polifónicos $\mathbf{u}, \mathbf{v} \in \mathbb{Z}_N^d$ se cuantifica mediante la métrica de $L_1$ de parsimonia cinemática:

$$\mathcal{D}(\mathbf{u}, \mathbf{v}) = \sum_{i=1}^{d} \min\Big( |u_i - v_i|, \; N - |u_i - v_i| \Big)$$

Bajo esta métrica, $T_N$ exhibe la propiedad de **mínima dispersión de conducción**:

$$\mathcal{D}\Big(T_N, \; (T_N + A_N) \pmod N\Big) \le 2 \cdot A_N$$

Esto permite transiciones de voces suaves donde un subconjunto disonante converge hacia consonancias del límite correspondiente mediante micro-desplazamientos de exactamente $1$ grado ($\pm \frac{1200}{N}\text{ cents}$).

#### 2.4.2 Mecanismo de Modulación Microtonal y Rotación de Fase

La modulación entre regiones microtonales disjuntas se formaliza mediante el **operador de desfase modal** $\mathcal{M}_\theta$:

$$\mathcal{M}_\theta(v) = \left( v \cdot P_m + \theta \cdot A_N \right) \pmod N, \quad \theta \in \mathbb{Z}_N$$

Cuando $T_N$ opera como acorde pivote microtonal, la progresión no conmuta bajo adición escalar simple; exhibe una no-conmutatividad inducida por las asimetrías de su cajita:

1.  **Fijación del Eje:** Se retiene el grado correspondiente a $A_N$ como pivote armónico invariante ($3$ en ambos sistemas).
2.  **Permutación Tensorial:** Se aplica una contracción de voz sobre el vector dinámico:
    *   En $N = 9$: el intervalo $[3, 4]$ (amplitud $133.33$ cents) se invierte para redefinir el centro tonal sobre el grado complementario $6$.
    *   En $N = 11$: el par neutro $[3, 4]$ colapsa a través de la relación de armónico undécimo hacia el diapasón $[5, 6]$, mutando la polaridad de la escala sin solución de continuidad y produciendo una traslación de $P_m = 4$ pasos ($436.36$ cents).

De este modo, el Acorde Transformante $T_N$ actúa como una compuerta algorítmica: reorienta la dirección interválica de la escala mediante variaciones cinemáticas mínimas sobre el tensor de la Cajita Central, garantizando coherencia motívica a lo largo de cualquier modulación en el espacio temperado no estándar.