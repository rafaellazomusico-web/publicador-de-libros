# Capítulo 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

El análisis formal de los temperamentos iguales no estándar ($N$-ET) requiere trascender la mera transposición de categorías analíticas del sistema dodecafónico. Cuando el espacio interválico continuo $\mathbb{R}^+$ se cuantiza mediante un generador cociente $\mathbb{Z}_N \cong \mathbb{R}/\sim$, las relaciones armónicas quedan determinadas por la interacción entre la aproximación diofántica de los armónicos naturales y la combinatoria interválica interna del retículo generado. 

En este capítulo se formaliza el comportamiento de la **Cajita Central** ($C_N$), su proyección sobre la escala cromática de paso, y la mecánica topológica del **Acorde Transformante** ($T_N$) como eje de la conducción de voces y la modulación microtonal.

---

## 2.1. Mapeo Acústico y Generación Interválica desde la Cajita Central ($C_N$)

La **Cajita Central** $C_N$ se define como un vector tetradimensional de clases de altura (pitch classes, PCs) en el anillo $\mathbb{Z}_N$:

$$C_N = [c_1, c_2, c_3, c_4] \in \mathbb{Z}_N^4$$

Este vector condensa las proyecciones primarias de los intervalos generadores del sistema: el polo dinámico-armónico fundamental, la mediante microtonal, el pivote transformante y el punto de reposo acústico relativo.

### Mapeo Logarítmico y Desviación Acústica
La correspondencia entre un índice de paso $k \in \mathbb{Z}_N$ y la frecuencia acústica $f(k)$ está regida por:

$$f(k) = f_0 \cdot 2^{\frac{k}{N}}$$

Para cualquier cociente de just intonation (JI) $p/q \in \mathbb{Q}^+$, la distancia en cents viene dada por:

$$\not I_{\text{cents}}(p/q) = 1200 \log_2\left(\frac{p}{q}\right)$$

La aproximación óptima en $\mathbb{Z}_N$ para dicho intervalo corresponde al entero $k$ que minimiza el error de cierre interválico (error diofántico) $\Delta_N(p/q)$:

$$k_{\text{opt}} = \left\lfloor N \log_2\left(\frac{p}{q}\right) \right\rceil$$

$$\Delta_N(p/q) = 1200 \log_2\left(\frac{p}{q}\right) - k_{\text{opt}} \cdot \left(\frac{1200}{N}\right)$$

La Cajita Central $C_N$ selecciona un subespacio de $\mathbb{Z}_N$ optimizado no para duplicar las consonancias puras del sistema diatónico pitagórico ($3/2$ y $4/3$), sino para aislar los puntos de menor entropía armónica dentro del sistema particular $N$-ET.

---

## 2.2. Ordenamiento Escalar, Grados de Paso y Simetría Tonal

El conjunto soporte generado por $C_N$, denotado por $\mathcal{S}_N = \{c_1, c_2, c_3, c_4\} \cup \{0\}$, no induce necesariamente una topología simétrica en su presentación directa. Para convertir este conjunto de alturas en una escala aplicable compositivamente, se realiza un ordenamiento canónico en el toro unitario de $\mathbb{Z}_N$:

$$\mathcal{E}_N = \text{sort}\left( \mathcal{S}_N \pmod N \right) = \langle x_0, x_1, x_2, \dots, x_{m-1} \rangle$$

donde $0 \le x_0 < x_1 < \dots < x_{m-1} < N$, con $m \le 5$.

### Vector de Pasos Interválicos (Step-Interval Vector)
A partir del conjunto ordenado $\mathcal{E}_N$, se computa el vector de diferencias sucesivas cíclicas $\Delta \mathcal{E}_N$:

$$\Delta \mathcal{E}_N = \langle \delta_0, \delta_1, \dots, \delta_{m-1} \rangle, \quad \delta_i = (x_{i+1} - x_i) \pmod N$$

con la convención $x_m = x_0 + N$.

La simetría de la cadena tonal se evalúa a través de las operaciones de reflexión sobre $\mathbb{Z}_N$:

$$I(\delta_i) = \delta_{m-1-i}$$

Si $\Delta \mathcal{E}_N$ es invariante bajo permutación cíclica de su inversión reflejada, el subespacio escalar exhibe **simetría especular finita**, lo que permite una conducción de voces de entropía mínima en ciclos moduladores cerrados.

---

## 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

A continuación, se examinan formalmente los parámetros calculados por el motor matemático para los dos sistemas en estudio:

$$\begin{array}{rcc}
\hline
\textbf{Parámetro} & \mathbf{N = 9} & \mathbf{N = 11} \\
\hline
\text{Tamaño del paso } (1200/N) & 133.\overline{33}\text{ cents} & 109.09\text{ cents} \\
\text{Cajita Central } C_N & [3, -1, 4, 0] & [3, -2, 4, -1] \\
P_m\text{ (Paso Mayor)} & 4 & 4 \\
A_N\text{ (Armónico/Apertura)} & 3 & 3 \\
\hline
\end{array}$$

---

### Caso I: Análisis de $N = 9$ ($9$-ET)

#### 1. Proyección y Reducción Módulo 9
Dada $C_9 = [3, -1, 4, 0]$:

$$c_1 = 3 \pmod 9 = 3$$
$$c_2 = -1 \pmod 9 = 8$$
$$c_3 = 4 \pmod 9 = 4$$
$$c_4 = 0 \pmod 9 = 0$$

El conjunto de clases de altura asociadas a la Cajita Central es:

$$\mathcal{S}_9 = \{0, 3, 4, 8\} \subset \mathbb{Z}_9$$

#### 2. Ordenamiento Escalar y Vector de Pasos
Ordenando las alturas en orden ascendente:

$$\mathcal{E}_9 = \langle 0, 3, 4, 8 \rangle$$

Calculamos los intervalos adyacentes:
* $\delta_0 = 3 - 0 = 3$
* $\delta_1 = 4 - 3 = 1$
* $\delta_2 = 8 - 4 = 4$
* $\delta_3 = (0 + 9) - 8 = 1$

$$\Delta \mathcal{E}_9 = \langle 3, 1, 4, 1 \rangle$$

Nótese que la suma confirma la clausura cíclica: $\sum \delta_i = 3 + 1 + 4 + 1 = 9$.

#### 3. Propiedades Acústicas e Interválicas de $N = 9$
El paso del sistema es de $\approx 133.33\text{ cents}$. Evaluamos los elementos escalares resultantes frente a las referencias acústicas naturales:

* **Grado 3 ($400.00\text{ cents}$):** 
  
  $$\Delta_9(5/4) = 1200 \log_2(1.25) - 3 \times 133.33 = 386.31 - 400.00 = -13.69\text{ cents}$$
  
  $9$-ET posee una **tercera mayor exacta de 400 cents**, coincidente con la tercera temperada de $12$-ET, actuando como el pivote armónico $A_9 = 3$.

* **Grado 4 ($533.33\text{ cents}$):**
  
  Este intervalo representa el Paso Mayor ($P_m = 4$). Actúa como una **cuarta hiper-aumentada** o **cuarta neutral-ancha**, aproximando al armónico 11 ($11/8 \approx 551.32\text{ cents}$) con un desvío de $-17.99\text{ cents}$.

* **Grado 8 ($1066.67\text{ cents}$):**
  
  Aproximación de la **séptima armónica** ($7/4 \approx 968.83\text{ cents}$ queda distante, pero aproxima la séptima menor clásica con función de sensible descendente subarmónica respecto a la octava).

El vector $\Delta \mathcal{E}_9 = \langle 3, 1, 4, 1 \rangle$ revela una estructura simétrica articulada alrededor de los semitonos de paso microtonal ($\delta_1 = 1$, $\delta_3 = 1$), separados alternadamente por un intervalo neutro menor ($\delta_0 = 3$) y el intervalo mayor del sistema ($\delta_2 = 4 = P_m$).

```
[0] ----(3)----> [3] --(1)--> [4] --------(4)--------> [8] --(1)--> [0]
 0 c            400 c        533.3 c                  1066.7 c      1200 c
```

---

### Caso II: Análisis de $N = 11$ ($11$-ET)

#### 1. Proyección y Reducción Módulo 11
Dada $C_{11} = [3, -2, 4, -1]$:

$$c_1 = 3 \pmod{11} = 3$$
$$c_2 = -2 \pmod{11} = 9$$
$$c_3 = 4 \pmod{11} = 4$$
$$c_4 = -1 \pmod{11} = 10$$

Conjunto con inclusión del origen modal:

$$\mathcal{S}_{11} = \{0, 3, 4, 9, 10\} \subset \mathbb{Z}_{11}$$

#### 2. Ordenamiento Escalar y Vector de Pasos
Ordenando las alturas de forma ascendente:

$$\mathcal{E}_{11} = \langle 0, 3, 4, 9, 10 \rangle$$

Calculamos las distancias interválicas:
* $\delta_0 = 3 - 0 = 3$
* $\delta_1 = 4 - 3 = 1$
* $\delta_2 = 9 - 4 = 5$
* $\delta_3 = 10 - 9 = 1$
* $\delta_4 = (0 + 11) - 10 = 1$

$$\Delta \mathcal{E}_{11} = \langle 3, 1, 5, 1, 1 \rangle$$

Verificación de clausura: $\sum \delta_i = 3 + 1 + 5 + 1 + 1 = 11$.

#### 3. Propiedades Acústicas e Interválicas de $N = 11$
El paso del sistema es de $\approx 109.09\text{ cents}$. El sistema $11$-ET es célebre por su neutralidad interválica radical respecto a los ejes de consonancia de quintas justas:

* **Paso 1 ($109.09\text{ cents}$):** 
  
  Funciona como un **semitono diatónico expandido**, casi idéntico al semitono mayor de la entonación justa ($16/15 \approx 111.73\text{ cents}$, error de apenas $-2.64\text{ cents}$).

* **Paso Mayor $P_m = 4$ ($436.36\text{ cents}$):**
  
  Genera una **tercera neutral aumentada**. No equivale a una tercera mayor (400 cents) ni a una cuarta (500 cents), sino que se ubica exactamente en el centro espectral entre $5/4$ y $4/3$.

* **Intervalo $\delta_2 = 5$ ($545.45\text{ cents}$):**
  
  Alineación casi perfecta con el **undécimo armónico** ($11/8 \approx 551.32\text{ cents}$). El error diofántico es mínimo:
  
  $$\Delta_{11}(11/8) = 551.32 - 545.45 = +5.87\text{ cents}$$
  
  Esto confiere a la tríada generada por $C_{11}$ un color espectral undecimal nativo no accesible en $12$-ET.

* **Grados $9$ y $10$ ($981.82\text{ cents}$ y $1090.91\text{ cents}$):**
  
  El grado 9 aproxima con alta fidelidad a la **séptima armónica natural** ($7/4 \approx 968.83\text{ cents}$, desvío $+12.99\text{ cents}$). El grado 10 actúa como una **séptima mayor comprimida**.

---

## 2.4. El Acorde Transformante $T_N$, Conducción de Voces y Dinámica Modulatoria

El **Acorde Transformante** $T_N$ no es una entidad morfológica estática, sino un operador de transición dinámico definido sobre el espacio proyectivo de $\mathbb{Z}_N$. Formalmente, $T_N$ se construye como una transformación afín sobre la Cajita Central:

$$T_N(C_N) = \mathbf{M}_\alpha \cdot C_N + \vec{\beta} \pmod N$$

donde $\mathbf{M}_\alpha$ es una matriz de automorfismo escalar (típicamente asociada a la inversión armónica o a la multiplicación por el factor de apertura $A_N$) y $\vec{\beta}$ es el vector de translocación motriz guiado por el Paso Mayor $P_m$.

### Conducción de Voces Parsimoniosa (Minimal Voice Leading)
En espacios microtonales, la métrica de desplazamiento interválico entre dos acordes $\mathbf{u}, \mathbf{v} \in \mathbb{Z}_N^k$ se cuantifica mediante la norma $\ell_1$ en el grafo de Cayley del sistema:

$$d_1(\mathbf{u}, \mathbf{v}) = \sum_{i=1}^k \min\left( |u_i - v_i|,\, N - |u_i - v_i| \right)$$

El Acorde Transformante $T_N$ maximiza el rendimiento morfológico cuando $d_1(C_N, T_N(C_N))$ alcanza un mínimo relativo local, produciendo un movimiento de voces donde múltiples partes se desplazan por micro-grados unitarios ($\delta = 1$), mientras una voz solista ejecuta el salto polar definido por $A_N$ o $P_m$.

```
Conducción Parsimoniosa en N = 9:
Cajita Central C_9:     [ 0 ] -----(1)-----> [ 8 ]  (Paso microtonal descendente)
                        [ 3 ] -------------> [ 3 ]  (Voz estacionaria - Pivote A_9)
                        [ 4 ] -----(0)-----> [ 4 ]  (Voz estacionaria)
                        [ 8 ] -----(4)-----> [ 3 ]  (Salto polar de Paso Mayor P_m)
```

### Dinámica Modulatoria y Bombas de Coma
En estos sistemas, la acumulación sucesiva del operador $T_N$ genera trayectorias no triviales que permiten la modulación entre centros de estabilidad polar sin necesidad de quintas justas:

1. **En $N = 9$:** Al ser $A_9 = 3$, el automorfismo multiplicativo colapsa en el subgrupo de orden 3:
   
   $$\langle 3 \rangle = \{0, 3, 6\} \subset \mathbb{Z}_9$$
   
   Esto divide el espacio en tres órbitas triádicas hiper-estables separadas por distancias de 400 cents. $T_9$ opera cruzando transversalmente estas tres macro-regiones mediante los desplazamientos unitarios de las voces de soporte ($\delta = 1$).

2. **En $N = 11$:** Dado que 11 es un número primo, $\mathbb{Z}_{11}$ es un cuerpo finito ($\mathbb{F}_{11}$). No existen subgrupos propios no triviales. Por consiguiente:
   
   $$\forall x \in \mathbb{Z}_{11} \setminus \{0\}, \quad \langle x \rangle = \mathbb{Z}_{11}$$
   
   El operador $T_{11}$ posee la propiedad de **ergodicidad modulante**: cualquier aplicación continuada del ciclo transformante $T_{11}$ sobre $C_{11}$ recorre de forma determinista la totalidad de las alturas de la escala de 11-ET antes de cerrar el ciclo. Este fenómeno permite modular de manera continua, produciendo desplazamientos cromático-microtonales que renuevan el centro espectral sin generar cadencias diatónicas tradicionales.

---

## 2.5. Conclusiones Estructurales del Mapeo Comparativo

El análisis dimensional de $N=9$ y $N=11$ a partir de la Cajita Central demuestra que las propiedades funcionales de un sistema de temperamento no convencional emergen directamente de su comportamiento diofántico:

* Mientras que **$9$-ET** polariza el espacio sonoro mediante simetrías derivadas de su divisibilidad compuesta ($9 = 3 \times 3$), facilitando la coexistencia de terceras mayores puras con saltos de cuarta extendida,
* **$11$-ET** instituye un continuo homogéneo y primo donde el operador transformante $T_{11}$ disuelve la jerarquía tonal clásica, reemplazándola por una red de conducción parsimoniosa de alta coherencia espectral en torno al undécimo armónico natural.