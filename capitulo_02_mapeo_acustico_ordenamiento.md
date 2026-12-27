# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

### 2.1 Formalización del Mapeo Acústico y Topología de la Cajita Central

La subdivisión uniforme del continuo de frecuencias mediante temperamentos de división igual de la octava ($N$-ET) opera formalmente a través del homomorfismo de grupos de proyección logarítmica:

$$\Phi_N : \mathbb{Q}^+ \longrightarrow \mathbb{Z}_N$$

Para cualquier intervalo acústico definido por una relación de frecuencia fraccionaria irreductible $p/q \in \mathbb{Q}^+$, el mapeo al grado discreto más próximo del espacio modular $\mathbb{Z}_N$ está determinado por la métrica de paso de valor de temperamento (*val* de patentes de Tenney-Euclid):

$$\Phi_N(p/q) = \left\lfloor N \cdot \log_2\left(\frac{p}{q}\right) \right\rceil \pmod N$$

donde la resolución fundamental de cada grado (amplitud del quanto elemental o *step*) equivale estrictamente a:

$$\Delta_N = \frac{1200}{N} \text{ cents}$$

Bajo este marco algebraico, se define la **Cajita Central** $\mathbf{C}_N$ como el tensor cuádruplo de contorno:

$$\mathbf{C}_N = [\alpha, \beta, \gamma, \delta] \in \mathbb{Z}_N^4$$

El vector $\mathbf{C}_N$ parametriza los límites de la cadena de proyección tímbrico-armónica y la compensación microinterválica del sistema. Sus componentes representan:
*   $\alpha$: El límite superior del vector consonante primario en el espacio tonal microtonal.
*   $\beta$: El factor de deflexión o deriva de coma temperada a la izquierda del núcleo.
*   $\gamma$: La capacidad cardinal de la ventana periódica (umbral de saturación de generadores).
*   $\delta$: El residuo asimétrico del sistema modular frente a la octava periódica.

La interacción entre la Cajita Central, el generador motriz primario $P_m \in \mathbb{Z}_N$ y el eje estructural $A_N \in \mathbb{Z}_N$ genera un subespacio proyectivo que gobierna las consonancias efectivas, transformando razones armónicas puras en clases de alturas microtonales discretas con un desvío tímbrico característico:

$$\varepsilon(p/q, N) = \left( N \cdot \log_2\left(\frac{p}{q}\right) - \Phi_N(p/q) \right) \cdot \Delta_N \quad [\text{cents}]$$

---

### 2.2 Generación, Simetría de Cadena y Ordenamiento Escalar

La expansión de un sistema $N$-ET surge de la aplicación recursiva del generador primario $P_m$ a partir de un centro coordenado cero, bajo la acción del grupo cíclico multiplicativo en $\mathbb{Z}_N$:

$$\mathcal{K}_N^{(k)} = \{ k \cdot P_m \pmod N \mid k \in [0, N-1] \}$$

Este conjunto genera una *cadena de proyección interválica*. Para transformar esta secuencia generativa en un conjunto ordenado utilizable para la conducción melódica y polifónica, se aplica el **Mapeo de Ordenamiento Escalar Monótono** $\mathcal{O}$:

$$\mathcal{O}: \mathcal{K}_N \longrightarrow \mathcal{S}_N = \langle s_0, s_1, s_2, \dots, s_{N-1} \rangle$$

tal que:

$$0 = s_0 < s_1 < s_2 < \dots < s_{N-1} < N, \quad \forall s_i \in \mathbb{Z}_N$$

#### Teorema de Simetría de Cadena
Si $\gcd(P_m, N) = 1$, la secuencia de distancias consecutivas $\Delta s_i = s_{i+1} - s_i$ (con $s_N = N \equiv s_0$) exhibe la propiedad de *Momento de Simetría* (MOS), conformando un sistema de dos o máximo tres tamaños de intervalos de paso (grados conjuntos).

Cuando $\gcd(P_m, N) = d > 1$, el espacio $\mathbb{Z}_N$ se particiona en $d$ órbitas disjuntas o sub-cadenas ortogonales de longitud $N/d$. En estos casos, la simetría tonal se preserva mediando el vector transformante axial $A_N$, que enlaza las sub-órbitas asegurando una simetría reflexiva o palindrómica respecto al baricentro del sistema:

$$s_i + s_{N-1-i} \equiv -A_N \pmod N$$

La alternancia periódica de estos pasos produce cadenas tonales palindrómicas, garantizando una compensación acústica estricta tanto en sentido ascendente como descendente.

---

### 2.3 Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

A continuación, se desarrolla paso a paso el análisis de dos temperamentos microtonales utilizando los datos de calibración del motor matemático.

```
                    COMPARATIVA DE DISCRETIZACIÓN
   
       N = 9 (Δ = 133.33 cents)             N = 11 (Δ = 109.09 cents)
   
  0 ─── 1 ─── 2 ─── 3 ─── 4 ─── 5 ...   0 ─── 1 ─── 2 ─── 3 ─── 4 ─── 5 ...
  │                 │                   │                 │
  └─ P_m=4 (533.3¢) ┘                   └─ P_m=4 (436.4¢) ┘
        A_N = 3 (400.0¢)                      A_N = 3 (327.3¢)
        C_9 = [3, -1, 4, 0]                   C_11 = [3, -2, 4, -1]
```

---

#### 2.3.1 Sistema $N = 9$
*   **Constantes Estructurales:**
    *   $\Delta_9 = \frac{1200}{9} \approx 133.33\text{ cents}$
    *   $\mathbf{C}_9 = [3, -1, 4, 0]$
    *   $P_m = 4$ ($4 \times 133.33 = 533.33\text{ cents}$, cuarta aumentada / tritono estrecho)
    *   $A_N = 3$ ($3 \times 133.33 = 400.00\text{ cents}$, tercera mayor acústica pura)

*   **Paso 1: Generación de la Cadena Interválica**
    Dado que $\gcd(P_m, N) = \gcd(4, 9) = 1$, el generador recorre el grupo completo $\mathbb{Z}_9$:
    $$\begin{aligned}
    k=0 &\implies 0 \cdot 4 \equiv 0 \\
    k=1 &\implies 1 \cdot 4 \equiv 4 \\
    k=2 &\implies 2 \cdot 4 \equiv 8 \\
    k=3 &\implies 3 \cdot 4 = 12 \equiv 3 \\
    k=4 &\implies 4 \cdot 4 = 16 \equiv 7 \\
    k=5 &\implies 5 \cdot 4 = 20 \equiv 2 \\
    k=6 &\implies 6 \cdot 4 = 24 \equiv 6 \\
    k=7 &\implies 7 \cdot 4 = 28 \equiv 1 \\
    k=8 &\implies 8 \cdot 4 = 32 \equiv 5
    \end{aligned}$$
    $$\mathcal{K}_9 = \{0, 4, 8, 3, 7, 2, 6, 1, 5\}$$

*   **Paso 2: Ordenamiento Escalar ($\mathcal{S}_9$) y Diferenciales de Grado**
    Ordenando monótonamente en el intervalo $[0, 9)$:
    $$\mathcal{S}_9 = \langle 0, 1, 2, 3, 4, 5, 6, 7, 8 \rangle$$
    
    El ordenamiento escalar genera una escala totalmente equipolente de pasos idénticos de $1$ grado ($\Delta s_i = 1 \implies 133.33\text{ cents}$).

*   **Paso 3: Análisis Topológico con la Cajita Central**
    Con $\mathbf{C}_9 = [3, -1, 4, 0]$:
    *   $\alpha = 3$: Corresponde exactamente a $A_9 = 3$. La tercera acústica fundamental está embebida sin desvío de temperamento ($\varepsilon(5/4, 9) = 400 - 386.31 = +13.69\text{ cents}$, precisión superior a la del 12-ET).
    *   $\beta = -1$: Señala que la desviación de coma negativa actúa como tensión de retorno hacia el grado inferior relativo a la tónica.
    *   $\gamma = 4$: El ciclo alcanza su autosimilaridad proyectiva cada $4$ pasos de generador (observar que para $k=0,1,2,3$, los puntos generados son $\{0, 4, 8, 3\}$, cerrando una subdivisión regular de tríada aumentada modulada).
    *   $\delta = 0$: Residuo asimétrico nulo. El espacio se comporta de manera periódicamente balanceada en sus reflexiones modulares.

---

#### 2.3.2 Sistema $N = 11$
*   **Constantes Estructurales:**
    *   $\Delta_{11} = \frac{1200}{11} \approx 109.09\text{ cents}$
    *   $\mathbf{C}_{11} = [3, -2, 4, -1]$
    *   $P_m = 4$ ($4 \times 109.09 = 436.36\text{ cents}$, tercera mayor super-ampliada / neutra mayor)
    *   $A_N = 3$ ($3 \times 109.09 = 327.27\text{ cents}$, tercera menor sub-disminuida / neutra menor)

*   **Paso 1: Generación de la Cadena Interválica**
    Dado que $11$ es primo, $\gcd(4, 11) = 1$:
    $$\begin{aligned}
    k=0 &\implies 0 \cdot 4 \equiv 0 \\
    k=1 &\implies 1 \cdot 4 \equiv 4 \\
    k=2 &\implies 2 \cdot 4 \equiv 8 \\
    k=3 &\implies 3 \cdot 4 = 12 \equiv 1 \\
    k=4 &\implies 4 \cdot 4 = 16 \equiv 5 \\
    k=5 &\implies 5 \cdot 4 = 20 \equiv 9 \\
    k=6 &\implies 6 \cdot 4 = 24 \equiv 2 \\
    k=7 &\implies 7 \cdot 4 = 28 \equiv 6 \\
    k=8 &\implies 8 \cdot 4 = 32 \equiv 10 \\
    k=9 &\implies 9 \cdot 4 = 36 \equiv 3 \\
    k=10 &\implies 10 \cdot 4 = 40 \equiv 7
    \end{aligned}$$
    $$\mathcal{K}_{11} = \{0, 4, 8, 1, 5, 9, 2, 6, 10, 3, 7\}$$

*   **Paso 2: Ordenamiento Escalar ($\mathcal{S}_{11}$)**
    $$\mathcal{S}_{11} = \langle 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 \rangle$$
    
    Cada paso escalar representa un microtono neutro de $109.09\text{ cents}$, intermedio entre el semitono diatónico y el tono de afinación justa.

*   **Paso 3: Análisis Topológico con la Cajita Central**
    Con $\mathbf{C}_{11} = [3, -2, 4, -1]$:
    *   $\alpha = 3$: Eje modal $A_{11} = 3$ ($327.27\text{ cents}$), que mapea de forma casi exacta el septeno submenor armónico de razón $7/6 \approx 266.87\text{ cents}$ o $13/11 \approx 289.4\text{ cents}$.
    *   $\beta = -2$: Desplazamiento de dos grados microtonales que genera una asimetría obligada para cerrar la tonalidad local: el salto descendente compensatorio requiere un intervalo neutro doble ($218.18\text{ cents}$).
    *   $\gamma = 4$: El ciclo generador opera a través de pasos de cuatro unidades interválicas.
    *   $\delta = -1$: Asimetría de rotación impar. A diferencia de $N=9$, la cadena tonal en $N=11$ es monotípicamente quiral: el ciclo proyectado no posee simetría par respecto a los ejes diametrales de la octava.

---

### 2.4 El Acorde Transformante $T_N$, Conducción de Voces y Modulaciones Microtonales

El nexo analítico y dinámico entre las tensiones generadas por la Cajita Central y el ordenamiento escalar se cristaliza en el **Acorde Transformante $T_N$**.

#### Definición y Estructura Formal de $T_N$
$T_N$ es un complejo multivoz formulado como un subconjunto de $\mathbb{Z}_N$ de cardinalidad $k$, expresado canónicamente en coordenadas de paso:

$$T_N = \left\{ x \in \mathbb{Z}_N \mid x = \mu \cdot A_N + \nu \cdot \beta \pmod N \right\}, \quad \mu \in \{0, 1\}, \;\nu \in \{0, 1, \dots\}$$

Para $N = 9$:
$$T_9 = \{ 0, A_9, A_9 + \beta, 2A_9 \} \pmod 9 = \{0, 3, 3 - 1, 6\} = \{0, 2, 3, 6\}$$
Intervalos sucesivos: $[2 - 0, 3 - 2, 6 - 3, 9 - 6] = [2, 1, 3, 3]$ (medidos en pasos de $133.33\text{ cents}$).

Para $N = 11$:
$$T_{11} = \{ 0, A_{11}, A_{11} + \beta, 2A_{11} \} \pmod{11} = \{0, 3, 3 - 2, 6\} = \{0, 1, 3, 6\}$$
Intervalos sucesivos: $[1 - 0, 3 - 1, 6 - 3, 11 - 6] = [1, 2, 3, 5]$ (medidos en pasos de $109.09\text{ cents}$).

```
                     CONDUCCIÓN PARSIMONIOSA DE VOCES MEDIANTE T_N
                     
         Acorde de Partida (I)               Acorde Transformante (T_N)               Acorde Destino (II)
    
  Voz 4: [ Grado k_4 ] ────────────────────> [  (k_4 + 1) mod N  ] ───────────────> [  Grado m_4  ]
  Voz 3: [ Grado k_3 ] ─────── (0) ────────> [      Grado k_3     ] ─── (-1 mod N) > [  Grado m_3  ]
  Voz 2: [ Grado k_2 ] ─── (+β mod N) ─────> [  (k_2 + β) mod N  ] ─────── (0) ────> [  Grado m_2  ]
  Voz 1: [ Grado k_1 ] ────────────────────> [  (k_1 - 1) mod N  ] ───────────────> [  Grado m_1  ]
```

#### Métricas de Parsimonia Microtonal
La conducción de voces en el espacio $N$-ET no se rige por las reglas diatónicas de la armonía tradicional, sino por la minimización de la métrica $L_1$ (distancia de Manhattan o *taxicab*) sobre el toroide $\mathbb{T}_N^k$:

$$d_{L_1}(V, W) = \sum_{i=1}^k \min\left( |v_i - w_i|, N - |v_i - w_i| \right)$$

El acorde $T_N$ actúa como el atractor variacional de mínima energía: minimiza la distancia total de conducción de voces ($\min \sum d_{L_1}$) para redirigir el flujo armónico hacia un nuevo centro de estabilidad acústica.

#### Dinámica de Modulación Microtonal
El proceso modulatorio guiado por $T_N$ se articula en tres fases algebraicas:

1.  **Fijación del Eje por Isotropía Local:** Las voces que descansan sobre el eje estructural $A_N$ permanecen estacionarias ($\Delta v = 0$), reteniendo la memoria consonante del sistema.
2.  **Deflexión Microinterválica:** La voz conductora realiza un micro-desplazamiento parsimonioso dictado por el parámetro residual $\beta$ o $\delta$ de la Cajita Central ($\Delta v = \beta \pmod N$).
3.  **Permutación Rotacional del Centro Tonal:** Al activarse la deflexión, el centro de gravedad acústica se transfiere a un nuevo polo $G' \in \mathbb{Z}_N$:

$$G' = G_0 + \sum_{x \in T_N} x \pmod N$$

*   **En $N = 9$:** La suma vectorial de $T_9$ produce $0 + 2 + 3 + 6 = 11 \equiv 2 \pmod 9$. La modulación produce una transposición de dos pasos modulares ($266.66\text{ cents}$, una tercera menor neutra justa), estableciendo un nuevo centro tonal sin saltos melódicos abruptos.
*   **En $N = 11$:** La suma de $T_{11}$ da $0 + 1 + 3 + 6 = 10 \equiv -1 \pmod{11}$. El Acorde Transformante produce una modulación de compensación de coma descendente exacta de un paso microtonal ($-109.09\text{ cents}$), permitiendo derivas escalares continuas e inflexiones cromático-microtonales homogéneas a lo largo de la textura compositiva.