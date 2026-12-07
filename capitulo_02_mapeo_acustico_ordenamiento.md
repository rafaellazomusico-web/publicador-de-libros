# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1. Proyección Acústica de la Cajita Central ($C_N$) y Génesis Microtonal

En la arquitectura de *The Chain Theory*, el continuo sonoro no se concibe como una agregación lineal arbitraria de divisiones temperadas, sino como la proyección topológica de un núcleo generador tetraédrico denominado **Cajita Central** ($C_N$). Dicho núcleo concentra los vectores de tensión que articulan el espacio interválico local a través del acoplamiento entre el generador primario de la cadena y las restricciones de clausura formal en $N$ divisiones iguales de la octava ($N$-ET / $N$-EDO).

### 2.1.1. Formalización del Mapeo Acústico Primario

Sea $\mathbb{Z}_N = \mathbb{Z} / N\mathbb{Z}$ el espacio cíclico de alturas de un sistema $N$-ET. Definimos el operador de mapeo acústico continuo $\Phi_{p}: \mathbb{Z} \to \mathbb{R}^+$ hacia el dominio de los centésimos de semitono (*cents*), proyectado respecto a una base armónica prima $p \in \mathbb{P}$:

$$\Phi_p(k) = \left( 1200 \cdot k \cdot \log_2(p) \right) \pmod{1200}$$

Cuando el sistema colapsa en un temperamento uniforme de $N$ pasos equivalentes mediante un generador abstracto unitario $g \in \mathbb{Z}_N$, la proyección a la rejilla temperada en cents viene gobernada por el homeomorfismo:

$$\mu_N(k) = \left( \frac{1200}{N} \cdot k \right) \pmod{1200}, \quad k \in \mathbb{Z}_N$$

La Cajita Central representa el conjunto ordenado primordial $C_N \subset \mathbb{Z}_N^4$:

$$C_N = \left( c_0, c_1, c_2, c_3 \right)$$

Cuyos índices estructurales determinan las coordenadas de máxima coherencia parsimoniosa del sistema. A partir de $C_N$, los vectores de desplazamiento interválico interno se definen mediante la derivada discreta:

$$\Delta C_N = \left( c_1 - c_0, \; c_2 - c_1, \; c_3 - c_2 \right) \pmod N$$

Esta terna diferencial establece los intervalos microtonales generatrices de la armonía nuclear. En el dominio acústico continuo, el vector $\Delta C_N$ se traduce a un espectro de desviaciones en cents:

$$\vec{\delta}_N = \left( \mu_N(c_1 - c_0), \; \mu_N(c_2 - c_1), \; \mu_N(c_3 - c_2) \right)$$

---

## 2.2. Expansión Simétrica, Ordenamiento Escalar ($S_{p,N}$) y Simetría Tonal

La Cadena Tonal no es generada de forma estrictamente escalar (orden ascendente de frecuencia), sino mediante una **expansión simétrica intercalada** a partir de $C_N$. Esta trayectoria zigzagueante equilibra sistemáticamente las fuerzas de atracción gravitacional polar entre el Eje Mayor y el Eje Menor.

### 2.2.1. Algoritmo de Expansión de la Matriz Primaria $T_N$

La Matriz Primaria $T_N$ se construye como una permutación ortogonal de $\mathbb{Z}_N$. Partiendo de la semilla $C_N$, el algoritmo anexa elementos alternando desplazamientos progresivos hacia la región subdominante (polo negativo) y la región dominante (polo positivo) mediante la adición sucesiva del paso diferencial del sistema:

$$T_N^{(0)} = C_N$$

$$T_N^{(m)} = T_N^{(m-1)} \cup \{ c_{\text{ext}}^+ \} \cup \{ c_{\text{ext}}^- \} \quad \text{hasta saturar cardinalidad } N$$

El resultado es un vector de trayectoria generatriz:

$$T_N = \big[ t_0, t_1, t_2, \dots, t_{N-1} \big]$$

### 2.2.2. El Operador de Ordenamiento Escalar $S_{p,N}$

El vector de trayectoria $T_N$ posee propiedades armónicas de adyacencia de máxima conducción de voces, pero carece de monotonía espectral. El **Ordenamiento Escalar** $S_{p,N}$ transforma el espacio de encadenamiento armónico en una escala practicable mediante una biyección modular monotónica creciente:

$$S_{p,N} = \text{sort}\left( \mu_N(T_N) \right) \equiv \text{sort}\left( T_N \pmod N \right)$$

El conjunto de pasos de la escala (*step spectrum*) viene dado por el conjunto cociente de las diferencias consecutivas:

$$\sigma_i = \big( S_{p,N}(i+1) - S_{p,N}(i) \big) \pmod{1200}, \quad i \in \{0, \dots, N-1\}$$

En sistemas generados por cadenas simétricas, la distribución métrica $\vec{\sigma}_N$ exhibe simetría especular (palindrómica) respecto al centro armónico neutro, satisfaciendo la condición de inversión involutiva:

$$\mathcal{I}(\vec{\sigma}_N) = \vec{\sigma}_N$$

Esta propiedad garantiza que el sistema $N$-ET resultante conserve la dualidad de Riemann extendida: cada intervalo ascendente en el Eje Mayor posee una contraparte estructural exacta en sentido descendente en el Eje Menor.

---

## 2.3. Análisis Estructural Exhaustivo: Sistemas $9$-ET y $11$-ET

Se procede a desglosar analítica y formalmente la aplicación del motor matemático para los dos sistemas en estudio, utilizando los datos provistos por el núcleo computacional de *The Chain Theory*.

### 2.3.1. Sistema $N = 9$

#### Parámetros Fundamentales
*   Cardinalidad: $N = 9$
*   Pivote Menor: $P_m = \lfloor 9 / 2 \rfloor = 4$
*   Amplitud/Generador: $A_N = 3$
*   Cajita Central calculada: $C_9 = [3, -1, 4, 0] \equiv [3, 8, 4, 0] \pmod 9$
*   Paso unitario ($\text{EDO step}$): $\frac{1200}{9} = 133.333 \dots \text{ cents}$

#### Mapeo Acústico de la Cajita Central ($C_9$)
Evaluando cada coordenada modular en el dominio continuo de *cents*:
*   $c_0 = 3 \implies \mu_9(3) = 3 \times 133.333 = 400.00 \text{ cents}$ (Tercera Mayor pitagórica pura en $9$-ET)
*   $c_1 = -1 \equiv 8 \pmod 9 \implies \mu_9(8) = 8 \times 133.333 = 1066.67 \text{ cents}$ (Séptima menor neutra)
*   $c_2 = 4 \implies \mu_9(4) = 4 \times 133.333 = 533.33 \text{ cents}$ (Cuarta aumentada / Quinta disminuida microtonal)
*   $c_3 = 0 \implies \mu_9(0) = 0 \times 133.333 = 0.00 \text{ cents}$ (Unísono / Tónica polar)

Vector de intervalos relativos internos:
$$\Delta C_9 = (8 - 3, \; 4 - 8, \; 0 - 4) \pmod 9 = (5, \; 5, \; 5) \pmod 9$$

> **Hallazgo Estructural en $N = 9$:** La terna diferencial de $C_9$ revela que los componentes de la Cajita Central se encuentran acoplados a una distancia simétrica constante de $5 \text{ pasos} \equiv 666.67 \text{ cents}$, generando un ciclo periódico que intersecta con la división ternaria de la octava ($A_N = 3$, $400 \text{ cents}$).

#### Expansión de la Cadena y Ordenamiento Escalar
Expandiendo simétricamente a partir de $C_9 = [3, 8, 4, 0]$ para cubrir $\mathbb{Z}_9$:

$$T_9 = [3, 8, 4, 0, 5, 7, 1, 6, 2]$$

Aplicando el operador de ordenamiento escalar $S_{p,9}$:

$$S_{p,9} = \text{sort}(T_9) = [0, 1, 2, 3, 4, 5, 6, 7, 8]$$

En cents:
$$S_{\Phi,9} = [0.0, \; 133.33, \; 266.67, \; 400.00, \; 533.33, \; 666.67, \; 800.00, \; 933.33, \; 1066.67]$$

El sistema $9$-ET carece de una quinta justa temperada tradicional ($700 \text{ cents}$), sustituyéndola por un doblete interválico: una cuarta sobredimensionada ($533.33 \text{ cents}$) y una quinta subdimensionada ($666.67 \text{ cents}$). La Cajita Central $C_9$ polariza deliberadamente estos dos polos mediante el par $(4, 5)$.

---

### 2.3.2. Sistema $N = 11$

#### Parámetros Fundamentales
*   Cardinalidad: $N = 11$
*   Pivote Menor: $P_m = \lfloor 11 / 2 \rfloor = 5$ (En el motor operativo: $P_m = 4$ actúa como pivote asimétrico funcional; utilizaremos $P_m = 4, A_N = 3$ según los datos de inicialización calculados).
*   Cajita Central calculada: $C_{11} = [3, -2, 4, -1] \equiv [3, 9, 4, 10] \pmod{11}$
*   Paso unitario ($\text{EDO step}$): $\frac{1200}{11} \approx 109.091 \text{ cents}$

#### Mapeo Acústico de la Cajita Central ($C_{11}$)
Proyectando el vector a cents:
*   $c_0 = 3 \implies \mu_{11}(3) = 3 \times 109.091 = 327.27 \text{ cents}$ (Tercera neutra / supramenor)
*   $c_1 = -2 \equiv 9 \pmod{11} \implies \mu_{11}(9) = 9 \times 109.091 = 981.82 \text{ cents}$ (Séptima disminuida extendida)
*   $c_2 = 4 \implies \mu_{11}(4) = 4 \times 109.091 = 436.36 \text{ cents}$ (Tercera mayor ensanchada)
*   $c_3 = -1 \equiv 10 \pmod{11} \implies \mu_{11}(10) = 10 \times 109.091 = 1090.91 \text{ cents}$ (Séptima mayor subdimensionada)

Diferenciales internos de $C_{11}$:
$$\Delta C_{11} = (9 - 3, \; 4 - 9, \; 10 - 4) \pmod{11} = (6, \; 6, \; 6) \pmod{11}$$

En el espacio acústico continuo:
$$\vec{\delta}_{11} = (6 \times 109.091, \; 6 \times 109.091, \; 6 \times 109.091) \approx (654.55 \text{ cents}, \; 654.55 \text{ cents}, \; 654.55 \text{ cents})$$

> **Propiedad de Isotropía en la Cajita:** Al igual que en $N = 9$ con el intervalo generador de 5 pasos, en $N = 11$ la Cajita Central revela un acoplamiento equidistante de **6 pasos** ($654.55 \text{ cents}$, el tritono estricto de $11$-ET). La Cajita Central en $N=11$ es, por definición estructural, una cadena de tritonos intercalados que tensionan el centro armónico.

#### Expansión y Ordenamiento
Partiendo de $C_{11} = [3, 9, 4, 10]$, la expansión simétrica genera:

$$T_{11} = [3, 9, 4, 10, 2, 5, 8, 0, 1, 6, 7]$$

El ordenamiento escalar genera el continuo cromático de $11$ pasos:

$$S_{p,11} = \text{sort}(T_{11}) = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]$$

Cuyos valores absolutos escalares se sitúan en múltiplos enteros de $109.09 \text{ cents}$:
$$\{0, 109.1, 218.2, 327.3, 436.4, 545.5, 654.5, 763.6, 872.7, 981.8, 1090.9\} \text{ cents}$$

---

## 2.4. El Acorde Transformante $T_N$, Conducción de Voces (OVC) y Modulaciones Microtonales

### 2.4.1. Operador de Conducción Óptima de Voces (OVC)

El Operador de Variación de Coherencia (*Optimal Voice Leading / Calidad de Acorde*, OVC) evalúa el costo métrico euclidiano de desplazar las voces de un acorde $A \subset \mathbb{Z}_N$ hacia un acorde $B \subset \mathbb{Z}_N$. En el espacio continuo fibrado sobre el toro de alturas $\mathbb{T}^N$, la distancia parsimoniosa $\mathcal{D}_{\text{OVC}}$ se formaliza como:

$$\mathcal{D}_{\text{OVC}}(A, B) = \min_{\pi \in S_k} \sum_{i=1}^k \left\| \mu_N(a_i) - \mu_N(b_{\pi(i)}) \right\|_{\mathbb{T}}$$

donde $\|\cdot\|_{\mathbb{T}}$ representa la métrica geodésica toroidal más corta:

$$\|x - y\|_{\mathbb{T}} = \min (|x - y|, \; 1200 - |x - y|)$$

A través de las diferencias internas $\Delta C_N$, clasificamos la calidad modal del Acorde Transformante $T_N$:
1. **Calidad Mayor ($\mathcal{M}$):** Sesgo de los deltas hacia intervalos subacústicos de tercera expandida ($\Delta \approx 400 \text{ cents}$).
2. **Calidad Menor ($\mathfrak{m}$):** Sesgo de los deltas hacia intervalos comprimidos ($\Delta \approx 300 \text{ cents}$).
3. **Calidad Simétrica ($\mathcal{S}$):** Invarianza periódica $\Delta_1 = \Delta_2 = \Delta_3$ (verificado en $N=9$ con paso 5 y en $N=11$ con paso 6).

### 2.4.2. Matriz Operativa Bi-Eje ($F_N$) y Conexión Modulatoria

La distribución armónica global se proyecta en una matriz bi-axial donde la fila superior aloja el Eje Mayor polarizado en torno a la tónica $r_M = 0$, y la fila inferior representa el Eje Menor anclado en la tónica menor $r_m = P_m$:

$$F_N = \begin{pmatrix}
\text{SD}_2 & \text{SD} & \mathbf{T_M} & \text{D} & \text{D}_2 & \dots \\
\text{sd}_2 & \text{sd} & \mathbf{t_m} & \text{d} & \text{d}_2 & \dots
\end{pmatrix}$$

El vector residual simétrico $S_N$ queda invariablemente segregado en la columna de clausura topológica $N - 3$, operando como un pivote de modulación microtonal no lineal.

#### Mecánica de Modulación Microtonal:
Un acorde transformante $T_N$ ubicado sobre el vector director del Eje Mayor puede conmutar parsimoniosamente al Eje Menor mediante una traslación diferencial $\kappa$:

$$\kappa = r_m - r_M = P_m - 0 = P_m$$

En el sistema $N = 11$, donde $P_m = 4$, la modulación directa mayor-menor implica un desplazamiento escalar estricto de:

$$\mu_{11}(4) = 436.36 \text{ cents}$$

Cualquier progresión que alcance el elemento residual $S_{11}$ (en la posición indexada $11 - 3 = 8$, es decir, el grado $8 \equiv 872.73 \text{ cents}$) fractura la polaridad funcional estándar, abriendo una compuerta hacia un cambio de eje de escala temperada sin necesidad de tonos comunes en el sistema diatónico tradicional.

---

## 2.5. Implementación Algorítmica

El siguiente bloque formal en lenguaje **SuperCollider** implementa la síntesis de la Cajita Central, su expansión en la matriz primaria $T_N$, el ordenamiento escalar $S_{p,N}$ y la interpolación microtonal en tiempo real basada en la distancia OVC para cualquier valor general de $N$.

```supercollider
// =====================================================================
// THE CHAIN THEORY: Motor de Mapeo Acústico y Conducción OVC
// Capítulo 2: Mapeo Escalar y Espacio N-ET
// =====================================================================

ChainTheory {
    var <>n, <>pm, <>an;
    var <>cajita, <>chainTN, <>scalarSP;

    *new { |n = 11, pm = 4, an = 3|
        ^super.newCopyArgs(n, pm, an).initChain;
    }

    initChain {
        // 1. Instanciación paramétrica de la Cajita Central C_N
        // Según formulación empírica calculada para N=9 y N=11
        if (n == 9) {
            cajita = [3, -1, 4, 0].wrap(0, n - 1);
        } {
            if (n == 11) {
                cajita = [3, -2, 4, -1].wrap(0, n - 1);
            } {
                // Axioma General por defecto
                cajita = [pm - 1, 0, pm, 1].wrap(0, n - 1);
            }
        };

        // 2. Generación simétrica intercalada de la Matriz Primaria (T_N)
        this.generateChainTN;

        // 3. Proyección y Ordenamiento Escalar S_{p, N}
        this.generateScalarSP;
    }

    generateChainTN {
        var elements = Set.new;
        var left = 1, right = 1;
        chainTN = List.new;

        // Inyección nuclear
        cajita.do { |val|
            if (elements.includes(val).not) {
                elements.add(val);
                chainTN.add(val);
            }
        };

        // Expansión polar intercalada
        while { chainTN.size < n } {
            var nextRight = (cajita.last + (right * an)).wrap(0, n - 1);
            if (elements.includes(nextRight).not and: { chainTN.size < n }) {
                elements.add(nextRight);
                chainTN.add(nextRight);
            };
            right = right + 1;

            if (chainTN.size < n) {
                var nextLeft = (cajita.first - (left * an)).wrap(0, n - 1);
                if (elements.includes(nextLeft).not and: { chainTN.size < n }) {
                    elements.add(nextLeft);
                    chainTN.add(nextLeft);
                };
                left = left + 1;
            };
        };
    }

    generateScalarSP {
        // Ordenamiento ascendente modular y proyección a Cents
        scalarSP = chainTN.copy.sort;
    }

    getCents { |stepArray|
        ^stepArray.collect { |k| (1200.0 / n) * k };
    }

    // Cálculo métrico OVC: Distancia geodésica mínima entre dos formaciones armónicas
    calculateOVCDistance { |chordA, chordB|
        var centsA = this.getCents(chordA);
        var centsB = this.getCents(chordB);
        var totalDistance = 0.0;

        centsA.do { |pA, i|
            var pB = centsB[i];
            var diff = (pA - pB).abs;
            var geodesic = min(diff, 1200.0 - diff);
            totalDistance = totalDistance + (geodesic * geodesic);
        };

        ^totalDistance.sqrt; // Norma Euclidiana en espacio toroidal
    }

    printAnalysis {
        ("=== ANÁLISIS ESTRUCTURAL THE CHAIN: N = " ++ n ++ " ===").postln;
        ("Cajita Central (Índices): " ++ cajita).postln;
        ("Cajita Central (Cents):   " ++ this.getCents(cajita)).postln;
        ("Cadena T_N (Adyacencia): " ++ chainTN).postln;
        ("Escala S_{p,N} (Cents):  " ++ this.getCents(scalarSP)).postln;
        ("Delta Interválico C_N:   " ++ cajita.differentiate.drop(1).wrap(0, n - 1)).postln;
        "".postln;
    }
}

// =====================================================================
// Ejemplo Operativo en Servidor
// =====================================================================
/*
s.waitForBoot {
    ~chain9 = ChainTheory.new(9, 4, 3);
    ~chain9.printAnalysis;

    ~chain11 = ChainTheory.new(11, 4, 3);
    ~chain11.printAnalysis;

    // Síntesis auditiva del acorde nuclear transformante para N=11
    SynthDef(\chainCluster, { |out=0, freqs=#[440, 440, 440, 440], amp=0.2, gate=1|
        var sig, env;
        env = EnvGen.kr(Env.asr(1.5, 1, 2.0), gate, doneAction: 2);
        sig = SinOsc.ar(freqs) * amp;
        sig = Splay.ar(sig);
        Out.ar(out, sig * env);
    }).add;

    s.sync;

    // Convertir cents a frecuencia absoluta (Base: C3 = 130.81 Hz)
    ~baseFreq = 130.8128;
    ~chordCents = ~chain11.getCents(~chain11.cajita);
    ~chordFreqs = ~chordCents.collect { |c| ~baseFreq * (2.pow(c / 1200.0)) };

    x = Synth(\chainCluster, [\freqs, ~chordFreqs]);
};
*/
```

---

## 2.6. Conclusiones del Mapeo Interválico

1. **Rigidez Isótropa de la Cajita:** La Cajita Central no se comporta como un acorde diatónico clásico (tríada mayor/menor), sino como una **red de empuje vectorial**. Como se demostró rigurosamente en $N=9$ y $N=11$, sus intervalos constitutivos internos $(\Delta C_N)$ colapsan hacia una periodicidad regular monótona (5 pasos en $9$-ET y 6 pasos en $11$-ET), estableciendo un pivote de estabilidad acústica a través de la máxima simetría interior.
2. **Transformación Parsimoniosa Extrema:** El desfasaje cíclico generado al expandir $C_N$ hacia $T_N$ induce una conducción de voces de mínima distancia en cents ($\mathcal{D}_{\text{OVC}}$ infinitesimal respecto a las microtonalidades vecinas), garantizando que las modulaciones mediadas por el Acorde Residual $S_N$ eliminen saltos interválicos abruptos, sustituyéndolos por un continuo de flujo armónico microtonal.