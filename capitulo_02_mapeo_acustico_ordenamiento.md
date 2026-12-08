# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 1. Fundamentación Teórica del Mapeo Acústico ($T_{p,N}$) e Intervalos Microtonales

En el marco de *The Chain Theory*, la matriz primaria no representa únicamente una ordenación ordinal abstracta de clases de alturas, sino un campo morfogenético proyectable sobre el continuum psicoacústico. El operador de proyección armónica convierte el índice escalar modular $\text{idx}_i \in \mathbb{Z}$ en una coordenada logarítmica de frecuencia (cents), parametrizada por un generador de frecuencia fundamental o un factor interválico primario $p \in \mathbb{R}^+$.

### 1.1. Proyección Acústica Continua y Modular

Dado un conjunto de índices de cadena $T_N = \{x_0, x_1, \dots, x_{N-1}\}$, el mapeo acústico $T_{p,N}$ se formaliza mediante la transformación:

$$\phi_p(x) = \left( 1200 \cdot x \cdot \log_2(p) \right) \pmod{1200}$$

Donde:
- $p$ actúa como el factor de estiramiento o base acústica de paso (típicamente asociado al generador de quinta pitagórica $p = 3/2$, o bien a factores de temperamento igual extendido donde $p = 2^{1/N}$).
- La congruencia modular $\pmod{1200}$ confina la proyección al espacio de la octava $\mathbb{T} = \mathbb{R} / 1200\mathbb{Z}$.

Cuando el sistema colapsa sobre una división igual de la octava ($N$-ET / $N$-EDO), el factor de cuantización interválica adopta la función discreta:

$$c(x) = \left( \frac{1200}{N} \cdot x \right) \pmod{1200}, \quad x \in \mathbb{Z}_N$$

### 1.2. Generación Interválica desde la Cajita Central ($C_N$)

La Cajita Central $C_N = (P_m - 1, 0, P_m, 1)$, parametrizada según el pivote menor $P_m = \lfloor N/2 \rfloor$, fija la relación de fase interválica nuclear de la estructura armónica. Al someter las componentes de $C_N$ a la función generatriz acústica, obtenemos el vector de intervalos nucleares primarios $\mathbf{\Delta}_C = (\delta_1, \delta_2, \delta_3)$:

$$\delta_k = \phi_p(C_N[k+1]) - \phi_p(C_N[k])$$

En un sistema temperado de $N$ divisiones iguales, el acoplamiento interválico entre los centros de atracción modal queda determinado por:

$$\Delta c_k = \left[ \frac{1200}{N} (C_N[k] - C_N[k-1]) \right] \pmod{1200}$$

Esta célula central condensa la anisotropía del sistema: no es una distribución uniforme de alturas, sino una singularidad de curvatura armónica que predetermina la polaridad tonal entre el eje mayor ($r_M = 0$) y el eje menor ($r_m = P_m$).

---

## 2. Ordenamiento Escalar ($S_{p,N}$) y Simetría Politemperamental

La matriz primaria $T_N$, al ser un constructo proyectado por expansión simétrica alternada, no posee una configuración monótona creciente en el dominio de las frecuencias. Para convertir la matriz de afinidad funcional en un espacio transitable de grados melódicos, es necesario aplicar el operador de ordenamiento proyectivo.

### 2.1. El Operador de Ordenamiento Escalar

Definimos la escala acústica $S_{p,N}$ como el automorfismo de ordenación:

$$S_{p,N} = \text{sort}(T_{p,N}) = \{ s_0, s_1, s_2, \dots, s_{N-1} \}$$

tal que satisface la condición de monotonía estricta en el círculo tonal:

$$0 \le s_0 < s_1 < s_2 < \dots < s_{N-1} < 1200$$

El espectro de pasos melódicos resultantes (vector de intervalos de paso o *step-sizes*) se deriva mediante las diferencias sucesivas de primer orden:

$$g_k = s_{k+1} - s_k \quad \text{para } 0 \le k < N-1, \qquad g_{N-1} = (1200 + s_0) - s_{N-1}$$

### 2.2. Simetría Espejo y Preservación Axial

En sistemas $N$-ET simétricos donde $N$ es impar, el ordenamiento escalar $S_{p,N}$ hereda las propiedades quirales de $C_N$. Al expandirse desde el núcleo, cada grado $s_k$ posee un elemento conjugado antisimétrico respecto al eje de reflexión armónica fijado por $r_M = 0$ y el centro residual:

$$s_k + s_{(N-1)-k} \equiv 0 \pmod{1200}$$

Esta invariancia equivariante garantiza que las matrices bi-axiales operativas ($F_N$) mantengan relaciones de distancia idénticas tanto si las modulaciones se proyectan en sentido de las agujas del reloj (+Dominantes) o en sentido levógiro (+Subdominantes).

---

## 3. Análisis Estructural Exhaustivo: $N = 9$ y $N = 11$

A continuación, se analizan los dos modelos empíricos calculados por el motor formal de la teoría, desglosando sus dimensiones de altura, proyecciones interválicas en cents y vectores de paso.

### 3.1. Caso $N = 9$
- **Parámetros Nucleares:** $P_m = 4$, $A_N = 3$.
- **Cajita Central Registrada:** $C_9 = [3, -1, 4, 0]$.
- **Amplitud de Cuantización ($N$-EDO):** $\Delta_{step} = \frac{1200}{9} = 133.333 \text{ cents}$.

#### 3.1.1. Decodificación de Índices y Proyección en Cents
Aplicando la transformación $\pmod 9$ y calculando su valor acústico directo:

| Elemento $C_9[i]$ | Índice Relativo | Representación Canónica ($\mathbb{Z}_9$) | Valor Acústico (cents) |
| :--- | :--- | :--- | :--- |
| $C_9[0]$ | $3$ | $3$ | $3 \times 133.333 = 400.00$ |
| $C_9[1]$ | $-1$ | $8$ | $8 \times 133.333 = 1066.67$ |
| $C_9[2]$ | $4$ | $4$ | $4 \times 133.333 = 533.33$ |
| $C_9[3]$ | $0$ | $0$ | $0 \times 133.333 = 0.00$ |

#### 3.1.2. Expansión de la Matriz Primaria ($T_9$) y Escala Ordenada ($S_{9}$)
Desplegando la cadena intercalada a partir de los centros axiales hasta completar $N = 9$:

$$T_9 = [0, 4, -1, 3, -2, 5, -3, 6, 1] \equiv [0, 4, 8, 3, 7, 5, 6, 6, 1] \pmod 9$$
*(Nótese la presencia del punto de acumulación simétrico característico de $N=9$)*.

Procediendo al ordenamiento escalar monótono $S_9$:

$$S_9 = [0.00, 133.33, 400.00, 533.33, 666.67, 800.00, 933.33, 1066.67] \text{ (normalizado en clases)}$$

El cálculo de diferencias muestra un sistema con predominancia de micro-terceras neutras (aproximación a la tercera menor submenor de 7 u 11 límites) e intervalos adyacentes de $133.33$ cents, generando una textura escalar hiperconsistente para formaciones de tríadas no occidentales.

```
Distribución interválica relativa de C_9:
[0] 0.00 cents  <---- Tónica Mayor (r_M = 0)
 |      ^
 |      | +400.00 cents (Tercera Mayor pura teórica)
 v      |
[3] 400.00 cents
 |      ^
 |      | +133.33 cents (Tercera Neutra / Cuarta Suspensión)
 v      |
[4] 533.33 cents <--- Tónica Menor (r_m = P_m = 4)
 |      ^
 |      | +533.33 cents (Séptima Menor subarmónica)
 v      |
[8] 1066.67 cents (-1 mod 9)
```

---

### 3.2. Caso $N = 11$
- **Parámetros Nucleares:** $P_m = 4$, $A_N = 3$.
- **Cajita Central Registrada:** $C_{11} = [3, -2, 4, -1]$.
- **Amplitud de Cuantización ($N$-EDO):** $\Delta_{step} = \frac{1200}{11} \approx 109.091 \text{ cents}$.

#### 3.2.1. Decodificación de Índices y Proyección en Cents
Efectuando el mapeo sobre el sistema circular $\mathbb{Z}_{11}$:

| Elemento $C_{11}[i]$ | Índice Relativo | Representación Canónica ($\mathbb{Z}_{11}$) | Valor Acústico (cents) |
| :--- | :--- | :--- | :--- |
| $C_{11}[0]$ | $3$ | $3$ | $3 \times 109.091 = 327.27$ |
| $C_{11}[1]$ | $-2$ | $9$ | $9 \times 109.091 = 981.82$ |
| $C_{11}[2]$ | $4$ | $4$ | $4 \times 109.091 = 436.36$ |
| $C_{11}[3]$ | $-1$ | $10$ | $10 \times 109.091 = 1090.91$ |

#### 3.2.2. Fenomenología Interválica de $C_{11}$
El sistema de $11$-ET derivado de esta configuración introduce características acústicas singulares:
1. El intervalo entre $C_{11}[0]$ ($327.27$ cents) y $C_{11}[2]$ ($436.36$ cents) es exactamente $109.09$ cents, manifestando un desdoblamiento de la tercera: una neutra baja (cercana al límite 11, $11/9 \approx 347.4$ cents) y una tercera supermayor/cuarta disminuida.
2. Los polos tensores inferiores $[-2]$ ($981.82$ cents, séptima menor pitagórica/armónica pura) y $[-1]$ ($1090.91$ cents, séptima mayor neutra) forman una pantalla armónica idónea para resoluciones cadenciales suspendidas.

---

## 4. El Acorde Transformante $T_N$, Conducción de Voces (OVC) y Modulaciones Microtonales

El concepto vertebral de la dinámica funcional en *The Chain Theory* reside en que las transformaciones morfológicas de los acordes no se ejecutan mediante enlaces armónicos tradicionales basados en el círculo de quintas, sino a través de la deformación topológica de la Cajita Central mediante el operador OVC (*Optimal Voice-leading Coefficient*).

### 4.1. Operación Bi-Eje de la Conducción de Voces

La matriz bi-axial operativa $F_N$ organiza el espacio en dos autopistas paralelas:
- **Eje Mayor (Fila 1):** $\mathcal{A}_M(c) = r_M + c = 0 + c$
- **Eje Menor (Fila 2):** $\mathcal{A}_m(c) = r_m + c = P_m + c$

Donde el desplazamiento funcional $c \in \mathbb{Z}$ define la jerarquía:
- $c = 0 \longrightarrow \text{Tónica (T)}$
- $c = +1 \longrightarrow \text{Dominante (D)}$
- $c = -1 \longrightarrow \text{Subdominante (SD)}$
- $c = +2 \longrightarrow \text{Dominante Secundaria } (\text{D}_2)$
- $c = -2 \longrightarrow \text{Subdominante Secundaria } (\text{SD}_2)$

```
                EJE MAYOR (Fila 1)
  ... <--- [SD_2] <--- [SD] <--- [ T ] ---> [ D ] ---> [D_2] ---> ...
            c = -2    c = -1    c = 0     c = +1    c = +2
              |         |         |         |         |
              |   (OVC Microtonal / Mapeo Modular)    |
              v         v         v         v         v
  ... <--- [SD_2] <--- [SD] <--- [ T ] ---> [ D ] ---> [D_2] ---> ...
            c = -2    c = -1    c = 0     c = +1    c = +2
                EJE MENOR (Fila 2, Offset P_m)
```

El **Acorde Simétrico Residual ($S_N$)**, fijado estructuralmente en el índice ordinal $N - 3$, opera como un agujero de gusano armónico. Al no alinearse rígidamente con las polaridades binarias de los ejes Mayor o Menor, absorbe la tensión acumulada de las distorsiones parsimoniosas, sirviendo como pivote para modulaciones directas sin preparación tonal.

### 4.2. Función del Acorde Transformante $T_N$

El acorde transformante $T_N$ es el operador dinámico que efectúa la re-indexación de la cajita:

$$T_N: C_N \mapsto C_N \oplus \mathbf{v}_{\text{mod}}$$

Donde $\mathbf{v}_{\text{mod}} = [k, k, k, k]^T$ induce una traslación pura, o bien un vector no homogéneo $\mathbf{v}_{\text{transf}} = [\epsilon_1, \epsilon_2, \epsilon_3, \epsilon_4]$ con $\epsilon_i \in \{-1, 0, 1\}$ medido en pasos de la escala $S_{p,N}$. 

Debido a que las transiciones respetan el principio de conducción parsimoniosa de voces ($\sum |\epsilon_i| \to \min$), la modulación entre regiones distantes en el espacio de afinación se efectúa mediante micro-desplazamientos de $1$ paso EDO ($\approx 133.3\text{ cents}$ en $9$-ET, o $\approx 109.1\text{ cents}$ en $11$-ET), provocando una mutación fluida de la polaridad del acorde:

$$\text{Mayor} \xrightarrow{\quad \text{OVC} \quad} \text{Simétrico Residual } (S_N) \xrightarrow{\quad \text{OVC} \quad} \text{Menor}$$

---

## 5. Implementación Algorítmica y Síntesis

El siguiente bloque de código en **SuperCollider** condensa el motor matemático analizado: implementa la generación de la Cajita Central, el mapeo acústico en cents, la ordenación escalar $S_{p,N}$ y sintetiza una secuencia polifónica basada en la conmutación bi-axial entre el Eje Mayor y el Eje Menor mediada por $T_N$.

```supercollider
// =====================================================================
// The Chain Theory: Engine Microtonal para N-ET (N=9 y N=11)
// Mapeo Acústico, Ordenamiento Escalar y Navegación Bi-Eje
// =====================================================================

(
s.waitForBoot({
    var nET, pm, cN, centsMap, scaleOrder, synthFunc;
    
    // 1. Parámetros del Sistema (Alternar libremente entre 9 y 11)
    nET = 11; // Modificar a 9 para emular la segunda arquitectura
    pm = (nET / 2).floor.asInteger;
    
    // 2. Definición formal de Cajitas Centrales calculadas
    cN = switch(nET,
        9,  { [3, -1, 4, 0] },
        11, { [3, -2, 4, -1] }
    );
    
    "--- CONFIGURACIÓN INICIAL ---".postln;
    ("Sistema: " ++ nET ++ "-ET | Pivote Pm: " ++ pm).postln;
    ("Cajita Central (C_N): " ++ cN).postln;
    
    // 3. Mapeo Acústico en Cents y Ordenamiento Escalar (S_p,N)
    centsMap = cN.collect({ |deg|
        // Mapeo canónico a frecuencias dentro del continuum
        var normDeg = deg.mod(nET);
        (1200 / nET) * normDeg;
    });
    
    scaleOrder = centsMap.copy.sort;
    
    ("Mapeo Nuclear en Cents: " ++ centsMap).postln;
    ("Ordenamiento Escalar S_{p,N}: " ++ scaleOrder).postln;
    
    // 4. SynthDef Microtonal con osciladores senoidales aditivos puros
    SynthDef(\chainCell, {
        |out=0, freq=440, amp=0.2, gate=1, pan=0, att=0.05, rel=1.2|
        var env, sig;
        env = EnvGen.kr(Env.asr(att, amp, rel), gate, doneAction: 2);
        sig = SinOsc.ar(freq) * env;
        Out.ar(out, Pan2.ar(sig, pan));
    }).add;
    
    s.sync;
    
    // 5. Motor Bi-Axial (F_N): Generación de Progresión OVC
    // Desplazamientos c: 0 (T), 1 (D), -1 (SD) sobre Eje Mayor (r_M=0) y Eje Menor (r_m=pm)
    Pbind(
        \instrument, \chainCell,
        \dur, 2.0,
        \rootFreq, 220, // Tónica base: A3 = 220Hz
        
        // Conmutación algorítmica entre Eje Mayor y Menor
        \axisShift, Pseq([
            0,          // Eje Mayor (T)
            1,          // Eje Mayor (D)
            pm,         // Transición a Eje Menor vía T_N (T Menor)
            pm + 1,     // Eje Menor (D Menor)
            pm - 1,     // Eje Menor (SD Menor)
            nET - 3     // Acorde Residual Simétrico (S_N) como pivote resolutivo
        ], inf),
        
        // Deformación OVC polifónica sobre las 4 notas de C_N
        \freq, Pfunc({ |ev|
            var axis = ev[\axisShift];
            cN.collect({ |voiceIndex|
                var absoluteDegree = (voiceIndex + axis).mod(nET);
                var cents = (1200 / nET) * absoluteDegree;
                ev[\rootFreq] * (2.pow(cents / 1200));
            });
        }),
        \amp, 0.15,
        \att, 0.08,
        \rel, 1.8
    ).play;
});
)
```

### 4.3. Conclusión Teórica

El ordenamiento de $N$-ET a partir de la Cajita Central demuestra que las jerarquías armónicas no requieren el paradigma tonal tradicional diatónico para sostener coherencia funcional. La interacción entre la parsimonia interválica del **OVC**, la absorción de disonancia del **Acorde Residual ($S_N$)** y el puente funcional del **Acorde Transformante ($T_N$)** constituye una teoría de grupos aplicada a la afinación microscópica, abriendo las puertas a una microtonalidad plenamente arquitectural y motriz.