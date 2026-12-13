# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Fundamentación del Mapeo Acústico y la Morfología de la Cajita Central

En la teoría analítica de temperamentos iguales no estándar ($N$-ET), la proyección armónica depende de una base mínima generadora de intervalos contenida en la **Cajita Central** $\mathbf{C}_N$. Formalmente, definimos $\mathbf{C}_N$ como un vector proyectivo cuatridimensional en el espacio modular $\mathbb{Z}_N$:

$$\mathbf{C}_N = [\alpha_1, \alpha_2, \beta_1, \beta_2] \in \mathbb{Z}_N^4$$

donde los coeficientes $\{\alpha_i, \beta_i\}$ gobiernan las deformaciones microtonales de consonancias arquetípicas (aproximaciones a terceras, cuartas y sus extensiones por sobretonos) proyectadas sobre el continuo cromático dividido en $N$ partes alícuotas.

El mapeo acústico asigna a cada grado entero $k \in \mathbb{Z}_N$ una altura logarítmica en unidades interválicas de *cents* definida mediante el operador:

$$\cent(k, N) = k \cdot \left(\frac{1200}{N}\right)$$

La Cajita Central codifica simultáneamente desviaciones respecto a la consonancia pura (límites primos 3 y 5) y desfases de polaridad simétrica respecto al pivote modal $P_m$ y al índice anarmónico fundamental $A_N$. El acoplamiento entre $P_m$ y $A_N$ establece una geometría diferencial en la escala: las celdas interválicas adyacentes no se perciben únicamente por distancia cuantitativa, sino como tensiones dinámicas derivadas de los residuos modulares que inducen fluctuaciones microtonales.

```
       Eje Acústico N-ET
       0 ──── α₁ ──── β₁ ──── (Pm) ──── (An) ──── N
       │       │      │        │        │         │
       └─ C₁ ──┴─ C₂ ─┴── C₃ ──┴── C₄ ──┴── ... ──┘
              Subespacio de la Cajita Central
```

---

## 2.2 Ordenamiento Escalar, Grados de Paso y Simetría de la Cadena Tonal

La expansión de $N$-ET desde la Cajita Central hacia un sistema tonalmente operativo requiere ordenar un subconjunto disjunto de clases de alturas $\mathcal{S} \subset \mathbb{Z}_N$, sujeto a invariancia o cuasi-invariancia bajo inversión interválica $\mathcal{I}_x$. 

### 2.2.1 El Algoritmo de Proyección Escalar

El conjunto escalar $\mathcal{E}_N$ se genera proyectando $\mathbf{C}_N$ cíclicamente a través del pivote modal $P_m$ bajo la iteración:

$$\mathcal{E}_N = \mathrm{Sort}\left( \bigcup_{k=0}^{M} \left\{ k \cdot P_m + \mathbf{C}_N \pmod N \right\} \right)$$

Los elementos resultantes que no coinciden con las consonancias estructurales actúan como **grados de paso microtonales**. La función de estos grados es mediar entre nodos disonantes, minimizando el salto entonativo conforme a la métrica cíclica de Lee-Krenek:

$$d_N(x, y) = \min(|x - y|, N - |x - y|)$$

### 2.2.2 Simetría Axial y Cadena Tonal

La cadena tonal despliega los grados de paso alrededor de un eje central de simetría $S$. Para un sistema de orden mayor, una escala exhibe simetría reflectiva si existe un centro $\sigma \in \mathbb{Z}_N$ tal que:

$$\forall x \in \mathcal{E}_N \implies \mathcal{I}_\sigma(x) = (2\sigma - x) \pmod N \in \mathcal{E}_N$$

Cuando la simetría es estricta, la textura microtonal evita centros tonales privilegiados, generando un espacio afín neutro. Por el contrario, cuando la Cajita Central introduce una ruptura de simetría impuesta por el vector de dispersión (componentes impares o asimétricos), la cadena tonal produce vectores de atracción gravitacional dirigida, indispensables para la cadencia armónica en temperamentos no octaviantes o impares.

---

## 2.3 Análisis Estructural Exhaustivo: Casos de Estudio $N = 9$ y $N = 11$

A continuación, se detalla la parametrización de los sistemas $N=9$ y $N=11$ a partir de sus especificaciones formales.

```
                  PARÁMETROS ESTRUCTURALES
┌─────┬──────────────────────────┬───────┬───────┬─────────────────┐
│  N  │    Cajita Central C_N    │  P_m  │  A_N  │ Tamaño de paso  │
├─────┼──────────────────────────┼───────┼───────┼─────────────────┤
│  9  │     [3, -1, 4, 0]        │   4   │   3   │   133.33 cents  │
│ 11  │     [3, -2, 4, -1]       │   4   │   3   │   109.09 cents  │
└─────┴──────────────────────────┴───────┴───────┴─────────────────┘
```

---

### 2.3.1 Caso I: Sistema 9-ET ($N = 9$)

* **Paso básico:** $\Delta_9 = \frac{1200}{9} \approx 133.33 \text{ cents}$.
* **Parámetros:** $P_m = 4$, $A_N = 3$.
* **Cajita Central:** $\mathbf{C}_9 = [3, -1, 4, 0] \equiv [3, 8, 4, 0] \pmod 9$.

#### Mapeo Acústico e Intervalos
Transformando los valores de $\mathbf{C}_9$ a *cents*:
* $c_1 = 3 \implies 3 \times 133.33 = 400.00\text{ cents}$ (Tercera mayor pura: $5:4 = 386.31\text{ cents}$, error: $+13.69\text{ cents}$).
* $c_2 = -1 \equiv 8 \implies 8 \times 133.33 = 1066.67\text{ cents}$ (Séptima menor neutra / submáxima).
* $c_3 = 4 \implies 4 \times 133.33 = 533.33\text{ cents}$ (Cuarta aumentada / tritono estrecho o cuarta acústica inflada; cf. $4:3 = 498.04\text{ cents}$).
* $c_4 = 0 \implies 0\text{ cents}$ (Unísono fundamental).

```
Mapeo Cents (9-ET):
[0] 0.00¢ ── [3] 400.00¢ ── [4] 533.33¢ ── [8] 1066.67¢ ── [9/0] 1200.00¢
```

#### Estructura Escalar y Grados de Paso
Al ordenar las alturas de $\mathbf{C}_9$:
$$\mathcal{S}_9 = \{0, 3, 4, 8\}$$

Generando los grados secundarios mediante el paso $P_m = 4$:
$$\mathcal{S}'_9 = (\mathcal{S}_9 + 4) \pmod 9 = \{4, 7, 8, 3\}$$

La unión produce el conjunto heptatónico simétrico:
$$\mathcal{E}_9 = \{0, 1, 3, 4, 6, 7, 8\}$$

* Grados estructurales consonantes: $\{0, 3, 6\}$ (Tríada simétrica aumentada, subgrupo cíclico de orden 3 generado por $A_N = 3$).
* Grados de paso funcionales: $\{1, 4, 7, 8\}$. El grado $k=4$ actúa como bisagra modal ($P_m = 4$), resolviendo tensorialmente hacia $A_N = 3$ mediante una fuerza de atracción de un paso microtonal:
$$d_9(4, 3) = 1 \quad (133.33\text{ cents})$$

---

### 2.3.2 Caso II: Sistema 11-ET ($N = 11$)

* **Paso básico:** $\Delta_{11} = \frac{1200}{11} \approx 109.09 \text{ cents}$.
* **Parámetros:** $P_m = 4$, $A_N = 3$.
* **Cajita Central:** $\mathbf{C}_{11} = [3, -2, 4, -1] \equiv [3, 9, 4, 10] \pmod{11}$.

#### Mapeo Acústico e Intervalos
Transformando los valores de $\mathbf{C}_{11}$ a *cents*:
* $c_1 = 3 \implies 3 \times 109.09 = 327.27\text{ cents}$ (Tercera menor neutra; muy cercana a la tercera submenor $7:6 = 266.87\text{ cents}$ o neutra Zalzal).
* $c_2 = -2 \equiv 9 \implies 9 \times 109.09 = 981.82\text{ cents}$ (Sexta mayor / séptima disminuida).
* $c_3 = 4 \implies 4 \times 109.09 = 436.36\text{ cents}$ (Tercera mayor superneutra, aproximación notable a la proporción undecimal $11:9 = 347.4\text{ cents}$ no temperada o $14:11$).
* $c_4 = -1 \equiv 10 \implies 10 \times 109.09 = 1090.91\text{ cents}$ (Séptima mayor suave).

```
Mapeo Cents (11-ET):
[0] 0.00¢ ── [3] 327.27¢ ── [4] 436.36¢ ── [9] 981.82¢ ── [10] 1090.91¢ ── [11/0] 1200.00¢
```

#### Estructura Escalar y Grados de Paso
Ordenamos la base fundamental de $\mathbf{C}_{11}$ normalizada con el origen:
$$\mathcal{S}_{11} = \{0, 3, 4, 9, 10\}$$

Los intervalos consecutivos en pasos intermodales son:
$$\Delta \mathcal{S}_{11} = \langle 3, 1, 5, 1, 1 \rangle$$

Aquí surge una concentración interválica crítica: los dobletes adyacentes de pasos unitarios $\langle 3 \to 4 \rangle$ ($109.09\text{ cents}$) y $\langle 9 \to 10 \to 0 \rangle$ ($109.09\text{ cents}$ cada uno).

A diferencia de 9-ET, $\gcd(P_m, 11) = \gcd(4, 11) = 1$ y $\gcd(A_N, 11) = \gcd(3, 11) = 1$. Dado que 11 es primo, tanto el pivote modal como el índice anarmónico actúan como generadores coprimos completos de la escala entera, asegurando que cualquier proyección cíclica sea estrictamente ergódica y cubra $\mathbb{Z}_{11}$ sin atrapar la estructura armónica en subgrupos periódicos disjuntos.

---

## 2.4 Dinámica del Acorde Transformante ($T_N$), Conducción de Voces y Modulaciones Microtonales

El **Acorde Transformante** $T_N$ se define como el operador de permutación tensorial que traslada el centro modal primario al espacio expandido mediante la acción de la Cajita Central articulada con $P_m$ y $A_N$:

$$T_N = \mathbf{C}_N \oplus \langle A_N \rangle \subset \mathbb{Z}_N$$

Analíticamente, $T_N$ asume la forma de una matriz de asignación de alturas que actúa como puente de conducción de voces (*voice-leading*) parsimoniosa en el retículo generalizado de Tonnetz microtonal.

```
       Visualización del Tonnetz Microtonal para T_N
       
               [c₁] ─── +An ───> [c₁ + An]
                │                  │
               +Pm                +Pm
                │                  │
                v                  v
               [c₃] ─── +An ───> [c₃ + An]
```

### 2.4.1 Conducción de Voces Parsimoniosa

La conducción armónica entre un acorde base $X \subset \mathbb{Z}_N$ y su transformación $Y = T_N(X)$ se optimiza minimizando el desplazamiento escalar de trabajo mecánicovocal $\mathcal{W}(X \to Y)$:

$$\mathcal{W}(X \to Y) = \sum_{i=1}^{k} d_N(x_i, \sigma(y_i))$$

donde $\sigma$ es la biyección que minimiza la distancia total de paso sobre el toro unitario de $\mathbb{Z}_N$.

#### Dinámica en 9-ET
Para $N=9$, $T_9$ opera acoplando $A_9 = 3$ y $P_9 = 4$:

$$T_9 = [3, 8, 4, 0] + 3 \equiv [6, 2, 7, 3] \pmod 9$$

La conducción de voces entre $\mathbf{C}_9$ y $T_9$:
* Voz 1: $0 \to 2$ ($+2$ pasos = $+266.67\text{ cents}$)
* Voz 2: $3 \to 3$ ($0$ pasos = voz estática / nota común)
* Voz 3: $4 \to 6$ ($+2$ pasos = $+266.67\text{ cents}$)
* Voz 4: $8 \to 7$ ($-1$ paso = $-133.33\text{ cents}$)

El trabajo escalar total es:
$$\mathcal{W}_9 = 2 + 0 + 2 + 1 = 5 \text{ pasos de 9-ET}$$

La nota común persistente en $k=3$ retiene la coherencia tonal mientras que la voz 4 ($8 \to 7$) proporciona una resolución descendente cuasidiatónica.

#### Dinámica en 11-ET
Para $N=11$, calculamos $T_{11}$ con $A_{11} = 3$:

$$T_{11} = [3, 9, 4, 10] + 3 \equiv [6, 1, 7, 2] \pmod{11}$$

Reordenando la conducción de voces entre $\mathbf{C}_{11} = \{10, 9, 4, 3\}$ y $T_{11} = \{7, 6, 2, 1\}$:
* Voz 1: $10 \to 1$ ($+2$ pasos = $+218.18\text{ cents}$, considerando $10 \to 0 \to 1$)
* Voz 2: $9 \to 7$ ($-2$ pasos = $-218.18\text{ cents}$)
* Voz 3: $4 \to 2$ ($-2$ pasos = $-218.18\text{ cents}$)
* Voz 4: $3 \to 1$ ($-2$ pasos = $-218.18\text{ cents}$)

Trabajo escalar total:
$$\mathcal{W}_{11} = 2 + 2 + 2 + 2 = 8 \text{ pasos de 11-ET}$$

Esta transformación genera un desplazamiento paralelo estricto en contrapunto inverso: tres voces descienden conjuntamente por microintervalo neutro mientras la voz extrema asciende simétricamente, induciendo una mutación modal completa sin centros de altura estacionarios.

---

### 2.4.2 Modulaciones Microtonales Trans-sistémicas

El Acorde Transformante $T_N$ permite articular tres modalidades de desviación y modulación tonal:

1. **Modulación por Enarmonía Neutra:** Aprovecha la ambivalencia interválica generada por $P_m = 4$. En 9-ET, un intervalo de 4 pasos ($533.33\text{ cents}$) funciona contextualmente como una cuarta extendida o como una quinta disminuida. La reorientación de la Cajita Central mediante la sustitución del ancla $A_N = 3$ fuerza a las voces a converger en un nuevo centro armónico:
   $$\text{Eje inicial: } [0, 3, 6] \xrightarrow{T_9} \text{Eje secundario: } [1, 4, 7]$$

2. **Modulación por Dispersión Coprima (Espacios Primos):** En sistemas donde $\gcd(N, A_N) = 1$ (como 11-ET), el encadenamiento recursivo del operador transformante:
   $$T_{11}^m(X) = X + m \cdot A_N \pmod{11}$$
   recorre la totalidad del espacio cromático sin degenerar en ciclos armónicos cerrados antes de $m=11$. Cada aplicación sucesiva de $T_{11}$ preserva la coherencia interna de la Cajita Central $\mathbf{C}_{11}$, mientras que la transposición cíclica a razón de $A_{11} = 3$ pasos transporta el centro de atracción auditiva en saltos de:
   $$3 \times 109.09 = 327.27 \text{ cents}$$
   Este comportamiento genera una modulación helicoidal continua a través de terceras neutras puras, imposible de reproducir en el sistema estándar de 12-ET.

3. **Inflexión Cadencial por Polaridad del Pivote $P_m$:** El pivote actúa como atractor dinámico. Cuando el acorde transformante sustituye el grado de reposo por $P_m$, el sistema incrementa la inestabilidad acústica. La resolución por conducción de voces se formaliza mediante la contracción del tensor armónico hacia los grados fundamentales:
   $$T_N \xrightarrow{\text{resolución}} \mathbf{C}_N^{\text{fundamental}} = \lim_{\delta \to 0} \left( T_N \odot [-\mathrm{signo}(\nabla d_N)] \right)$$
   cerrando el circuito de modulación microtonal dentro de la frontera estructural del temperamento equivalente correspondiente.