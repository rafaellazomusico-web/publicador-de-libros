# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

### 2.1. Mapeo Acústico e Intervalos Microtonales desde la Cajita Central

La formalización de los temperamentos iguales no estándar ($N$-ET) exige una reconciliación entre la geometría cíclica del espacio de alturas $\mathbb{Z}_N$ y el espectro armónico continuo $\mathbb{R}^+$. En este marco, definimos la **Cajita Central** $\mathcal{C}_N$ como el operador tensorial o vector de estados:

$$\mathcal{C}_N = [c_1, c_2, c_3, c_4] \in \mathbb{Z}^4$$

que codifica la desviación y asignación estructural de los componentes interválicos mínimos respecto a la malla de armónicos fundamentales (específicamente la proyección de los armónicos 3, 5 y 7 proyectados en el espacio logarítmico modular).

En un sistema de $N$ divisiones iguales de la octava, la función de mapeo acústico $f_{N}: \mathbb{Z}_N \to \mathbb{R}$ mapea cada grado entero $k \in \mathbb{Z}_N$ a su valor en cents:

$$\Phi_N(k) = k \cdot \frac{1200}{N} \quad [\text{cents}]$$

La Cajita Central actúa como la matriz de acoplamiento de micro-desviaciones:

$$\mathcal{C}_N = [\Delta_3, \delta_{\text{sub}}, \Delta_5, \delta_{\text{sup}}]$$

donde:
*   $c_1 = \Delta_3$: Proyección del ancla o generador primario ($A_N$).
*   $c_2 = \delta_{\text{sub}}$: Grado de desviación inferior o alteración cromática descendente relativa al punto de consonancia.
*   $c_3 = P_m$: Densidad modal o umbral de grados de paso.
*   $c_4 = \delta_{\text{sup}}$: Vector de cierre superior o corrección de coma cíclica.

A partir de $\mathcal{C}_N$, los intervalos microtonales fundamentales se derivan como la cuantización en la malla de paso $\delta_N = \frac{1200}{N}$. La interacción de estas componentes produce intervalos neutros característicos (terceras neutras, segundas supermayores, cuartas subdisminuidas) cuya viabilidad acústica queda parametrizada por la relación de error cuadrático respecto a los intervalos justos de la serie armónica:

$$\varepsilon_N(p/q) = \min_{k \in \mathbb{Z}_N} \left| 1200 \log_2\left(\frac{p}{q}\right) - k \frac{1200}{N} \right|$$

---

### 2.2. Ordenamiento Escalar, Grados de Paso ($P_m$) y Simetría Tonal

El ordenamiento de las alturas en una escala generada en $N$-ET no sigue necesariamente la distribución diatónica tradicional de pasos de tono y semitono ($L$ y $s$). En su lugar, el comportamiento escalar se rige por:

1. **El Grado de Paso ($P_m$):** El parámetro $P_m = 4$ determina la cardinalidad mínima de paso requerida para atravesar una región interválica sin generar discontinuidades de conducción espectral mayores a la distancia crítica psicoacústica.
2. **El Ancla Estructural ($A_N$):** Con $A_N = 3$, la escala se vertebra en torno a un intervalo pivote que delimita el esqueleto armónico primario (un tricordio o un generador ternario).

Para proyectar la cadena tonal en sistemas mayores $N$-ET, se define el conjunto generador escalar $\mathcal{E}_N \subset \mathbb{Z}_N$ mediante la iteración modular de una matriz de traslación afín:

$$x_{j+1} = (x_j + A_N + \omega_j \cdot P_m) \pmod N$$

donde $\omega_j \in \{-1, 0, 1\}$ es un factor dinámico de ponderación escalar extraído de los índices internos de $\mathcal{C}_N$.

#### Simetría Axial e Inversional

La cadena tonal se organiza en una órbita autosimétrica dentro del espacio cociente $\mathbb{Z}_N$. Si se define el eje de simetría $S \in \mathbb{Z}_N$, la involución de la escala $\mathcal{I}_S: \mathbb{Z}_N \to \mathbb{Z}_N$ viene dada por:

$$\mathcal{I}_S(x) = (2S - x) \pmod N$$

Un sistema escalar en $N$-ET es *estructuralmente simétrico* si y solo si:

$$\mathcal{I}_S(\mathcal{E}_N) = \mathcal{E}_N$$

En sistemas donde $P_m = 4$ y $A_N = 3$, la simetría tonal se manifiesta a través de un eje dual (un bicentro) provisto por los grados complementarios que anulan las desviaciones acumuladas en $\mathcal{C}_N$.

---

### 2.3. Aplicación Práctica y Análisis Estructural Paso a Paso: $N = 9$ y $N = 11$

```
                   SISTEMAS N-ET COMPARADOS
                   
      N = 9 (Paso fundamental: 133.33 cents)
      0       1       2       3       4       5       6       7       8       0
      |-------|-------|-------|-------|-------|-------|-------|-------|-------|
      0.0   133.3   266.7   400.0   533.3   666.7   800.0   933.3  1066.7  1200.0
                              ^ A_9=3         ^ P_m=4 (paso)
                              
      N = 11 (Paso fundamental: 109.09 cents)
      0     1     2     3     4     5     6     7     8     9    10     0
      |-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
      0.0 109.1 218.2 327.3 436.4 545.5 654.5 763.6 872.7 981.8 1090.9 1200.0
                          ^ A_11=3    ^ P_m=4 (paso)
```

#### 2.3.1. Caso $N = 9$

*   **Parámetros:** $\mathcal{C}_9 = [3, -1, 4, 0]$, $P_m = 4$, $A_N = 3$.
*   **Paso básico:** $\Phi_9(1) = \frac{1200}{9} = 133.33$ cents.

##### 1. Mapeo de la Cajita Central
*   $c_1 = 3 \implies \Phi_9(3) = 3 \times 133.33 = 400.00$ cents (Tercera Mayor Justa/Pitagórica perfecta: $5/4 \approx 386.3$ cents, error de $+13.69$ cents).
*   $c_2 = -1 \implies \Phi_9(-1 \equiv 8) = 1066.67$ cents (Séptima menor subarmónica, desvío descendente de un paso).
*   $c_3 = 4 \implies P_m = 4 \implies \Phi_9(4) = 533.33$ cents (Cuarta aumentada neutra o sub-quinta).
*   $c_4 = 0 \implies$ Cierre cíclico puro sin residuo de coma interna sobre el módulo 9.

##### 2. Construcción de la Escala Estructural
Utilizando el ancla $A_9 = 3$ y el vector de paso $P_m = 4$, generamos el ciclo estructural sobre $\mathbb{Z}_9$:

$$\text{Núcleo primario: } \mathcal{K}_9 = \{0, 3, 6\}$$

Este núcleo particiona el espacio de 9 alturas en tres regiones de equivalencia simétrica de $400$ cents cada una (sistema simétrico augmentado). Los grados de paso intermedios son proyectados por $P_m$:

$$\text{Expansión: } x_k = \{k \cdot P_m \pmod 9\}_{k=0}^8 = \{0, 4, 8, 3, 7, 2, 6, 1, 5\}$$

Reordenando de forma escalar sobre $\mathbb{Z}_9$:

$$\mathcal{E}_9 = \{0, 1, 2, 3, 4, 5, 6, 7, 8\}$$

| Grado | Cents | Razón Justa Próxima | Intervalo Aproximado | Error |
|:---:|:---:|:---:|:---:|:---:|
| $0$ | $0.00$ | $1/1$ ($0.0$ c) | Tónica | $0.0$ c |
| $1$ | $133.33$ | $13/12$ ($138.6$ c) | Segunda menor neutra | $-5.3$ c |
| $2$ | $266.67$ | $7/6$ ($266.9$ c) | Tercera menor subdisminuida / Septimal | $-0.2$ c |
| $3$ | $400.00$ | $5/4$ ($386.3$ c) | Tercera mayor pura | $+13.7$ c |
| $4$ | $533.33$ | $11/8$ ($551.3$ c) | Cuarta hiper-aumentada | $-18.0$ c |
| $5$ | $666.67$ | $3/2$ ($702.0$ c) | Quinta deficiente (Tercio de tritono invertido) | $-35.3$ c |
| $6$ | $800.00$ | $8/5$ ($813.7$ c) | Sexta menor pura | $-13.7$ c |
| $7$ | $933.33$ | $12/7$ ($933.1$ c) | Sexta septimal mayor / Séptima disminuida | $+0.2$ c |
| $8$ | $1066.67$ | $15/8$ ($1088.3$ c) | Séptima mayor subneutra | $-21.6$ c |

*Nota compositiva:* La quinta ($k=5$, $666.67$ cents) exhibe un temperamento severo; por tanto, la estabilidad estructural se transfiere obligatoriamente al soporte triádico simétrico $[0, 3, 6]$, desplazando la consonancia acústica clásica hacia una estabilidad por simetría interválica.

---

#### 2.3.2. Caso $N = 11$

*   **Parámetros:** $\mathcal{C}_{11} = [3, -2, 4, -1]$, $P_m = 4$, $A_N = 3$.
*   **Paso básico:** $\Phi_{11}(1) = \frac{1200}{11} = 109.09$ cents.

##### 1. Mapeo de la Cajita Central
*   $c_1 = 3 \implies \Phi_{11}(3) = 327.27$ cents (Tercera neutra undecimal: armónico 11 $\approx 347.4$ cents, con desviación subarmónica de $-20.13$ cents).
*   $c_2 = -2 \implies \Phi_{11}(-2 \equiv 9) = 981.82$ cents (Séptima menor neutra, altamente consonante con el armónico 7 corregido: $7/4 \approx 968.8$ cents).
*   $c_3 = 4 \implies P_m = 4 \implies \Phi_{11}(4) = 436.36$ cents (Tercera mayor undecimal super-aumentada).
*   $c_4 = -1 \implies$ Factor de desfase microtonal cíclico implícito en el cierre de la octava.

##### 2. Construcción y Ordenamiento Escalar
La generación de la escala a partir del ancla $A_{11} = 3$ y los grados de paso $P_m = 4$ opera como una órbita coprima, pues $\gcd(4, 11) = 1$ y $\gcd(3, 11) = 1$:

$$\text{Órbita generatriz: } k \cdot A_{11} \pmod{11} \implies \{0, 3, 6, 9, 1, 4, 7, 10, 2, 5, 8\}$$

Ordenamiento escalar en $\mathbb{Z}_{11}$:

$$\mathcal{E}_{11} = \{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$$

| Grado | Cents | Razón Justa Próxima | Intervalo Acústico Representado | Error |
|:---:|:---:|:---:|:---:|:---:|
| $0$ | $0.00$ | $1/1$ ($0.0$ c) | Fundamental | $0.0$ c |
| $1$ | $109.09$ | $12/11$ ($150.6$ c) | Semitono undecimal angosto | $-41.5$ c |
| $2$ | $218.18$ | $8/7$ ($231.2$ c) | Tono septimal entero | $-13.0$ c |
| $3$ | $327.27$ | $11/9$ ($347.4$ c) | Tercera neutra undecimal | $-20.1$ c |
| $4$ | $436.36$ | $5/4$ ($386.3$ c) o $9/7$ ($435.1$ c) | Tercera mayor superdensa septimal | $+1.3$ c |
| $5$ | $545.45$ | $11/8$ ($551.3$ c) | Cuarta undecimal pura | $-5.8$ c |
| $6$ | $654.55$ | $16/11$ ($648.7$ c) | Quinta undecimal angosta | $+5.8$ c |
| $7$ | $763.64$ | $14/9$ ($764.9$ c) | Sexta menor subseptimal | $-1.3$ c |
| $8$ | $872.73$ | $18/11$ ($852.6$ c) | Sexta neutra undecimal | $+20.1$ c |
| $9$ | $981.82$ | $7/4$ ($968.8$ c) | Séptima menor septimal pura | $+13.0$ c |
| $10$ | $1090.91$ | $22/12$ ($1049.4$ c) | Séptima mayor undecimal angosta | $+41.5$ c |

*Observación analítica:* $N=11$ es un sistema armónico excepcionalmente apto para relaciones del armónico 11 ($11/8$, $11/9$, $16/11$) y armónico 7 ($9/7$, $7/4$), presentando errores inferiores a 6 cents en los grados clave $4$, $5$, $6$ y $7$.

---

### 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Modulaciones Microtonales

#### Formalización del Acorde Transformante $T_N$

Definimos el **Acorde Transformante** $T_N \in \mathcal{P}(\mathbb{Z}_N)$ como un conjunto ordenado de clases de alturas:

$$T_N = \langle v_1, v_2, \dots, v_k \rangle^T, \quad v_i \in \mathbb{Z}_N$$

cuya estructura interválica interna maximiza el número de grados de paso generados por $P_m$ y satisface la ecuación de equilibrio acústico definida por la Cajita Central:

$$\sum_{i=1}^k (v_{i+1} - v_i) \equiv c_1 + c_3 \equiv A_N + P_m \pmod N$$

El operador de transformación parsimoniosa $\mathcal{T}_{\vec{\mu}}: \mathbb{Z}_N^k \to \mathbb{Z}_N^k$ desplaza el acorde según el vector de desplazamiento de voz mínima $\vec{\mu} = (\mu_1, \mu_2, \dots, \mu_k)$ donde $\mu_i \in \{-1, 0, 1\}$.

La métrica de coste de conducción de voces (distancia Manhattan o norma $L_1$) sobre el toro multidimensional $\mathbb{T}^k_N$ es:

$$\mathcal{D}_{L_1}(X, Y) = \sum_{i=1}^k |y_i - x_i|_{\mathbb{Z}_N}$$

donde $|a - b|_{\mathbb{Z}_N} = \min(|a - b|, N - |a - b|)$.

#### Conducción de Voces en $N = 9$

En $N = 9$, el ancla $A_9 = 3$ induce la división simétrica triádica. Definimos el Acorde Transformante fundamental como el tricordio mixto derivado de $\mathcal{C}_9$:

$$T_9 = \langle 0, 3, 4 \rangle$$

*   Intervalos internos: $\Delta(0 \to 3) = 3$ ($400$ cents), $\Delta(3 \to 4) = 1$ ($133.33$ cents), $\Delta(4 \to 0) = 5$ ($666.67$ cents).
*   La superposición de la tercera mayor justa ($400$ cents) con el paso microtonal adyacente ($133.33$ cents) crea una disonancia crítica concentrada que actúa como resorte de modulación.

##### Modulación Parsimoniosa en $N=9$:
Para modular entre regiones axiales del espacio modular $\mathbb{Z}_9$, se aplica la permutación por desplazamiento mínimo:

$$\begin{aligned}
T_9^{(0)} &= \langle 0, 3, 4 \rangle \\
&\Downarrow \vec{\mu} = (0, -1, 0) \\
T_9^{(1)} &= \langle 0, 2, 4 \rangle \quad (\text{Tríada neutra: transiciones a pasos iguales de } 266.67 \text{ cents}) \\
&\Downarrow \vec{\mu} = (0, 0, +1) \\
T_9^{(2)} &= \langle 0, 2, 5 \rangle \equiv \langle 5, 0, 2 \rangle \quad (\text{Rotación al centro tonal secundario } k = 5)
\end{aligned}$$

El coste total de esta transición modulante es:

$$\mathcal{D}_{L_1}(T_9^{(0)}, T_9^{(2)}) = |0| + |-1| + |1| = 2 \text{ pasos microtonales } (266.67 \text{ cents acumulados})$$

```
Espacio de Modulación T_9:
    [0, 3, 4]  ---(μ₂ = -1)--->  [0, 2, 4]  ---(μ₃ = +1)--->  [0, 2, 5]
    (Tensión)                   (Neutro)                     (Eje k=5)
```

Esta operación transfiere la estabilidad armónica desde el eje modal $0$ hasta el polo modal $5$ sin recurrir al ciclo de quintas tradicional, ausente en $N=9$.

---

#### Conducción de Voces en $N = 11$

En $N = 11$, el acorde transformante incorpora la polaridad del armónico 11 ($11/8$) mediante el ancla $A_{11} = 3$ y el paso $P_m = 4$. Formamos la tétrada transformante:

$$T_{11} = \langle 0, 3, 5, 9 \rangle$$

*   Intervalos internos:
    *   $\Delta(0 \to 3) = 3$ ($327.27$ c, Tercera neutra undecimal).
    *   $\Delta(3 \to 5) = 2$ ($218.18$ c, Tono septimal).
    *   $\Delta(5 \to 9) = 4$ ($436.36$ c, Tercera mayor undecimal superdensa).
    *   $\Delta(9 \to 0) = 2$ ($218.18$ c, Tono septimal).

$T_{11}$ contiene una simetría interna palindrómica en sus intervalos: $\langle 3, 2, 4, 2 \rangle$, unida rígidamente al vector de la Cajita Central $[3, -2, 4, -1]$.

##### Mecanismo de Modulación Microtonal (Tétrada Pivote Undecimal):
La modulación de un centro polar $k = 0$ a un centro microtonal distante $k = 1$ (desplazamiento de $109.09$ cents, inaccesible por métodos diatónicos comunes sin salto abrupto) se logra mediante una rotación de fase sobre el espacio toroidal $\mathbb{T}^4_{11}$:

$$\begin{array}{cccccc}
T_{11}^{(A)}: & \langle 0, & 3, & 5, & 9 \rangle & (\text{Tónica undecimal extendida sobre } 0) \\
\vec{\mu}_1 \downarrow & \downarrow 0 & \downarrow +1 & \downarrow 0 & \downarrow 0 & \text{Coste: } 1 \\
T_{11}^{(B)}: & \langle 0, & 4, & 5, & 9 \rangle & (\text{Compresión del intervalo } 3 \to 4) \\
\vec{\mu}_2 \downarrow & \downarrow +1 & \downarrow 0 & \downarrow 0 & \downarrow +1 & \text{Coste: } 2 \\
T_{11}^{(C)}: & \langle 1, & 4, & 5, & 10 \rangle & (\text{Resolución al centro tonal modular } k = 1)
\end{array}$$

$$\mathcal{D}_{L_1}(T_{11}^{(A)}, T_{11}^{(C)}) = 0 + 1 + 0 + 0 + 1 + 0 + 0 + 1 = 3 \text{ pasos microtonales } (327.27 \text{ cents})$$

El acorde transformante $T_{11}$ actúa como una "rótula armónica": absorbe la disonancia microinterválica gracias a la ambivalencia acústica de sus intervalos de $327.3$ y $436.4$ cents (que el sistema auditivo agrupa como sustitutos flotantes de la tercera menor y mayor), permitiendo una transición de fase continua que reorienta el centro armónico general a cualquier grado de $\mathbb{Z}_{11}$.

---

### Resumen Matemático-Estructural del Capítulo

$$\begin{array}{|l|c|c|}
\hline
\textbf{Propiedad} & \boldsymbol{N = 9} & \boldsymbol{N = 11} \\
\hline
\text{Cajita Central } \mathcal{C}_N & [3, -1, 4, 0] & [3, -2, 4, -1] \\
\text{Tamaño de Grado (Paso)} & 133.33 \text{ cents} & 109.09 \text{ cents} \\
\text{Ancla Estructural } (A_N) & 3 \text{ (Tercera Mayor Justa, } 400\text{c)} & 3 \text{ (Tercera Neutra Undecimal, } 327.3\text{c)} \\
\text{Grados de Paso } (P_m) & 4 \text{ (Cuarta Aumentada Neutra)} & 4 \text{ (Tercera Mayor Superdensa)} \\
\text{Simetría Polar Dominante} & \text{Tricordio simétrico modular } \mathbb{Z}_3 & \text{Tétrada palindrómica } \langle 3, 2, 4, 2 \rangle \\
\text{Comportamiento de } T_N & \text{Tricordio mixto } \langle 0, 3, 4 \rangle & \text{Tétrada undecimal } \langle 0, 3, 5, 9 \rangle \\
\text{Coste Parsimonioso Mínimo} & \Delta_{L_1} = 2 & \Delta_{L_1} = 3 \\
\hline
\end{array}$$