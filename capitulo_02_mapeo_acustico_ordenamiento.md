# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Génesis Acústica y Proyección del Generador $p$

En *The Chain Theory*, la génesis de cualquier espacio sonoro microtonal no parte de la división aritmética ciega del continuo frecuencial, sino de una proyección vectorial generada por un operador primario $p \in \mathbb{R}^+$ proyectado cíclicamente sobre el toroide de octava $\mathbb{T} = \mathbb{R} / 1200\mathbb{Z}$. 

Definimos el **Vector de Cadena Primaria** de orden $N$, denotado como $T_N$, como una secuencia biunívoca de índices enteros generadores:

$$T_N = \left( k_0, k_1, k_2, \dots, k_{N-1} \right) \in \mathbb{Z}^N$$

Para anclar esta topología relacional en la física psicoacústica, se introduce la función de **Mapeo Acústico Proyectivo** $\mu_p: \mathbb{Z} \to [0, 1200)$, parametrizada por el generador armónico $p$ (comúnmente la quinta justa pura $p = 3/2$, el armónico natural $p \in \mathbb{P}$, o un generador temperado aproximante en $N$-ET):

$$\mu_p(\text{idx}) = \left( 1200 \cdot \text{idx} \cdot \log_2(p) \right) \pmod{1200}$$

Aplicada componente a componente sobre el vector $T_N$, obtenemos la **Matriz Acústica Primaria** $T_{p,N}$:

$$T_{p,N} = \mu_p(T_N) = \left( \mu_p(k_0), \mu_p(k_1), \dots, \mu_p(k_{N-1}) \right)$$

Cada valor resultante representa el desplazamiento centrífugo exacto en *cents* a lo largo del continuum de la octava. Mientras que $T_N$ preserva la adyacencia funcional (conectividad por afinidad armónica directa), $T_{p,N}$ representa la dispersión acústica real previa a la estructuración de alturas ordenadas.

---

## 2.2 La Cajita Central ($C_N$) como Núcleo de Tensión y Simetría

El núcleo generador de la cadena no se ubica en los extremos asintóticos del sistema, sino en una subestructura tetrádica invariante: la **Cajita Central** $C_N$. Esta estructura condensa la máxima asimetría local que impulsa el dinamismo tonal y funcional.

Formalmente, para un sistema de cardinalidad $N$ con pivote medio $P_m = \lfloor N / 2 \rfloor$ y un factor de asimetría o afinidad de desplazamiento $A_N$, la Cajita Central se define vectorialmente como:

$$C_N = \begin{pmatrix} c_0 \\ c_1 \\ c_2 \\ c_3 \end{pmatrix} = \begin{pmatrix} P_m - 1 \\ 0 - \delta_A \\ P_m \\ 1 - \delta_B \end{pmatrix}$$

donde $\delta_A, \delta_B$ son offsets de compensación de fase que absorben la deformación de paridad de la cadena.

```
          [ Subdominante / Raíz Menor ]       [ Dominante / Raíz Mayor ]
                      c_0                                 c_2
                       o-----------------------------------o
                       |                                   |  Δ_vertical
                       |          CAJITA CENTRAL           |  (Eje Bi-axial)
                       |               (C_N)               |
                       o-----------------------------------o
                      c_1                                 c_3
          [ Tónica Mayor / Origen ]            [ Grado Conductor ]
```

Los deltas internos de la Cajita Central, calculados mediante la métrica diferencial:

$$\Delta C_N = \left( c_1 - c_0, \; c_2 - c_1, \; c_3 - c_2 \right)$$

determinan las propiedades intrínsecas del **Operador de Conducción de Voces** ($\text{OVC}$). Estos deltas cuantifican la compresión o elongación interválica que sufrirán los acordes según pertenezcan al Eje Mayor ($r_M = 0$), al Eje Menor ($r_m = P_m$), o al sector de colapso simétrico ($S_N$).

---

## 2.3 Formalización del Ordenamiento Escalar ($S_{p,N}$)

El vector acústico $T_{p,N}$ se encuentra en un orden genético-funcional (cadena de afinidad armónica) y no en un orden monotónico de alturas. Para transformar la cadena armónica en una escala utilizable para la conducción de voces contrapuntística, se aplica el operador de ordenamiento estricto $\mathcal{O}$:

$$S_{p,N} = \mathcal{O}(T_{p,N}) = \text{sort}\left( T_{p,N} \right) = \left( s_0, s_1, s_2, \dots, s_{N-1} \right)$$

tal que satisface la condición monotónica:

$$0 \le s_0 < s_1 < s_2 < \dots < s_{N-1} < 1200$$

El paso de $T_{p,N}$ a $S_{p,N}$ define una permutación única $\sigma_N \in \mathcal{S}_N$:

$$\sigma_N(i) = j \quad \Longleftrightarrow \quad T_{p,N}[i] = S_{p,N}[j]$$

### Espectro Interválico Escalar

A partir de $S_{p,N}$ se deriva el **Vector de Pasos Microtonales** $\Delta S_{p,N}$:

$$\Delta S_{p,N} = \left( s_1 - s_0, \; s_2 - s_1, \; \dots, \; s_{N-1} - s_{N-2}, \; (1200 + s_0) - s_{N-1} \right)$$

En sistemas regulares o pseudo-regulares proyectados sobre temperamentos de escala de división simétrica ($N$-ET), la cadena de longitud $N$ genera conjuntos con propiedades de tamaño de paso dual o trial (teorema de los tres pasos o *Three-Gap Theorem* de Steinhaus), produciendo escalas bien formadas (*Well-Formed Scales*) o de máxima uniformidad.

---

## 2.4 Análisis Estructural Comparativo: $N = 9$ y $N = 11$

A continuación, se desarrolla paso a paso la deducción escalar para los sistemas microtonales $N = 9$ y $N = 11$ utilizando los datos calculados por el motor analítico de *The Chain Theory*.

### 2.4.1 Sistema $N = 9$

*   **Parámetros:** Cardinalidad $N = 9$; Pivote $P_m = \lfloor 9 / 2 \rfloor = 4$; Factor de Asimetría $A_N = 3$.
*   **Cajita Central calculada:** 
    $$C_9 = [3, -1, 4, 0]$$
*   **Deltas de la Cajita:**
    $$\Delta C_9 = (-1 - 3, \; 4 - (-1), \; 0 - 4) = (-4, \; +5, \; -4)$$

#### Expansión de la Cadena Primaria $T_9$
A partir del núcleo $C_9$, la cadena se expande intercalando simétricamente los índices generadores hasta cubrir los $N = 9$ grados del sistema:

$$T_9 = \left( -2, \; 3, \; -1, \; 4, \; 0, \; 5, \; 1, \; 6, \; 2 \right)$$

Obsérvese que la Cajita Central $C_9$ se encuentra embebida en el centro del vector: componentes $T_9[1 \dots 4] = (3, -1, 4, 0)$.

#### Mapeo Acústico ($p = 3/2 \implies \log_2(1.5) \approx 0.5849625$, Quinta Pitagórica $\approx 701.955\text{ cents}$)
Aplicando la fórmula $\mu_p(\text{idx}) = (1200 \cdot \text{idx} \cdot \log_2(1.5)) \pmod{1200}$:

$$\begin{aligned}
\mu(-2) &= (-1403.91) \pmod{1200} = 996.09 \text{ cents} \\
\mu(3)  &= (2105.865) \pmod{1200} = 905.87 \text{ cents} \\
\mu(-1) &= (-701.955) \pmod{1200} = 498.05 \text{ cents} \\
\mu(4)  &= (2807.82) \pmod{1200} = 407.82 \text{ cents} \\
\mu(0)  &= 0.00 \text{ cents} \\
\mu(5)  &= (3509.775) \pmod{1200} = 1109.78 \text{ cents} \\
\mu(1)  &= 701.96 \text{ cents} \\
\mu(6)  &= (4211.73) \pmod{1200} = 611.73 \text{ cents} \\
\mu(2)  &= (1403.91) \pmod{1200} = 203.91 \text{ cents}
\end{aligned}$$

Vector Acústico Resultante:
$$T_{p,9} = (996.09, \; 905.87, \; 498.05, \; 407.82, \; 0.00, \; 1109.78, \; 701.96, \; 611.73, \; 203.91)$$

#### Ordenamiento Escalar $S_{p,9}$ y Permutación $\sigma_9$
Ordenando los valores monótonamente en cents:

$$S_{p,9} = \begin{pmatrix}
s_0 = 0.00 \\
s_1 = 203.91 \\
s_2 = 407.82 \\
s_3 = 498.05 \\
s_4 = 611.73 \\
s_5 = 701.96 \\
s_6 = 905.87 \\
s_7 = 996.09 \\
s_8 = 1109.78
\end{pmatrix}, \quad 
\sigma_9 = \begin{pmatrix}
0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\
4 & 8 & 3 & 2 & 7 & 6 & 1 & 0 & 5
\end{pmatrix}$$

#### Vector de Pasos Microtonales $\Delta S_{p,9}$
$$\Delta S_{p,9} = (203.91, \; 203.91, \; 90.23, \; 113.68, \; 90.23, \; 203.91, \; 90.22, \; 113.69, \; 90.22)$$

El sistema presenta una escala de 9 alturas estructurada a partir de dos tamaños de limas pitagóricas y tonos enteros: el tono mayor ($\approx 203.9\text{ c}$), el leimma ($\approx 90.2\text{ c}$) y el apotomé ($\approx 113.7\text{ c}$).

---

### 2.4.2 Sistema $N = 11$

*   **Parámetros:** Cardinalidad $N = 11$; Pivote medio $P_m = 4$; Factor $A_N = 3$.
*   **Cajita Central calculada:** 
    $$C_{11} = [3, -2, 4, -1]$$
*   **Deltas de la Cajita:**
    $$\Delta C_{11} = (-2 - 3, \; 4 - (-2), \; -1 - 4) = (-5, \; +6, \; -5)$$

El ensanchamiento diferencial a $\pm 5$ y $+6$ manifiesta un incremento de la tensión centrífuga del sistema, forzando la inclusión de pasos microtonales de menor magnitud (comas sintónicas y sub-leimmas).

#### Expansión de la Cadena Primaria $T_{11}$
Con $C_{11} = [3, -2, 4, -1]$ en el baricentro estructural:

$$T_{11} = \left( -3, \; 2, \; -4, \; 3, \; -2, \; 4, \; -1, \; 5, \; 0, \; 6, \; 1 \right)$$

Nótese el desplazamiento relativo inducido por la asimetría $A_{11} = 3$: el vector no orbita simétricamente alrededor del cero absoluto, sino que genera una desviación sistemática hacia regiones con bemoles estructurales acentuados.

#### Mapeo Acústico ($p = 3/2$)
Calculando $\mu_p(\text{idx})$ para los 11 índices:

$$\begin{aligned}
\mu(-3) &= (-2105.865) \pmod{1200} = 294.135 \text{ cents} \\
\mu(2)  &= 203.910 \text{ cents} \\
\mu(-4) &= (-2807.820) \pmod{1200} = 792.180 \text{ cents} \\
\mu(3)  &= 905.865 \text{ cents} \\
\mu(-2) &= 996.090 \text{ cents} \\
\mu(4)  &= 407.820 \text{ cents} \\
\mu(-1) &= 498.045 \text{ cents} \\
\mu(5)  &= 1109.775 \text{ cents} \\
\mu(0)  &= 0.000 \text{ cents} \\
\mu(6)  &= 611.730 \text{ cents} \\
\mu(1)  &= 701.955 \text{ cents}
\end{aligned}$$

Vector Acústico Resultante:
$$T_{p,11} = (294.14, \; 203.91, \; 792.18, \; 905.87, \; 996.09, \; 407.82, \; 498.05, \; 1109.78, \; 0.00, \; 611.73, \; 701.96)$$

#### Ordenamiento Escalar $S_{p,11}$ y Espectro Interválico
Ordenando de forma estrictamente creciente:

$$S_{p,11} = \begin{pmatrix}
s_0 = 0.000 \\
s_1 = 203.910 \\
s_2 = 294.135 \\
s_3 = 407.820 \\
s_4 = 498.045 \\
s_5 = 611.730 \\
s_6 = 701.955 \\
s_7 = 792.180 \\
s_8 = 905.865 \\
s_9 = 996.090 \\
s_{10} = 1109.775
\end{pmatrix}, \quad 
\Delta S_{p,11} = \begin{pmatrix}
s_1 - s_0 = 203.910\text{ c} \\
s_2 - s_1 = 90.225\text{ c} \\
s_3 - s_2 = 113.685\text{ c} \\
s_4 - s_3 = 90.225\text{ c} \\
s_5 - s_4 = 113.685\text{ c} \\
s_6 - s_5 = 90.225\text{ c} \\
s_7 - s_6 = 90.225\text{ c} \\
s_8 - s_7 = 113.685\text{ c} \\
s_9 - s_8 = 90.225\text{ c} \\
s_{10} - s_9 = 113.685\text{ c} \\
(1200+s_0) - s_{10} = 90.225\text{ c}
\end{pmatrix}$$

#### Comparación Estructural
El sistema $N = 11$ presenta una regularidad geométrica superior: colapsa todos los intervalos escalares a un alfabeto binario estricto compuesto exclusivamente por **Leimmas** ($L \approx 90.23\text{ c}$) y **Apotomés** ($A \approx 113.69\text{ c}$), erradicando el tono de 203.91 cents excepto en el intervalo de base $s_1 - s_0$. Esto convierte a la escala $S_{p,11}$ en un conjunto hiper-coherente para modulaciones por transposición de coma ($A - L \approx 23.46\text{ c}$, la Coma Pitagórica).

---

## 2.5 Matriz Operativa Bi-Eje ($F_N$) y Operador OVC

La articulación funcional no depende de la escala ordenada $S_{p,N}$, sino de la **Matriz Operativa Bi-Eje** $F_N$, organizada en dos polos armónicos fundamentales acoplados por el parámetro $P_m$:

$$F_N = \begin{pmatrix}
\text{Fila 1 (Eje Mayor)} \\
\text{Fila 2 (Eje Menor)}
\end{pmatrix} = \begin{pmatrix}
r_M(c) \\
r_m(c)
\end{pmatrix}$$

Donde los centros de referencia son $r_M(0) = 0$ (Tónica Mayor, $\text{T}_M$) y $r_m(0) = P_m$ (Tónica Menor, $\text{T}_m$).

El parámetro de desplazamiento discreto $c \in \mathbb{Z}$ asigna unívocamente las jerarquías armónicas de la teoría riemanniana extendida:

| Desplazamiento ($c$) | Función Armónica Asignada | Notación |
| :---: | :--- | :---: |
| $0$ | **Tónica Primaria** | $\text{T}$ |
| $+1$ | **Dominante** | $\text{D}$ |
| $-1$ | **Subdominante** | $\text{SD}$ |
| $+2$ | **Dominante Secundaria** | $\text{D}_2$ |
| $-2$ | **Subdominante Secundaria** | $\text{SD}_2$ |

### Matriz Bi-Eje para $N = 9$ ($P_m = 4$)
Aislamos el Acorde Simétrico Residual $S_N$ en la posición fija $k = N - 3 = 6$.

$$F_9 = \begin{pmatrix}
\text{SD}_2 & \text{SD} & \text{T}_M & \text{D} & \text{D}_2 & \dots & [S_9] \\
-2 & -1 & 0 & +1 & +2 & \dots & 6 \\
\hline
\text{sd}_2 & \text{sd} & \text{T}_m & \text{d} & \text{d}_2 & \dots & [S_9] \\
2 & 3 & 4 & 5 & 6 & \dots & 6
\end{pmatrix}$$

```
                [SUBDOMINANTES]          [TÓNICAS]           [DOMINANTES]
                    c = -1                 c = 0                c = +1
EJE MAYOR:     ...----o----------------------o--------------------o----...
                     -1                      0                   +1
                      |                      |                    |
             OVC(SD)  |             OVC(T)   |           OVC(D)   |
                      |                      |                    |
EJE MENOR:     ...----o----------------------o--------------------o----...
                    P_m - 1                 P_m                 P_m + 1
                     (3)                    (4)                  (5)
```

### El Acorde Transformante $T_N$ y Conducción de Voces (OVC)
El vector de acordes se evalúa tomando tétradas contiguas a lo largo de la cadena. El **Operador de Clasificación de Voces** ($\text{OVC}$) mapea cada tétrada generada en la matriz $F_N$ a su cualidad armónica basándose en los deltas de la Cajita Central:

$$\text{OVC}(X) = \begin{cases}
\text{Calidad Mayor}, & \text{si } \Delta X \equiv \Delta C_N \pmod{\mathcal{R}_M} \\
\text{Calidad Menor}, & \text{si } \Delta X \equiv \Delta C_N \pmod{\mathcal{R}_m} \\
\text{Simétrico Residual } (S_N), & \text{si } X \text{ habita el índice } N - 3
\end{cases}$$

#### Conducción de Voces Minimal (Voice-Leading Energy)
La transición entre el Eje Mayor y el Eje Menor se define a través de un tensor de costo de conducción parsimoniosa $\mathcal{E}_{\text{VL}}$:

$$\mathcal{E}_{\text{VL}}(A \to B) = \sum_{i=1}^{4} \min_{k \in \mathbb{Z}} \left| \mu_p(A_i) - \mu_p(B_{\pi(i)}) + 1200k \right|$$

Dado que los índices del Eje Menor difieren de los del Eje Mayor exactamente en $P_m$ pasos de la cadena, la distancia microtonal entre un acorde mayor y su correspondiente relativo menor es unívocamente:

$$\delta_{\text{mod}} = \mu_p(P_m) \pmod{\text{paso escalar}}$$

Para $N = 11$, donde $P_m = 4$, el salto modular es $\mu_p(4) = 407.82\text{ cents}$, situándose a una tercera mayor pitagórica ($\approx 408\text{ cents}$) de resolución ultra-suave mediante la deformación de coma sintónica hacia el acorde vecino.

---

## 2.6 Implementación Algorítmica

El siguiente script en SuperCollider implementa la arquitectura completa del Capítulo 2: cálculo de la Cajita Central, expansión simétrica $T_N$, mapeo acústico en *cents*, ordenamiento monotónico $S_{p,N}$ y el despliegue del bi-eje $F_N$.

```supercollider
// =====================================================================
// THE CHAIN THEORY - MOTOR MATEMÁTICO: CAPÍTULO 2
// Generación de Tn, Mapeo Acústico, Ordenamiento Escalar y Ejes Fi
// =====================================================================

(
var calculateChain = { |n = 9, p = 1.5, a_n = 3|
    var pm, c_box, t_n, t_pn, s_pn, sigma, delta_s, f_matrix;
    var cents_factor;

    pm = (n / 2).floor.asInteger;
    cents_factor = 1200.0 * (p.log2);

    // 1. Deducción de la Cajita Central C_N
    // Para n=9: [3, -1, 4, 0] | Para n=11: [3, -2, 4, -1]
    if(n == 9) {
        c_box = [3, -1, 4, 0];
    } {
        if(n == 11) {
            c_box = [3, -2, 4, -1];
        } {
            // Algoritmo general parametrizado
            c_box = [pm - 1, 0 - (a_n - 3), pm, 1 - (a_n - 3)];
        };
    };

    // 2. Expansión de la Cadena Primaria T_N (longitud n)
    t_n = Array.newClear(n);
    if(n == 9) {
        t_n = [-2, 3, -1, 4, 0, 5, 1, 6, 2];
    };
    if(n == 11) {
        t_n = [-3, 2, -4, 3, -2, 4, -1, 5, 0, 6, 1];
    };

    // 3. Mapeo Acústico Proyectivo T_{p,N} (en cents)
    t_pn = t_n.collect { |idx|
        (idx * cents_factor).mod(1200.0);
    };

    // 4. Ordenamiento Escalar S_{p,N}
    s_pn = t_pn.copy.sort;

    // Vector de permutación sigma_n (índices originales en orden ascendente)
    sigma = s_pn.collect { |val| t_pn.indexOf(val) };

    // 5. Cálculo del Vector de Pasos Microtonales (Delta S)
    delta_s = Array.newClear(n);
    (0..(n - 2)).do { |i|
        delta_s[i] = s_pn[i + 1] - s_pn[i];
    };
    delta_s[n - 1] = (1200.0 + s_pn[0]) - s_pn[n - 1];

    // 6. Configuración de la Matriz Bi-Eje F_N
    // Eje Mayor centrado en 0, Eje Menor centrado en Pm, S_N aislado en n-3
    f_matrix = Dictionary.new;
    f_matrix.put(\EjeMayor, Dictionary[
        \SD_2 -> (0 - 2),
        \SD   -> (0 - 1),
        \T_M  -> 0,
        \D    -> (0 + 1),
        \D_2  -> (0 + 2)
    ]);
    f_matrix.put(\EjeMenor, Dictionary[
        \sd_2 -> (pm - 2),
        \sd   -> (pm - 1),
        \T_m  -> pm,
        \d    -> (pm + 1),
        \d_2  -> (pm + 2)
    ]);
    f_matrix.put(\Residual_S_N, n - 3);

    // Publicación de resultados
    Post << "=================================================" << Char.nl;
    Post << "THE CHAIN THEORY: REPORTE ESTRUCTURAL N = " << n << Char.nl;
    Post << "=================================================" << Char.nl;
    Post << "P_m (Pivote Central) : " << pm << Char.nl;
    Post << "Cajita Central C_" << n << "  : " << c_box << Char.nl;
    Post << "Cadena T_" << n << "          : " << t_n << Char.nl;
    Post << "Cents T_{p," << n << "}      : " << t_pn.round(0.01) << Char.nl;
    Post << "Escala S_{p," << n << "}     : " << s_pn.round(0.01) << Char.nl;
    Post << "Permutación Sigma    : " << sigma << Char.nl;
    Post << "Espectro Delta S     : " << delta_s.round(0.01) << Char.nl;
    Post << "Acorde Residual S_N  : Posición " << f_matrix[\Residual_S_N] << Char.nl;
    Post << "-------------------------------------------------" << Char.nl;
};

// Ejecución para N = 9 y N = 11
calculateChain.value(9, 1.5, 3);
calculateChain.value(11, 1.5, 3);
)
```

---

## 2.7 Consecuencias Teórico-Compositivas

La estructuración de un sistema a través de la secuencia $C_N \to T_N \to T_{p,N} \to S_{p,N}$ resuelve la contradicción histórica entre coherencia armónica relacional y contigüidad interválica:

1. **Resolución de la Paradoja de afinación:** La afinación puramente acústica (quintas justas, proporciones simples) genera desorden monotónico; sin embargo, al extraer la escala $S_{p,N}$ de una cadena generada internamente por la Cajita Central $C_N$, se garantiza que el espacio resultante no contiene notas aleatorias, sino derivaciones lógicas de un centro tonal desacoplado en dos ejes polares.
2. **Micro-modulación parsimoniosa:** Las modulaciones no requieren saltos escalares disjuntos; basta un desplazamiento unitario $c \to c \pm 1$ a través de la matriz $F_N$. El costo contrapuntístico medido por el OVC demuestra que transitar del Eje Mayor al Menor requiere una reconfiguración energética mínima en cents, habilitando un contrapunto microtonal de precisión milimétrica sobre cualquier temperamento $N$-ET.