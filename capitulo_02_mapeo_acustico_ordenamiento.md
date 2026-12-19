# Capítulo 2: Mapeo Acústico, Ordenamiento Escalar y Expansión de $N$-ET

---

### 2.1. Topología de la Cajita Central y Mapeo Acústico en $N$-ET

En el marco de la teoría de conjuntos de clases de alturas (*pitch-class sets*) generalizada a temperamentos iguales de $N$ divisiones de la octava ($N$-ET), la **Cajita Central** se define formalmente como un 4-vector coordenado en el espacio cociente $\mathbb{Z}_N$:

$$\mathbf{C}_N = [\delta_1, \delta_2, \delta_3, \delta_4] \in \mathbb{Z}_N^4$$

Este constructo algebraico condensa la matriz de deformación interválica que gobierna la microestructura armónica local. Cada componente $\delta_i$ representa un desplazamiento polar en pasos de escala respecto a un centro tímbrico-tonal prefijado. El mapeo continuo hacia la frecuencia física se realiza mediante el homomorfismo logarítmico canónico $\phi_N: \mathbb{Z}_N \to \mathbb{R}^+$, evaluado en el continuum de cents:

$$I_{\text{cents}}(k) = k \cdot \left(\frac{1200}{N}\right), \quad k \in \mathbb{Z}_N$$

La interpretación física de $\mathbf{C}_N$ trasciende la mera combinatoria discreta. En un sistema temperado no estándar, las consonancias de la serie armónica (terceras mayores $[5/4 \approx 386.31\text{ cents}]$, quintas justas $[3/2 \approx 701.96\text{ cents}]$ y armónicos naturales como el séptimo submenor $[7/4 \approx 968.83\text{ cents}]$) se proyectan como vectores de error residual:

$$\varepsilon(p, q) = \left| 1200 \log_2\left(\frac{p}{q}\right) - k \cdot \frac{1200}{N} \right|$$

El vector $\mathbf{C}_N$ opera como el núcleo proyectivo que minimiza colectivamente la varianza del error cuadrático medio de consonancia respecto a las razones puras fundamentales del retículo armónico. Constituye, por ende, el *tensor métrico intrínseco* sobre el cual se articulan las funciones armónicas del sistema.

---

### 2.2. Ordenamiento Escalar y Simetría de la Cadena Tonal

La conformación de un sistema modal o escalar congruente a partir de la Cajita Central exige definir dos operadores topológicos primarios: el **Paso Generador** ($P_m$) y el **Eje de Anclaje Estructural** ($A_N$).

1. **El Generador Proyectivo ($P_m$):** Opera como una extensión abstracta del ciclo de quintas tradicional. Define la iteración progresiva que genera una cadena de clases de altura mediante traslaciones lineales en el grupo cíclico $\mathbb{Z}_N$:
   
   $$\mathcal{S}_k = \{x \in \mathbb{Z}_N \mid x = x_0 + k \cdot P_m \pmod N\}$$

2. **El Eje Estructural ($A_N$):** Determina la cardinalidad del subespacio nodal primario y fija los puntos de reposo o simetría reflexiva dentro de la cadena tonal generada.

La cadena tonal se expande mediante la órbita de $P_m$ sobre $\mathbb{Z}_N$. Si $\gcd(P_m, N) = 1$, el grupo engendrado $\langle P_m \rangle = \mathbb{Z}_N$ garantiza la clausura monotonal; no obstante, cuando $\gcd(P_m, N) > 1$, el espacio tonal colapsa en órbitas disjuntas cuyo entrecruzamiento exige el auxilio funcional de los **grados de paso**.

El ordenamiento escalar ascendente $\mathcal{E}_N = \{e_0, e_1, \dots, e_{N-1}\}$ distribuye los intervalos adyacentes según las distancias interválicas consecutivas $\Delta_j = e_{j+1} - e_j$. En sistemas expandidos de $N$-ET, la noción tradicional de tono y semitono es reemplazada por un espectro de microintervalos graduados que configuran un politopo de simetría diédrica $D_N$. 

La presencia del eje $A_N$ descompone este espacio en pares quirales invertibles, garantizando que todo agrupamiento generado a la izquierda de la simetría central posea un correlato conjugado a su derecha bajo operaciones de inversión modal $I_x^N: y \mapsto (x - y) \pmod N$.

---

### 2.3. Aplicación Práctica y Análisis Estructural: $N = 9$ y $N = 11$

```
          ESPACIO MODULAR N=9                          ESPACIO MODULAR N=11
            (Pasos de 133.33¢)                           (Pasos de 109.09¢)
                   [0]                                          [0]
              8           1                                10         1
            7               2                            9               2
           6                 3                          8                 3
            5               4                            7               4
                   [4]                                      6         5
       P_m = 4 (Cadena: 0-4-8-3...)                 P_m = 4 (Cadena: 0-4-8-1-5...)
       Cajita: [3, 8, 4, 0]                         Cajita: [3, 9, 4, 10]
```

#### 2.3.1. Análisis Estructural de $N = 9$

* **Datos de partida:** 
  $$\mathbf{C}_9 = [3, -1, 4, 0] \equiv [3, 8, 4, 0] \pmod 9, \quad P_m = 4, \quad A_N = 3$$
* **Paso interválico unitario:** 
  $$1200 / 9 = 133.33\text{ cents}$$

##### Mapeo Acústico de $\mathbf{C}_9$:
* $\delta_1 = 3 \implies 3 \times 133.33 = 400.00\text{ cents}$. Equivale acústicamente a una **tercera mayor pura pitagórica/temperada exacta** ($400\text{ cents}$).
* $\delta_2 = -1 \equiv 8 \implies 8 \times 133.33 = 1066.67\text{ cents}$. Séptima menor hiperaguda (armónico $7$ atenuado).
* $\delta_3 = 4 \implies 4 \times 133.33 = 533.33\text{ cents}$. Cuarta aumentada / tritono neutral estrecho (cuarta hiperjusta).
* $\delta_4 = 0 \implies 0\text{ cents}$ (Unísono fundamental).

##### Dinámica del Generador y Distribución Escalar:
Como $\gcd(P_m, N) = \gcd(4, 9) = 1$, el generador $P_m = 4$ recorre la totalidad del grupo:
$$\mathcal{O}_4(9) = \{0, 4, 8, 3, 7, 2, 6, 1, 5\} \pmod 9$$

El anclaje $A_N = 3$ divide el total cromático de 9 pasos en tres regiones simétricas o tríadas aumentadas funcionales $\{0, 3, 6\}$. 

La escala ordenada ascendente presenta una cuantización isométrica estricta de $133.33\text{ cents}$ por paso. No obstante, al estructurar la jerarquía armónica mediante la Cajita Central $\mathbf{C}_9$, las agrupaciones triádicas primarias articuladas desde la fundamental $0$ se definen por el conjunto $\{0, 3, 4\}$. Este agrupamiento genera un complejo de tercera menor neutra/mayor:
* Intervalo $[0, 3] = 400\text{ cents}$ (tercera pura);
* Intervalo $[3, 4] = 133.33\text{ cents}$ (segunda neutra menor);
* Intervalo $[0, 4] = 533.33\text{ cents}$ (cuarta extendida).

#### 2.3.2. Análisis Estructural de $N = 11$

* **Datos de partida:**
  $$\mathbf{C}_{11} = [3, -2, 4, -1] \equiv [3, 9, 4, 10] \pmod{11}, \quad P_m = 4, \quad A_N = 3$$
* **Paso interválico unitario:** 
  $$1200 / 11 \approx 109.09\text{ cents}$$

##### Mapeo Acústico de $\mathbf{C}_{11}$:
* $\delta_1 = 3 \implies 3 \times 109.09 = 327.27\text{ cents}$. Tercera submenor / neutra (a medio camino entre tercera menor tradicional de $300\text{ cents}$ y mayor de $400\text{ cents}$, aproximando el intervalo undecimal $11/9 \approx 347.4\text{ cents}$).
* $\delta_2 = -2 \equiv 9 \implies 9 \times 109.09 = 981.82\text{ cents}$. Séptima menor expandida (muy cercana a la razón natural $7/4 = 968.83\text{ cents}$, con un residuo de solo $+13\text{ cents}$).
* $\delta_3 = 4 \implies 4 \times 109.09 = 436.36\text{ cents}$. Tercera supermayor o cuarta disminuida undecimal.
* $\delta_4 = -1 \equiv 10 \implies 10 \times 109.09 = 1090.91\text{ cents}$. Séptima mayor subtemperada.

##### Dinámica del Generador y Distribución Escalar:
Puesto que $\gcd(4, 11) = 1$, la proyección de $P_m = 4$ expande la totalidad de la microescala cíclica undecimal:
$$\mathcal{O}_4(11) = \{0, 4, 8, 1, 5, 9, 2, 6, 10, 3, 7\} \pmod{11}$$

El anclaje $A_N = 3$ actúa como un contrapeso de asimetría dinámica. A diferencia de $N = 9$, donde $9$ es divisible por $A_N = 3$, en $N = 11$ la relación $\gcd(3, 11) = 1$ impide la formación de subgrupos propios cíclicos cerrados. Esto genera una tensión interválica periódica no resolutiva que convierte a $N = 11$ en un sistema inherentemente dinámico y modulante.

---

### 2.4. El Acorde Transformante $T_N$: Conducción de Voces y Modulaciones Microtonales

El **Acorde Transformante** $T_N$ se define formalmente como la matriz de transferencia operatoria construida sobre la base de $\mathbf{C}_N$, destinada a ejecutar la conducción parsimoniosa de voces entre campos escalares disjuntos en $N$-ET. Formalmente:

$$T_N = \begin{pmatrix} 0 & \delta_1 \\ \delta_2 & \delta_3 \end{pmatrix} \pmod N$$

En los sistemas $N = 9$ y $N = 11$, $T_N$ asume las siguientes representaciones matriciales:

$$T_9 = \begin{pmatrix} 0 & 3 \\ 8 & 4 \end{pmatrix} \pmod 9, \qquad T_{11} = \begin{pmatrix} 0 & 3 \\ 9 & 4 \end{pmatrix} \pmod{11}$$

```
                CONDUCCIÓN DE VOCES PARSIMONIOSA EN N-ET
                       (Transformación T_N)

     Estructura Base                         Estructura Transformada
      v_1: [ x ] ---------- displacement 0 ----------> [ x ]
      v_2: [ y ] ---------- displacement \delta_1 ---> [ y + 3 ]
      v_3: [ z ] ---------- displacement \delta_3 ---> [ z + 4 ]
```

#### 2.4.1. Conducción de Voces Parsimoniosa (Minimal Voice Leading)
En la geometría neorriemanniana generalizada a microtonalidad, la distancia métrica entre dos acordes $\mathbf{u}, \mathbf{w} \in \mathbb{Z}_N^k$ está dada por la norma $L_1$ en el espacio toroidal:

$$d_1(\mathbf{u}, \mathbf{w}) = \sum_{i=1}^k \min(|u_i - w_i|, N - |u_i - w_i|)$$

El acorde transformante $T_N$ minimiza esta distancia actuando como pivote microtonal. Por ejemplo, en $N = 11$, una tríada nodal $\mathbf{u} = \{0, 3, 4\}$ es sometida a la acción de $T_{11}$ mediante un deslizamiento de sus componentes:
* La componente fija $0 \mapsto 0$ permanece invariante (nodo de anclaje, varianza cero);
* La componente $3 \mapsto 3 + 1 = 4$ o $3 - 1 = 2$ ejecuta un deslizamiento microtonal de un solo paso de $109.09\text{ cents}$;
* La componente $4$ se conecta mediante movimiento contrario oblicuo al armónico natural subyacente $\delta_2 = 9$.

La métrica de costo se reduce al desplazamiento hiperparsimonioso $d_1 = 1$, posibilitando enlaces texturales continuos (*glissandi armónicos de grano fino*) imperceptibles al oído como saltos interválicos discretos típicos de la armonía diatónica.

#### 2.4.2. Modulaciones Microtonales y Traslación del Retículo
La modulación entre regiones microtonales remotas se logra utilizando $T_N$ como un vector de deformación sobre la red (*Tonnetz*) de clase residual:

$$\mathcal{M}_{T_N}: \mathbb{Z}_N \to \mathbb{Z}_N, \quad \mathbf{x} \mapsto \mathbf{x} \cdot T_N + \vec{b} \pmod N$$

1. **En $N = 9$:** La existencia del divisor común $\gcd(3, 9) = 3$ subdivide el espacio en tres órbitas afines. $T_9$ actúa como el operador de conmutación inter-orbital: transfiere progresiones desde la macro-región $\{0, 3, 6\}$ a las sub-regiones adyacentes $\{1, 4, 7\}$ y $\{2, 5, 8\}$ sin recurrir a saltos melódicos mayores a un paso modular ($133.33\text{ cents}$). Modula, en efecto, entre tres realidades cromáticas paralelas.

2. **En $N = 11$:** Debido a la indivisibilidad prima de $11$, no existen órbitas cerradas simétricas intermedias. Aquí, el Acorde Transformante $T_{11}$ genera una **modulación por contracción de fase**. Toda aplicación continuada de $T_{11}$ barre helicoidalmente el espacio interválico completo, impidiendo la cristalización cadencial en un centro tonal único y conduciendo a un continuum micro-modulatorio de deriva tonal constante.