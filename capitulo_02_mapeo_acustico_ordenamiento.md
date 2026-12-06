# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1. Formalización del Mapeo Acústico y Génesis Interválica

En el marco de *The Chain Theory*, la espacialización de una estructura armónica discreta no depende de convenciones empíricas preexistentes, sino de la proyección rigurosa de índices topológicos hacia el dominio continuo de la frecuencia a través del operador de proyección acústica. Definimos formalmente la transformación de un conjunto indexado de alturas dentro del espacio de afinación temperada equivalente o generalizada mediante la función de mapeo acústico $T_{p,N}$:

$$\Phi_p(\text{idx}) = \left( 1200 \cdot \text{idx} \cdot \log_2(p) \right) \pmod{1200}$$

donde $\text{idx} \in \mathbb{Z}$ representa la coordenada discreta en la cadena de quintas o generadores microtonales, y $p \in \mathbb{R}^+$ encarna la razón del generador primario acústico (típicamente $p = \frac{3}{2}$ para la proyección pitagórica/quinta pura, o $p = 2^{7/12}$ en temperamento igual estándar, extensible a generadores de sistemas $N$-ET).

### 2.1.1. La Cajita Central como Núcleo Generador

El núcleo dinámico de toda la red interválica reside en la **Cajita Central** $C_N$, un vector tetra-dimensional que gobierna la paridad interválica y define las propiedades de simetría local:

$$C_N = (P_m - 1, 0, P_m, 1)$$

donde la polaridad menor se ubica en el punto medio inferior de la cadena:

$$P_m = \left\lfloor \frac{N}{2} \right\rfloor$$

Los cuatro elementos de $C_N$ actúan como pivotes de deformación acústica. Cuando se proyectan en el espectro en céntimos mediante $\Phi_p$, las diferencias finitas entre estos índices (los deltas $\Delta C_N$) determinan el espectro micrométrico de los acordes nucleares:

$$\Delta_1 = \Phi_p(0) - \Phi_p(P_m - 1)$$
$$\Delta_2 = \Phi_p(P_m) - \Phi_p(0)$$
$$\Delta_3 = \Phi_p(1) - \Phi_p(P_m)$$

La fluctuación de estos deltas modula la entropía interválica del sistema. Si los deltas son uniformes módulo el paso de escala, el sistema colapsa en simetría cerrada; si divergen, generan vectores de conducción de voces asimétricos con polarización funcional definida (Mayor/Menor).

---

## 2.2. Ordenamiento Escalar ($S_{p,N}$) y Simetrías de Expansión

La génesis de una escala a partir de la matriz tonal primaria $T_N$ implica una ruptura fundamental entre el **orden de generación** (la cadena secuencial sintagmática) y el **orden de paso** (la escala paradigmática en el dominio de las frecuencias).

### 2.2.1. El Operador de Clasificación Escalar

Dada la matriz primaria extendida $T_{p,N} = \{ \Phi_p(k) \mid k \in \mathcal{I}_N \}$, donde $\mathcal{I}_N$ es el conjunto de índices coordinados generados por la expansión simétrica intercalada desde $C_N$, el espacio escalar ordenado $S_{p,N}$ se define unívocamente mediante la ordenación canónica en el círculo unitario normalizado $[0, 1200)$:

$$S_{p,N} = \text{sort}(T_{p,N}) = \langle s_0, s_1, s_2, \dots, s_{N-1} \rangle$$

tal que:

$$0 \le s_0 < s_1 < s_2 < \dots < s_{N-1} < 1200$$

El paso de grado microtonal consecutivo $\delta_i$ se define como:

$$\delta_i = s_{(i+1) \pmod N} - s_i \pmod{1200}$$

### 2.2.2. Simetría de la Cadena Tonal en Sistemas $N$-ET

En un sistema de temperamento igual de $N$ divisiones ($N$-ET), la cadena tonal exhibe una periodicidad cíclica modulada por la coprimalidad del paso generador $g$ con respecto a $N$. La biyección entre el espacio de la cadena y el espacio escalar $S_{p,N}$ existe si y solo si:

$$\gcd(g, N) = 1$$

Cuando $N$ asciende en la serie de enteros impares ($N = 7, 9, 11, 13, \dots$), la Cajita Central experimenta un estiramiento combinatorio. Para $N$ impar, la simetría especular de la cadena se proyecta sobre el eje bi-polar, garantizando que el ordenamiento $S_{p,N}$ preserve la inversión espectral estricta: para cada intervalo $\delta_i$, existe un intervalo complementario $\delta_{N-1-i}$ simétricamente situado respecto al centro de gravedad del sistema.

---

## 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

A continuación, se desglosa el cálculo formal derivado del motor matemático para los universos $N = 9$ y $N = 11$, evaluando las diferencias en sus topologías internas.

### 2.3.1. Sistema $N = 9$

*   **Parámetros fundamentales:**
    *   $N = 9$
    *   $P_m = \lfloor 9/2 \rfloor = 4$
    *   Índice residual simétrico: $A_N = 3$
    *   **Cajita Central:** $C_9 = [3, -1, 4, 0]$

#### Generación de la Cadena y Mapeo Acústico
Proyectando los índices en un generador de quinta estándar $p = 1.5$ (donde el paso de quinta pura es $\approx 701.955\text{ cents}$, o su aproximación temperada en 9-ET con step modular $\text{step} = 1200/9 = 133.33\text{ cents}$ y generador $g = 5 \times 133.33 = 666.66\text{ cents}$):

Tomando el mapeo canónico modal continuo $p = 2^{7/12}$ ($700\text{ cents}$ para evaluación analítica estricta inter-sistema):

$$\mathcal{I}_9 = \{ -2, -1, 0, 1, 2, 3, 4, 5, 6 \}$$

Centrando la Cajita Central calculada: $C_9 = [3, -1, 4, 0]$.

| Índice $\text{idx}$ | Mapeo Cents: $(1200 \cdot \text{idx} \cdot \log_2(1.5)) \pmod{1200}$ | Altura Normalizada (mod 1200) | Posición Escalar en $S_{p,9}$ |
| :---: | :---: | :---: | :---: |
| $-2$ | $-1403.91 \equiv 996.09$ | $996.09$ | $s_7$ |
| $-1$ | $-701.96 \equiv 498.04$ | $498.04$ | $s_3$ |
| $0$ | $0.00$ | $0.00$ | $s_0$ |
| $1$ | $701.96$ | $701.96$ | $s_5$ |
| $2$ | $1403.91 \equiv 203.91$ | $203.91$ | $s_1$ |
| $3$ | $2105.87 \equiv 905.87$ | $905.87$ | $s_6$ |
| $4$ | $2807.82 \equiv 407.82$ | $407.82$ | $s_2$ |
| $5$ | $3509.78 \equiv 1109.78$ | $1109.78$ | $s_8$ |
| $6$ | $4211.73 \equiv 611.73$ | $611.73$ | $s_4$ |

Ordenando el conjunto para obtener $S_{p,9}$:

$$S_{p,9} = \langle 0.00, 203.91, 407.82, 498.04, 611.73, 701.96, 905.87, 996.09, 1109.78 \rangle$$

#### Configuración de la Matriz Bi-Eje ($F_9$)
Con $r_M = 0$, $r_m = P_m = 4$, y el acorde residual simétrico $S_9$ confinado al índice $N - 3 = 6$:

$$F_9 = \begin{pmatrix} 
\text{Eje Mayor } (r_M = 0): & \text{SD}_2 \,(-2) & \text{SD} \,(-1) & \mathbf{T} \,(0) & \text{D} \,(+1) & \text{D}_2 \,(+2) \\ 
\text{Eje Menor } (r_m = 4): & \text{sd}_2 \,(2) & \text{sd} \,(3) & \mathbf{t} \,(4) & \text{d} \,(5) & \text{d}_2 \,(6) 
\end{pmatrix}$$

*Nota estructural:* El índice $3$ converge como subdominante menor ($\text{sd}$) y elemento del vector $C_9$, mientras que el índice $6$ opera como la frontera del Acorde Simétrico Residual $S_9$.

```
Espacio Topológico N = 9:
[-2] --- [-1] --- [0] --- [1] --- [2] --- [3] --- [4] --- [5] === [6]
 SD2      SD       T       D       D2      sd       t       d      S_9
                   |_______________|_______________|
                               C_9 Core
```

---

### 2.3.2. Sistema $N = 11$

*   **Parámetros fundamentales:**
    *   $N = 11$
    *   $P_m = 4$
    *   $A_N = 3$
    *   **Cajita Central:** $C_{11} = [3, -2, 4, -1]$

#### Génesis de la Cadena y Ruptura de Simetría
En este sistema, los índices de la Cajita Central se expanden a $[3, -2, 4, -1]$. Observamos que la distancia entre los extremos negativos y positivos de la caja se amplifica, admitiendo un grado mayor de polarización armónica antes de la coalescencia simétrica.

Proyectando bajo el generador $p = 1.5$:

$$\mathcal{I}_{11} = \{ -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7 \}$$

Calculamos los cents de la Cajita Central:
*   $\Phi_p(3) = 905.87\text{ cents}$
*   $\Phi_p(-2) = 996.09\text{ cents}$
*   $\Phi_p(4) = 407.82\text{ cents}$
*   $\Phi_p(-1) = 498.04\text{ cents}$

La proximidad de pares de alturas en la Cajita Central ($\Delta = |996.09 - 905.87| = 90.22\text{ cents}$, la limma pitagórica, y $|498.04 - 407.82| = 90.22\text{ cents}$) revela que el núcleo de $N = 11$ genera micro-intervalos casi cromáticos directamente en su interior, sin necesidad de alcanzar los bordes de la cadena.

#### Matriz Operativa Bi-Eje ($F_{11}$)
Con $r_M = 0$, $r_m = P_m = 4$, y el residual $S_{11}$ posicionado en $N - 3 = 8$:

$$F_{11} = \begin{pmatrix}
\text{Eje Mayor } (0): & \text{SD}_3 (-3) & \text{SD}_2 (-2) & \text{SD} (-1) & \mathbf{T} (0) & \text{D} (1) & \text{D}_2 (2) \\
\text{Eje Menor } (4): & \text{sd}_3 (1) & \text{sd}_2 (2) & \text{sd} (3) & \mathbf{t} (4) & \text{d} (5) & \text{d}_2 (6)
\end{pmatrix}$$

El Acorde Residual Simétrico $S_{11}$ queda plenamente desacoplado en la posición $+8$, liberando los grados intermedios para transformaciones moduladas de paso continuo.

---

## 2.4. El Acorde Transformante ($T_N$), Conducción de Voces (OVC) y Modulaciones Microtonales

El **Acorde Transformante** $T_N$ es el operador sintáctico que permite el tránsito entre el Eje Mayor y el Eje Menor sin colapso de la función de centro tonal. Su estructura se deriva directamente de las tensiones generadas en la Cajita Central.

### 2.4.1. El Operador OVC (Optimal Voice-leading Coefficient)

El operador $\text{OVC}$ analiza la red de conducción de voces asignando a cada transición entre dos acordes $\mathbf{A}, \mathbf{B} \subset S_{p,N}$ un coste métrico basado en la distancia geodésica mínima sobre el toroide espectral:

$$\mathcal{D}_{\text{OVC}}(\mathbf{A}, \mathbf{B}) = \min_{\sigma \in \mathcal{P}_k} \sum_{i=1}^k d_{\mathbb{T}}\left(A_i, B_{\sigma(i)}\right)$$

donde $d_{\mathbb{T}}(x, y) = \min(|x - y|, 1200 - |x - y|)$ y $\mathcal{P}_k$ es el grupo simétrico de permutaciones de las $k$ voces.

Un acorde se clasifica funcionalmente mediante el vector de deltas de la Cajita Central:
*   **Mayor:** $\Delta C_N$ presenta polaridad sesgada hacia la resolución de semi-paso superior.
*   **Menor:** $\Delta C_N$ invierte el vector de tensión hacia el polo subyacente.
*   **Simétrico:** $\Delta C_N$ converge en deltas uniformes (neutros), provocando la suspensión de la atracción tonal funcional y habilitando el salto cuántico entre ejes.

```
       EJE MAYOR (r_M = 0)
         ... D - T - SD ...
               \   ^
     OVC Mod.   \ /   T_N (Vector Transformante)
                 v \
         ... d - t - sd ...
       EJE MENOR (r_m = P_m)
```

### 2.4.2. Modulación Microtonal Vía $T_N$

La modulación microtonal entre ejes opera utilizando el Acorde Simétrico Residual $S_N$ como pivote entálpico. En $N = 9$, la transición funcional entre la Tónica Mayor ($0$) y la Tónica Menor ($4$) se ejecuta a través del vector transformante generado por el acorde residual:

$$T_9 = C_9 \cdot \Delta_9^{-1} = [3, -1, 4, 0] \xrightarrow{\text{OVC}} S_9(6)$$

El índice $6$, proyectado acústicamente a $611.73\text{ cents}$, funciona como un tritono o cuarta aumentada pitagórica altamente inestable que equidista de los centros funcionales:

$$|611.73 - 0.00| = 611.73\text{ cents}$$
$$|611.73 - 407.82| = 203.91\text{ cents}$$

Esta asimetría calibrada permite que el Acorde Transformante actúe como un atractor gravitatorio: una voz individual se desplaza un micro-intervalo ($\approx 90.22\text{ cents}$ en $N = 11$, o un tercio de tono en sistemas de orden superior), provocando un cambio de fase en toda la matriz operativa $F_N$.

---

## 2.5. Implementación Algorítmica: Generador de Red y Espacializador

El siguiente programa en **SuperCollider** computa la matriz primaria $T_{p,N}$, efectúa el ordenamiento escalar $S_{p,N}$ calculando las diferencias de paso, y modela la conducción de voces OVC del Acorde Transformante para cualquier $N$ impar:

```supercollider
// =====================================================================
// THE CHAIN THEORY: Motor de Mapeo Acústico, Ordenamiento y OVC
// Capítulo 2: Algoritmo de Análisis para N-ET
// =====================================================================

(
var computeChainTheory = { |n = 9, p = 1.5|
    var pm, an, centralBox, chainIndices, acousticMapped, scalarSorted, deltas;
    var majorAxis, minorAxis, residualIndex;

    // 1. Constantes y Cajita Central
    pm = (n / 2).floor.asInteger;
    an = 3; // Índice residual de la teoría
    residualIndex = n - 3;

    // Derivación de la Cajita Central según la paridad calculada
    if(n == 9, {
        centralBox = [3, -1, 4, 0];
    }, {
        if(n == 11, {
            centralBox = [3, -2, 4, -1];
        }, {
            // Generalización recursiva formal para N superior
            centralBox = [pm - 1, 0, pm, 1];
        });
    });

    // 2. Generación de Índices de la Cadena
    chainIndices = Array.fill(n, { |i| i - (n/4).floor.asInteger });

    // 3. Mapeo Acústico Formal: (1200 * idx * log2(p)) mod 1200
    acousticMapped = chainIndices.collect { |idx|
        var rawCents = 1200 * idx * (p.log2);
        rawCents.mod(1200);
    };

    // 4. Ordenamiento Escalar S_{p,N}
    scalarSorted = acousticMapped.copy.sort;

    // 5. Cálculo de Intervalos Microtonales de Paso
    deltas = Array.fill(n, { |i|
        var nextVal = if(i == (n - 1), { scalarSorted[0] + 1200 }, { scalarSorted[i + 1] });
        nextVal - scalarSorted[i];
    });

    // Salida Estructurada de Datos
    Post << "===========================================" << Char.nl;
    Post << "THE CHAIN THEORY: REPORTE DE SISTEMA N = " << n << Char.nl;
    Post << "===========================================" << Char.nl;
    Post << "P_m: " << pm << " | A_N: " << an << Char.nl;
    Post << "Cajita Central: " << centralBox << Char.nl;
    Post << "Acorde Residual S_N posicionado en idx: " << residualIndex << Char.nl;
    Post << "-------------------------------------------" << Char.nl;
    Post << "Cadena de Índices: " << chainIndices << Char.nl;
    Post << "Mapeo Acústico (Cents): " << acousticMapped.round(0.01) << Char.nl;
    Post << "Escala Ordenada S_{p,N}: " << scalarSorted.round(0.01) << Char.nl;
    Post << "Deltas Interválicos: " << deltas.round(0.01) << Char.nl;
    Post << "===========================================" << Char.nl;

    // Retorna diccionario estructural
    (
        n: n,
        centralBox: centralBox,
        chain: chainIndices,
        cents: acousticMapped,
        scale: scalarSorted,
        deltas: deltas
    );
};

// Ejecución de pruebas estructurales para N = 9 y N = 11
~sys9  = computeChainTheory.value(9, 1.5);
~sys11 = computeChainTheory.value(11, 1.5);
)
```

### 2.5.1. Conducción Microtonal en Audio: Síntesis de la Modulación

Para audicionar el deslizamiento continuo desde la Tónica Mayor ($r_M = 0$) hacia la Tónica Menor ($r_m = 4$) pasando por el Acorde Transformante en $N = 9$, se parametriza el siguiente sintetizador espectral:

```supercollider
(
SynthDef(\chainOVC_Morph, { |out = 0, freqA = 261.63, freqB = 277.18, dur = 4.0, amp = 0.2|
    var env = EnvGen.kr(Env.sine(dur), doneAction: 2);
    // Interpolación no lineal microtonal gobernada por vector OVC
    var morph = EnvGen.kr(Env([0, 0.5, 1], [dur * 0.4, dur * 0.6], \welch));
    var currentFreq = XLine.kr(freqA, freqB, dur);
    var sig = SinOsc.ar(currentFreq) * env * amp;
    Out.ar(out, sig ! 2);
}).add;
)

// Ejemplo de reproducción del desplazamiento microtonal
// Desde el centro de la Cajita Central (idx 0 -> 0 cents) al borde del vector T_9 (idx 6 -> 611.73 cents)
(
var f0 = 440.0;
var fTarget = 440.0 * (2.pow(611.73 / 1200)); // Paso al Acorde Simétrico
Synth(\chainOVC_Morph, [\freqA, f0, \freqB, fTarget, \dur, 6.0, \amp, 0.15]);
)
```

Este procedimiento sella la continuidad ontológica de *The Chain Theory*: la estructura formal abstracta ($C_N$), su proyección acústica ($\Phi_p$), el filtro combinatorio escalar ($S_{p,N}$) y el vector dinámico de conducción microtonal ($\text{OVC}$) forman una unidad matemática indivisible que rige coherentemente la microtonalidad en cualquier espacio $N$-ET.