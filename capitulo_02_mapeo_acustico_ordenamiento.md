# Capítulo 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1. El Mapeo Acústico y la Morfología Interválica de la Cajita Central

El tratamiento analítico de las divisiones no estándar del continuo acústico en sistemas $N$-ET (sistemas de temperamento igual con $N$ divisiones por octava) exige formular un operador que proyecte el espacio periódico lineal sobre el anillo de clases de alturas $\mathbb{Z}_N$. La unidad elemental de discretización o cuanto interválico fundamental ($\delta_N$) se define en el dominio logarítmico (cents) como:

$$\delta_N = \frac{1200}{N} \quad [\text{cents}]$$

Dentro de este marco, la **Cajita Central** constituye una matriz o tupla vectorial de orden $4$:

$$\mathbf{C}_N = [c_1, c_2, c_3, c_4]$$

Esta tupla encapsula los índices canónicos de deformación estructural y los coeficientes de proyección armónica del sistema. Los componentes de $\mathbf{C}_N$ operan como un subespacio generador tetra-dimensional local que acopla:
1. **$c_1$**: El intervalo esquelético de anclaje (generalmente una clase pseudo-tercera o aproximación de subarmónico).
2. **$c_2$**: El factor de corrección de fase o desviación de entonación justa (micro-desviación dirigida, $\pm \epsilon$).
3. **$c_3$**: El generador primario de paso o centroide interválico modal.
4. **$c_4$**: El residuo periódico modulante que asegura la congruencia cíclica módulo $N$.

El mapeo acústico transforma la red bidimensional estándar de afinación (retículo de 3-límites o 5-límites de Euler-Riemann) en una trayectoria unidimensional compactada $\mathbb{Z}_N$. Para cualquier intervalo racional $p/q$, el vector de aproximación acústica $k \in \mathbb{Z}_N$ satisface:

$$k = \left\lfloor N \cdot \log_2\left(\frac{p}{q}\right) \right\rceil \pmod N$$

La morfología que engendra la Cajita Central actúa sobre este valor $k$ restringiendo los grados de libertad interválicos: los componentes $c_1$ y $c_3$ determinan los límites de convergencia armónica, mientras que $c_2$ y $c_4$ cuantifican el grado de inarmonicidad intrínseca asumida por el temperamento.

---

## 2.2. Ordenamiento Escalar, Grados de Paso ($P_m$) y Simetría de la Cadena Tonal

La ordenación escalar en un espacio microtonal arbitrario $N$-ET no depende de la jerarquía de consonancia de quintas justas del sistema pitagórico ordinario (12-ET), sino de la distribución homogénea de sus **grados de paso** (denotados por $P_m$) y del **intervalo de anclaje** estructural ($A_N$).

### 2.2.1. Métricas de Paso y Densidad de Partición ($P_m$)
El valor $P_m$ define el tamaño del salto elemental de paso en la formación de la línea melódica proyectada. Cuando $P_m$ y $N$ son coprimos ($\operatorname{mcd}(P_m, N) = 1$), la proyección cíclica:

$$\mathcal{S}_{(P_m)} = \{ n \cdot P_m \pmod N \mid n \in [0, N-1] \}$$

engendra un ciclo hamiltoniano completo en el grafo de afinación de $\mathbb{Z}_N$. En los casos en que $\operatorname{mcd}(P_m, N) > 1$, la escala se fragmenta en subcadenas simétricas o modos paralelos disjuntos.

### 2.2.2. Simetría de la Cadena Tonal
La cadena tonal en sistemas $N$-ET expandidos se organiza a través de reflexiones anti-involutivas respecto al centro axial determinado por el intervalo neutro central $\frac{N}{2}$ (cuando $N$ es par) o por los mediadores adyacentes $\frac{N \pm 1}{2}$ (cuando $N$ es impar). La invariancia interválica de la escala queda parametrizada por la función de simetría de intervalo:

$$I(x) = (-x) \pmod N$$

El intervalo de anclaje $A_N$ actúa como el centro de simetría reflexiva del acorde basal, permitiendo que la suma interválica de grados de paso adyacentes preserve la cohesión interválica del sistema.

---

## 2.3. Casos de Estudio Estructural: Micro-espacios $N = 9$ y $N = 11$

### 2.3.1. Análisis Estructural de 9-ET
Datos del motor matemático:
$$\mathbf{C}_9 = [3, -1, 4, 0], \quad P_m = 4, \quad A_N = 3$$

*   **Paso fundamental:** $\delta_9 = \frac{1200}{9} = 133.33 \text{ cents}$.
*   **Vector de la Cajita Central:**
    *   $c_1 = 3 \implies 3 \times 133.33 = 400.00 \text{ cents}$ (Tercera mayor justa exacta).
    *   $c_2 = -1 \implies$ Desviación monádica de $-133.33 \text{ cents}$.
    *   $c_3 = 4 \implies 4 \times 133.33 = 533.33 \text{ cents}$ (Cuarta aumentada/quinta disminuida neutral).
    *   $c_4 = 0 \implies$ Cierre axial sin dispersión de fase residual.
*   **Generador de paso:** $P_m = 4$. Dado que $\operatorname{mcd}(4, 9) = 1$, el generador $P_m = 4$ recorre el espacio completo:
$$\text{Ciclo: } 0 \to 4 \to 8 \to 3 \to 7 \to 2 \to 6 \to 1 \to 5 \to 0$$
*   **Ordenamiento escalar (grados de paso sucesivos):** Reordenando el conjunto cíclico en sentido escalar estándar $\{0, 1, 2, 3, 4, 5, 6, 7, 8\}$:
    *   $A_N = 3$ actúa como pivote de la escala (400 cents, tercera mayor pura).
    *   El espacio de 9-ET neutraliza la quinta justa ordinaria (700 cents queda a medio camino entre el grado 5 [666.67 cents] y el grado 6 [800 cents]), delegando la máxima estabilidad a la tríada aumentada simétrica generada por $A_N = 3$:
$$\mathbb{T}_9 = \{0, 3, 6\} \quad [0 \text{ c}, 400 \text{ c}, 800 \text{ c}]$$

```
0 cents (0) -------- 400 cents (3) -------- 800 cents (6) -------- 1200 cents (0)
   \                   /      \                   /
    \-- [Pm=4] -> 533 c       \-- [Pm=4] -> 933 c
```

### 2.3.2. Análisis Estructural de 11-ET
Datos del motor matemático:
$$\mathbf{C}_{11} = [3, -2, 4, -1], \quad P_m = 4, \quad A_N = 3$$

*   **Paso fundamental:** $\delta_{11} = \frac{1200}{11} \approx 109.09 \text{ cents}$.
*   **Vector de la Cajita Central:**
    *   $c_1 = 3 \implies 3 \times 109.09 = 327.27 \text{ cents}$ (Tercera neutra undecimal, armónico 11 $\approx 351 \text{ c}$).
    *   $c_2 = -2 \implies -218.18 \text{ cents}$ (Compresión bicameral de segunda mayor).
    *   $c_3 = 4 \implies 4 \times 109.09 = 436.36 \text{ cents}$ (Super-tercera / sub-cuarta).
    *   $c_4 = -1 \implies$ Sesgo microtonal cíclico hacia el grave.
*   **Generador de paso:** $P_m = 4$. Dado que $\operatorname{mcd}(4, 11) = 1$, la escala generada es:
$$\text{Ciclo: } 0 \to 4 \to 8 \to 1 \to 5 \to 9 \to 2 \to 6 \to 10 \to 3 \to 7 \to 0$$
*   **Propiedades acústicas emergentes:**
    *   11-ET aproxima con un error mínimo las relaciones de armónicos basados en el 11 ($\frac{11}{8} \approx 551.32 \text{ cents}$; grado 5 en 11-ET $= 545.45 \text{ cents}$, error $< 6 \text{ cents}$).
    *   El anclaje $A_{11} = 3$ ($327.27 \text{ cents}$) no polariza una tercera mayor funcional, sino la **tercera neutra**, anulando la dicotomía mayor/menor tradicional e inaugurando una armonía no dual.

---

## 2.4. El Acorde Transformante $T_N$, Conducción de Voces y Dinámica Modulatoria

### 2.4.1. Definición Formal de $T_N$
El **Acorde Transformante** $T_N$ se formula como el operador interválico que vincula simultáneamente el anclaje estructural $A_N$ con los extremos activos de la Cajita Central:

$$T_N = \{0, \, A_N, \, c_1 + c_3 \pmod N, \, P_m\} \subset \mathbb{Z}_N$$

Sustituyendo los valores analíticos:

*   **Para $N = 9$:**
    $$T_9 = \{0, \, 3, \, 3 + 4 \pmod 9, \, 4\} = \{0, 3, 4, 7\}$$
    *Contenido en cents:* $\{0, \, 400.0, \, 533.3, \, 933.3\}$.
    *Morfología:* El cluster central $\{3, 4\}$ presenta una vecindad interválica de un paso elemental ($\delta_9 = 133.33 \text{ cents}$), generando una tensión crítica contrapuesta al anclaje consonante $\{0, 3\}$.

*   **Para $N = 11$:**
    $$T_{11} = \{0, \, 3, \, 3 + 4 \pmod{11}, \, 4\} = \{0, 3, 4, 7\}$$
    *Contenido en cents:* $\{0, \, 327.3, \, 436.4, \, 763.6\}$.
    *Morfología:* Idéntica notación modular, pero semántica acústica radicalmente divergente: el intervalo $\{3, 4\}$ es de solo $109.09 \text{ cents}$, y el intervalo total $\{0, 7\}$ equivale a $763.64 \text{ cents}$ (aproximación directa al intervalo 13:8, la sexta menor undecimal).

### 2.4.2. Conducción de Voces Parsimoniosa en Redes Microtonales
La conducción de voces en el entorno de $T_N$ no opera por atracción semitonal tradicional, sino mediante el desplazamiento minimal de un solo grado del sistema:

$$d(\mathbf{v}_A, \mathbf{v}_B) = \sum_{i=1}^{k} |v_{A,i} - v_{B,i}| \pmod N$$

Para modular entre regiones armónicas remotas mediante $T_N$, se aplica una permutación cíclica inducida por el coeficiente $c_2$ de la Cajita:

$$\mathbf{v}' = \mathbf{v} + [0, 0, c_2, 0]^T \pmod N$$

*   **Modulación en 9-ET:**
    Al aplicar $c_2 = -1$ sobre la componente interna del acorde $T_9$:
    $$\{0, 3, 4, 7\} \xrightarrow{\Delta v_3 = -1} \{0, 3, 3, 7\} \equiv \{0, 3, 7\}$$
    La resolución colapsa la disonancia microtonal $\{3, 4\}$ hacia el grado 3, estabilizando el modo sobre un acorde formado por el intervalo neutro $A_9 = 3$ y el intervalo de paso invertido.

*   **Modulación en 11-ET:**
    Al aplicar $c_2 = -2$ sobre la tercera voz de $T_{11}$:
    $$\{0, 3, 4, 7\} \xrightarrow{\Delta v_3 = -2} \{0, 3, 2, 7\} \equiv \{0, 2, 3, 7\}$$
    Se produce una inversión de adyacencia donde la super-tercera (grado 4) decae no a una consonancia tradicional, sino a una sub-segunda extendida (grado 2), trasladando el centroide de masa armónica de la escala hacia el polo modulante inferior con un movimiento global de mínima energía ($\Delta = 2 \text{ pasos} \approx 218 \text{ cents}$).

### 2.4.3. Conexión Estructural
El Acorde Transformante $T_N$ se consolida como la bisagra topológica del retículo tonal: aprovecha la compresión interválica de la Cajita Central para permutar los anclajes axiales ($A_N$) mediante desplazamientos parsimoniosos de escala micrométrica, habilitando la modulación funcional entre micro-espacios armónicos ajenos a la tonalidad diatónica regular.