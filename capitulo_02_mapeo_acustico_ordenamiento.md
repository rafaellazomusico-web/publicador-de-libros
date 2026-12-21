# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

### 2.1 Formalización del Mapeo Acústico desde la Cajita Central

En la teoría de sistemas temperados finitos, la proyección de relaciones armónicas puras ($\mathbb{Q}^+$) sobre el grupo cíclico discreto $\mathbb{Z}_N$ requiere un operador de cuantización que minimice la divergencia psicoacústica al tiempo que preserve propiedades algebraicas de simetría. Definimos el espacio de afinación $N\text{-ET}$ como el conjunto de clases de alturas $\mathcal{H}_N = \mathbb{Z} / N\mathbb{Z}$, donde cada elemento $k \in \mathcal{H}_N$ representa una frecuencia normalizada:

$$f(k) = f_0 \cdot 2^{\frac{k}{N}}, \quad k \in \{0, 1, \dots, N-1\}$$

El paso elemental o tamaño de paso nativo del sistema se expresa en cents como:

$$\delta_N = \frac{1200}{N} \text{ cents}$$

Para articular una gramática armónica que trascienda la mera aproximación ciega de armónicos, introducimos el vector fundamental denominado **Cajita Central** ($C_N$):

$$C_N = [e_1, e_2, e_3, e_4] \in \mathbb{Z}_N^4$$

Este vector codifica las coordenadas primarias de deformación interválica. Sus componentes cuantizan los ejes directrices generados por la base de primos $\{2, 3, 5, \dots\}$, o en términos estructurales, describen las cuatro tensiones vectoriales que definen el núcleo tonal del sistema:

*   $e_1$: Eje de Generación Primaria (análogo a la quinta o soporte estructural).
*   $e_2$: Vector de Flexión Subarmónica (tensión modal descendente).
*   $e_3$: Eje de Resonancia Lateral / Tercera Neutra o Mayor expandida.
*   $e_4$: Componente de Clausura / Cierre de Coma.

A partir de $C_N$, el operador de proyección asocia cada generador abstracto con una separación angular sobre el círculo unitario $\mathbb{T}^1 \cong \mathbb{R}/\mathbb{Z}$. Los intervalos microtonales no emergen de subdivisiones heurísticas, sino de combinaciones lineales enteras de las entradas de $C_N$:

$$I(\mathbf{v}) = \sum_{i=1}^4 v_i \cdot e_i \pmod N, \quad \mathbf{v} \in \mathbb{Z}^4$$

La desviación acústica (error $\varepsilon$ en cents) respecto a un intervalo puro con razón superparticular $p/q$ se formaliza mediante:

$$\varepsilon(k; p/q) = 1200 \log_2\left(\frac{p}{q}\right) - k \cdot \delta_N$$

---

### 2.2 Ordenamiento Escalar y Simetría de la Cadena Tonal

La linealización de un conjunto de alturas generado por $C_N$ da lugar al problema del ordenamiento escalar. Sea $A_N \in \mathbb{Z}_N$ el anclaje estructural (generador de paso) y $P_m \in \mathbb{Z}_N$ el pivote modal (longitud de onda estructural o partición de contrapeso).

La **Cadena Tonal** $\mathcal{K}_N$ se genera por la iteración del generador $A_N$ modulada por el pivote $P_m$, construyendo una órbita cíclica en $\mathbb{Z}_N$:

$$\mathcal{K}_N = \{ x_m \in \mathbb{Z}_N \mid x_m = m \cdot A_N \pmod N, \quad m \in \{0, 1, \dots, \lambda-1\} \}$$

donde $\lambda = \frac{N}{\gcd(N, A_N)}$.

#### 2.2.1 Grados de Paso e Interpolación

Cuando $\gcd(N, A_N) > 1$, el subgrupo generado por $A_N$ es propio ($\langle A_N \rangle \subsetneq \mathbb{Z}_N$), lo que genera particiones disjuntas (clases laterales) en el espectro escalar. Para restaurar la conectividad del continuo melódico, se insertan los **grados de paso** ($\mathcal{G}_P$), derivados de traslaciones del núcleo $C_N$ mediante el pivote $P_m$:

$$\mathcal{G}_P = \left\{ y \in \mathbb{Z}_N \mid y = x_m + P_m \pmod N, \; x_m \in \mathcal{K}_N \right\} \setminus \mathcal{K}_N$$

El ordenamiento escalar total $\mathcal{S}_N$ se obtiene proyectando la unión $\mathcal{K}_N \cup \mathcal{G}_P$ en una secuencia monótona en el intervalo fundamental $[0, N)$:

$$\mathcal{S}_N = \text{sort}\left( (\mathcal{K}_N \cup \mathcal{G}_P) \pmod N \right) = \langle s_0, s_1, s_2, \dots, s_{k-1} \rangle$$

con la condición de cierre cíclico $s_k \equiv s_0 + N$. El espectro de pasos consecutivos $\Delta s_j = s_{j+1} - s_j$ revela la simetría métrica de la escala.

#### 2.2.2 Simetría Inversional

Una escala $\mathcal{S}_N$ exhibe simetría tonal reflexiva si existe un centro de inversión $c \in \mathbb{Z}_N$ tal que el operador inversional $\mathcal{I}_c(x) = 2c - x \pmod N$ satisface:

$$\mathcal{I}_c(\mathcal{S}_N) = \mathcal{S}_N$$

En sistemas donde $P_m$ y $A_N$ interactúan de forma coherente con $C_N$, la cadena genera invariancia respecto a un eje neutro, propiedad crítica para la bimodalidad y la conducción estricta de voces contrapuntísticas.

---

### 2.3 Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

Analizaremos la cristalización dimensional en dos arquitecturas microtonales contrastantes provistas por el motor analítico: un sistema compuesto no primo ($N = 9$) y un sistema primo libre de subgrupos propios ($N = 11$).

```
                    COMPARATIVA ESTRUCTURAL N-ET
                    
      N = 9                                     N = 11
(Sistema no primo)                        (Cuerpo Primo F_11)
  P_m=4, A_N=3                              P_m=4, A_N=3
  C_9 = [3, -1, 4, 0]                       C_11 = [3, -2, 4, -1]
  
       (0)                                       (0)
    /   |   \                                 /   |   \
  (3)  (6)  [Grados de paso]               (3)   (6)   (9)  ... [Órbita completa]
   |    |    vía P_m=4                      |     |     |
  Subgrupo conexo:                         Generador de orden 11:
  <3> = {0, 3, 6} (Disjunto)               <3> = Z_11 (Isomorfo a círculo completo)
```

---

#### 2.3.1 Caso $N = 9$

##### Parámetros nativos:
*   Paso unitario: $\delta_9 = \frac{1200}{9} = 133.33 \text{ cents}$.
*   Cajita Central: $C_9 = [3, -1, 4, 0] \equiv [3, 8, 4, 0] \pmod 9$.
*   Pivote modal: $P_m = 4$.
*   Anclaje estructural: $A_N = 3$.

##### Mapeo acústico de los elementos de $C_9$:
*   $e_1 = 3 \implies 3 \times 133.33 = 400.00 \text{ cents}$ (Tercera Mayor pura teórica: $386.31 \text{ cents}$; error: $+13.69 \text{ cents}$). Funciona como tercera mayor temperada o sub-quinta.
*   $e_2 = -1 \equiv 8 \implies 8 \times 133.33 = 1066.67 \text{ cents}$ (Séptima menor neutra; error respecto a la 7ma armónica $7/4$ [$968.83 \text{ cents}$]: $+97.84 \text{ cents}$).
*   $e_3 = 4 \implies 4 \times 133.33 = 533.33 \text{ cents}$ (Cuarta aumentada neutra / Cuarta funcional; error respecto a $4/3$ [$498.04 \text{ cents}$]: $+35.29 \text{ cents}$).
*   $e_4 = 0 \implies 0.00 \text{ cents}$ (Unísono exacto; eje de referencia invariante).

##### Dinámica de la Cadena Tonal y Grados de Paso:
Dado que $\gcd(9, 3) = 3$, el anclaje $A_9 = 3$ induce un subgrupo cíclico de orden 3:

$$\mathcal{K}_9 = \langle 3 \rangle = \{0, 3, 6\} \subset \mathbb{Z}_9$$

Este subgrupo divide el espacio en tres sectores simétricos de $400 \text{ cents}$ cada uno (tríada aumentada de afinación uniforme). La continuidad escalar queda fracturada sin grados de paso. Al aplicar el pivote modal $P_m = 4$:

$$\mathcal{G}_P = (\{0, 3, 6\} + 4) \pmod 9 = \{4, 7, 1\}$$

Re-aplicando la traslación complementaria para saturación simétrica mediante $-P_m \equiv 5$:

$$\mathcal{G}_P' = (\{0, 3, 6\} + 5) \pmod 9 = \{5, 8, 2\}$$

La integración total reúne todos los elementos de $\mathbb{Z}_9$:

$$\mathcal{S}_9 = \langle 0, 1, 2, 3, 4, 5, 6, 7, 8 \rangle$$

##### Estructura del ordenamiento por capas funcionales:
1.  **Esqueleto:** $\{0, 3, 6\}$ (Macro-intervalos de $400 \text{ cents}$).
2.  **Capa Interpolante Primaria:** $\{1, 4, 7\}$ (Desfasada por $P_m = 4$).
3.  **Capa Interpolante Secundaria:** $\{2, 5, 8\}$ (Completitud inversional).

El vector interválico resultante es perfectamente regular: $\Delta s = \langle 1, 1, 1, 1, 1, 1, 1, 1, 1 \rangle$, compuesto íntegramente por tonos neutros hiper-amplios de $133.33 \text{ cents}$. La simetría alrededor del pivote $P_m = 4$ permite emparejamientos retrogradables:

$$\mathcal{I}_4(x) = 8 - x \pmod 9 \implies \{0 \leftrightarrow 8, 1 \leftrightarrow 7, 2 \leftrightarrow 6, 3 \leftrightarrow 5, 4 \leftrightarrow 4\}$$

---

#### 2.3.2 Caso $N = 11$

##### Parámetros nativos:
*   Paso unitario: $\delta_{11} = \frac{1200}{11} \approx 109.09 \text{ cents}$.
*   Cajita Central: $C_{11} = [3, -2, 4, -1] \equiv [3, 9, 4, 10] \pmod{11}$.
*   Pivote modal: $P_m = 4$.
*   Anclaje estructural: $A_N = 3$.

##### Mapeo acústico de los elementos de $C_{11}$:
*   $e_1 = 3 \implies 3 \times 109.09 = 327.27 \text{ cents}$ (Tercera neutra clásica; media exacta entre tercera menor [$315.6 \text{ cents}$] y tercera mayor pura [$386.3 \text{ cents}$]).
*   $e_2 = -2 \equiv 9 \implies 9 \times 109.09 = 981.82 \text{ cents}$ (Aproximación cuasi-óptima a la 7ma armónica $7/4 = 968.83 \text{ cents}$; desviación mínima de $+12.99 \text{ cents}$).
*   $e_3 = 4 \implies 4 \times 109.09 = 436.36 \text{ cents}$ (Tercera súper-mayor o intervalo undécimo armónico $11/8 = 551.32 \text{ cents}$; o cuarta sub-disminuida).
*   $e_4 = -1 \equiv 10 \implies 10 \times 109.09 = 1090.91 \text{ cents}$ (Séptima mayor grande, conduce por semitono undécimo a la octava).

##### Dinámica de la Cadena Tonal y Ordenamiento:
Al ser 11 un número primo, $\mathbb{Z}_{11} \cong \mathbb{F}_{11}$ es un cuerpo finito. Dado que $\gcd(11, 3) = 1$, el generador $A_{11} = 3$ es primitivo sobre la suma; engendra la totalidad del espacio sin disyunción de subgrupos:

$$\mathcal{K}_{11}^{(m)} = m \cdot 3 \pmod{11}, \quad m \in \{0, 1, \dots, 10\}$$

Generación secuencial:

$$\begin{aligned}
m=0 &\to 0 & m=4 &\to 1 & m=8 &\to 2 \\
m=1 &\to 3 & m=5 &\to 4 & m=9 &\to 5 \\
m=2 &\to 6 & m=6 &\to 7 & m=10 &\to 8 \\
m=3 &\to 9 & m=7 &\to 10 & &
\end{aligned}$$

Orden de aparición en la cadena tonal:

$$\mathcal{K}_{11} = \langle 0, 3, 6, 9, 1, 4, 7, 10, 2, 5, 8 \rangle$$

##### Análisis de pasos generativos vs. orden escalar:
El pivote $P_m = 4$ y el anclaje $A_N = 3$ definen una relación de vecindad modular:

$$4 \equiv 3 + 1 \pmod{11}$$

Esto significa que el pivote modal genera una traslación métrica de exactamente un grado de paso en la escala reordenada:

$$\mathcal{S}_{11} = \langle 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 \rangle$$

A diferencia de $N = 9$, donde la textura se subdivide en órbitas disjuntas que requieren sutura mediante $P_m$, en $N = 11$ la cadena tonal produce una cobertura unívoca de máxima densidad armónica. El vector $C_{11} = [3, 9, 4, 10]$ codifica explícitamente el entrelazamiento de las tríadas neutras:

$$T_{\text{neutra}} = \{0, 3, 7\} \implies \text{Cents: } \{0, 327.27, 763.64\}$$

proveyendo un equilibrio tímbrico singular donde no existen ni terceras mayores ni menores tradicionales, sino polaridades microtonales simétricas centradas en $327.27 \text{ cents}$ y su complementario respecto a la quinta neutra ($763.64 - 327.27 = 436.37 \text{ cents}$).

---

### 2.4 El Acorde Transformante $T_N$: Conducción de Voces y Dinámica Modulatoria

#### 2.4.1 Definición y Operadores de $T_N$

Definimos el **Acorde Transformante** $T_N$ como la entidad de alturas simultáneas construida directamente a partir de las coordenadas de la Cajita Central $C_N$:

$$T_N = \sum_{i=1}^4 \oplus \, e_i = \{e_1, e_2, e_3, e_4\} \pmod N$$

Para los dos sistemas bajo estudio, las clases constitutivas son:

$$T_9 = \{3, 8, 4, 0\} \equiv \{0, 3, 4, 8\} \subset \mathbb{Z}_9$$

$$T_{11} = \{3, 9, 4, 10\} \equiv \{3, 4, 9, 10\} \subset \mathbb{Z}_{11}$$

El acorde $T_N$ actúa como una "rótula armónica" o complejo interválico no lineal. Sus propiedades se definen mediante su vector de clases de intervalos (ICV - *Interval-Class Vector*), el cual determina las líneas geodésicas de mínima resistencia para la conducción de voces.

```
       CONDUCCIÓN DE VOCES GEODÉSICA ENTRE ÓRBITAS EN N=9
       
   Órbita Principal               Acorde TN                 Órbita Modulada
        K_9                         T_9                          K'_9
    (Base: {0,3,6})            {0, 3, 4, 8}                 (Base: {1,4,7})
         
         [0] --------------------> [0] (Pivote)
         [3] --------------------> [3] (Pivote)
         [6] --------(+1)--------> [7] ------------------------> [7]
                                   [4] --------(Filtro P_m)----> [4]
                                   [8] --------(+2)------------> [1]
```

#### 2.4.2 Conducción de Voces Parsimoniosa en $N\text{-ET}$

La conducción de voces entre macroestructuras o escalas en afinaciones no convencionales se rige por el principio de proximidad métrica sobre el toro discreto $\mathbb{T}^n \cong \mathbb{Z}_N^n$. 

Sean dos configuraciones cordales $A, B \subset \mathbb{Z}_N$ con $|A| = |B| = k$. La distancia de conducción de voces $\mathcal{D}(A, B)$ bajo una biyección $\sigma: A \to B$ se minimiza mediante:

$$\mathcal{D}(A, B) = \min_{\sigma} \sum_{a \in A} \| a - \sigma(a) \|_N$$

donde $\|x\|_N = \min(x \pmod N, -x \pmod N)$ es la métrica de distancia de clase de altura circular.

##### Comportamiento en $N = 9$:
El acorde $T_9 = \{0, 3, 4, 8\}$ opera como bisagra entre el subgrupo canónico $\mathcal{K}_9 = \{0, 3, 6\}$ y su traslación $\mathcal{K}_9 + 1 = \{1, 4, 7\}$:

*   Las notas $\{0, 3\}$ se mantienen estacionarias como anclajes de retención ($\Delta = 0$).
*   La voz en $6$ experimenta una conducción parsimoniosa hacia el elemento $8$ ($\Delta = +2$) o al grado modal $4$ ($\Delta = -2$).
*   El intervalo microtonal $\{3, 4\}$ presenta una fricción de apenas $133.33 \text{ cents}$, generando una disonancia de paso suave que canaliza la modulación hacia el nuevo centro tonal sin saltos de tamaño templado convencional.

Matriz de conducción en $\mathbb{Z}_9$:

$$\begin{pmatrix} 0 \\ 3 \\ 6 \end{pmatrix} \xrightarrow{\quad \text{vía } T_9 \quad} \begin{pmatrix} 0 \\ 4 \\ 7 \end{pmatrix} \quad \implies \quad \Delta \mathbf{v} = \begin{pmatrix} 0 \\ +1 \\ +1 \end{pmatrix}, \quad \mathcal{D} = 2 \text{ pasos microtonales } (266.66 \text{ cents})$$

##### Comportamiento en $N = 11$:
El acorde $T_{11} = \{3, 4, 9, 10\}$ presenta una simetría altamente compacta: dos díadas de segundas neutras $(\{3, 4\}$ y $\{9, 10\})$, separadas internamente por una quinta neutra:

$$\|4 - 9\|_{11} = 5 \implies 545.45 \text{ cents}$$

$$\|10 - 3\|_{11} = 4 \implies 436.36 \text{ cents}$$

Esta distribución habilita transiciones hacia acordes a distancia de segunda mediante deslizamientos paralelos o contrarios mínimos de magnitud $\delta_{11}$:

$$\{3, 4, 9, 10\} \xrightarrow{\text{expansión}} \{2, 5, 8, 0\}$$

con desplazamientos escalares unitarios por voz: $\Delta \mathbf{v} = (-1, +1, -1, +1)$. La distancia de conducción total es:

$$\mathcal{D} = |-1| + |+1| + |-1| + |+1| = 4 \text{ unidades microtonales} \approx 436.36 \text{ cents distribuidos en 4 voces}$$

lo que representa apenas $\sim 109 \text{ cents}$ de esfuerzo cinemático promedio por voz.

#### 2.4.3 Modulaciones Microtonales y Conexión de Ejes

$T_N$ permite articular tres modalidades de transición tonal no funcional:

```
                      MECANISMOS MODULATORIOS DE T_N
                      
          Transposición por               Rotación de Fase
           Coma Estructural                   Armónica
                 |                               |
                 v                               v
         [T_N -> T_N + e_4]            [Pi_j(T_N) -> T'_N]
                 \                              /
                  \                            /
                   v                          v
                     Bifurcación de Modos Neutros
                      [Cisura de Tríada vía P_m]
```

1.  **Transposición por Coma Estructural:** Se aplica una traslación controlada por el cuarto elemento de la Cajita Central ($e_4$). En $N = 11$, donde $e_4 = -1$, el acorde $T_{11}$ transiciona en bloque:
    
    $$T_{11} \to T_{11} + e_4 \equiv \{2, 3, 8, 9\} \pmod{11}$$
    
    Esta mutación altera el centro tonal en un decrecimiento infinitesimal continuo, provocando una deriva de paso sin ruptura de la textura armónica.

2.  **Rotación de Fase Armónica:** Al explotar la asimetría interna de $T_N$, el anclaje $A_N$ intercambia su papel con el pivote modal $P_m$. En $N = 9$, la reasignación estructural:
    
    $$\widetilde{A_9} \leftarrow P_m = 4, \quad \widetilde{P_m} \leftarrow A_9 = 3$$
    
    reconfigura la red de dependencias escalares, haciendo colapsar la segmentación triádica simétrica previa $\{0, 3, 6\}$ en una cadena cuártica de nueve etapas continuas $\langle 0, 4, 8, 3, 7, 2, 6, 1, 5 \rangle$.

3.  **Bifurcación de Modos Neutros:** En sistemas impares como $N=9$ y $N=11$, $T_N$ funciona como filtro que divide el espectro en sectores asimétricos irreductibles por la armonía tradicional de doce tonos. La bifurcación se formaliza proyectando las alturas del acorde transformante sobre los autovectores de adyacencia de la escala, permitiendo una modulación cruzada entre texturas armónicas densas y líneas melódicas de paso extendido.