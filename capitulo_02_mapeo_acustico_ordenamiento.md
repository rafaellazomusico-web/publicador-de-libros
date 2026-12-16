# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Mapeo Acústico e Intervalos Microtonales desde la Cajita Central

La formalización de los temperamentos de división igual de la octava ($N$-ET) exige trascender la noción euclidiana de afinación y adentrarse en la geometría proyectiva del espacio interválico modular $\mathbb{Z}_N$. En este marco, la **Cajita Central** se define como la matriz o vector de proyección basal:

$$C_N = [c_1, c_2, c_3, c_4] \in \mathbb{Z}_N^4$$

Este operador codifica las relaciones de distorsión y anclaje armónico de las razones primarias sobre el retículo acústico generado por los armónicos impares $\{3, 5, 7\}$. 

En el espacio continuo de frecuencias, un intervalo se expresa mediante la razón racional $p/q$, cuya equivalencia logarítmica en cents está dada por:

$$\Phi(p/q) = 1200 \log_2\left(\frac{p}{q}\right)$$

La cuantización inherente a un sistema $N$-ET induce un mapeo lineal y regularizante $M_N: \mathbb{Q}^+ \to \mathbb{Z}_N$, tal que el tamaño del paso unitario del sistema es:

$$\delta_N = \frac{1200}{N} \quad [\text{cents}]$$

Para un vector de la Cajita Central $C_N$, cada componente $c_i$ representa el desplazamiento discreto (positivo, nulo o negativo) en unidades de paso $\delta_N$ respecto a un nodo de referencia generativo. La desviación acústica o error interválico $\varepsilon(c_i)$ respecto a la consonancia pura asociada $\Phi_i$ se expresa como:

$$\varepsilon(c_i) = c_i \cdot \delta_N - \Phi_i$$

La Cajita Central actúa como el operador de compresión interválica de los armónicos fundamentales:
* $c_1$ y $c_3$ operan como las **columnas de contención estructural** (asociadas a aproximaciones de la quinta justa $3/2$ y las terceras mayores/neutras $5/4$).
* $c_2$ y $c_4$ modulan los **grados de inflexión microtonal** (desviaciones activas que absorben la coma sintónica o tensiones septimales $7/4$).

La correlación armónica $A_N$ y el peso métrico $P_m$ emergen como invariantes topológicos que delimitan el grado de dispersión acústica del sistema:

$$P_m = \sum_{i=1}^4 |c_i| - \kappa_N, \quad A_N = \gcd(N, c_1 \cdot c_3 - c_2 \cdot c_4)$$

donde $\kappa_N$ es un factor de corrección de paridad dependiente de la periodicidad del retículo. La interacción entre $P_m$ y $A_N$ establece la tensión entre rigidez estructural y flexibilidad conectiva en el continuo microtonal.

---

## 2.2 Ordenamiento Escalar, Grados de Paso y Simetría Tonal en Sistemas $N$-ET

La generación de escalas a partir de $C_N$ no responde a una mera interpolación aritmética, sino a la órbita de una transformación cíclica actuando sobre el conjunto cociente $\mathbb{Z}_N$. Sea el generador de la cadena tonal $g \in \mathbb{Z}_N$, definido fundamentalmente por el valor de anclaje de la quinta temperada del sistema ($g = \text{round}(N \log_2(1.5))$ o derivado directamente de la componente principal de $C_N$). 

La cadena tonal se expande como el conjunto cíclico:

$$\Omega_k = \{k \cdot g \pmod N \mid k \in \mathbb{Z}\}$$

El proceso de **ordenamiento escalar** se formaliza proyectando los elementos del subconjunto $\Omega_k$ en el intervalo normalizado $[0, N)$ mediante una relación de orden estricto:

$$0 = s_0 < s_1 < s_2 < \dots < s_{m-1} < N$$

Las diferencias consecutivas $\Delta_j = s_{j+1} - s_j$ definen el **vector de pasos** $\vec{\Delta} = (\Delta_0, \Delta_1, \dots, \Delta_{m-1})$, que manifiesta la estructura modal intrínseca del sistema.

### Grados de Paso y Simetría Reticular

En sistemas no residuales donde $\gcd(g, N) = 1$, la escala generada presenta simetría bilateral si y solo si la secuencia de intervalos es invariante bajo inversión temporal:

$$\Delta_j = \Delta_{m-1-j} \quad \forall j \in \{0, \dots, m-1\}$$

Los **grados de paso** (passing steps) surgen como elementos de acoplamiento entre los polos armónicos estructurales definidos por los componentes positivos de $C_N$. Estos grados llenan los vacíos del retículo interválico actuando como pivotes de baja inercia escalar. Cuando se expande el universo $N$-ET hacia sistemas mayores, la densidad de estos grados permite la coexistencia de microintervalos neutros (intervalos de tres cuartos de tono, semitonos mayores y menores independientes), garantizando la continuidad motriz en la conducción de voces.

---

## 2.3 Análisis Estructural Exhaustivo: $N=9$ y $N=11$

### 2.3.1 Caso $N = 9$ ET

* **Parámetros del Sistema:**
  * Tamaño del paso: $\delta_9 = \frac{1200}{9} = 133.33$ cents.
  * Vector Cajita Central: $C_9 = [3, -1, 4, 0]$.
  * Indicadores dinámicos: $P_m = 4$, $A_N = 3$.

```
Espacio interválico en 9-ET (Pasos de 133.33 cents):
Grado:  0       1       2       3       4       5       6       7       8       (9)
Cents:  0    133.3   266.7   400.0   533.3   666.7   800.0   933.3  1066.7  (1200)
Armon:  1:1                   5:4?            3:2?                    7:4?     2:1
C_9:                    [-1]    [3]     [4]    [0]
```

#### Desglose Vectorial y Acústico de $C_9$
1. **$c_1 = 3$**: Corresponde a $3 \times 133.33 = 400.00$ cents. Proyecta una tercera mayor temperada pura acorde al sistema pitagórico-justo ($\Phi(5/4) = 386.31$ cents, $\varepsilon = +13.69$ cents).
2. **$c_2 = -1$**: Equivale a una desviación de $-133.33$ cents (o paso modal descendente). Funciona como correctivo sub-interválico frente al tritono central o neutro.
3. **$c_3 = 4$**: Proyecta $4 \times 133.33 = 533.33$ cents. Representa la cuarta justa sobredimensionada ($\Phi(4/3) = 498.04$ cents, $\varepsilon = +35.29$ cents) o la cuasi-quinta defectiva por inversión ($666.67$ cents).
4. **$c_4 = 0$**: Invariante neutral. Ancla el punto nodal en el unísono/octava modular.

El peso métrico $P_m = 4$ señala una concentración armónica densa. El factor $A_N = 3$ revela una **subestructura simétrica triradial** ($\mathbb{Z}_9 / \langle 3 \rangle \cong \mathbb{Z}_3$); el sistema tiende naturalmente a particionarse en tres regiones aumentadas isomórficas de $400$ cents cada una.

#### Secuencia de Pasos y Configuración Escalar en 9-ET
Tomando el generador modal primario derivado de $C_9$ (paso $g = 5$, la quinta acústica de $666.67$ cents):

$$\Omega(9) = \{0, 5, 1, 6, 2, 7, 3, 8, 4\}$$

Al reordenar linealmente los grados $\{0, 1, 2, 3, 4, 5, 6, 7, 8\}$ sobre $\mathbb{Z}_9$, el vector de pasos es estrictamente homogéneo: $\vec{\Delta}_9 = (1, 1, 1, 1, 1, 1, 1, 1, 1)$.

Si filtramos la escala pentatónica generada por la Cajita Central tomando el núcleo de anclaje $\{0, c_1, c_3, N-c_3, N-c_1\} = \{0, 3, 4, 5, 6\}$, el ordenamiento resulta:

$$\text{Escala Central}_9 = \{0, 3, 4, 5, 6\} \quad \Longrightarrow \quad \vec{\Delta}_{\text{central}} = (3, 1, 1, 1, 3)$$

Esta estructura evidencia una simetría axial palindrómica alrededor del eje $4.5$ ($600$ cents, tritono ausente en la rejilla impar). Los grados $\{4, 5\}$ forman un clúster microtonal central de $133.33$ cents flanqueado por distancias de tercera mayor ($400$ cents).

---

### 2.3.2 Caso $N = 11$ ET

* **Parámetros del Sistema:**
  * Tamaño del paso: $\delta_{11} = \frac{1200}{11} = 109.09$ cents.
  * Vector Cajita Central: $C_{11} = [3, -2, 4, -1]$.
  * Indicadores dinámicos: $P_m = 4$, $A_N = 3$.

```
Espacio interválico en 11-ET (Pasos de 109.09 cents):
Grado:  0     1     2     3     4     5     6     7     8     9    10    (11)
Cents:  0   109   218   327   436   545   655   764   873   982  1091   (1200)
C_11:        [-1]  [-2]   [3]   [4]
```

#### Desglose Vectorial y Acústico de $C_{11}$
1. **$c_1 = 3$**: Corresponde a $3 \times 109.09 = 327.27$ cents. Representa la **tercera neutra** característica, posicionada exactamente a medio camino entre la tercera menor justa ($315.64$ cents) y la mayor ($386.31$ cents). Se aproxima con notable precisión al armónico undecimal $11/9$ ($347.41$ cents, $\varepsilon = -20.14$ cents).
2. **$c_2 = -2$**: Equivale a $-218.18$ cents. Proyecta un tono entero neutro mayor descendente, amortiguando la distorsión del retículo.
3. **$c_3 = 4$**: $4 \times 109.09 = 436.36$ cents. Tercera mayor sobredimensionada o cuarta disminuida undecimal, interactuando directamente con el armónico 11 ($11/8 = 551.32$ cents).
4. **$c_4 = -1$**: Inflexión de $-109.09$ cents. Actúa como el micro-semitono de escape que resuelve asimetrías de conducción modal.

La invariancia de los indicadores ($P_m = 4, A_N = 3$) entre $N=9$ y $N=11$ revela una **homología estructural latente**: ambos sistemas comparten idéntica capacidad de entrelazamiento sintáctico, pero $N=11$ dispersa la tensión armónica sobre una granularidad más fina.

#### Secuencia de Pasos y Configuración Escalar en 11-ET
Tomando el generador $g = 7$ ($7 \times 109.09 = 763.64$ cents, aproximación a la quinta justa $\Phi(3/2) = 701.96$ cents, $\varepsilon = +61.68$ cents), la expansión tonal cíclica de 7 notas resulta:

$$\Omega_7(11) = \{0 \cdot 7, 1 \cdot 7, 2 \cdot 7, 3 \cdot 7, 4 \cdot 7, 5 \cdot 7, 6 \cdot 7\} \pmod{11}$$
$$\Omega_7(11) = \{0, 7, 3, 10, 6, 2, 9\}$$

Ordenando los elementos de menor a mayor en el espacio $[0, 11)$:

$$\text{Escala Heptatónica}_{11} = \{0, 2, 3, 6, 7, 9, 10\}$$

Calculando el vector de intervalos consecutivos:
* $2 - 0 = 2$
* $3 - 2 = 1$
* $6 - 3 = 3$
* $7 - 6 = 1$
* $9 - 7 = 2$
* $10 - 9 = 1$
* $(11 + 0) - 10 = 1$

$$\vec{\Delta}_{11} = (2, 1, 3, 1, 2, 1, 1)$$

Esta escala genera una geometría asimétrica altamente dinámica donde los pasos $1$ ($\approx 109$ cents) operan como grados de paso microtonales que descomponen los saltos mayores de tamaño $2$ ($218$ cents) y $3$ ($327$ cents), posibilitando modulaciones angulares intempestivas en distancias de coma undecimal.

---

## 2.4 El Acorde Transformante $T_N$: Conducción de Voces y Dinámica Modulatoria

### 2.4.1 Formalización de $T_N$

El **Acorde Transformante** $T_N$ es el operador armónico polifónico proyectado directamente a partir de la signatura de la Cajita Central:

$$T_N = \{0, c_1, c_1 + c_3, c_1 + c_3 + c_2\} \pmod N$$

Para los dos sistemas analizados:

* **En $N = 9$:**
  $$T_9 = \{0, 3, 3 + 4, 3 + 4 + (-1)\} \pmod 9 = \{0, 3, 7, 6\}$$
  Reordenado canónicamente: $T_9 = \{0, 3, 6, 7\}$. 
  *Constitución:* Superposición de dos intervalos de $400$ cents ($0 \to 3 \to 6$) rematada por un grado de paso unitario de $133.33$ cents ($6 \to 7$).

* **En $N = 11$:**
  $$T_{11} = \{0, 3, 3 + 4, 3 + 4 + (-2)\} \pmod{11} = \{0, 3, 7, 5\}$$
  Reordenado canónicamente: $T_{11} = \{0, 3, 5, 7\}$. 
  *Constitución:* Una tercera neutra ($0 \to 3$), un tono neutro ($3 \to 5$) y otro tono neutro ($5 \to 7$), configurando una estructura perfectamente equilibrada sobre la cuarta undecimal superpuesta.

### 2.4.2 Conducción de Voces Parsimoniosa (Teoría Neo-Riemanniana Microtonal)

En el retículo modular $\mathbb{Z}_N$, definimos una transformación parsimoniosa de voces $\mathcal{P}_{x, y}$ como la traslación de una estructura interválica hacia otra minimizando la métrica de desplazamiento $L_1$:

$$d_{L_1}(A, B) = \sum_{k=1}^m |b_k - a_k|$$

donde cada voz individual satisface la condición de suavidad microtonal:

$$\Delta v_k = (b_k - a_k) \in \{-1, 0, 1\}$$

```
Desplazamiento Parsimonioso de T_9 hacia su Inversión Rotacional I(T_9):

      T_9                  I(T_9)             Vector de Conducción
Voz 4: [7] ----------------> [6]                 Δv_4 = -1
Voz 3: [6] ----------------> [7]                 Δv_3 = +1   (Cruce de voz)
Voz 2: [3] ----------------> [4]                 Δv_2 = +1
Voz 1: [0] ----------------> [0]                 Δv_1 =  0
                                             -----------------
                                             Distancia Total L_1 = 3 pasos
```

El Acorde Transformante $T_N$ posee propiedades singulares de simetría interna: actúa como un **conector birrefringente**. Debido a la divergencia nula o cuasi-nula inducida por el factor $A_N = 3$, $T_N$ puede resolver mediante una perturbación parsimoniosa unívoca de $\pm 1$ paso hacia diferentes regiones armónicas (órbitas o *pitch-class sets* disjuntos).

### 2.4.3 Modulaciones Microtonales y Dinámica de Órbitas

Sea $\mathcal{O}_k$ una órbita generada por subgrupos en $\mathbb{Z}_N$:
* En $\mathbb{Z}_9$, existe el subgrupo canónico $\mathbb{H} = \{0, 3, 6\}$. El acorde $T_9 = \{0, 3, 6, 7\}$ contiene a $\mathbb{H}$ íntegramente más el polo extensor $\{7\}$. 
* La aplicación de una traslación microtonal elemental $\tau_1(x) = x + 1 \pmod 9$ sobre el componente de escape ($7 \to 8 \to 0$) permite transferir la masa armónica de la escala base a una escala transmutada:

$$\{0, 3, 6, 7\} \xrightarrow{\text{mutación}} \{0, 3, 6, 8\} \xrightarrow{\text{resolución}} \{1, 4, 7, 0\}$$

Esto produce un **desplazamiento de fase escalar** sin colapso funcional: la tonalidad modula un tercio de octava ($133.33$ cents) por debajo del umbral de percepción cromática convencional.

* En $\mathbb{Z}_{11}$, al ser 11 un número primo, $\mathbb{Z}_{11}$ no admite subgrupos propios no triviales: cada elemento es generador cíclico completo. Esto transforma a $T_{11} = \{0, 3, 5, 7\}$ en un **atractor de flujo libre**:

```
      Matriz de Adyacencia Modulatoria para T_11 en Z_11:
      
                 T_11 = {0, 3, 5, 7}
                    /     |     \
          (-1 en V1)/     |      \(+1 en V4)
                   /      |       \
     {10, 3, 5, 7}   {0, 3, 5, 8}   {0, 3, 5, 8}
          |               |               |
          v               v               v
     Órbita Región A  Eje Isótropo   Órbita Región B
       (Centro 10)     (Centro 0)      (Centro 8)
```

Mediante una alteración de un único grado microtonal ($\Delta v = \pm 109.09$ cents), $T_{11}$ transiciona sin rupturas de enlace textural entre las 11 fases posibles del espacio interválico. 

La Cajita Central demuestra de este modo su condición estructural: no conforma una mera abstracción posicional, sino el mapa topológico que codifica y gobierna la conducción armónica, la coherencia escalar y la navegación polifónica en los universos de afinación $N$-ET.