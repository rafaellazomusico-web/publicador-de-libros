# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

### 2.1 Fundamentación del Mapeo Acústico e Intervalos Microtonales de la Cajita Central

En la teoría de sistemas temperados iguales de $N$ divisiones por octava ($N$-ET / $N$-EDO), el espacio acústico continuo se proyecta sobre el grupo cíclico discreto $\mathbb{Z}_N$. La formulación canónica del mapeo acústico viene dada por el homomorfismo logarítmico:

$$\phi_N: \mathbb{Q}^+ \to \mathbb{Z}_N \quad \text{o bien} \quad \mu_N(k) = k \cdot \frac{1200}{N} \quad [\text{cents}], \quad \forall k \in \mathbb{Z}_N$$

Bajo este marco, definimos la **Cajita Central** $\mathcal{C}_N$ como un 4-vector entero:

$$\mathcal{C}_N = [\alpha, \beta, \gamma, \delta] \in \mathbb{Z}^4$$

que encapsula los desfases coordenados y proyecciones primarias del retículo de generadores de afinación. La Cajita Central codifica la matriz de distorsión microtonal mínima alrededor del centro armónico del sistema, donde:
* $\alpha$ y $\gamma$ actúan como índices de avance de frontera interválica (componentes de proyección tensorial positiva).
* $\beta$ y $\delta$ operan como desfases moduladores y deflectores de paridad (componentes de retroceso o estabilidad espectral).

El espacio intervalar proyectivo gobernado por $\mathcal{C}_N$ se articula mediante el **Paso Maestro** $P_m \in \mathbb{Z}_N$ y el **Eje Armónico/Ancho Estructural** $A_N \in \mathbb{Z}_N$. La interacción entre $\mathcal{C}_N$, $P_m$ y $A_N$ deriva las clases intervalares fundamentales:

$$I_{\text{base}} = \{ \alpha \cdot P_m + \beta \cdot A_N \pmod N, \; \gamma \cdot P_m + \delta \cdot A_N \pmod N \}$$

Esta relación formaliza el anclaje de consonancias virtuales. Cuando el sistema proyecta los armónicos impares naturales (3, 5, 7, 11) sobre el anillo $\mathbb{Z}_N$, $\mathcal{C}_N$ absorbe el error de temperamento (comas sintónicas, pitagóricas o undecimales) reconfigurándolas como distancias discretas cerradas.

```
       [ α ] ─── ( × Pm ) ───┐
                             ├── ( + ) ───> Proyección Primaria ──> Mapeo en Cents
       [ β ] ─── ( × AN ) ───┘
   C_N
       [ γ ] ─── ( × Pm ) ───┐
                             ├── ( + ) ───> Proyección Secundaria ─> Mapeo en Cents
       [ δ ] ─── ( × AN ) ───┘
```

---

### 2.2 Ordenamiento Escalar de Grados de Paso y Simetría de la Cadena Tonal

La generación de un conjunto escalar a partir del generador primario $P_m$ procede mediante la acción del automorfismo aditivo sobre $\mathbb{Z}_N$:

$$\mathcal{O}_N = \langle P_m \rangle = \{ k \cdot P_m \pmod N \mid k \in [0, M-1] \}, \quad M \le N$$

El conjunto desordenado de clases de alturas generadas $\mathcal{O}_N$ debe someterse a una operación de ordenamiento canónico estricto $\operatorname{Sort}(\mathcal{O}_N)$ para construir la escala cíclica:

$$S_N = (s_0, s_1, s_2, \dots, s_{M-1}), \quad \text{con } 0 = s_0 < s_1 < s_2 < \dots < s_{M-1} < N$$

El vector de pasos diferenciales o espectro de pasos $\Delta S_N$ define la firma interválica del sistema:

$$\Delta S_N = (\delta_0, \delta_1, \dots, \delta_{M-1}), \quad \text{donde } \delta_j = s_{j+1} - s_j \pmod N$$

#### Simetría Bilateral e Invarianza Quiral
Para sistemas expandidos donde $\gcd(P_m, N) = 1$, la cadena tonal generada posee simetría reflexiva si y sólo si existe un automorfismo de inversión $I_x: z \mapsto -z + x \pmod N$ que preserva el conjunto $S_N$:

$$I_x(S_N) = S_N$$

En términos del espectro diferencial, la simetría implica que $\Delta S_N$ es una palabra palindrómica módulo rotaciones cíclicas:

$$\Delta S_N \cong \operatorname{rev}(\Delta S_N)$$

Cuando $\mathcal{C}_N$ fija $A_N$ como pivote simétrico, la cadena genera subespacios armónicos complementarios cuya suma dual restituye la neutralidad espectral del macro-sistema $N$-ET.

---

### 2.3 Análisis Estructural Exhaustivo: $N=9$ y $N=11$

```
          COMPARATIVA DE MAPEO INTERVALAR (9-ET vs 11-ET)
     0 c           400 c         600 c         800 c        1200 c
9-ET : |─────|─────|─────|─────|─────|─────|─────|─────|─────|
       0     1     2     3     4     5     6     7     8    (9)
                   ↑[AN] ↑[Pm]

     0 c       327.3 c 436.4 c        763.6 c              1200 c
11-ET: |───|───|───|───|───|───|───|───|───|───|───|
       0   1   2   3   4   5   6   7   8   9   10 (11)
                   ↑[AN] ↑[Pm]
```

#### 2.3.1 Caso $N = 9$
* **Parámetros:** $\mathcal{C}_9 = [3, -1, 4, 0]$, $P_m = 4$, $A_N = 3$.
* **Mapeo Acústico:** El quantum del sistema es $\mu_9(1) = \frac{1200}{9} = 133.33$ cents.

```
Paso k:       0       1       2       3       4       5       6       7       8
Cents:       0.00   133.33  266.67  400.00  533.33  666.67  800.00  933.33 1066.67
```

**Evaluación algebraica de la Cajita Central:**
1. Componente Primaria:
   $$\kappa_1 = \alpha \cdot P_m + \beta \cdot A_N = 3(4) + (-1)(3) = 12 - 3 = 9 \equiv 0 \pmod 9$$
2. Componente Secundaria:
   $$\kappa_2 = \gamma \cdot P_m + \delta \cdot A_N = 4(4) + 0(3) = 16 \equiv 7 \pmod 9$$

*Interpretación de $\kappa$*: $\kappa_1 \equiv 0$ indica el cierre idéntico de la octava (bucle nulo), mientras que $\kappa_2 \equiv 7$ genera un intervalo de $7 \times 133.33 = 933.33$ cents (séptima disminuida neutra / sexta mayor pitagórica deprimida).

**Construcción de la Cadena Tonal vía $P_m = 4$:**
Dado que $\gcd(4, 9) = 1$, el generador $P_m = 4$ (intervalo de 533.33 cents, una "cuarta inflada") recorre la totalidad de $\mathbb{Z}_9$:

$$\mathcal{O}_9 = \{0 \cdot 4, 1 \cdot 4, 2 \cdot 4, 3 \cdot 4, 4 \cdot 4, 5 \cdot 4, 6 \cdot 4, 7 \cdot 4, 8 \cdot 4\} \pmod 9$$
$$\mathcal{O}_9 = \{0, 4, 8, 3, 7, 2, 6, 1, 5\}$$

Ordenando el conjunto escalado:
$$S_9 = (0, 1, 2, 3, 4, 5, 6, 7, 8)$$
$$\Delta S_9 = (1, 1, 1, 1, 1, 1, 1, 1, 1)$$

El sistema proyecta una escala no heptatónica isomorfa a la división de unísonos múltiplos de 3: el eje $A_N = 3$ descompone el espacio en un sistema simétrico de tres partes idénticas (tríada de terceras mayores puras en 9-ET: $3 \times 133.33 = 400.00$ cents exacta, correspondiente a $5/4$ temperado con error cero respecto al temperamento igual ternario).

---

#### 2.3.2 Caso $N = 11$
* **Parámetros:** $\mathcal{C}_{11} = [3, -2, 4, -1]$, $P_m = 4$, $A_N = 3$.
* **Mapeo Acústico:** El quantum del sistema es $\mu_{11}(1) = \frac{1200}{11} \approx 109.09$ cents.

```
Paso k:     0      1      2      3      4      5      6      7      8      9      10
Cents:     0.0   109.1  218.2  327.3  436.4  545.5  654.5  763.6  872.7  981.8  1090.9
```

**Evaluación algebraica de la Cajita Central:**
1. Componente Primaria:
   $$\lambda_1 = \alpha \cdot P_m + \beta \cdot A_N = 3(4) + (-2)(3) = 12 - 6 = 6 \pmod{11}$$
   $$\text{Intervalo: } 6 \times 109.09 = 654.55 \text{ cents (tritono undecimal / semidiapente)}$$
2. Componente Secundaria:
   $$\lambda_2 = \gamma \cdot P_m + \delta \cdot A_N = 4(4) + (-1)(3) = 16 - 3 = 13 \equiv 2 \pmod{11}$$
   $$\text{Intervalo: } 2 \times 109.09 = 218.18 \text{ cents (tono entero supramayor / undecimal)}$$

**Construcción de la Cadena Tonal vía $P_m = 4$:**
Como $\gcd(4, 11) = 1$, la órbita de $P_m = 4$ (436.36 cents, tercera mayor neutral-elevada undecimal, representativa del armónico 11 y del intervalo $14/11$) recorre $\mathbb{Z}_{11}$:

$$\mathcal{O}_{11} = \{0, 4, 8, 1, 5, 9, 2, 6, 10, 3, 7\}$$

Reordenando para subconjuntos de paso de cardinalidad 7 (heptatónicos microtonales en 11-ET generados por 6 aplicaciones de $P_m$):
$$S_{11}^{(7)} = \operatorname{Sort}(\{0, 4, 8, 1, 5, 9, 2\}) = (0, 1, 2, 4, 5, 8, 9)$$

El vector de pasos $\Delta S_{11}^{(7)}$ es:
$$\Delta S_{11}^{(7)} = (1, 1, 2, 1, 3, 1, 2)$$

Este vector rompe la simetría tradicional diatónica, introduciendo grados de paso variables de $109.09$, $218.18$ y $327.27$ cents, estabilizados armónicamente por el deflector $\delta = -1$ de la Cajita Central.

---

### 2.4 El Acorde Transformante $T_N$: Conducción de Voces y Dinámica Modulatoria

Definimos formalmente el **Acorde Transformante** $T_N$ como un endomorfismo o clase de conjunto sonoro que opera como el pivote tensorial mínimo entre regiones del grafo de permutaciones armónicas:

$$T_N = \{ x_0, x_1, \dots, x_{p-1} \} \subset \mathbb{Z}_N$$

determinado por la condición de frontera impuesta por $\mathcal{C}_N$:

$$T_N \equiv \{0, A_N, P_m, P_m + A_N \pmod N\}$$

Sustituyendo los parámetros para cada sistema:
* **En $N = 9$:**
  $$T_9 = \{0, 3, 4, 7\}$$
  *Estructura interválica*: $[3, 1, 3, 2]$ (intervalos en pasos de $\mathbb{Z}_9$: 400 c, 133.33 c, 400 c, 266.67 c).
* **En $N = 11$:**
  $$T_{11} = \{0, 3, 4, 7\}$$
  *Estructura interválica*: $[3, 1, 3, 4]$ (intervalos en pasos de $\mathbb{Z}_{11}$: 327.27 c, 109.09 c, 327.27 c, 436.36 c).

```
         T_9 (400 c / 133 c / 400 c)             T_11 (327 c / 109 c / 327 c)
     0 ─────── 3 ── 4 ─────── 7              0 ───── 3 ── 4 ───── 7 ────────── (0)
        +3       +1      +3                     +3     +1     +3         +4
```

#### Métrica de Conducción de Voces (Voice Leading)
Sea un acorde origen $X \subset \mathbb{Z}_N$ y un acorde de llegada $Y \subset \mathbb{Z}_N$ de igual cardinalidad $k$. La distancia de conducción de voces dentro del fibrado métrico $\ell_1$ viene cuantificada por:

$$D_{\text{VL}}(X, Y) = \min_{\sigma \in \mathfrak{S}_k} \sum_{i=0}^{k-1} |x_i - y_{\sigma(i)}|_{\circ}$$

donde $|a - b|_{\circ} = \min(|a - b|, N - |a - b|)$ define la distancia métrica geodésica sobre el toro discreto $\mathbb{T}_N = \mathbb{Z}_N$.

El Acorde Transformante $T_N$ minimiza $D_{\text{VL}}$ cuando se ejecutan modulaciones entre subespacios tonales generados por rotación del eje $A_N$. 

#### Aplicación Modulatoria en $N=11$
Considérese la modulación entre el sistema base centrado en $0$ hacia el sistema desplazado microtonalmente por el intervalo neutro $P_m = 4$.

```
Estado I:   A_0 = {0, 3, 6, 9} (Disminuido simétrico en 11-ET)
              ↓   [Voz 1: 0 -> 0]  [Voz 2: 3 -> 3]  [Voz 3: 6 -> 4]  [Voz 4: 9 -> 7]
Transform:  T_11 = {0, 3, 4, 7}     ──> D_VL(A_0, T_11) = 0 + 0 + 2 + 2 = 4 pasos
              ↓   [Voz 1: 0 -> 1]  [Voz 2: 3 -> 4]  [Voz 3: 4 -> 5]  [Voz 4: 7 -> 8]
Estado II:  B_0 = {1, 4, 5, 8}      ──> D_VL(T_11, B_0) = 1 + 1 + 1 + 1 = 4 pasos
```

El acorde transformante absorbe la asimetría intrínseca del sistema $N=11$:
1. Las voces que permanecen invariantes ($\{0, 3\}$ en la primera transición) actúan como **anclas homotópicas**.
2. Las voces móviles experimentan desplazamientos mínimos de micro-segundas ($\pm 1$ o $\pm 2$ grados de $N$-ET, equivalentes a $109.09$ y $218.18$ cents), lo cual garantiza una parsimonia interválica suave (parsimonious voice-leading).
3. Gracias a la relación $\mathcal{C}_{11} \implies \gamma P_m + \delta A_N \equiv 2$, la resolución de $T_{11}$ sobre $B_0$ completa la reorientación del centro espectral hacia un nuevo macro-polo armónico sin transiciones de paso abruptas en el espacio interválico continuo.