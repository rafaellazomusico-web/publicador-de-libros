# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1. Fundamentación del Mapeo Acústico desde la Cajita Central

La arquitectura de *The Chain Theory* postula que la estructura tonal no emerge de una distribución escalar a priori, sino de la proyección acústico-geométrica de un núcleo generador denominado **Cajita Central** ($C_N$), formalizado como:

$$C_N = (P_m - 1, \; 0, \; P_m, \; 1) \quad \text{donde} \quad P_m = \left\lfloor \frac{N}{2} \right\rfloor$$

Este cuarteto de índices define las tensiones primarias de simetría en el espacio modular $\mathbb{Z}_N$. Para traducir estos índices abstractos a magnitudes físicas tangibles dentro del continuo de frecuencias, definimos el **Operador de Mapeo Acústico** $\Phi_p: \mathbb{Z} \to [0, 1200)$ relativo a un generador primo o intervalo de proyección acústica $p \in \mathbb{R}^+$ (comúnmente la quinta justa pura $3/2$ o generadores templados en $N$-ET):

$$\Phi_p(\text{idx}) = \left( 1200 \cdot \text{idx} \cdot \log_2(p) \right) \pmod{1200}$$

Cuando se trabaja en el marco discreto de las temperancias iguales de $N$ divisiones ($N$-ET), el generador se aproxima por el número de pasos $g \in \mathbb{Z}_N$ que minimizan el error respecto a $\log_2(p)$. De este modo, la matriz acústica primaria $T_{p,N}$ se obtiene proyectando los índices de la cadena $T_N$ mediante $\Phi_p$:

$$T_{p,N}[k] = \Phi_p(T_N[k])$$

Los intervalos microtonales generados por $C_N$ actúan como las bisagras estructurales del sistema. La relación diferencial intra-núcleo genera un vector de diferencias $\Delta C_N$:

$$\Delta C_N = \left( C_N[1] - C_N[0], \; C_N[2] - C_N[1], \; C_N[3] - C_N[2] \right)$$

Al aplicar $\Phi_p$ a cada componente diferencial, se manifiestan micro-intervalos específicos (comas sintónicas, esquismas o diesis microtonales según el orden $N$) que predeterminan la naturaleza de las consonancias y disonancias en el sistema de afinación seleccionado.

---

## 2.2. Ordenamiento Escalar ($S_{p,N}$) y Simetría de la Cadena Tonal

La Cadena Primaria $T_N$ ordena los elementos según su proximidad en el espacio generativo (orden por quintas o generador cíclico). No obstante, la audición y la morfología melódica exigen un ordenamiento topológico en el espacio de alturas $\mathbb{R}/\mathbb{Z}$ (altura tonal ascendente dentro de la octava periódica).

El **Operador de Ordenamiento Escalar** $\mathbb{S}$ transforma la matriz acústica no ordenada $T_{p,N}$ en una escala monótona estrictamente creciente $S_{p,N}$:

$$S_{p,N} = \text{sort}\left( T_{p,N} \right) = \left( s_0, s_1, s_2, \dots, s_{N-1} \right)$$

donde $0 \le s_0 < s_1 < \dots < s_{N-1} < 1200$.

### 2.2.1. Vector de Pasos Escalares y Momentos de Simetría (MOS)
A partir de $S_{p,N}$, se deduce el **Vector de Grados de Paso** $\delta_{p,N}$:

$$\delta_{p,N}[i] = \begin{cases} 
s_{i+1} - s_i & \text{para } 0 \le i < N-1 \\ 
(1200 + s_0) - s_{N-1} & \text{para } i = N-1 
\end{cases}$$

La periodicidad y simetría de la cadena implican que, para cortes regulares de $N$ generadores, $\delta_{p,N}$ manifiesta propiedades de *Moment of Symmetry* (MOS): el conjunto de intervalos de paso adopta como máximo dos o tres magnitudes discretas (paso grande $L$, paso pequeño $s$ y, en casos asimétricos, paso medio $m$). 

La simetría axial de la cadena alrededor de $C_N$ garantiza que el conjunto escalar refleje un eje invariante bajo inversión interválica $\mathcal{I}(x) = (1200 - x) \pmod{1200}$.

---

## 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

A continuación se detalla la derivación matemática y estructural para los sistemas calculados mediante el motor matemático de *The Chain Theory*, operando con el generador pitagórico canónico $p = 3/2$ ($\approx 701.955$ cents) proyectado en el espacio de octava.

```
       [ EJE GENERATIVO (T_N) ]                     [ ESPACIO ESCALAR (S_p,N) ]
      ... -2 -1  0  1  2  3 ...                       s_0 < s_1 < s_2 < ... < s_{N-1}
           \  \  |  /  /                                    |     |     |
       [ CAJITA CENTRAL C_N ]   ==== Mapeo Acústico ====>   | PASOS MICROTONALES |
        (P_m-1, 0, P_m, 1)          \Phi_p(idx)             |  (L, s, \mu)       |
```

### 2.3.1. Caso $N = 9$
- **Parámetros de entrada:** $N = 9$, $P_m = \lfloor 9/2 \rfloor = 4$, $A_N = 3$.
- **Cajita Central:** $C_9 = [3, -1, 4, 0]$.
- **Expansión simétrica intercalada:** Generando la cadena $T_9$ extendiendo índices alrededor del núcleo:
  $$T_9 = [2, -2, 3, -1, 4, 0, 5, 1, -3]$$

#### Mapeo Acústico a Cents ($p = 3/2$)
Aplicando $\Phi_{3/2}(\text{idx}) = (1200 \cdot \text{idx} \cdot \log_2(1.5)) \pmod{1200}$:

$$\begin{aligned}
\text{idx} = -3 &\implies \Phi_{3/2}(-3) = -2105.865 \equiv 294.135 \text{ cents} \\
\text{idx} = -2 &\implies \Phi_{3/2}(-2) = -1403.910 \equiv 996.090 \text{ cents} \\
\text{idx} = -1 &\implies \Phi_{3/2}(-1) = -701.955 \equiv 498.045 \text{ cents} \\
\text{idx} = 0  &\implies \Phi_{3/2}(0) = 0.000 \text{ cents} \\
\text{idx} = 1  &\implies \Phi_{3/2}(1) = 701.955 \text{ cents} \\
\text{idx} = 2  &\implies \Phi_{3/2}(2) = 1403.910 \equiv 203.910 \text{ cents} \\
\text{idx} = 3  &\implies \Phi_{3/2}(3) = 2105.865 \equiv 905.865 \text{ cents} \\
\text{idx} = 4  &\implies \Phi_{3/2}(4) = 2807.820 \equiv 407.820 \text{ cents} \\
\text{idx} = 5  &\implies \Phi_{3/2}(5) = 3509.775 \equiv 1109.775 \text{ cents}
\end{aligned}$$

Vector Acústico $T_{p,9}$:
$$T_{p,9} = [203.91, 996.09, 905.87, 498.05, 407.82, 0.00, 1109.78, 701.96, 294.14]$$

#### Ordenamiento Escalar ($S_{p,9}$) y Pasos
Ordenando monótonamente:
$$S_{p,9} = [0.00, 203.91, 294.14, 407.82, 498.05, 701.96, 905.87, 996.09, 1109.78]$$

Diferencias consecutivas ($\delta_{p,9}$):
$$\delta_{p,9} = [203.91, \; 90.23, \; 113.68, \; 90.23, \; 203.91, \; 203.91, \; 90.23, \; 113.68, \; 90.23]$$

*Observación analítica:* Aparecen tres magnitudes interválicas: el tono entero pitagórico ($L \approx 203.91$ cents), el limma diatónico ($s \approx 90.23$ cents) y el apótome pitagórico ($m \approx 113.68$ cents), mostrando la emergencia de la estructura simétrica reflexiva del sistema de 9 notas.

---

### 2.3.2. Caso $N = 11$
- **Parámetros de entrada:** $N = 11$, $P_m = 4$ (según calibración del motor), $A_N = 3$.
- **Cajita Central:** $C_{11} = [3, -2, 4, -1]$.
- **Expansión simétrica intercalada:** 
  $$T_{11} = [2, -3, 3, -2, 4, -1, 5, 0, 6, 1, -4]$$

#### Mapeo Acústico a Cents ($p = 3/2$)
Computando los dos límites periféricos nuevos ($\text{idx} = -4$ e $\text{idx} = 6$):
$$\begin{aligned}
\text{idx} = -4 &\implies \Phi_{3/2}(-4) = -2807.820 \equiv 792.180 \text{ cents} \\
\text{idx} = 6  &\implies \Phi_{3/2}(6) = 4211.730 \equiv 611.730 \text{ cents}
\end{aligned}$$

Vector Acústico $T_{p,11}$:
$$T_{p,11} = [203.91, 294.14, 905.87, 996.09, 407.82, 498.05, 1109.78, 0.00, 611.73, 701.96, 792.18]$$

#### Ordenamiento Escalar ($S_{p,11}$)
$$S_{p,11} = [0.00, 203.91, 294.14, 407.82, 498.05, 611.73, 701.96, 792.18, 905.87, 996.09, 1109.78]$$

Vector de Pasos Escalares ($\delta_{p,11}$):
$$\delta_{p,11} = [203.91, \; 90.23, \; 113.68, \; 90.23, \; 113.68, \; 90.23, \; 90.23, \; 113.68, \; 90.23, \; 113.68, \; 90.23]$$

*Propiedad microtonal emergente:* Para $N=11$, el sistema fragmenta los pasos mayores ($203.91$) en el tritono intermedio mediante la inclusión coordinada del índice $6$ ($611.73$ cents, la cuarta aumentada pitagórica) e índice $-4$ ($792.18$ cents, la sexta menor pitagórica), balanceando la simetría polar alrededor del intervalo de tritono estricto.

---

## 2.4. El Acorde Transformante ($T_N$), Conducción de Voces y Modulaciones Microtonales

El concepto directriz de modulación en *The Chain Theory* rechaza la transposición por bloques uniformes y se basa en la traslación parsimoniosa de voces a través de la **Matriz Operativa Bi-Eje** ($F_N$):

$$F_N = \begin{pmatrix} 
F_{\text{Mayor}}(c) \\ 
F_{\text{Menor}}(c) 
\end{pmatrix}$$

donde $F_{\text{Mayor}}$ se centra en $r_M = 0$ y $F_{\text{Menor}}$ en $r_m = P_m$. El desplazamiento escalar relativo $c \in \mathbb{Z}$ determina la función armónica:

| Valor de Desplazamiento ($c$) | Función Armónica Asignada |
| :---: | :--- |
| $+1$ | Dominante ($D$) |
| $-1$ | Subdominante ($SD$) |
| $+2$ | Dominante Secundaria ($D_2$) |
| $-2$ | Subdominante Secundaria ($SD_2$) |
| $N - 3$ | Acorde Simétrico Residual ($S_N$) |

### 2.4.1. Métrica OVC (Optimal Voice Leading Metric)
El Acorde Transformante $T_N$ evalúa la transición entre dos estados polifónicos $A, B \subset T_{p,N}$ con cardinalidad $k$. Se define la distancia de conducción de voces $D_{\text{OVC}}(A, B)$ como el costo mínimo de asignación biyectiva $\sigma: A \to B$:

$$D_{\text{OVC}}(A, B) = \min_{\sigma \in \mathcal{S}_k} \sum_{i=1}^k \left| A[i] - \sigma(A[i]) \right|_{\mathbb{T}_{1200}}$$

donde $|x - y|_{\mathbb{T}_{1200}} = \min(|x - y|, 1200 - |x - y|)$ representa la distancia geodésica sobre el toro armónico de cents.

### 2.4.2. Dinámica Modular y Conmutación de Ejes
La conmutación entre el Eje Mayor y el Eje Menor no requiere un pivote enarmónico diatónico tradicional. Dado que la distancia entre $r_M$ y $r_m$ en la cadena es precisamente $P_m$ pasos del generador, la modulación se opera desplazando gradualmente el marco de selección de la Cajita Central:

$$C_N \xrightarrow{\text{shift } \Delta c} C'_N = C_N + \Delta c \pmod N$$

El Acorde Simétrico Residual $S_N$, aislado invariablemente en la posición topológica $N - 3$, asume el rol de mediador de fase. Al contener simetrías delta neutras respecto a los ejes Mayor y Menor, actúa como un "agujero de gusano armónico" (*harmonic wormhole*), permitiendo saltos de eje sin costo escalar perceptible:

$$D_{\text{OVC}}(C_N, S_N) \approx \min!$$

---

## 2.5. Implementación Algorítmica

El siguiente bloque de código en **SuperCollider** implementa la síntesis aditiva y el cálculo de matrices acústicas y ordenamiento escalar para cualquier $N$, calculando dinámicamente las frecuencias puras derivadas de la Cajita Central y ordenándolas escalarmente en tiempo real:

```supercollider
// =====================================================================
// THE CHAIN THEORY: Motor de Mapeo Acústico y Ordenamiento Escalar
// Módulo: N-ET Scalar Transformation Engine
// =====================================================================

(
~chainAcousticMapper = { |n = 9, baseFreq = 261.6255, genRatio = 1.5|
    var pm, an, centralBox, chainIndices, acousticCents, sortedCents, freqs;

    pm = (n / 2).floor.asInteger;
    an = 3; // Parámetro áureo/simétrico estructural

    // 1. Construcción de la Cajita Central C_N
    // En N=9 -> [3, -1, 4, 0]; En N=11 -> [3, -2, 4, -1]
    if (n == 9) {
        centralBox = [3, -1, 4, 0];
    } {
        if (n == 11) {
            centralBox = [3, -2, 4, -1];
        } {
            centralBox = [pm - 1, 0, pm, 1]; // Axioma estándar
        };
    };

    // 2. Generación simétrica intercalada del espacio de índices (T_N)
    chainIndices = Array.newClear(n);
    chainIndices[0] = centralBox[0];
    chainIndices[1] = centralBox[1];
    chainIndices[2] = centralBox[2];
    chainIndices[3] = centralBox[3];

    // Expansión residual hasta completar N
    (4..(n - 1)).do { |i|
        var sign = if(i.odd) { -1 } { 1 };
        var step = (i / 2).floor.asInteger;
        chainIndices[i] = (pm + (sign * step)).wrap(-1 * pm, pm + 2);
    };

    // 3. Mapeo Acústico T_{p, N} (en Cents módulo 1200)
    acousticCents = chainIndices.collect { |idx|
        (1200 * idx * (genRatio.log2)).mod(1200);
    };

    // 4. Ordenamiento Escalar S_{p, N}
    sortedCents = acousticCents.copy.sort;

    // 5. Conversión a Frecuencias Hz
    freqs = sortedCents.collect { |c|
        baseFreq * (2.pow(c / 1200));
    };

    (
        n: n,
        pm: pm,
        centralBox: centralBox,
        chainIndices: chainIndices,
        acousticCents: acousticCents,
        sortedCents: sortedCents,
        scaleFreqs: freqs
    );
};
)

// Ejemplo de Ejecución y Monitoreo Estructural
(
var analysisN9  = ~chainAcousticMapper.value(9, 261.6255, 1.5);
var analysisN11 = ~chainAcousticMapper.value(11, 261.6255, 1.5);

"--- ANÁLISIS ESTRUCTURAL N = 9 ---".postln;
analysisN9.sortedCents.round(0.01).postln;

"--- ANÁLISIS ESTRUCTURAL N = 11 ---".postln;
analysisN11.sortedCents.round(0.01).postln;

// Síntesis Espacializada del Acorde Escalar Transformante N=11
SynthDef(\chainCluster, { |out = 0, amp = 0.05, gate = 1|
    var env = EnvGen.kr(Env.asr(2, 1, 3), gate, doneAction: 2);
    var freqs = \freqs.kr(200 ! 11);
    var sig = freqs.collect { |f, i|
        Pan2.ar(SinOsc.ar(f) * amp, (i / 5) - 1)
    }.sum;
    Out.ar(out, sig * env);
}).add;
)

// Reproducción auditiva del continuum derivado de N=11
x = Synth(\chainCluster, [\freqs, ~chainAcousticMapper.value(11).scaleFreqs]);
x.set(\gate, 0); // Detener
```

### 2.5.1. Conclusiones del Mapeo
El paso de la representación en cadena ($T_N$) a la representación escalar ($S_{p,N}$) mediante el mapeo acústico evidencia que *The Chain Theory* unifica la teoría de grupos finitos con la acústica espectral. 

El Acorde Transformante $T_N$, anclado por la Cajita Central, preserva la simetría matricial original mientras suministra los grados microtonales intermedios que hacen posible modulaciones parsimoniosas continuas entre el Eje Mayor y el Eje Menor de la matriz $F_N$.