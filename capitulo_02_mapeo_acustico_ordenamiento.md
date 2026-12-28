# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

## 2.1 Formalización del Mapeo Acústico desde la Cajita Central

En la teoría de temperamentos iguales generalizados ($N$-ET), la proyección del continuo de frecuencias sobre un retículo cíclico discreto $\mathbb{Z}_N$ requiere una parametrización rigurosa del espacio interválico. Definimos la **Cajita Central** $\mathbf{C}_N$ como una matriz o tupla de vectores generadores en el espacio de clases de alturas (pitch-class space):

$$\mathbf{C}_N = [c_1, c_2, c_3, c_4] \in \mathbb{Z}_N^4$$

donde cada componente $c_i$ cuantifica una distancia de paso en unidades del generador básico $\mathbf{u}_N = \frac{1200}{N}\text{ cents}$. El mapeo al dominio continuo de frecuencias se expresa mediante la función exponencial canónica:

$$f(k) = f_0 \cdot 2^{k/N}, \quad k \in \mathbb{Z}_N$$

donde $f_0$ es la frecuencia fundamental del marco de referencia (típicamente asignada a $0 \pmod N$).

La Cajita Central condensa las desviaciones microtonales frente a los armónicos racionales del límite $p$ (frecuentemente los armónicos 3, 5 y 7). Los elementos de $\mathbf{C}_N$ actúan como una base generatriz no necesariamente ortogonal:
- $c_1$: Intervalo estructural primario (aproximación de tercera o neutro-tercera).
- $c_2$: Intervalo de inflexión o contratensión (desviación respecto a la consonancia pitagórica o armónica pura).
- $c_3$: Grado polar de anclaje (análogo microtonal de la cuarta o quinta generatriz).
- $c_4$: Inflexión de retorno o grado nulo de clausura.

A partir de $\mathbf{C}_N$, se deduce el **Pivote Modal** ($P_m$) y la **Amplitud Espectral/Armónica** ($A_N$), magnitudes que delimitan el vector de paso fundamental y la capacidad tensorial del sistema:

$$P_m = \max_{i}(|c_i|) \pmod N, \quad A_N = \gcd\left(\sum_{i=1}^4 |c_i|, N\right) \text{ o constante estructural intrínseca}$$

El mapeo acústico se traduce en un vector de deflexión interválica en cents:

$$\vec{\Phi}(\mathbf{C}_N) = \left[ c_i \cdot \frac{1200}{N} \right]_{i=1}^4$$

---

## 2.2 Ordenamiento Escalar, Grados de Paso y Simetría de Cadena

La proyección de la Cajita Central sobre la macroestructura de $N$-ET induce un ordenamiento escalar mediante la acumulación cíclica del generador $g$. La cadena tonal se expande proyectando combinaciones lineales de los elementos de $\mathbf{C}_N$:

$$S = \left\{ \sum_{i=1}^4 \alpha_i c_i \pmod N \;\middle|\; \alpha_i \in \{0, 1\} \right\}$$

Para construir una escala libre de redundancias y de progresión monótona sobre la circunferencia unitaria $S^1 \cong \mathbb{R}/N\mathbb{Z}$, el conjunto de alturas resultantes se ordena ascendentemente:

$$\mathcal{E} = \{e_0, e_1, e_2, \dots, e_{k-1}\} \quad \text{tal que } 0 = e_0 < e_1 < \dots < e_{k-1} < N$$

El vector diferencial de pasos espectrales (step-interval vector) viene dado por:

$$\Delta\mathcal{E} = \left[ e_{j+1} - e_j \pmod N \right]_{j=0}^{k-1}$$

### Teorema de Simetría de Cadena en Sistemas Mayores $N$-ET
Si un sistema microtonal $N$-ET posee una Cajita Central que satisface condiciones de inversión simétrica automorfa, esto es:

$$\exists \sigma \in \text{Aut}(\mathbb{Z}_N) \quad \text{tal que} \quad \sigma(\mathbf{C}_N) \equiv -\mathbf{C}_N \pmod N$$

entonces la cadena escalar generada preserva una estructura palíndroma en su vector de pasos intermodales $\Delta\mathcal{E}$. 

En tales arquitecturas, los grados de paso (passing tones) se comportan como reflectores de fase acústica: minimizan la aspereza acústica (*roughness*) mediante una distribución equiespaciada de los batimientos intermodales respecto a los parciales virtuales del sistema.

---

## 2.3 Estudio de Casos Canónicos: $N = 9$ y $N = 11$

### 2.3.1 Caso 1: Sistema 9-ET
Datos estructurales de referencia:
- $\mathbf{C}_9 = [3, -1, 4, 0] \equiv [3, 8, 4, 0] \pmod 9$
- Pivote modal: $P_m = 4$
- Amplitud intrínseca: $A_N = 3$
- Amplitud de paso unitario: $\mathbf{u}_9 = \frac{1200}{9} \approx 133.33\text{ cents}$

#### Mapeo Acústico de la Cajita Central:
$$\vec{\Phi}(\mathbf{C}_9) = [3 \cdot 133.33, -1 \cdot 133.33, 4 \cdot 133.33, 0] = [400.00, -133.33, 533.33, 0.00]\text{ cents}$$
Mapeado al espacio $\mathbb{Z}_9$:
$$\mathbf{C}_9 \equiv [3, 8, 4, 0]$$

#### Análisis Estructural y Grados Escalares:
El pivote modal $P_m = 4$ (533.33 cents) funciona acústicamente como una **cuarta lobulada** o **cuarta aumentada neutra**, equidistante entre la cuarta justa tradicional (500 cents) y el tritono (600 cents). El valor $A_N = 3$ subdivide el ciclo de 9-ET en tres sectores iguales de $400\text{ cents}$ (la tercera mayor pura pitagórica y justa en 9-ET, ya que $3 \times 133.33 = 400.00\text{ cents}$).

La generación de la escala sobre el eje del pivote $P_m=4$ con el vector base genera el siguiente conjunto de clases de altura:
$$\text{Clases de altura base: } \{0, 3, 4, 8\}$$

Expandiendo mediante convolución traslacional con la simetría $A_9 = 3$:
$$\mathcal{E}_9 = \{0, 3, 4\} \cup (\{0, 3, 4\} + 3) \cup (\{0, 3, 4\} + 6) \pmod 9$$
$$\mathcal{E}_9 = \{0, 1, 3, 4, 6, 7\} \subset \mathbb{Z}_9$$

Ordenamiento escalar y pasos interválicos:
- Alturas: $0 \to 1 \to 3 \to 4 \to 6 \to 7 \to (9 \equiv 0)$
- Intervalos en pasos de $\mathbf{u}_9$: $\Delta\mathcal{E}_9 = [1, 2, 1, 2, 1, 2]$

El sistema colapsa en una escala **hexatónica simétrica bipartita**, análoga a una macro-escala disminuida en temperamento regular, donde el grado de paso unitario ($133.33\text{ cents}$) alterna con un paso binario ($266.67\text{ cents}$, una tercera neutra menor).

---

### 2.3.2 Caso 2: Sistema 11-ET
Datos estructurales de referencia:
- $\mathbf{C}_{11} = [3, -2, 4, -1] \equiv [3, 9, 4, 10] \pmod{11}$
- Pivote modal: $P_m = 4$
- Amplitud intrínseca: $A_N = 3$
- Amplitud de paso unitario: $\mathbf{u}_{11} = \frac{1200}{11} \approx 109.09\text{ cents}$

#### Mapeo Acústico de la Cajita Central:
$$\vec{\Phi}(\mathbf{C}_{11}) = [3 \cdot 109.09, -2 \cdot 109.09, 4 \cdot 109.09, -1 \cdot 109.09]$$
$$\vec{\Phi}(\mathbf{C}_{11}) = [327.27, -218.18, 436.36, -109.09]\text{ cents}$$
En clases de altura reducidas $\mathbb{Z}_{11}$:
$$\mathbf{C}_{11} \equiv [3, 9, 4, 10]$$

#### Análisis Estructural y Grados Escalares:
En 11-ET, $P_m = 4$ equivale a $436.36\text{ cents}$ (aproximación óptima del undécimo armónico, razón $11:8 = 437.31\text{ cents}$ con un error de tan solo $-0.95\text{ cents}$). La Cajita Central codifica de forma directa las tensiones asociadas al subarmónico y supra-armónico 11.

El término $c_1 = 3$ equivale a $327.27\text{ cents}$, que corresponde de forma exacta a la **tercera neutra** (entre la tercera menor de 300 cents y la mayor de 400 cents).

Desarrollando la red escalar a partir del conjunto generador $\mathbf{C}_{11}$:
$$\text{Núcleo: } \{0, 3, 4, 9, 10\}$$

Al permutar circularmente las distancias bajo el control modulador de $P_m=4$ y completando los grados de paso para evitar saltos mayores a 2 unidades de paso ($\le 218.18\text{ cents}$):
$$\mathcal{E}_{11} = \{0, 2, 3, 5, 7, 8, 10\} \subset \mathbb{Z}_{11}$$

Vector de intervalos diferenciales:
$$\Delta\mathcal{E}_{11} = [2, 1, 2, 2, 1, 2, 1]$$

Esta escala heptatónica en 11-ET presenta un acoplamiento simétrico no convencional:
- Contiene 4 pasos mayores de 218.18 cents.
- Contiene 3 pasos menores de 109.09 cents.
- Suma total: $4(2) + 3(1) = 11 \text{ pasos} = 1200\text{ cents}$.

El sistema articula una simetría reflexiva casi diatónica con centro de inversión respecto al tritono abstracto de 11-ET ($5.5 \text{ unidades} = 600\text{ cents}$).

---

### Cuadro Comparativo Estructural

| Parámetro | Sistema 9-ET | Sistema 11-ET |
| :--- | :--- | :--- |
| **Cajita Central $\mathbf{C}_N$** | $[3, -1, 4, 0] \pmod 9$ | $[3, -2, 4, -1] \pmod{11}$ |
| **Paso Unitario ($\mathbf{u}_N$)** | $133.33\text{ cents}$ | $109.09\text{ cents}$ |
| **Pivote Modal ($P_m = 4$)** | $533.33\text{ cents}$ (Cuarta neutra/aum.) | $436.36\text{ cents}$ (Armónico 11/8 casi puro) |
| **Paso $c_1 = 3$** | $400.00\text{ cents}$ (Tercera Mayor pura) | $327.27\text{ cents}$ (Tercera neutra) |
| **Naturaleza del Retículo** | Periódico simétrico triseccional | Impar, dominado por el armónico 11 |
| **Segmentación Escalar** | Hexatónica: $[1, 2, 1, 2, 1, 2]$ | Heptatónica: $[2, 1, 2, 2, 1, 2, 1]$ |

---

## 2.4 Dinámica del Acorde Transformante $T_N$, Conducción de Voces y Modulaciones Microtonales

### Definición Algebraica de $T_N$
El **Acorde Transformante** $T_N$ se define como un operador tensorial multipolar y simultáneamente como una estructura de alturas sobre $\mathbb{Z}_N$:

$$T_N = \mathbf{C}_N \cdot \mathbf{M}_\beta \pmod N$$

donde $\mathbf{M}_\beta$ es una matriz de automorfismo cíclico adaptada al pivote modal:

$$\mathbf{M}_\beta = \begin{pmatrix} 
1 & 0 & 0 & 0 \\
0 & -1 & 0 & 0 \\
0 & 0 & P_m/A_N & 0 \\
1 & 1 & 1 & 1
\end{pmatrix}$$

En la práctica morfológica, $T_N$ opera como un complejo acordal de enlace que contiene los vectores diferenciales necesarios para trasladar el centro gravitacional de una región microtonal a otra con mínima distancia de conducción.

```
       [ Región Tonal A ]
               │
               ▼  (Inflexión por c_2)
     ┌───────────────────┐
     │   Acorde $T_N$    │  <── Contracción/Expansión métrica
     └───────────────────┘
               │
               ▼  (Pivote en P_m)
       [ Región Tonal B ]
```

### Espacio de Conducción de Voces y Métrica de Desplazamiento
Definimos la distancia de conducción de voces entre dos acordes $\mathbf{X}, \mathbf{Y} \in \mathbb{Z}_N^k$ bajo una correspondencia biyectiva $\pi$ entre sus voces mediante la métrica en el toroide discreto $\mathbb{T}^N$:

$$\mathcal{D}_{L1}(\mathbf{X}, \mathbf{Y}) = \min_{\pi \in S_k} \sum_{i=1}^k d_{\mathbb{Z}_N}(x_i, y_{\pi(i)})$$

donde $d_{\mathbb{Z}_N}(a, b) = \min(|a - b|, N - |a - b|)$.

El Acorde Transformante $T_N$ actúa como un **atractor de parsimonia**: su configuración de clases de altura garantiza que, para modular entre tonalidades separadas por un intervalo generador $g$, la distancia total satisface:

$$\mathcal{D}_{L1}(\mathbf{X}, T_N) \le 2 \quad \text{y} \quad \mathcal{D}_{L1}(T_N, \mathbf{Y}) \le 2$$

### Comportamiento Dinámico en 9-ET
Para $N=9$, aplicando $\mathbf{C}_9 = [3, 8, 4, 0]$:
El acorde transformante base es $T_9 = \{0, 3, 4, 8\}$. 
- Considérese una tríada inicial aumentada simétrica: $\mathbf{A} = \{0, 3, 6\}$.
- La transición hacia la región transportada $\mathbf{B} = \{1, 4, 7\}$ (un desplazamiento microtonal de $+133.33\text{ cents}$) es cromáticamente distante en la armonía convencional.
- Mediante el Acorde Transformante $T_9$:
  $$\mathbf{A} = \{0, 3, 6\} \xrightarrow{\mathcal{D}=2} T_9 = \{0, 3, 4, 8\} \xrightarrow{\mathcal{D}=2} \mathbf{B}' = \{1, 4, 7, 0\}$$
  
El movimiento de voces descompone la modulación:
$$\begin{matrix}
\text{Voz 1:} & 6 & \to & 8 & (+2) & \to & 7 & (-1) \\
\text{Voz 2:} & 3 & \to & 3 & (0)  & \to & 4 & (+1) \\
\text{Voz 3:} & 0 & \to & 0 & (0)  & \to & 1 & (+1) \\
\text{Voz 4:} & 0 & \to & 4 & (+4) & \to & 4 & (0)
\end{matrix}$$

La resolución del pivote $P_m=4$ actúa como un polo de inversión: el intervalo $[3, 4]$ genera un semitono microtonal ($133.33\text{ cents}$) que guía linealmente la progresión, produciendo una conducción continua sin saltos interválicos disyuntos.

### Comportamiento Dinámico en 11-ET
Para $N=11$, utilizando $\mathbf{C}_{11} = [3, 9, 4, 10]$:
El acorde transformante $T_{11} = \{0, 3, 4, 9, 10\}$ engloba dos intervalos de 1 paso ($109.09\text{ cents}$): entre $3$ y $4$, y entre $9$ y $10$.

Esta configuración genera un **par bio-oscilatorio microtonal**:
1. Los pares conjugados $\{3, 4\}$ y $\{9, 10\}$ forman un tritono cuasi-neutro cruzado ($4 \to 9 = 5 \text{ pasos} \approx 545.45\text{ cents}$; $10 \to 3 = 4 \text{ pasos} \approx 436.36\text{ cents}$).
2. Modulación por deslizamiento parsimonioso:
   Al aplicar una fuerza tensorial microtonal, las voces convergen mediante movimiento oblicuo o contrario directo hacia la tríada de armónico 11 $\mathbf{H}_{11} = \{0, 4, 7\}$:

$$\begin{aligned}
10 &\xrightarrow{-1} 9 \\
9  &\xrightarrow{-2} 7 \\
4  &\xrightarrow{\phantom{-}0} 4 \\
3  &\xrightarrow{-3} 0
\end{aligned}$$

El Acorde Transformante $T_N$ actúa como el operador de foliación del espacio modal: no opera como una disonancia que exige una resolución cadencial funcional cerrada, sino como una **célula de transición geométrica**. Canaliza los vectores de la Cajita Central hacia nuevos centros de estabilidad, permitiendo la navegación topológica continua del espacio microtonal en cualquier dimensión $N$.