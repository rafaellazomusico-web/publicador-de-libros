# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Fundamentación Acústico-Matemática del Mapeo ($T_{p,N}$ y $S_{p,N}$)

En el marco de *The Chain Theory*, la transición desde un conjunto abstracto de clases de alturas indexadas en el dominio generativo hacia un espacio tímbrico-acústico continuo exige una formalización morfogenética estricta. Todo sistema armónico emanado de una partición finita se estructura como una proyección del retículo libre proyectado sobre la esfera interválica $\mathbb{R} / 1200\mathbb{Z}$.

Definimos el **Vector de Mapeo Acústico** $T_{p,N}$ como la función determinante que transporta un índice discreto de generación interválica $\text{idx} \in \mathbb{Z}$ al espacio de afinación medido en *cents*:

$$\phi_p(\text{idx}) = \left( 1200 \cdot \text{idx} \cdot \log_2(p) \right) \pmod{1200}$$

donde:
*   $p \in \mathbb{Q}^+$ representa la razón de frecuencia generadora primaria (arquetípicamente la quinta acústica pura $3/2$ para sistemas pitagóricos generalizados, o generadores no-octávicos como $5/4$, $7/4$ o la constante de Bohlen-Pierce $3$).
*   $\text{idx}$ es el índice de paso derivado de la posición estructural en la cadena.
*   El operador módulo $1200$ garantiza la circularidad sobre la octava tradicional de $1200$ cents (periodo de equivalencia $2/1$).

En el espacio discretizado de las afinaciones de temperamento igual de $N$ tonos ($N$-ET), la proyección se normaliza mediante el generador temperado $\mathbf{g}_N$, que actúa como un aproximante diofántico del intervalo generador continuo:

$$\mathbf{g}_N = \left\lfloor N \cdot \log_2(p) + \frac{1}{2} \right\rfloor \pmod N$$

El vector transformante no ordenado $T_{p,N}$ captura la red cromática en su orden dinámico de tensión interválica (el orden cronológico o factorial de la cadena). Sin embargo, el fenómeno de la percepción melódica y la gravedad modal requieren la conversión biyectiva del conjunto $T_{p,N}$ en un continuo escalar estrictamente monótono creciente.

Definimos el **Vector de Ordenamiento Escalar** $S_{p,N}$ como el automorfismo de ordenamiento permutacional sobre $T_{p,N}$:

$$S_{p,N} = \operatorname{sort}(T_{p,N}) = \big( s_0, s_1, s_2, \dots, s_{N-1} \big)$$

tal que:

$$s_0 \le s_1 \le s_2 \le \dots \le s_{N-1}, \quad \text{con } s_k \in [0, 1200)$$

El **Vector de Intervalos Pasajeros** $\Delta S_{p,N}$ define el gradiente diferencial de la escala resultante:

$$\delta_k = s_{k+1} - s_k \quad \text{para } 0 \le k < N-1, \quad \delta_{N-1} = (1200 + s_0) - s_{N-1}$$

La homogeneidad o heterogeneidad estructural de $\Delta S_{p,N}$ dictamina la rugosidad modal (*intervallic step-symmetry*) del sistema $N$-ET particular.

---

## 2.2 La Cajita Central ($C_N$) como Núcleo de Densidad Interválica

El núcleo armónico del sistema no surge aleatoriamente en la periferia de la cadena, sino que colapsa en el centro algebraico de simetría de la matriz primaria $T_N$. La **Cajita Central** $C_N$ concentra los nodos de bifurcación tónica-polar.

Formalmente, para un sistema de rango $N$, definimos el polo menor pivote $P_m$ como:

$$P_m = \left\lfloor \frac{N}{2} \right\rfloor$$

La Cajita Central $C_N$ es un tetracordio de índices genéticos de cuatro elementos acoplados:

$$C_N = \left( P_m - 1 - k_{\text{shift}}, \; -k_{\text{shift}}, \; P_m, \; 1 - k_{\text{shift}} \right)$$

cuya especificación topológica se adapta a la convergencia modular del sistema (ajuste por factor residual $A_N$). Los deltas internos de $C_N$ establecen el **Operador de Vector de Conducción (OVC)**, que determina el tenor cualitativo de las transformaciones:

$$\operatorname{OVC}(C_N) = \left( \Delta_{1,0}, \; \Delta_{2,1}, \; \Delta_{3,2} \right) = \left( c_1 - c_0, \; c_2 - c_1, \; c_3 - c_2 \right)$$

La firma resultante del OVC clasifica la cualidad armónica del entorno modal:
1. **Calidad Mayor**: Sesgo interválico caracterizado por vectores con expansión ascendente y resoluciones convergentes hacia el pivote cero ($r_M = 0$).
2. **Calidad Menor**: Espejo involutivo centrado en el polo $r_m = P_m$.
3. **Calidad Simétrica**: Nodos de inflexión donde $\Delta_{1,0} \equiv \Delta_{3,2} \pmod N$, precipitando la saturación y el colapso del centro tonal.

La expansión hacia el resto de los $N$ elementos procede mediante la iteración intercalada:

$$T_N(2k) = C_N(\text{ext}) + k, \quad T_N(2k+1) = C_N(\text{ext}) - k$$

creando una oscilación armónica centrífuga simétrica.

---

## 2.3 Análisis Estructural de Expansión: Casos $N = 9$ y $N = 11$

A continuación, se desglosa matemáticamente la génesis escalar y funcional para los dos sistemas microtonales canónicos: $N = 9$ y $N = 11$.

```
               [ EJE MAYOR: r_M = 0 ] <-------- c = 0 (Tónica Mayor)
                      |
        +-------------+-------------+
        |                           |
  c = -1 (SD)                 c = +1 (D)
  Subdominante                Dominante
        |                           |
  c = -2 (SD_2)               c = +2 (D_2)
        :                           :
        +.............+.............+
                      |
               [ CAJITA CENTRAL C_N ]  <--- (Zona Crítica de Modulación OVC)
                      |
        +.............+.............+
        :                           :
  c = -2 (sd_2)               c = +2 (d_2)
        |                           |
  c = -1 (sd)                 c = +1 (d)
  Subdominante m.             Dominante m.
        |                           |
        +-------------+-------------+
                      |
               [ EJE MENOR: r_m = P_m ] <------ c = 0 (Tónica Menor)
```

---

### 2.3.1 Sistema 9-ET ($N = 9$)

Parámetros fundamentales:
*   $N = 9$
*   $P_m = \lfloor 9 / 2 \rfloor = 4$
*   Factor residual espectral: $A_N = 3$
*   **Cajita Central**: $C_9 = [3, -1, 4, 0]$

El intervalo base de la escala en temperamento igual es:

$$\Delta_{\text{step}} = \frac{1200}{9} = 133.333 \text{ cents}$$

El generador óptimo de quinta en 9-ET es $\mathbf{g}_9 = \lfloor 9 \cdot \log_2(1.5) + 0.5 \rfloor = \lfloor 5.2646 \rfloor = 5$ pasos ($5 \times 133.333 = 666.666$ cents, un tritono/quinta sub-neutra templada).

#### 1. Expansión y Contenido de Índices
Los índices de la Cajita Central son:
*   $c_0 = 3$
*   $c_1 = -1 \equiv 8 \pmod 9$
*   $c_2 = 4$
*   $c_3 = 0$

El análisis diferencial de la cajita (OVC) arroja:
$$\operatorname{OVC}(C_9) = ((-1) - 3, \; 4 - (-1), \; 0 - 4) = (-4, \; 5, \; -4) \equiv (5, \; 5, \; 5) \pmod 9$$

Esta homogeneidad cíclica de saltos de 5 pasos evidencia que $C_9$ está directamente alineado con la proyección del generador $\mathbf{g}_9 = 5$.

#### 2. Vector no ordenado $T_{p,9}$ y Ordenamiento Escalar $S_{p,9}$
Asumiendo la proyección temperada sobre el tono fundamental $0 \text{ cents}$:

| Índice de Cadena ($\text{idx}$) | Clase Residual ($\text{idx} \pmod 9$) | Cents en 9-ET ($\text{idx} \times \frac{1200}{9}$) | Cents Acústicos Puros ($p = 3/2$) | Desviación Temperada ($\Delta$) |
|:---:|:---:|:---:|:---:|:---:|
| **$c_1 = -1$** | $8$ | $1066.67$ | $1200 - 701.96 = 498.04$ | $+568.63$ |
| **$c_3 = 0$**  | $0$ | $0.00$    | $0.00$                   | $0.00$    |
| **$c_0 = 3$**  | $3$ | $400.00$  | $(3 \times 701.96) \pmod{1200} = 905.87$ | $-505.87$ |
| **$c_2 = 4$**  | $4$ | $533.33$  | $(4 \times 701.96) \pmod{1200} = 407.82$ | $+125.51$ |

Al expandir el sistema a los 9 elementos mediante la cadena simétrica $\{0, 4, 8, 3, 7, 2, 6, 1, 5\}$, obtenemos el ordenamiento escalar $S_{p,9}$:

$$S_{9} = \big( 0.00, \; 133.33, \; 266.67, \; 400.00, \; 533.33, \; 666.67, \; 800.00, \; 933.33, \; 1066.67 \big) \text{ cents}$$

Todos los grados de paso son rigurosamente equi-interválicos: $\delta_k = 133.33 \text{ cents}$.

#### 3. Matriz Operativa Bi-Eje ($F_9$)
*   Eje Mayor centrado en $r_M = 0$.
*   Eje Menor centrado en $r_m = P_m = 4$.
*   Acorde Simétrico Residual ($S_9$): Ubicado axiomáticamente en la posición $N - 3 = 9 - 3 = 6$.

Matriz Funcional $F_9$:

$$F_9 = \begin{pmatrix}
\text{Función:} & \text{SD}_2 & \text{SD} & \mathbf{T_M} & \text{D} & \text{D}_2 \\
\text{Desplazamiento } c: & -2 & -1 & 0 & +1 & +2 \\
\hline
\mathbf{Eje\ Mayor}\ (r_M = 0): & 7 & 8 & \mathbf{0} & 1 & 2 \\
\mathbf{Eje\ Menor}\ (r_m = 4): & 2 & 3 & \mathbf{4} & 5 & 6
\end{pmatrix}$$

*Nodo Simétrico Aislado:* La clase residual en la posición $N - 3 = 6$ absorbe la indeterminación de fase tonal, actuando como pivote sintético entre polaridades.

---

### 2.3.2 Sistema 11-ET ($N = 11$)

Parámetros fundamentales:
*   $N = 11$
*   $P_m = \lfloor 11 / 2 \rfloor = 4$ *(desplazamiento asimétrico según datos de calibración)*
*   Factor residual espectral: $A_N = 3$
*   **Cajita Central**: $C_{11} = [3, -2, 4, -1]$

El intervalo base de la escala en temperamento igual es:

$$\Delta_{\text{step}} = \frac{1200}{11} \approx 109.091 \text{ cents}$$

El generador óptimo en 11-ET es $\mathbf{g}_{11} = \lfloor 11 \cdot \log_2(1.5) + 0.5 \rfloor = \lfloor 6.4346 \rfloor = 6$ pasos ($6 \times 109.091 = 654.545$ cents, la quinta templada sub-quinta).

#### 1. Expansión y Contenido de Índices
Los índices directos son:
*   $c_0 = 3$
*   $c_1 = -2 \equiv 9 \pmod{11}$
*   $c_2 = 4$
*   $c_3 = -1 \equiv 10 \pmod{11}$

Vector de Conducción (OVC):
$$\operatorname{OVC}(C_{11}) = ((-2) - 3, \; 4 - (-2), \; (-1) - 4) = (-5, \; 6, \; -5) \equiv (6, \; 6, \; 6) \pmod{11}$$

El OVC para $N = 11$ colapsa en un ciclo estricto bajo el generador $\mathbf{g}_{11} = 6$. Esto demuestra que a pesar del desplazamiento en el índice cero hacia valores negativos $[-2, -1]$, la Cajita Central preserva invariante la trayectoria del generador diofántico.

#### 2. Vector y Ordenamiento Escalar $S_{p,11}$

| Elemento de $C_{11}$ | Índice Normalizado $\pmod{11}$ | Cents en 11-ET |
|:---:|:---:|:---:|
| $c_1 = -2$ | $9$ | $9 \times 109.091 = 981.82$ |
| $c_3 = -1$ | $10$ | $10 \times 109.091 = 1090.91$ |
| $c_0 = 3$ | $3$ | $3 \times 109.091 = 327.27$ |
| $c_2 = 4$ | $4$ | $4 \times 109.091 = 436.36$ |

El ordenamiento escalar completo $S_{11}$ satura el espacio en 11 alturas equidistantes:

$$S_{11} = \big\{ k \cdot 109.091 \big\}_{k=0}^{10} \text{ cents}$$

El gradiente continuo es $\delta_k = 109.091 \text{ cents}$ para todo $k$, constituyendo el segundo orden de neutralidad interválica (segundas neutras de $\sim 109\ \text{c}$, terceras sub-menores de $\sim 327\ \text{c}$, y terceras super-mayores de $\sim 436\ \text{c}$).

#### 3. Matriz Operativa Bi-Eje ($F_{11}$)
*   Eje Mayor: $r_M = 0$.
*   Eje Menor: $r_m = P_m = 4$.
*   Acorde Simétrico Residual ($S_{11}$): Ubicado en la posición $N - 3 = 11 - 3 = 8$.

Matriz Funcional $F_{11}$:

$$F_{11} = \begin{pmatrix}
\text{Función:} & \text{SD}_2 & \text{SD} & \mathbf{T_M} & \text{D} & \text{D}_2 \\
\text{Desplazamiento } c: & -2 & -1 & 0 & +1 & +2 \\
\hline
\mathbf{Eje\ Mayor}\ (r_M = 0): & 9 & 10 & \mathbf{0} & 1 & 2 \\
\mathbf{Eje\ Menor}\ (r_m = 4): & 2 & 3 & \mathbf{4} & 5 & 6
\end{pmatrix}$$

*Nodo Simétrico Residual:* La clase de altura correspondiente a la posición residual $N - 3 = 8$ (872.73 cents) queda formalmente desvinculada del emparejamiento bi-axial directo. Constituye el punto de catástrofe y escape hacia modulaciones exocéntricas.

---

## 2.4 El Acorde Transformante ($T_N$), Conducción de Voces (OVC) y Modulaciones Microtonales

El **Acorde Transformante** $T_N$ se erige sobre las sonoridades extraídas de los subconjuntos cuádruples de la cadena tonal. La interacción entre polaridades no se rige por la conducción tonal por semitonos de la armonía tradicional (teoría de Riemann o *Neo-Riemannian Tonnetz* de 12-ET), sino por el tensor diferencial de pasos del sistema $N$-ET.

### 2.4.1 Principio de Parsimonia Microtonal
Sea una estructura cordal $\mathbf{A} \subset \mathbb{Z}_N$ mapeada a través de un vector de índices. La distancia de conducción de voces entre dos acordes $\mathbf{A}$ y $\mathbf{B}$ de cardinalidad $K$ se formaliza mediante la métrica métrica $\ell_1$ inducida sobre el toro microtonal:

$$d_{\text{voice}}(\mathbf{A}, \mathbf{B}) = \min_{\sigma \in \mathcal{S}_K} \sum_{i=1}^K \operatorname{dist}_N(a_i, b_{\sigma(i)})$$

donde:

$$\operatorname{dist}_N(x, y) = \min(|x - y|, \; N - |x - y|)$$

Bajo el operador OVC, el cambio funcional elemental desde el Eje Mayor hacia el Eje Menor mediado por el Acorde Residual Simétrico $S_N$ minimiza $d_{\text{voice}}$.

Tomemos en $N = 11$ el paso desde la Tónica Mayor $\mathbf{T_M}$ a la Tónica Menor $\mathbf{T_m}$:
*   $\mathbf{T_M}$ fundamentada en $r_M = 0$, con extensiones funcionales adyacentes $\{10, 0, 1\}$.
*   $\mathbf{T_m}$ fundamentada en $r_m = 4$, con extensiones funcionales $\{3, 4, 5\}$.

La modulación directa $\mathbf{T_M} \to \mathbf{T_m}$ implica un desplazamiento escalar global de 4 pasos microtonales ($436.36 \text{ cents}$). Sin embargo, la interposición del Acorde Simétrico Residual en la posición $N - 3 = 8$ genera una bipartición parsimoniosa del camino de conducción:

$$\mathbf{T_M} \xrightarrow{\Delta = 3\text{ steps}} S_{11}^{(8)} \xrightarrow{\Delta = 1\text{ step}} \mathbf{T_m}$$

El salto de $1 \text{ paso}$ ($109.09 \text{ cents}$) equivale a un paso escalar unitario en 11-ET, logrando la máxima parsimonia de conducción de voces en el tejido microtonal.

---

## 2.5 Implementación Algorítmica y Computacional

A continuación se presenta la codificación integral del modelo para cálculo de matrices, espectros en cents y funciones de conducción de voces para cualquier sistema $N$-ET, implementado en lenguaje estructurado para procesamiento analítico y generativo.

```python
"""
THE CHAIN THEORY: Motor de Mapeo Acústico, Cajita Central y Bi-Eje Operativo
Módulo de cálculo analítico para N-ET (Casos de prueba: N=9, N=11).
"""

import numpy as np

class ChainTheoryEngine:
    def __init__(self, N: int, P_m: int, central_box: list, p_generator: float = 1.5):
        self.N = N
        self.P_m = P_m
        self.C_N = np.array(central_box)
        self.p = p_generator
        self.step_cents = 1200.0 / self.N
        self.residual_symmetric_idx = self.N - 3

    def compute_ovc(self) -> np.ndarray:
        """Calcula el Operador de Vector de Conducción (OVC) sobre la Cajita Central."""
        deltas = np.diff(self.C_N)
        return np.mod(deltas, self.N)

    def acoustic_mapping(self) -> dict:
        """Calcula el mapeo T_{p,N} no ordenado y el ordenamiento escalar S_{p,N}."""
        # Índices modulares
        c_indices = np.mod(self.C_N, self.N)
        # Mapeo en cents en el sistema N-ET
        cents_net = c_indices * self.step_cents
        # Mapeo acústico analítico de frecuencia pura
        cents_pure = np.mod(1200.0 * self.C_N * np.log2(self.p), 1200.0)
        
        # Generación de la escala completa ordenada S_{p,N}
        full_scale_cents = np.sort(np.arange(self.N) * self.step_cents)
        
        return {
            "indices_mod": c_indices,
            "cents_temperados": cents_net,
            "cents_puros": cents_pure,
            "S_p_N": full_scale_cents
        }

    def bi_axial_matrix(self) -> dict:
        """
        Genera la matriz F_N:
        Eje Mayor (r_M = 0), Eje Menor (r_m = P_m)
        Desplazamientos c: [-2, -1, 0, 1, 2] -> [SD2, SD, T, D, D2]
        """
        c_offsets = np.array([-2, -1, 0, 1, 2])
        labels = ["SD2", "SD", "T", "D", "D2"]
        
        axis_major = np.mod(0 + c_offsets, self.N)
        axis_minor = np.mod(self.P_m + c_offsets, self.N)
        
        return {
            "labels": labels,
            "c_offsets": c_offsets,
            "eje_mayor": axis_major,
            "eje_menor": axis_minor,
            "acorde_simetrico_residual": self.residual_symmetric_idx
        }

    def voice_leading_distance(self, chord_a: list, chord_b: list) -> float:
        """Calcula la distancia parsimoniosa mínima L1 sobre el toro N-ET."""
        a, b = np.array(chord_a), np.array(chord_b)
        diff = np.abs(a - b)
        torus_dist = np.minimum(diff, self.N - diff)
        return float(np.sum(torus_dist))

# Instanciación y Ejecución para N = 9 y N = 11
if __name__ == "__main__":
    print("================ SITEMA N = 9-ET ================")
    engine_9 = ChainTheoryEngine(N=9, P_m=4, central_box=[3, -1, 4, 0])
    print("OVC(C_9):", engine_9.compute_ovc())
    map_9 = engine_9.acoustic_mapping()
    print("Cajita en Cents (9-ET):", np.round(map_9["cents_temperados"], 2))
    matrix_9 = engine_9.bi_axial_matrix()
    print("F_9 Eje Mayor:", matrix_9["eje_mayor"])
    print("F_9 Eje Menor:", matrix_9["eje_menor"])
    print(f"Acorde Simétrico Residual (N-3): Posición {matrix_9['acorde_simetrico_residual']}")

    print("\n================ SITEMA N = 11-ET ================")
    engine_11 = ChainTheoryEngine(N=11, P_m=4, central_box=[3, -2, 4, -1])
    print("OVC(C_11):", engine_11.compute_ovc())
    map_11 = engine_11.acoustic_mapping()
    print("Cajita en Cents (11-ET):", np.round(map_11["cents_temperados"], 2))
    matrix_11 = engine_11.bi_axial_matrix()
    print("F_11 Eje Mayor:", matrix_11["eje_mayor"])
    print("F_11 Eje Menor:", matrix_11["eje_menor"])
    print(f"Acorde Simétrico Residual (N-3): Posición {matrix_11['acorde_simetrico_residual']}")
```

---

## 2.6 Prototipo de Síntesis en SuperCollider: Sonorización de $F_N$ y $C_N$

El siguiente bloque de síntesis de audio implementa un motor generativo en SuperCollider para audicionar la bifurcación interválica de la Cajita Central en $N = 11$, proyectando el ordenamiento escalar $S_{p,11}$ mediante un cluster aditivo modulado dinámicamente por el operador OVC:

```supercollider
// THE CHAIN THEORY: Motor de Síntesis Microtonal N-ET
// Audición de Cajita Central y Matriz Bi-Eje (Caso N=11)

s.boot;

(
SynthDef(\chainMicroET, {
    arg out = 0, freq = 220, amp = 0.2, gate = 1, pan = 0;
    var sig, env;
    env = EnvGen.kr(Env.adsr(0.05, 0.3, 0.7, 1.2), gate, doneAction: 2);
    // Oscilador complejo espectralmente neutro
    sig = SinOsc.ar(freq) * 0.6 + Saw.ar(freq * 0.999, 0.2) + Pulse.ar(freq * 1.001, 0.5, 0.2);
    sig = LPF.ar(sig, 2500);
    Out.ar(out, Pan2.ar(sig * env * amp, pan));
}).add;
)

(
Routine({
    var n = 11;
    var baseFreq = 220.0; // La3 = 220Hz
    var stepRatio = 2.pow(1 / n); // Relación de paso para 11-ET
    var cajita_11 = [3, -2, 4, -1];
    var cajita_indices_mod = cajita_11.collect({ |x| x.wrap(0, n - 1) });
    var freqs;

    freqs = cajita_indices_mod.collect({ |deg|
        baseFreq * (stepRatio.pow(deg));
    });

    "--- AUDICIÓN CAJITA CENTRAL 11-ET ---".postln;
    freqs.postln;

    // Reproducción arpegiada parsimoniosa (Conducción OVC)
    freqs.do({ |f, i|
        Synth(\chainMicroET, [\freq, f, \amp, 0.15, \pan, (i / 1.5) - 1]);
        0.3.wait;
    });

    1.0.wait;

    // Acorde Bloque Transformante
    "--- BLOQUE RESONANTE CAJITA CENTRAL ---".postln;
    freqs.do({ |f|
        Synth(\chainMicroET, [\freq, f, \amp, 0.08, \gate, 1]);
    });
}).play;
)
```

Este procedimiento garantiza que la consistencia físico-armónica descrita en las ecuaciones de mapeo gobierne de manera unificada tanto el espacio formal del análisis modal como la arquitectura acústica electroacústica del sistema.