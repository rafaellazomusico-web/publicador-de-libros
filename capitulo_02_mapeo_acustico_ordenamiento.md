# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Fundamentación del Mapeo Acústico e Intervalos Microtonales

En el marco de *The Chain Theory*, la matriz primaria $T_N$ no se concibe como una abstracción combinatoria aislada, sino como un operador de proyección morfológica entre el dominio de índices discretos de generación armónica y el continuo psicoacústico de las alturas. 

Para derivar un espacio microtonal a partir de un sistema de $N$ elementos generados por un factor acústico $p \in \mathbb{R}^+$ (comúnmente la quinta pura $p = 3/2$, o bien generadores no temperados como el armónico 7 o aproximaciones de temperamentos mesotónicos), definimos la función de mapeo acústico continuo $\mu_p: \mathbb{Z} \to [0, 1200)$ mediante la ecuación:

$$\mu_p(\text{idx}) = (1200 \cdot \text{idx} \cdot \log_2(p)) \pmod{1200}$$

La colección discreta de alturas resultantes para la matriz $T_N$ se denota mediante el conjunto proyectado $T_{p,N}$:

$$T_{p,N} = \{ \mu_p(k) \mid k \in T_N \}$$

### La Cajita Central $C_N$ como Núcleo Generador

El núcleo topológico del sistema reside en la **Cajita Central** $C_N$. Esta subestructura tetracordal o cuádrupla de índices contiene los vectores directores a partir de los cuales se propagan las tensiones acústicas hacia la periferia de la cadena tonal. Matemáticamente, definimos la Cajita Central como:

$$C_N = \left( c_1, c_2, c_3, c_4 \right)$$

cuyos índices, según los datos operacionales de nuestro motor para sistemas expandidos, adoptan configuraciones dependientes de la paridad y del pivote simétrico $P_m$:

*   Para $N=9$: $C_9 = [3, -1, 4, 0]$ con $P_m = 4$ y parámetro axial $A_N = 3$.
*   Para $N=11$: $C_{11} = [3, -2, 4, -1]$ con $P_m = 4$ y parámetro axial $A_N = 3$.

La densidad microtonal interna de $C_N$ está determinada por los deltas intervalares acústicos inter-índice:

$$\Delta_{ij}(p) = |\mu_p(c_i) - \mu_p(c_j)| \pmod{1200}$$

Cuando se proyecta sobre el generador de quinta justa ($p = 3/2$, donde $1200 \log_2(3/2) \approx 701.955$ cents), los deltas de $C_N$ establecen no solo consonancias por terceras y quintas pitagóricas, sino intervalos microtonales críticos (comas sintónicas y pitagóricas, según el orden del ciclo) que dictan la cualidad armónica a través del Operador de Clasificación de Voces (OVC).

---

## 2.2 Ordenamiento Escalar ($S_{p,N}$) y Simetría de la Cadena

El conjunto proyectado $T_{p,N}$ se encuentra indexado en el *orden de generación cíclica* (espacio de quintas/generadores). Para convertir este espacio armónico en un espacio melódico navegable de grados de paso, se formaliza el operador de ordenamiento escalar:

$$S_{p,N} = \text{sort}(T_{p,N}) = \left( s_0, s_1, s_2, \dots, s_{N-1} \right)$$

sujeto a la restricción canónica de orden de alturas:

$$0 \le s_0 < s_1 < s_2 < \dots < s_{N-1} < 1200$$

### Espectro de Pasos Intervalares y Grados de Paso

El vector de pasos inter-grados (step-interval vector) de la escala microtonal generada se define como:

$$\sigma_i = \begin{cases} 
s_{i+1} - s_i & \text{para } 0 \le i < N-1 \\
(1200 + s_0) - s_{N-1} & \text{para } i = N-1 
\end{cases}$$

De acuerdo con el Teorema de los Tres Intervalos (conjetura de Steinhaus/Duenas-Sós), toda partición del círculo cromático mediada por una rotación uniforme $k \cdot \theta \pmod 1$ genera a lo sumo tres amplitudes de paso distintas:

$$\text{Card}(\{ \sigma_i \mid 0 \le i < N \}) \le 3$$

En el contexto de *The Chain Theory*, estas amplitudes se descomponen estructuralmente en:
1.  **Pasos Diatónicos ($L$):** Saltos intervalares correspondientes a tonos mayores o pseudotonos.
2.  **Pasos Cromáticos ($s$):** Semitonos y micro-intervalos de transición.
3.  **Comas de Clausura Residual ($\epsilon$):** Grados microtonales de paso generados por la asimetría en el corte de la cadena cíclica en sistemas $N$-ET incompletos.

La simetría quiral de la cadena se conserva si y solo si la secuencia de intervalos $\{\sigma_i\}$ manifiesta un palíndromo formal respecto al eje dictado por la Cajita Central, reflejando de forma unívoca la paridad axial mayor-menor del sistema.

---

## 2.3 Análisis Estructural Exhaustivo: Casos $N = 9$ y $N = 11$

A continuación, se desarrolla paso a paso el cálculo de la cadena tonal, su Cajita Central y el comportamiento acústico bajo el generador pitagórico canónico $p = 3/2$ ($\theta \approx 701.955$ cents) para los sistemas provistos por el motor.

### Caso 1: Sistema $N = 9$

*   **Parámetros:** $P_m = 4$, $A_N = 3$.
*   **Cajita Central calculada:** $C_9 = [3, -1, 4, 0]$.

La cadena primaria de índices, distribuida simétricamente alrededor del pivote de la Cajita Central, adopta la configuración vectorial:

$$T_9 = \left( -2, -1, 0, 1, 2, 3, 4, 5, 6 \right)$$

Nótese que los cuatro elementos de $C_9 = [3, -1, 4, 0]$ contienen la disyunción entre el subsistema inferior negativo $[-1, 0]$ y el subsistema superior positivo $[3, 4]$.

```
                      CAJITA CENTRAL C_9
                     ┌──────────────────┐
  -2    -1      0    │  3   -1   4   0  │   1     2     5     6
 ───┼─────┼──────┼───┴──────┼────┼───┼──┴───┼─────┼─────┼─────┼───
   SD2   SD      T          [Núcleo]        D    D2   (Res) (Ext)
```

#### Mapeo a Cents ($T_{3/2, 9}$)

Evaluando $\mu_{3/2}(\text{idx}) = (1200 \cdot \text{idx} \cdot \log_2(1.5)) \pmod{1200}$:

| Índice ($\text{idx}$) | Cálculo Exacto (Cents) | Cents Normalizados | Grado Asignado |
| :--- | :--- | :--- | :--- |
| **$-2$** | $-1403.910 \pmod{1200}$ | $996.090$ | $B\flat$ (Subdominante secundaria $SD_2$) |
| **$-1$** | $-701.955 \pmod{1200}$ | $498.045$ | $F$ (Subdominante $SD$) |
| **$0$** | $0.000$ | $0.000$ | $C$ (Tónica Mayor $T_M$) |
| **$1$** | $701.955$ | $701.955$ | $G$ (Dominante $D$) |
| **$2$** | $1403.910 \pmod{1200}$ | $203.910$ | $D$ (Dominante secundaria $D_2$) |
| **$3$** | $2105.865 \pmod{1200}$ | $905.865$ | $A$ ($C_9$ vector) |
| **$4$** | $2807.820 \pmod{1200}$ | $407.820$ | $E$ (Tónica Menor $T_m$ / $C_9$ vector) |
| **$5$** | $3509.775 \pmod{1200}$ | $1109.775$ | $B$ |
| **$6$** | $4211.730 \pmod{1200}$ | $611.730$ | $F\sharp$ (Acorde Simétrico Residual $S_9$, pos. $N-3 = 6$) |

#### Ordenamiento Escalar ($S_{3/2, 9}$)

Ordenando $T_{3/2, 9}$ de menor a mayor:

$$S_{3/2, 9} = (0.000, 203.910, 407.820, 498.045, 611.730, 701.955, 905.865, 996.090, 1109.775)$$

Vector de pasos intervalares $\sigma^{(9)}$:
*   $\sigma_0 = 203.910 - 0.000 = 203.910$ (Tono Mayor, $9/8$)
*   $\sigma_1 = 407.820 - 203.910 = 203.910$ (Tono Mayor, $9/8$)
*   $\sigma_2 = 498.045 - 407.820 = 90.225$ (Limma pitagórica, $256/243$)
*   $\sigma_3 = 611.730 - 498.045 = 113.685$ (Apotomé pitagórica, $2187/2048$)
*   $\sigma_4 = 701.955 - 611.730 = 90.225$ (Limma pitagórica)
*   $\sigma_5 = 905.865 - 701.955 = 203.910$ (Tono Mayor)
*   $\sigma_6 = 996.090 - 905.865 = 90.225$ (Limma pitagórica)
*   $\sigma_7 = 1109.775 - 996.090 = 113.685$ (Apotomé pitagórica)
*   $\sigma_8 = (1200 + 0.000) - 1109.775 = 90.225$ (Limma pitagórica)

El sistema genera una escala nonatónica no isócrona altamente estructurada, compuesta por 3 pasos de tono ($203.91$ cents), 4 pasos de limma ($90.23$ cents) y 2 pasos de apotomé ($113.69$ cents).

---

### Caso 2: Sistema $N = 11$

*   **Parámetros:** $P_m = 4$, $A_N = 3$.
*   **Cajita Central calculada:** $C_{11} = [3, -2, 4, -1]$.

Para $N = 11$, la expansión axial genera una extensión hacia el dominio subdominante negativo mayor, produciendo el vector de índices:

$$T_{11} = \left( -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7 \right)$$

En esta configuración, la Cajita Central se ha desplazado dinámicamente a $[3, -2, 4, -1]$. Observamos que la diferencia interna entre los pares conjugados revela:
$$3 - (-2) = 5, \quad 4 - (-1) = 5$$
El intervalo inter-índice es invariante e igual a 5 generadores (lo que equivale a un intervalo de tercera mayor pitagórica descendente, o bien cuarta justa compuesta).

```
                      CAJITA CENTRAL C_11
                     ┌────────────────────┐
  -3   [-2      -1]  │  3   -2    4   -1  │   0     1     2     5     6     7
 ───┼────┼───────┼───┴──────┼─────┼────┼──┴───┼─────┼─────┼─────┼─────┼─────┼───
  SD3  [SD2     SD]         [Núcleo]          T     D    D2    D3    (S11) (Ext)
```

#### Mapeo a Cents ($T_{3/2, 11}$)

Añadiendo los nuevos extremos generadores a los ya calculados en $N=9$:

*   $\mu_{3/2}(-3) = -2105.865 \pmod{1200} = 294.135$ cents ($E\flat$, Subdominante terciaria $SD_3$)
*   $\mu_{3/2}(7) = 4913.685 \pmod{1200} = 113.685$ cents ($C\sharp$)

#### Ordenamiento Escalar ($S_{3/2, 11}$)

Ordenando los 11 valores generados:

$$S_{3/2, 11} = (0.000, 113.685, 203.910, 294.135, 407.820, 498.045, 611.730, 701.955, 905.865, 996.090, 1109.775)$$

Vector de pasos intervalares $\sigma^{(11)}$:
*   $\sigma_0 = 113.685 - 0.000 = 113.685$ ($s_A$, Apotomé)
*   $\sigma_1 = 203.910 - 113.685 = 90.225$ ($s_L$, Limma)
*   $\sigma_2 = 294.135 - 203.910 = 90.225$ ($s_L$, Limma)
*   $\sigma_3 = 407.820 - 294.135 = 113.685$ ($s_A$, Apotomé)
*   $\sigma_4 = 498.045 - 407.820 = 90.225$ ($s_L$, Limma)
*   $\sigma_5 = 611.730 - 498.045 = 113.685$ ($s_A$, Apotomé)
*   $\sigma_6 = 701.955 - 611.730 = 90.225$ ($s_L$, Limma)
*   $\sigma_7 = 905.865 - 701.955 = 203.910$ ($L$, Tono Mayor)
*   $\sigma_8 = 996.090 - 905.865 = 90.225$ ($s_L$, Limma)
*   $\sigma_9 = 1109.775 - 996.090 = 113.685$ ($s_A$, Apotomé)
*   $\sigma_{10} = (1200 + 0.000) - 1109.775 = 90.225$ ($s_L$, Limma)

#### Análisis Comparativo y Fenómeno de Compresión

Al pasar de $N = 9$ a $N = 11$, el número de tonos enteros mayores ($L = 203.91$ cents) se comprime drásticamente de 3 a 1, mientras que los pasos de apotomé ($113.69$ cents) aumentan de 2 a 4 y las limmas ($90.23$ cents) se consolidan en 6. La Cajita Central $C_{11} = [3, -2, 4, -1]$ actúa absorbiendo las discontinuidades de frontera y distribuyendo micro-intervalos de semitono que posibilitan una subdivisión casi equitativa del espacio interválico sin perder la coherencia de la afinación justa/pitagórica subyacente.

---

## 2.4 El Acorde Transformante $T_N$, Conducción de Voces y Modulaciones Microtonales

### Matriz Bi-Eje Operativa ($F_N$)

La estructura funcional de los sistemas se articula a través de la **Matriz Operativa Bi-Eje** ($F_N$), donde la fila superior proyecta el Eje Mayor anclado en la Tónica Mayor $r_M = 0$, y la fila inferior proyecta el Eje Menor centrado en $r_m = P_m = 4$.

Para $N = 11$, la matriz se estructura operativamente mediante los desplazamientos $c \in \{-2, -1, 0, +1, +2\}$:

$$F_{11} = \begin{pmatrix} 
\text{Eje Mayor } (r_M = 0): & SD_2\,(-2) & SD\,(-1) & T_M\,(0) & D\,(+1) & D_2\,(+2) \\
\text{Eje Menor } (r_m = 4): & sd_2\,(2) & sd\,(3) & T_m\,(4) & d\,(5) & d_2\,(6)
\end{pmatrix}$$

El elemento simétrico residual queda aislado rigurosamente en la posición teórica $N - 3$:

$$S_{11} = T_{11}(11 - 3) = T_{11}(8) \implies \text{Índice } 5 \text{ de la expansión}$$

### Dinámica del Acorde Transformante ($T_N$) y Operador OVC

El **Acorde Transformante** $T_N$ se define como la entidad armónica resultante de mapear linealmente los cuatro vértices de la Cajita Central a través de la matriz de coeficientes de transformación microtonal:

$$T_N = \mu_p(C_N) \pmod{1200}$$

Para $N = 11$:

$$T_{11} = \mu_p([3, -2, 4, -1]) = [905.865, 996.090, 407.820, 498.045] \text{ cents}$$

Reordenando en forma de tetracorde cerrado:

$$\overline{T}_{11} = [407.820,\, 498.045,\, 905.865,\, 996.090]$$

Calculando las diferencias adyacentes de este acorde:
*   $\Delta_1 = 498.045 - 407.820 = 90.225$ cents (Limma)
*   $\Delta_2 = 905.865 - 498.045 = 407.820$ cents (Tercera Mayor pitagórica)
*   $\Delta_3 = 996.090 - 905.865 = 90.225$ cents (Limma)

El **Operador de Clasificación de Voces (OVC)** asigna a este acorde una topología de tipo **Simétrico Bifocal**:

$$\text{OVC}(T_{11}) = \mathbf{Sym}(90.225, 407.820, 90.225)$$

Esta simetría interválica otorga al Acorde Transformante una propiedad cinemática única dentro del espacio de alturas: posee parsimonia de conducción de voces de distancia mínima ($L_1 \le 1$ coma) tanto hacia la tríada de Tónica Mayor $T_M = \{0, 4, 1\}$ como hacia la Tónica Menor $T_m = \{4, 1, 5\}$.

### Modulación Microtonal Bi-Axial

La transición entre el Eje Mayor y el Eje Menor no requiere un salto abrupto de afinación ni una modulación tradicional por progresión de quintas; se efectúa a través de una reconfiguración interna de $T_N$. 

Al ser $T_N$ el contenedor directo de la Cajita Central, una micro-conducción de voces parsimoniosa (Voice Leading Smoothness):

$$\vec{v} = (\delta_1, \delta_2, \delta_3, \delta_4) \quad \text{donde } |\delta_i| \approx 21.5 \text{ cents (Coma Sintónica)}$$

permite colapsar el intervalo de apotomé ($113.69$ cents) en una limma ($90.23$ cents). De este modo, la función de Tónica Mayor ($0$ cents) muta suavemente a la Tónica Menor ($407.82$ cents), logrando modulaciones microtonales directas entre polos opuestos de la matriz $F_N$ mediante vectores de paso que minimizan el esfuerzo motriz acústico dentro de cualquier espacio temperado $N$-ET.

---

## 2.5 Implementación Algorítmica: Motor de Afinación y Mapeo en SuperCollider

El siguiente programa en SuperCollider implementa la síntesis de la Cajita Central, el mapeo acústico continuo y el ordenamiento escalar para los sistemas $N=9$ y $N=11$.

```supercollider
// =====================================================================
// THE CHAIN THEORY: Motor de Mapeo Acústico y Conducción Escalar
// Módulo: Expansión N-ET, Cajita Central y Síntesis Microtonal
// =====================================================================

(
s.waitForBoot({
    var calculateChain, printScaleAnalysis;

    // Función constructora del sistema The Chain Theory
    calculateChain = { |n, p_ratio, centralBox, pm, an|
        var indices, acousticCents, sortedScale, stepIntervals, transChord;

        // 1. Generación de índices centrados simétricamente
        var minIdx = 0 - (pm - 1 + if(n % 2 == 0, 0, 1));
        indices = Array.fill(n, { |i| minIdx + i });

        // 2. Mapeo Acústico continuo (cents)
        acousticCents = indices.collect({ |idx|
            (1200 * idx * (p_ratio.log2)).mod(1200);
        });

        // 3. Ordenamiento Escalar Sp,N
        sortedScale = acousticCents.copy.sort;

        // 4. Vector de pasos interválicos (Step-Interval Vector)
        stepIntervals = Array.fill(n, { |i|
            if(i < (n - 1), {
                sortedScale[i + 1] - sortedScale[i];
            }, {
                (1200 + sortedScale[0]) - sortedScale[n - 1];
            });
        });

        // 5. Acorde Transformante a partir de Cajita Central
        transChord = centralBox.collect({ |idx|
            (1200 * idx * (p_ratio.log2)).mod(1200);
        }).sort;

        (
            n: n,
            pm: pm,
            an: an,
            cajita: centralBox,
            indices: indices,
            centsMap: acousticCents,
            scale: sortedScale,
            steps: stepIntervals,
            tChord: transChord
        );
    };

    // Formateador y analizador de salida de terminal
    printScaleAnalysis = { |data|
        ("=======================================================").postln;
        ("ANÁLISIS ESTRUCTURAL DE LA CADENA N =" + data.n).postln;
        ("P_m =" + data.pm + "| A_N =" + data.an).postln;
        ("Cajita Central C_N:" + data.cajita).postln;
        ("-------------------------------------------------------").postln;
        ("Cadena de Índices:" + data.indices).postln;
        ("Escala Ordenada S_{p,N} (Cents):").postln;
        data.scale.do({ |c, i|
            postf("  Grado %2: %7.3f cents\n", i, c);
        });
        ("-------------------------------------------------------").postln;
        ("Vector de Pasos Interválicos (Steps):").postln;
        data.steps.do({ |s, i|
            postf("  Delta sigma_%2: %7.3f cents\n", i, s);
        });
        ("-------------------------------------------------------").postln;
        ("Acorde Transformante T_N (Ordenado):" + data.tChord.round(0.001)).postln;
        ("=======================================================\n").postln;
    };

    // Ejecución para N = 9 y N = 11 usando p = 3/2 (Quinta pura)
    ~data9 = calculateChain.value(9, 1.5, [3, -1, 4, 0], 4, 3);
    ~data11 = calculateChain.value(11, 1.5, [3, -2, 4, -1], 4, 3);

    printScaleAnalysis.value(~data9);
    printScaleAnalysis.value(~data11);

    // SynthDef para audición del Acorde Transformante T_N
    SynthDef(\chainVoiceLeading, { |out=0, freqs=#[440, 440, 440, 440], amp=0.15, gate=1, att=0.5, rel=3|
        var sig, env;
        env = EnvGen.kr(Env.asr(att, 1, rel), gate, doneAction: 2);
        sig = Mix.ar(SinOsc.ar(freqs) * 0.25);
        sig = sig * env * amp;
        sig = Pan2.ar(sig, 0);
        Out.ar(out, sig);
    }).add;

    s.sync;

    // Rutina de demostración sonora: Transición auditiva del Acorde Transformante
    Routine({
        var baseFreq = 261.625565; // C4 base
        var freqs11;

        // Conversión de cents a Hz
        freqs11 = ~data11.tChord.collect({ |cents|
            baseFreq * (2.pow(cents / 1200));
        });

        ("Sonificando Acorde Transformante T_11...").postln;
        x = Synth(\chainVoiceLeading, [\freqs, freqs11, \amp, 0.2]);
        3.wait;
        x.set(\gate, 0);
        1.wait;
        ("Demostración algorítmica finalizada.").postln;
    }).play;
});
)
```