# CAPÍTULO 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

El temperamento igual de $N$ divisiones de la octava ($N$-ET) no constituye únicamente una discretización aritmética del espectro logarítmico de frecuencias; representa un espacio afín finito $\mathbb{Z}_N$ provisto de propiedades algebraicas y métricas singulares. En este capítulo se formaliza la transición desde la estructura analítica abstracta —sintetizada en la **Cajita Central**— hacia el espacio continuo acústico en cents, estableciendo los algoritmos de ordenamiento escalar, el despliegue de grados de paso y la aplicación dinámica del **Acorde Transformante** $T_N$ en la conducción de voces multidimensional.

---

## 2.1. Fundamentación del Mapeo Acústico e Intervalos Generados

### 2.1.1. Isomorfismo Logarítmico y Retículo Acústico
Definimos el espacio continuo de alturas relativas $\mathcal{H} \cong \mathbb{R}$ parametrizado en cents respecto a una frecuencia fundamental $f_0$. El mapeo canónico de cuantización para un sistema $N$-ET se formaliza mediante la función inyectiva:

$$\Phi_N : \mathbb{Z}_N \to [0, 1200)$$

$$\Phi_N(k) = k \cdot \left(\frac{1200}{N}\right) \pmod{1200}, \quad \text{con } k \in \{0, 1, \dots, N-1\}$$

El valor $\mu_N = \frac{1200}{N}$ define el quanto de traslación mínima (semitono microtonal base). La proyección de intervalos acústicos primarios (3-limit, 5-limit) se evalúa a través del vector de error de sintonía $\vec{\varepsilon}$, el cual mide la desviación entre la razón de enteros armónicos $p/q$ y su mejor aproximación modular $k \in \mathbb{Z}_N$:

$$\varepsilon(p/q) = \Phi_N(k) - 1200 \log_2\left(\frac{p}{q}\right)$$

### 2.1.2. Deconstrucción de la Cajita Central
La **Cajita Central** $\mathcal{C}_N = [\alpha, \beta, \gamma, \delta]$ sintetiza la signatura interválica de un sistema $N$-ET en función de cuatro coordenadas generatrices:
1. $\alpha = A_N$: Coordenada de anclaje armónico primario (consonancia angular).
2. $\beta$: Componente de inflexión negativa / dispersión contrapuntística.
3. $\gamma = P_m$: Periodo métrico o generador proyectivo.
4. $\delta$: Residuo cíclico de clausura (error de cierre modular).

El álgebra generadora de la Cajita Central mapea sobre el retículo acústico mediante:

$$\mathcal{M}(\mathcal{C}_N) = \left\{ \Phi_N(\alpha),\, \Phi_N(\beta \bmod N),\, \Phi_N(\gamma),\, \Phi_N(\delta \bmod N) \right\}$$

Esta matriz de cuatro polos gobierna las tensiones mínimas del sistema, determinando simultáneamente la estabilidad axial y los umbrales de bifurcación microtonal.

---

## 2.2. Ordenamiento Escalar, Grados de Paso y Simetría Modular

### 2.2.1. Algoritmo de Despliegue de la Cadena Tonal
La construcción de un macro-sistema escalar continuo en $N$-ET se obtiene mediante el ciclo generado por el periodo métrico $P_m$. Para garantizar que el ciclo recorra la totalidad de la clase de alturas $\mathbb{Z}_N$, es condición necesaria y suficiente que:

$$\gcd(P_m, N) = 1$$

Si $\gcd(P_m, N) = d > 1$, el espacio modular degenera en $d$ órbitas disjuntas coprimas, exigiendo al anclaje armónico $A_N$ actuar como conector de fase transversal entre subespacios paralelos.

A partir del generador $g = P_m$, se deriva la cadena tonal:

$$\mathcal{S}_k = (k \cdot P_m) \pmod N, \quad k \in \{0, 1, \dots, N-1\}$$

El reordenamiento monotónico creciente sobre el intervalo $[0, N)$ define la escala proyectiva del sistema:

$$\mathcal{E}_N = \text{sort}\left( \{\mathcal{S}_k\}_{k=0}^{N-1} \right) = \langle 0, e_1, e_2, \dots, e_{N-1} \rangle$$

### 2.2.2. Grados de Paso e Involución Especular
Los intervalos adyacentes de paso se calculan como diferencias primeras:

$$\Delta_i = e_{i+1} - e_i \pmod N$$

La distribución del vector de pasos $\vec{\Delta} = (\Delta_0, \Delta_1, \dots, \Delta_{N-1})$ refleja el principio de simetría de orden superior:
- **Eje de simetría inversional:** El sistema admite un automorfismo de reflexión $I_x(y) = (x - y) \pmod N$ que preserva la estructura de intervalos si y solo si la Cajita Central $\mathcal{C}_N$ mantiene paridad simétrica entre sus componentes extremas e intermedias.
- **Grados de paso:** Aquellos grados generados en la periferia de la cadena $k \cdot P_m$ que actúan como tensiones de resolución hacia las notas ancla $A_N$.

---

## 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

```
          ESPACIO MODULAR 9-ET vs 11-ET
   
   N = 9 (P_m=4, A_N=3)            N = 11 (P_m=4, A_N=3)
   Paso: 133.33 cents              Paso: 109.09 cents
   
        [3, -1, 4, 0]                   [3, -2, 4, -1]
          |    |   |                       |    |   |
          v    v   v                       v    v   v
        400c 1066c 533c                  327c 982c 436c
      (Tercera M (Cuarta              (Tercera  (Cuarta
         Pura)   Aumentada)           Submenor) Neutra)
```

### 2.3.1. Análisis Estructural del Sistema $N = 9$

#### Parámetros Fundamentales
- Cuanto microtonal: $\mu_9 = \frac{1200}{9} \approx 133.33 \text{ cents}$.
- Cajita Central: $\mathcal{C}_9 = [3, -1, 4, 0]$.
- Periodo métrico: $P_m = 4$.
- Anclaje armónico: $A_N = 3$.

#### Mapeo Acústico de la Cajita Central
1. $\alpha = 3 \implies \Phi_9(3) = 3 \times 133.33 = 400.00 \text{ cents}$.
   *Equivalencia acústica:* Tercera mayor pura exacta ($5/4 \approx 386.31 \text{ cents}$, error: $+13.69 \text{ cents}$).
2. $\beta = -1 \equiv 8 \pmod 9 \implies \Phi_9(8) = 8 \times 133.33 = 1066.67 \text{ cents}$.
   *Equivalencia acústica:* Séptima menor pitagórica neutra / Grado subóctava.
3. $\gamma = 4 \implies \Phi_9(4) = 4 \times 133.33 = 533.33 \text{ cents}$.
   *Equivalencia acústica:* Cuarta ensanchada / Tercera mayor de octava extendida.
4. $\delta = 0 \implies \Phi_9(0) = 0.00 \text{ cents}$ (Unísono / Polo de identidad).

#### Despliegue de la Cadena y Grados Escalares
Dado que $\gcd(4, 9) = 1$, el generador $P_m = 4$ recorre la totalidad de $\mathbb{Z}_9$:

| $k$ | Expresión $k \cdot P_m$ | Grado Mod 9 | Frecuencia en Cents | Función Estructural |
|:---:|:---:|:---:|:---:|:---|
| 0 | $0 \times 4$ | **0** | $0.00$ | Tónica / Polo Cero |
| 1 | $1 \times 4$ | **4** | $533.33$ | Dominante Cuartal |
| 2 | $2 \times 4 = 8$ | **8** | $1066.67$ | Subtónica (Grado de paso) |
| 3 | $3 \times 4 = 12 \equiv 3$ | **3** | $400.00$ | **Anclaje $A_N$ (Tercera Mayor)** |
| 4 | $4 \times 4 = 16 \equiv 7$ | **7** | $933.33$ | Sexta neutra alta |
| 5 | $5 \times 4 = 20 \equiv 2$ | **2** | $266.67$ | Segunda neutra |
| 6 | $6 \times 4 = 24 \equiv 6$ | **6** | $800.00$ | Quinta aumentada / Sexta menor |
| 7 | $7 \times 4 = 28 \equiv 1$ | **1** | $133.33$ | Grado de paso cromático |
| 8 | $8 \times 4 = 32 \equiv 5$ | **5** | $666.67$ | Tritono armónico / Eje de cierre |

El ordenamiento escalar directo $\mathcal{E}_9 = \langle 0, 1, 2, 3, 4, 5, 6, 7, 8 \rangle$ produce un espaciado uniforme iso-métrico con intervalos $\Delta_i = 133.33 \text{ cents}$. La simetría interna revela que la tríada $\{0, 3, 6\}$ particiona la octava en tres partes de $400 \text{ cents}$, generando un retículo hiper-simétrico de terceras mayores puras sobre el cual operan los grados de paso alternados $\{1, 2, 4, 5, 7, 8\}$.

---

### 2.3.2. Análisis Estructural del Sistema $N = 11$

#### Parámetros Fundamentales
- Cuanto microtonal: $\mu_{11} = \frac{1200}{11} \approx 109.09 \text{ cents}$.
- Cajita Central: $\mathcal{C}_{11} = [3, -2, 4, -1]$.
- Periodo métrico: $P_m = 4$.
- Anclaje armónico: $A_N = 3$.

#### Mapeo Acústico de la Cajita Central
1. $\alpha = 3 \implies \Phi_{11}(3) = 3 \times 109.09 = 327.27 \text{ cents}$.
   *Equivalencia acústica:* Tercera submenor (aproximación al intervalo undécimo armónico $11/9 \approx 347.4 \text{ cents}$).
2. $\beta = -2 \equiv 9 \pmod{11} \implies \Phi_{11}(9) = 9 \times 109.09 = 981.82 \text{ cents}$.
   *Equivalencia acústica:* Séptima disminuida / Sexta neutra ampliada.
3. $\gamma = 4 \implies \Phi_{11}(4) = 4 \times 109.09 = 436.36 \text{ cents}$.
   *Equivalencia acústica:* Tercera supermayor / Cuarta subfuerte.
4. $\delta = -1 \equiv 10 \pmod{11} \implies \Phi_{11}(10) = 10 \times 109.09 = 1090.91 \text{ cents}$.
   *Equivalencia acústica:* Séptima mayor sensible / Inflexión residual de clausura.

#### Despliegue de la Cadena y Grados Escalares
Dado que $\gcd(4, 11) = 1$, el generador genera el ciclo de orden 11 completo sobre $\mathbb{Z}_{11}$:

| $k$ | Expresión $k \cdot P_m$ | Grado Mod 11 | Frecuencia en Cents | Función Estructural |
|:---:|:---:|:---:|:---:|:---|
| 0 | $0 \times 4$ | **0** | $0.00$ | Tónica / Polo Central |
| 1 | $1 \times 4$ | **4** | $436.36$ | Intervalo Generador $\gamma$ |
| 2 | $2 \times 4 = 8$ | **8** | $872.73$ | Grado de paso (Sexta) |
| 3 | $3 \times 4 = 12 \equiv 1$ | **1** | $109.09$ | Tono limático inferior |
| 4 | $4 \times 4 = 16 \equiv 5$ | **5** | $545.45$ | Cuarta lobulada (Punto medio) |
| 5 | $5 \times 4 = 20 \equiv 9$ | **9** | $981.82$ | Inflexión negativa $\beta$ |
| 6 | $6 \times 4 = 24 \equiv 2$ | **2** | $218.18$ | Grado de paso secuencial |
| 7 | $7 \times 4 = 28 \equiv 6$ | **6** | $654.55$ | Tritono neutro expansivo |
| 8 | $8 \times 4 = 32 \equiv 10$ | **10** | $1090.91$ | Residuo de cierre $\delta$ |
| 9 | $9 \times 4 = 36 \equiv 3$ | **3** | $327.27$ | **Anclaje $A_N$ (Tercera submenor)** |
| 10 | $10 \times 4 = 40 \equiv 7$ | **7** | $763.64$ | Quinta neutra / Grado cadencial |

---

## 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Modulaciones Microtonales

### 2.4.1. Definición Formal y Morfología de $T_N$
El Acorde Transformante $T_N$ se formaliza como el conjunto de clases de alturas (pitch-class set) derivado explícitamente de los componentes vectoriales de la Cajita Central actuando como desplazamientos relativos a una fundamental $x \in \mathbb{Z}_N$:

$$T_N(x) = \left\{ x,\, (x + \alpha) \bmod N,\, (x + \beta) \bmod N,\, (x + \gamma) \bmod N \right\}$$

Sustituyendo los parámetros directos:
- Para $N = 9$: 
  $$T_9(x) = \{ x,\, x+3,\, x-1,\, x+4 \} \equiv \{ x,\, (x+8),\, (x+3),\, (x+4) \} \pmod 9$$
- Para $N = 11$: 
  $$T_{11}(x) = \{ x,\, x+3,\, x-2,\, x+4 \} \equiv \{ x,\, (x+9),\, (x+3),\, (x+4) \} \pmod{11}$$

```
                CONDUCCIÓN DE VOCES PARSIMONIOSA EN T_N
    
           T_9(0) = {8, 0, 3, 4}          T_9(1) = {0, 1, 4, 5}
           
           Voz 1:    8  --------------->  0    (+1 paso: +133.3c)
           Voz 2:    0  ===============>  0    (Retención común)
           Voz 3:    3  --------------->  4    (+1 paso: +133.3c)
           Voz 4:    4  --------------->  5    (+1 paso: +133.3c)
           
           Distancia de Manhattan en el retículo modular: L_1 = 3
```

### 2.4.2. Dinámica de Conducción de Voces y Parsimonia Métrica
En el contexto microtonal, la suavidad de la conducción de voces se evalúa en el espacio métrico $\ell_1$ sobre el toro discreto $\mathbb{T}^n = (\mathbb{Z}_N)^n$. Para dos acordes $A, B \subset \mathbb{Z}_N$ de cardinalidad $m$, la distancia de conducción de voces se define mediante el emparejamiento biyectivo óptimo $\sigma \in S_m$:

$$\mathcal{D}_{VL}(A, B) = \min_{\sigma \in S_m} \sum_{i=1}^m |a_i - \sigma(a)_i|_{\circ}$$

donde $|x - y|_{\circ} = \min(|x - y|,\, N - |x - y|)$ representa la distancia modular geodésica.

#### Ejemplo de Conducción en $N = 9$
Consideremos la transición desde la tónica transformada $T_9(0) = \{0, 3, 8, 4\}$ (ordenada canónicamente como $\{8, 0, 3, 4\}$) hacia su traslación unitaria por el grado de paso $\Phi_9(1)$:

$$T_9(1) = \{1, 4, 0, 5\} \equiv \{0, 1, 4, 5\}$$

Asignación de voces:
- Voz 1: $8 \to 0$ ($\Delta = +1$)
- Voz 2: $0 \to 1$ ($\Delta = +1$) o bien retención de nota común ($0 \to 0$)
- Voz 3: $3 \to 4$ ($\Delta = +1$)
- Voz 4: $4 \to 5$ ($\Delta = +1$)

Al retener el polo común $\{0\}$, el vector de desplazamiento relativo es $\vec{v} = (1, 0, 1, 1)$, con una distorsión métrica mínima:

$$\mathcal{D}_{VL}(T_9(0), T_9(1)) = 1 + 0 + 1 + 1 = 3 \text{ pasos de cuanto } (400.00 \text{ cents totales de energía contrapuntística})$$

### 2.4.3. Modulaciones Microtonales y Permutación de Ejes
El Acorde Transformante $T_N$ funge como pivote multidireccional debido a su asimetría interna y a su multifuncionalidad interválica:

```
               RETÍCULO DE ENLACE MODULANTE (N=11)
               
                         [ T_{11}(0) ]
                       {0, 3, 9, 4}
                        /         \
   (Pivote: submenor 3) /           \ (Pivote: supermayor 4)
                      v             v
               [ T_{11}(3) ]     [ T_{11}(4) ]
               {3, 6, 1, 7}       {4, 7, 2, 8}
                     \               /
                      \             /
                       v           v
                        [ T_{11}(7) ]
                        {7, 10, 5, 0}
```

1. **Modulación por Inflexión $\beta$:** En $N = 11$, la presencia de $\beta = -2 \equiv 9$ permite a $T_{11}(0) = \{0, 3, 9, 4\}$ actuar simultáneamente como dominante neutra de una tonalidad proyectada sobre el grado modal inferior. El acoplamiento entre el grado 9 y el grado 0 se resuelve mediante un movimiento oblicuo de $2 \times 109.09 = 218.18 \text{ cents}$, transportando la base gravitacional sin necesidad de saltos interválicos disyuntos.
2. **Reconfiguración Armónica en $N = 9$:** La partición regular $\mathbb{Z}_9 / \{0, 3, 6\}$ permite que el acorde $T_9(0)$ contenga dos elementos de la tríada de división áurea ($0$ y $3$) junto con el generador de enlace $4$. El desplazamiento escalar de cualquiera de sus voces desestabiliza la tríada simétrica, forzando una modulación cataclísmica inmediata hacia uno de los tres macro-centros tonales simétricos ($k \in \{0, 3, 6\}$), con una modulación suave de distancia:

$$\Delta \mathcal{S} = \mu_9 \times |4 - 3| = 133.33 \text{ cents}$$

De este modo, el sistema $N$-ET se manifiesta no como una escala estática, sino como una estructura dinámica orientada donde la Cajita Central define la geometría celular y el Acorde Transformante proporciona los vectores continuos de propulsión y transición armónica.