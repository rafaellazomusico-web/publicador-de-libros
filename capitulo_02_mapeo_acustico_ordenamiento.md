# Capítulo 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1. Fundamentación del Mapeo Acústico desde la Cajita Central ($C_N$)

En el marco de *The Chain Theory*, la génesis del material interválico no responde a una interpolación lineal arbitraria del espectro audible, sino a la proyección acústica rigurosa de una subestructura simétrica originaria denominada **Cajita Central** ($C_N$). La Cajita Central actúa como el núcleo germinal generador a partir del cual se despliega la totalidad de la cadena mediante dilatación concéntrica.

Formalmente, para un universo temperado o microtonal discretizado de dimensión $N$ (donde $N$ designa la cardinalidad de divisiones primarias de la cadena), se establece un polo menor o centro simétrico menor definido por el punto entero:

$$P_m = \left\lfloor \frac{N}{2} \right\rfloor$$

La Cajita Central articula una tétrada de índices relativos en el espacio generador:

$$C_N = (\kappa_1, \kappa_2, \kappa_3, \kappa_4)$$

Los índices de $C_N$ parametrizan las tensiones acústicas mínimas que definen la polaridad mayor/menor antes de su expansión escalar. La traslación de estos índices discretos al dominio de la frecuencia continua y logarítmica (cents) se formaliza a través del **Operador de Mapeo Acústico** $\mathcal{M}_p$, el cual proyecta un índice $\text{idx} \in \mathbb{Z}$ sobre una clase de altura ponderada por una razón generadora $p \in \mathbb{R}^+$ (comúnmente la quinta pitagórica $3/2$, armónicos impares, o el intervalo generador de un sistema $N$-EDO):

$$\Phi(\text{idx}, p) = (1200 \cdot \text{idx} \cdot \log_2(p)) \pmod{1200}$$

De este modo, el vector acústico asociado a la Cajita Central se define como:

$$T_{p, C_N} = \Big( \Phi(\kappa_1, p),\, \Phi(\kappa_2, p),\, \Phi(\kappa_3, p),\, \Phi(\kappa_4, p) \Big)$$

A partir de este cuarteto, los intervalos generados derivan de las diferencias modulares:

$$\Delta_{ij} = |\Phi(\kappa_i, p) - \Phi(\kappa_j, p)|_{\text{circ}}$$

donde el valor modular circular se computa en el toro unidimensional $\mathbb{R} / 1200\mathbb{Z}$.

---

## 2.2. Expansión Concéntrica e Intercalación Simétrica de $T_N$

La matriz o cadena primaria $T_N$ no se obtiene mediante acumulación lineal progresiva, sino mediante una **expansión simétrica intercalada** que se abre hacia la izquierda (subdominante/polo menor) y hacia la derecha (dominante/polo mayor) a partir de los bordes externos de $C_N$.

Sea la secuencia ordenada de índices de la cadena:

$$T_N = (x_0, x_1, x_2, \dots, x_{N-1})$$

donde el núcleo medial está ocupado por los cuatro elementos de $C_N$. La expansión opera añadiendo progresivamente los índices restantes $\{x_k\}$ en alternancia estricta, preservando invariantes de distancia respecto al centro de inversión de la cadena.

Una vez obtenido el conjunto completo de índices generadores $T_N \subset \mathbb{Z}^N$, el mapeo acústico completo del sistema se define como el vector no ordenado:

$$T_{p,N} = \mathcal{M}_p(T_N) = \{ \Phi(x_k, p) \mid x_k \in T_N \}$$

### 2.2.1. Ordenamiento Escalar ($S_{p,N}$) y Grados de Paso

Mientras que $T_{p,N}$ preserva la topología de la conducción armónica y las afinidades de quinta/generador, carece de orden lineal de frecuencia. Para derivar una escala transitable en términos de pasos diatónicos o microtonales continuos, se aplica el **Operador de Ordenamiento Escalar**:

$$S_{p,N} = \operatorname{sort}(T_{p,N})$$

tal que:

$$S_{p,N} = (s_0, s_1, s_2, \dots, s_{N-1}), \quad \text{con } 0 \le s_0 < s_1 < \dots < s_{N-1} < 1200$$

El perfil interválico de la escala resultante (el espectro de "grados de paso") está completamente determinado por el vector de diferencias adyacentes:

$$\delta_k = s_{k+1} - s_k \quad (0 \le k < N-1), \quad \delta_{N-1} = (1200 - s_{N-1}) + s_0$$

En sistemas basados en cadenas de generadores $p$, el conjunto cociente $\{\delta_k\}$ cumple el *Teorema de los Tres Intervalos* (o Teorema de Steinhaus), produciendo un máximo de tres tamaños de paso distintos (usualmente categorizados como paso grande $L$, paso pequeño $s$ y, bajo ciertas degeneraciones, paso medio $M$), lo que garantiza una coherencia de cohesión interválica microtonal a lo largo del continuo.

---

## 2.3. Aplicación Práctica y Análisis Estructural

A continuación se detalla la derivación mecánica, escalar y acústica para dos implementaciones cardinales: $N = 9$ y $N = 11$, empleando una proyección en el temperamento de doce tonos estándar con generador de quinta pitagórica ($p = 1.5$, $\Phi(\text{idx}) = (1200 \cdot \text{idx} \cdot \log_2(1.5)) \pmod{1200} \approx (701.955 \cdot \text{idx}) \pmod{1200}$) y, alternativamente, su normalización en pasos EDO correspondientes para evidenciar su simetría de red.

---

### 2.3.1. Caso $N = 9$

#### Parámetros Estructurales
* Cardinalidad: $N = 9$
* Polo menor: $P_m = \left\lfloor \frac{9}{2} \right\rfloor = 4$
* Desplazamiento axial: $A_N = 3$
* Cajita Central de referencia provista por el motor:
  $$C_9 = [3, -1, 4, 0]$$

#### Expansión Simétrica de la Cadena
Tomando el núcleo $C_9$, la cadena $T_9$ se expande intercalando simétricamente los índices adyacentes hasta saturar la cardinalidad $N=9$:

$$T_9 = (-2, 2, -1, 3, 0, 4, 1, 5, -3)$$

Observemos cómo $C_9 = [3, -1, 4, 0]$ subyace en el corazón del cruce axial, conteniendo los índices de tensión primaria.

#### Mapeo Acústico ($p = 1.5$)
Calculando $\Phi(\text{idx}) = (701.955 \cdot \text{idx}) \pmod{1200}$ para cada elemento de $T_9$:

| Índice ($x_k$) | Cálculo (cents mod 1200) | Altura Pitagórica Aprox. | Altura Decimal (cents) |
| :---: | :---: | :---: | :---: |
| $-3$ | $(-2105.865) \pmod{1200}$ | $E\flat$ | $294.135$ |
| $-2$ | $(-1403.910) \pmod{1200}$ | $B\flat$ | $996.090$ |
| $-1$ | $(-701.955) \pmod{1200}$ | $F$ | $498.045$ |
| $0$ | $0.000$ | $C$ | $0.000$ |
| $1$ | $701.955$ | $G$ | $701.955$ |
| $2$ | $1403.910 \pmod{1200}$ | $D$ | $203.910$ |
| $3$ | $2105.865 \pmod{1200}$ | $A$ | $905.865$ |
| $4$ | $2807.820 \pmod{1200}$ | $E$ | $407.820$ |
| $5$ | $3509.775 \pmod{1200}$ | $B$ | $1109.775$ |

El vector acústico no ordenado resultante es:
$$T_{p,9} = \{996.090, 203.910, 498.045, 905.865, 0.000, 407.820, 701.955, 1109.775, 294.135\}$$

#### Ordenamiento Escalar ($S_{p,9}$)
Aplicando el operador de ordenación:

$$S_{p,9} = \operatorname{sort}(T_{p,9}) = (0.000, 203.910, 294.135, 407.820, 498.045, 701.955, 905.865, 996.090, 1109.775)$$

Mapeo a clases de tono pitagóricas:
$$(C, D, E\flat, E, F, G, A, B\flat, B)$$

#### Análisis Interválico de los Pasos ($\delta_k$)
1. $s_1 - s_0 = 203.910 - 0.000 = 203.910 \text{ cents}$ (Tono entero mayor: $T$)
2. $s_2 - s_1 = 294.135 - 203.910 = 90.225 \text{ cents}$ (Limma pitagórico: $\lambda$)
3. $s_3 - s_2 = 407.820 - 294.135 = 113.685 \text{ cents}$ (Apotomé pitagórico: $a$)
4. $s_4 - s_3 = 498.045 - 407.820 = 90.225 \text{ cents}$ ($\lambda$)
5. $s_5 - s_4 = 701.955 - 498.045 = 203.910 \text{ cents}$ ($T$)
6. $s_6 - s_5 = 905.865 - 701.955 = 203.910 \text{ cents}$ ($T$)
7. $s_7 - s_6 = 996.090 - 905.865 = 90.225 \text{ cents}$ ($\lambda$)
8. $s_8 - s_7 = 1109.775 - 996.090 = 113.685 \text{ cents}$ ($a$)
9. $(1200 - s_8) + s_0 = (1200 - 1109.775) + 0 = 90.225 \text{ cents}$ ($\lambda$)

La escala generada por $N=9$ manifiesta exactamente tres tipos de intervalos elementales:
* Paso $T \approx 203.91\text{ cents}$
* Paso $a \approx 113.69\text{ cents}$
* Paso $\lambda \approx 90.23\text{ cents}$

La estructura interválica periódica es: $\langle T, \lambda, a, \lambda, T, T, \lambda, a, \lambda \rangle$. Obsérvese la simetría especular con centro en el grado $G$ ($701.955\text{ cents}$).

---

### 2.3.2. Caso $N = 11$

#### Parámetros Estructurales
* Cardinalidad: $N = 11$
* Polo menor: $P_m = 4$
* Desplazamiento axial: $A_N = 3$
* Cajita Central calculada:
  $$C_{11} = [3, -2, 4, -1]$$

Nótese el ensanchamiento intrínseco del polo negativo en la Cajita: mientras en $N=9$ la ventana era $[-1, 4]$, en $N=11$ desciende a $[-2, 4]$, incrementando la subgravitación hacia el subdominante antes de la expansión simétrica de la cadena completa.

#### Expansión Simétrica de la Cadena
Expandiendo concéntricamente a partir de $C_{11}$:

$$T_{11} = (-3, 2, -2, 3, -1, 4, 0, 5, 1, 6, -4)$$

#### Mapeo Acústico ($p = 1.5$)
Calculando $\Phi(\text{idx})$ para los nuevos extremos:

| Índice ($x_k$) | Cálculo (cents mod 1200) | Altura Pitagórica Aprox. | Altura Decimal (cents) |
| :---: | :---: | :---: | :---: |
| $-4$ | $(-2807.820) \pmod{1200}$ | $A\flat$ | $792.180$ |
| $-3$ | $(-2105.865) \pmod{1200}$ | $E\flat$ | $294.135$ |
| $-2$ | $(-1403.910) \pmod{1200}$ | $B\flat$ | $996.090$ |
| $-1$ | $(-701.955) \pmod{1200}$ | $F$ | $498.045$ |
| $0$ | $0.000$ | $C$ | $0.000$ |
| $1$ | $701.955$ | $G$ | $701.955$ |
| $2$ | $1403.910 \pmod{1200}$ | $D$ | $203.910$ |
| $3$ | $2105.865 \pmod{1200}$ | $A$ | $905.865$ |
| $4$ | $2807.820 \pmod{1200}$ | $E$ | $407.820$ |
| $5$ | $3509.775 \pmod{1200}$ | $B$ | $1109.775$ |
| $6$ | $4211.730 \pmod{1200}$ | $F\sharp$ | $611.730$ |

#### Ordenamiento Escalar ($S_{p,11}$)
$$S_{p,11} = \operatorname{sort}(T_{p,11})$$

$$S_{p,11} = (0.000, 203.910, 294.135, 407.820, 498.045, 611.730, 701.955, 792.180, 905.865, 996.090, 1109.775)$$

Mapeo a clases de tono:
$$(C, D, E\flat, E, F, F\sharp, G, A\flat, A, B\flat, B)$$

#### Análisis Interválico de los Pasos
Al descomponer las diferencias adyacentes para $S_{p,11}$:
1. $D - C = 203.910\text{ cents}$ ($T$)
2. $E\flat - D = 90.225\text{ cents}$ ($\lambda$)
3. $E - E\flat = 113.685\text{ cents}$ ($a$)
4. $F - E = 90.225\text{ cents}$ ($\lambda$)
5. $F\sharp - F = 113.685\text{ cents}$ ($a$)
6. $G - F\sharp = 90.225\text{ cents}$ ($\lambda$)
7. $A\flat - G = 90.225\text{ cents}$ ($\lambda$)
8. $A - A\flat = 113.685\text{ cents}$ ($a$)
9. $B\flat - A = 90.225\text{ cents}$ ($\lambda$)
10. $B - B\flat = 113.685\text{ cents}$ ($a$)
11. $C - B = 90.225\text{ cents}$ ($\lambda$)

Secuencia de pasos resultante:
$$\langle T, \lambda, a, \lambda, a, \lambda, \lambda, a, \lambda, a, \lambda \rangle$$

En este punto, el sistema $N=11$ incorpora el tritono ($F\sharp$, índice $6$) y la sexta menor ($A\flat$, índice $-4$), saturando el espacio cromático hasta dejar exclusivamente una "brecha" de tamaño $T$ (entre $C$ y $D$), mientras que el resto de las transiciones se reduce a micropasos cromáticos alternados entre limmas ($\approx 90\text{ cents}$) y apotomés ($\approx 114\text{ cents}$). 

La Cajita Central $C_{11} = [3, -2, 4, -1]$ anticipa este colapso microinterválico al anclar el intervalo diferencial entre el índice $4$ ($E$) y $-1$ ($F$), y entre el índice $3$ ($A$) y $-2$ ($B\flat$).

---

## 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Dinámica Modular

El constructo nodal de la teoría armónica en la cadena es el **Acorde Transformante** $T_N$. Lejos de constituir un agregado armónico estático, $T_N$ se formaliza como un complejo multifuncional cuyas notas se leen directamente desde las posiciones críticas de la cadena expandida.

### 2.4.1. Operador OVC (Optimal Voice Leading Coefficient)
La transición entre regiones tonales adyacentes en la matriz bi-eje $F_N$ exige una conducción parsimoniosa de voces regida por el desplazamiento mínimo de distancias interválicas. Se define el costo métrico de desplazamiento entre dos acordes $\mathbf{u}, \mathbf{v} \in \mathbb{R}^k$ mediante la norma $L_1$ sobre el toro microtonal:

$$\operatorname{OVC}(\mathbf{u}, \mathbf{v}) = \min_{\sigma \in \mathcal{S}_k} \sum_{i=1}^k d_{\mathbb{T}}\big(u_i, v_{\sigma(i)}\big)$$

donde $d_{\mathbb{T}}(x, y) = \min(|x - y|, 1200 - |x - y|)$ y $\mathcal{S}_k$ es el grupo simétrico de permutaciones de las $k$ voces.

En la arquitectura de $T_N$, los acordes se particionan en calidades según los deltas de la Cajita Central:
* **Mayor ($M$):** Estructurado en torno a los deltas generados por el polo $r_M = 0$.
* **Menor ($m$):** Estructurado en torno a los deltas generados por el polo $r_m = P_m$.
* **Simétrico Residual ($S_N$):** Aislado invariablemente en la posición de orden $N-3$.

Para $N=9$ y $N=11$, el **Acorde Simétrico Residual** absorbe el error de cierre del ciclo pitagórico o microtonal (el residuo no templado o el salto de comma), comportándose como el pivote de inversión armónica.

### 2.4.2. Matriz Operativa Bi-Eje ($F_N$) y Mecánica de Desplazamiento
La matriz bi-eje organiza los vectores armónicos en dos órbitas acopladas:

$$F_N = \begin{pmatrix} 
\mathbf{r}_M(c) \\ 
\mathbf{r}_m(c) 
\end{pmatrix}_{c \in \mathbb{Z}}$$

* Eje Mayor (Fila 1): Centrado en $r_M = 0$ (Tónica Mayor, $\text{T}$).
* Eje Menor (Fila 2): Centrado en $r_m = P_m$ (Tónica Menor, $\text{T}$).

Las derivaciones funcionales se obtienen aplicando un desplazamiento entero $c$ a los índices generadores:
* $c = +1 \implies$ Dominante ($\text{D}$)
* $c = -1 \implies$ Subdominante ($\text{SD}$)
* $c = +2 \implies$ Dominante Secundaria ($\text{D}_2$)
* $c = -2 \implies$ Subdominante Secundaria ($\text{SD}_2$)

```
                  EJE SUBDOMINANTE                   EJE DOMINANTE
                   (Hacia Polo m)                    (Hacia Polo M)
                         c = -2        c = -1      c = 0      c = +1        c = +2
                     [   SD_2   ]   [   SD   ]   [   T   ]   [   D    ]   [   D_2   ]
  Fila 1 (Mayor):  ...    -2            -1           0          +1           +2     ...
  Fila 2 (Menor):  ...  P_m - 2       P_m - 1       P_m        P_m + 1     P_m + 2   ...
                                                     ^
                                            Inflexión Simétrica
```

Cuando el sistema se somete a una modulación de eje, la transformación parsimoniosa de $T_N$ conmuta las notas componentes de la tríada o tétrada preservando invariantes: tres de los factores permanecen estacionarios o se mueven por micro-intervalos residuales ($\lambda$ o $a$), mientras una única voz realiza un salto conjuntivo sobre el grado de paso escalar.

---

## 2.5. Implementación Algorítmica

El siguiente script en lenguaje **SuperCollider** computa el Mapeo Acústico, ejecuta el Ordenamiento Escalar y extrae la signatura interválica de pasos ($\Delta$ cents) para cualquier configuración de $N$, aplicando las especificaciones paramétricas de *The Chain Theory*.

```supercollider
// =====================================================================
// THE CHAIN THEORY: Motor de Mapeo Acústico, Ordenamiento Escalar y OVC
// =====================================================================

(
var calculateChain = { |n, pRatio, centralBox|
    var pm, chainIndices, acousticMapped, sortedScale, stepDeltas;
    
    // 1. Cálculo del Polo Menor
    pm = (n / 2).floor.asInteger;
    ("--- Procesando N =" + n + "| P_m =" + pm + "---").postln;
    
    // 2. Mapeo Acústico: Phi(idx) = (1200 * idx * log2(p)) mod 1200
    acousticMapped = centralBox.collect { |idx|
        var rawCents = 1200 * idx * (pRatio.log2);
        var modCents = rawCents % 1200;
        if(modCents < 0) { modCents = modCents + 1200 };
        modCents;
    };
    
    // 3. Ordenamiento Escalar (S_{p, N})
    sortedScale = acousticMapped.copy.sort;
    
    // 4. Perfil Interválico: Grados de Paso (Deltas)
    stepDeltas = Array.newClear(sortedScale.size);
    (0..(sortedScale.size - 2)).do { |i|
        stepDeltas[i] = sortedScale[i + 1] - sortedScale[i];
    };
    stepDeltas[sortedScale.size - 1] = (1200 - sortedScale.last) + sortedScale.first;
    
    // Devolución de Resultados Estructurados
    (
        n: n,
        pm: pm,
        centralBox: centralBox,
        mappedAcoustic: acousticMapped,
        scalarScale: sortedScale,
        stepProfile: stepDeltas
    );
};

// --- EJECUCIÓN CON LOS DATOS DE REFERENCIA DEL MOTOR MATEMÁTICO ---

// Para N = 9: Cajita Central = [3, -1, 4, 0]
~res9 = calculateChain.value(9, 1.5, [3, -1, 4, 0]);
"Resultados N = 9 (Cajita Central):".postln;
"Cents Mapeados : ".post; ~res9.mappedAcoustic.round(0.001).postln;
"Escala Ordenada: ".post; ~res9.scalarScale.round(0.001).postln;
"Pasos Escalada : ".post; ~res9.stepProfile.round(0.001).postln;
"".postln;

// Para N = 11: Cajita Central = [3, -2, 4, -1]
~res11 = calculateChain.value(11, 1.5, [3, -2, 4, -1]);
"Resultados N = 11 (Cajita Central):".postln;
"Cents Mapeados : ".post; ~res11.mappedAcoustic.round(0.001).postln;
"Escala Ordenada: ".post; ~res11.scalarScale.round(0.001).postln;
"Pasos Escalada : ".post; ~res11.stepProfile.round(0.001).postln;
)
```

---

## 2.6. Síntesis Estructural

1. **La Cajita Central ($C_N$) no es una reducción analítica a posteriori**, sino la condición de posibilidad topológica de la cadena: define las tensiones iniciales donde coexisten de manera simultánea el germen del eje mayor ($0$) y del eje menor ($P_m$).
2. **El Mapeo Acústico ($\Phi$) desacopla la adyacencia generativa de la adyacencia de altura**. Mientras que $T_N$ encadena afinidades armónicas por distancias en $p$, $S_{p,N}$ restituye la superficie escalar transitable por pasos melódicos mínimos.
3. **La dinámica de $N=9$ a $N=11$** documenta el paso crítico desde un sistema de tripartición interválica amplia ($\langle T, \lambda, a \rangle$) hacia un continuo saturado dominado por la alternancia de microintervalos cromáticos primarios ($\lambda \approx 90.23\text{ cents}$ y $a \approx 113.69\text{ cents}$), proporcionando el sustrato micromodular que rige la conducción en el operador OVC de *The Chain Theory*.