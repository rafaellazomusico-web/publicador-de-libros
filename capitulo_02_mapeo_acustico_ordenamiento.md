# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Formalización del Mapeo Acústico desde la Cajita Central

En la teoría de temperamentos iguales generalizados ($N$-ET o $N$-EDO), el espacio de alturas se formaliza mediante el grupo cíclico discreto $\mathbb{Z}_N$, donde cada entero $k \in \mathbb{Z}_N$ representa una clase de altura proyectada logarítmicamente sobre el continuo de frecuencias mediante la función de mapeo acústico:

$$\phi_N(k) = f_0 \cdot 2^{k/N}, \quad k \in \{0, 1, \dots, N-1\}$$

donde $f_0$ es la frecuencia fundamental de referencia (típicamente $A_4 = 440\text{ Hz}$). En términos interválicos relativos, la distancia angular o medida interválica en cents viene dada por:

$$I_{\text{cents}}(k) = k \cdot \left(\frac{1200}{N}\right)$$

La **Cajita Central** se define como un vector tetracordal o tupla generadora $\mathbf{C}_N = [c_1, c_2, c_3, c_4] \in \mathbb{Z}^4$, cuyos componentes codifican las desviaciones y anclajes primarios respecto a los ejes de simetría acústica del sistema (típicamente aproximaciones de submúltiplos de octava, terceras y quintas justas o armónicos de orden superior 5, 7 y 11).

La proyección al espacio modular $\mathbb{Z}_N$ normaliza las componentes negativas mediante la congruencia estándar:

$$\tilde{c}_i = c_i \pmod N, \quad \tilde{c}_i \in [0, N-1]$$

A partir del núcleo $\mathbf{C}_N$, el sistema define dos invariantes escalares de control estructural:
* **Pivote Mediador ($P_m$):** Grado de paso generador que gobierna la partición asimétrica del intervalo de soporte y actúa como centroide dinámico de la escala.
* **Ancla Tonal ($A_N$):** Operador de afinidad consonante primaria que estabiliza el eje funcional armónico análogo a la noción de generador de ciclo (como la quinta o la tercera mayor en temperamentos mesoatónicos extendidos).

El mapeo acústico resultante asocia a cada componente $\tilde{c}_i$ una desviación en cents respecto al límite armónico puro (límite-3, límite-5 o límites superiores de Harry Partch), permitiendo cuantificar la tensión psicofísica e inarmónica generada por la discretización en $N$ divisiones iguales.

---

## 2.2 Ordenamiento Escalar, Grados de Paso y Simetría de la Cadena Tonal

La derivación de una escala ejecutable a partir de la Cajita Central requiere colapsar los elementos de $\mathbf{C}_N$, junto con la tónica de referencia ($0$), en un conjunto estrictamente ordenado dentro del espacio proyectivo $[0, N)$:

$$\mathcal{S}_N = \text{sort}\left( \left( \bigcup_{i=1}^4 \{\tilde{c}_i\} \right) \cup \{0\} \right) = \{s_0, s_1, s_2, \dots, s_{M-1}\}$$

donde $M \le 5$ es la cardinalidad efectiva del conjunto generador y $s_0 = 0 < s_1 < \dots < s_{M-1} < N$.

### 2.2.1 Vector de Grados de Paso (Interval Pattern)
El vector de pasos fundamentales $\mathbf{\Delta S}_N = (\delta_0, \delta_1, \dots, \delta_{M-1})$ cuantifica los saltos microtonales consecutivos:

$$\delta_j = s_{j+1} - s_j \quad \text{para } 0 \le j < M-1; \quad \delta_{M-1} = N - s_{M-1}$$

La suma de sus elementos preserva estrictamente la clausura de octava:

$$\sum_{j=0}^{M-1} \delta_j = N$$

### 2.2.2 Simetría Palindrómica e Inversional
La cadena tonal generada por $\mathbf{C}_N$ se analiza bajo el operador de inversión canonizada $I_x(y) = (x - y) \pmod N$. Se dice que la escala posee simetría retrograda (palindrómica) si existe un eje $k$ tal que la secuencia periódica de diferencias $\mathbf{\Delta S}_N$ satisface:

$$\delta_j = \delta_{M - 2 - j} \pmod M$$

En los sistemas $N$-ET no convencionales (particularmente aquellos donde $N$ es impar), la ausencia de un trítono temperado exacto ($N/2 \notin \mathbb{Z}$) induce una simetría oblicua donde las funciones armónicas no se polarizan en oposiciones binarias directas, sino en cadenas de complementariedad distribuidas por los generadores $P_m$ y $A_N$.

---

## 2.3 Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

### 2.3.1 Sistema $N = 9$ (Enneatónico Equitemperado)
* **Paso básico de discretización:** $\Delta_{\text{cents}} = \frac{1200}{9} \approx 133.33\text{ cents}$.
* **Datos calculados:** $\mathbf{C}_9 = [3, -1, 4, 0]$, $P_m = 4$, $A_N = 3$.

#### Reducción y Ordenamiento
El vector generador procesado en $\mathbb{Z}_9$ es:
$$\tilde{c}_1 = 3 \pmod 9 = 3$$
$$\tilde{c}_2 = -1 \pmod 9 = 8$$
$$\tilde{c}_3 = 4 \pmod 9 = 4$$
$$\tilde{c}_4 = 0 \pmod 9 = 0$$

Conjunto de clases de altura:
$$\mathcal{S}_9 = \{0, 3, 4, 8\}$$

#### Estructura Interválica y Desviaciones Acústicas

| Grado ($s_j$) | Pasos ($k$) | Cents | Razón Pura más Próxima | Razón en Cents | Desviación ($\Delta \text{c}$) | Función Formal |
|---|---|---|---|---|---|---|
| $s_0$ | 0 | 0.00 | 1/1 | 0.00 | 0.00 | Tónica Fundamental |
| $s_1$ | 3 | 400.00 | 5/4 (Tercera Mayor pura) | 386.31 | +13.69 | $A_N$ (Ancla Tonal) |
| $s_2$ | 4 | 533.33 | 4/3 (Cuarta justa) / 11/8 | 498.04 / 551.32 | +35.29 / -17.99 | $P_m$ (Pivote Mediador) |
| $s_3$ | 8 | 1066.67 | 7/4 (Séptima armónica) / 9/5 | 968.83 / 1017.60 | +97.84 / +49.07 | Subtónica / Séptima |
| $(s_0')$ | 9 | 1200.00 | 2/1 | 1200.00 | 0.00 | Octava |

Vector de diferencias de paso:
$$\mathbf{\Delta S}_9 = (3 - 0, \, 4 - 3, \, 8 - 4, \, 9 - 8) = (3, 1, 4, 1)$$

```
Eje Cíclico Z_9:
  [0] --(3 pasos: 400c)--> [3] --(1 paso: 133.3c)--> [4] --(4 pasos: 533.3c)--> [8] --(1 paso: 133.3c)--> [0]
```

#### Análisis Estructural
1. **Consonancia Tríadica Terciada:** $N=9$ divide la octava exactamente en tres terceras mayores de $400\text{ cents}$ ($A_N = 3$). La tríada aumentada $\{0, 3, 6\}$ es intrínsecamente cerrada y simétrica en $\mathbb{Z}_9$.
2. **Naturaleza del Mediador:** El grado $P_m = 4$ ($533.33\text{ cents}$) opera como una "cuarta inflada" o intervalo undecimal (aproximación viable a la razón $11:8 = 551.32\text{ cents}$ con un error de tan solo $-17.99\text{ cents}$).
3. **Morfología Escalar:** La alternancia interválica $(3, 1, 4, 1)$ exhibe una simetría fragmentaria. El paso unitario ($133.33\text{ cents}$) actúa como semitono microtonal de conducción resolutiva hacia el núcleo consonante $A_N = 3$ y hacia la tónica desde el grado 8.

---

### 2.3.2 Sistema $N = 11$ (Endecatónico Equitemperado)
* **Paso básico de discretización:** $\Delta_{\text{cents}} = \frac{1200}{11} \approx 109.09\text{ cents}$.
* **Datos calculados:** $\mathbf{C}_{11} = [3, -2, 4, -1]$, $P_m = 4$, $A_N = 3$.

#### Reducción y Ordenamiento
El vector generador procesado en $\mathbb{Z}_{11}$ es:
$$\tilde{c}_1 = 3 \pmod{11} = 3$$
$$\tilde{c}_2 = -2 \pmod{11} = 9$$
$$\tilde{c}_3 = 4 \pmod{11} = 4$$
$$\tilde{c}_4 = -1 \pmod{11} = 10$$

Conjunto de clases de altura (incorporando la tónica $\{0\}$):
$$\mathcal{S}_{11} = \{0, 3, 4, 9, 10\}$$

#### Estructura Interválica y Desviaciones Acústicas

| Grado ($s_j$) | Pasos ($k$) | Cents | Razón Pura más Próxima | Razón en Cents | Desviación ($\Delta \text{c}$) | Función Formal |
|---|---|---|---|---|---|---|
| $s_0$ | 0 | 0.00 | 1/1 | 0.00 | 0.00 | Tónica Fundamental |
| $s_1$ | 3 | 327.27 | 7/6 (Tercera submenor) | 266.87 / 315.64 | +11.63 (vs 6/5) | $A_N$ (Tercera Neutra) |
| $s_2$ | 4 | 436.36 | 11/9 (Tercera neutra armónica) | 347.41 / 417.51 | +18.85 (vs 9/7) | $P_m$ (Tercera Supermayor) |
| $s_3$ | 9 | 981.82 | 7/4 (Séptima armónica) | 968.83 | +12.99 | Séptima Subarmónica |
| $s_4$ | 10 | 1090.91 | 15/8 (Séptima mayor diatónica) | 1088.27 | +2.64 | Sensible Microtonal |
| $(s_0')$ | 11 | 1200.00 | 2/1 | 1200.00 | 0.00 | Octava |

Vector de diferencias de paso:
$$\mathbf{\Delta S}_{11} = (3 - 0, \, 4 - 3, \, 9 - 4, \, 10 - 9, \, 11 - 10) = (3, 1, 5, 1, 1)$$

```
Eje Cíclico Z_11:
  [0] --(3: 327.3c)--> [3] --(1: 109.1c)--> [4] --(5: 545.5c)--> [9] --(1: 109.1c)--> [10] --(1: 109.1c)--> [0]
```

#### Análisis Estructural
1. **Bifurcación de Terceras Neutras:** En $N=11$, el par $\{A_N, P_m\} = \{3, 4\}$ delimita la región de las terceras. El grado $3$ ($327.27\text{ cents}$) corresponde a la *tercera neutra menor*, mientras que el grado $4$ ($436.36\text{ cents}$) es una *tercera supermayor/neutra alta*, aproximando la resonancia del armónico 11 ($11:9 \approx 347\text{ c}$ o $11:8 \approx 551\text{ c}$). Ambas rodean la tercera temperada estándar de 12-ET ($400\text{ cents}$) sin coincidir con ella.
2. **Inversión y Emparejamiento:** Nótese que los grados generados por las componentes negativas de la cajita $[-2, -1] \equiv [9, 10]$ actúan como complementos simétricos de $[2, 1]$. El salto central de $5$ pasos ($545.45\text{ cents}$) es el generador más cercano a la cuarta justa ($4:3$) o al tritono neutro.
3. **Agrupamiento Microtonal Terminal:** La secuencia final $(1, 1)$ entre los grados $9 \to 10 \to 0$ genera un clúster microtonal disyunto de resolución escalar con pasos de $\approx 109.09\text{ cents}$, muy cercanos al semitono menor temperado ($100\text{ cents}$).

---

## 2.4 El Acorde Transformante $T_N$, Conducción de Voces y Modulaciones Microtonales

### 2.4.1 Formalización del Acorde Transformante $T_N$
El **Acorde Transformante** $T_N$ se postula como un operador algebraico multivoz proyectado sobre $\mathbb{Z}_N^r$ (donde $r$ es el número de voces simultáneas). Actúa como un puente morfogenético que vincula la configuración escalar derivada de la Cajita Central con los ciclos de transposición $T_k(x) = (x + k) \pmod N$.

Estructuralmente, $T_N$ se sintetiza combinando el vector generador básico con las anclas fundamentales:

$$T_N = \mathbf{C}_N \oplus \langle P_m, A_N \rangle$$

Para los sistemas evaluados:
* En $N=9$: $T_9 = \{0, 3, 4, 8\}$
* En $N=11$: $T_{11} = \{0, 3, 4, 9, 10\}$

### 2.4.2 Conducción de Voces Microtonal (Métrica de Desplazamiento Mínimo)
La conducción de voces en el espacio $N$-ET se formaliza mediante la distancia métrica $\ell_1$ (norma Manhattan cíclica) sobre el toroide $\mathbb{T}_N^r$. Para dos acordes microtonales $\mathbf{A}, \mathbf{B} \subset \mathbb{Z}_N$ con cardinalidad $|\mathbf{A}| = |\mathbf{B}| = r$, la distancia de conducción de voz óptima $\mathcal{D}(\mathbf{A}, \mathbf{B})$ corresponde a:

$$\mathcal{D}(\mathbf{A}, \mathbf{B}) = \min_{\sigma \in \mathfrak{S}_r} \sum_{i=1}^r \|\mathbf{A}_i - \mathbf{B}_{\sigma(i)}\|_{\mathbb{Z}_N}$$

donde $\|x - y\|_{\mathbb{Z}_N} = \min(|x - y|, N - |x - y|)$ representa la distancia geodésica en el grafo circular de $N$ vértices.

#### Parsimonia Microtonal en $N=9$
Consideremos la transformación de $T_9 = \{0, 3, 4, 8\}$ bajo el operador de modulación impulsado por el pivote $P_m = 4$. La transposición directa produce $T'_9 = T_4(T_9) = \{4, 7, 8, 3\} \equiv \{3, 4, 7, 8\}$.

La comparación directa de componentes revela una parsimonia extrema:
$$\mathbf{A} = \{0, 3, 4, 8\}$$
$$\mathbf{B} = \{3, 4, 7, 8\}$$

* Voz 1: $3 \to 3$ (desplazamiento 0)
* Voz 2: $4 \to 4$ (desplazamiento 0)
* Voz 3: $8 \to 8$ (desplazamiento 0)
* Voz 4: $0 \to 7$ (desplazamiento geodésico $\|0 - 7\|_9 = 2$ pasos $\approx 266.67\text{ cents}$)

$$\mathcal{D}(T_9, T_4(T_9)) = 0 + 0 + 0 + 2 = 2 \text{ pasos de red.}$$

Tres de las cuatro alturas se preservan como tonos comunes invariantes, permitiendo una modulación microtonal fluida entre regiones tonales sin discontinuidad acústica perceptible.

```
Conducción Parsimoniosa en N=9:
  Voz 1 (Sol):  [8] -----------> [8]  (invariante)
  Voz 2 (Mi+):  [4] -----------> [4]  (invariante)
  Voz 3 (Re#):  [3] -----------> [3]  (invariante)
  Voz 4 (Do):   [0] --(+2 p)-->  [7]  (desplazamiento: 266.7 cents)
```

#### Parsimonia y Modulación en $N=11$
En $N=11$, donde la primalidad del orden excluye subgrupos propios no triviales, todo elemento distinto de cero es un generador del grupo cíclico $\mathbb{Z}_{11}$. El Acorde Transformante $T_{11} = \{0, 3, 4, 9, 10\}$ modula a lo largo de la cadena generada por $A_{11} = 3$:

$$T_{11}^{(0)} = \{0, 3, 4, 9, 10\}$$
$$T_{11}^{(1)} = T_3(T_{11}) = \{3, 6, 7, 1, 2\} = \{1, 2, 3, 6, 7\}$$

La distancia de conducción de voz óptima entre estos conjuntos viene dada por el emparejamiento biyectivo:
* $0 \to 1$ ($\Delta = 1$)
* $3 \to 3$ ($\Delta = 0$, tono común)
* $4 \to 2$ ($\Delta = 2$)
* $9 \to 7$ ($\Delta = 2$)
* $10 \to 6$ ($\Delta = 4$)

$$\mathcal{D}(T_{11}, T_3(T_{11})) = 1 + 0 + 2 + 2 + 4 = 9 \text{ pasos totales (promedio } 1.8 \text{ pasos/voz)}.$$

Si en su lugar se aplica una modulación inducida por deslizamiento cromático unitario $T_1(T_{11}) = \{1, 4, 5, 10, 0\}$:
* $0 \to 0$ ($\Delta = 0$)
* $4 \to 4$ ($\Delta = 0$)
* $10 \to 10$ ($\Delta = 0$)
* $3 \to 1$ ($\Delta = 2$)
* $9 \to 5$ ($\Delta = 4$)

El acorde retiene un subespacio de dimensión 3 en tonos invariantes $\{0, 4, 10\}$, confirmando a $T_{11}$ como un pivote politonal altamente flexible.

```
Retención de Tonos Comunes en N=11 bajo T_1:
       T_{11}:  { [0],   3,   [4],   9,   [10] }
  T_1(T_{11}):  { [0],   1,   [4],   5,   [10] }
                   ^           ^           ^
                   |-- Retención de 3 voces --|
```

### 2.4.3 Caminos de Modulación Microtonal y Grafos de Conectividad
La interacción entre $\mathbf{C}_N$, $P_m$ y $A_N$ define un grafo regular conexo (red neo-riemanniana microtonal) cuyos vértices son las transposiciones de $T_N$ y cuyas aristas son las transformaciones con $\mathcal{D}(\cdot, \cdot) \le 2$.

```
Grafo de Conectividad Modulacional (Esquema general para N-ET):

      [T_N] <==== P_m ====> [T_N + P_m]
        ^                         ^
        |                         |
       A_N                       A_N
        |                         |
        v                         v
  [T_N + A_N] <== P_m ====> [T_N + P_m + A_N]
```

1. **Ejes de Deriva:** Las modulaciones primarias se ejecutan alternando la adición vectorial de $P_m$ (que preserva invariantes tetracordales) y de $A_N$ (que redefine el centroide tonal).
2. **Ciclos Cerrados:** En $N=9$, dado que $\gcd(A_9, 9) = \gcd(3, 9) = 3$, la aplicación recursiva de $A_N$ cierra una órbita simétrica de período 3:
   $$T_9 \xrightarrow{+3} T_9 + 3 \xrightarrow{+3} T_9 + 6 \xrightarrow{+3} T_9$$
   generando una partición estricta del espacio de alturas en tres macro-familias interválicas mutuamente complementarias.
3. **Ciclos Ergódicos:** En contraste, para $N=11$, al ser 11 primo absoluto, $\gcd(A_{11}, 11) = \gcd(3, 11) = 1$. La aplicación continuada de $A_N$ genera una órbita hamiltoniana completa de período 11 que visita todas las clases de alturas disponibles:
   $$0 \to 3 \to 6 \to 9 \to 1 \to 4 \to 7 \to 10 \to 2 \to 5 \to 8 \to 0$$
   Este comportamiento ergódico garantiza que el Acorde Transformante $T_{11}$ pueda actuar como modulador omnidireccional continuo en composiciones de complejidad microtonal avanzada.