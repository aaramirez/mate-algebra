---
titulo: "El grupo simétrico y las representaciones"
curso: "Álgebra abstracta"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El grupo simétrico y las representaciones

*Barajar un mazo, girar una cara del cubo de Rubik o renombrar las esquinas de un cuadrado son la misma operación: reordenar. El conjunto de todos los reordenamientos de n objetos es el grupo simétrico, y resulta ser el grupo universal: todo grupo finito vive dentro de uno. Este capítulo aprende a escribir permutaciones con ciclos, demuestra que su signo está bien definido (por eso el rompecabezas del 15 tiene posiciones imposibles), prueba el teorema de Cayley, convierte grupos en matrices y usa todo para entender el orden de una secuencia de giros del cubo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Permutaciones y notación de ciclos

Cinco personas se sientan en cinco sillas numeradas; todos se levantan y se vuelven a sentar de modo que cada silla sigue ocupada por una sola persona. Eso es una permutación. Las simetrías del cuadrado del [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) ya eran permutaciones de sus cuatro vértices; ahora las estudiamos todas.

**Definición 4.1** (permutación y grupo simétrico). Una **permutación** (*permutation*) de $\{1,\dots,n\}$ es una función biyectiva $\sigma\colon\{1,\dots,n\}\to\{1,\dots,n\}$. El conjunto de todas, con la composición, es el **grupo simétrico** (*symmetric group*) $S_n$, de orden $n!$. Se compone de derecha a izquierda: $\sigma\tau$ es «primero $\tau$, después $\sigma$». El neutro es $\mathrm{id}$.

Hay dos maneras de escribir una permutación. La de **dos filas** pone arriba cada número y abajo su imagen. La de **ciclos** (*cycle notation*) sigue la historia de cada número: $\sigma=\begin{pmatrix}1&2&3&4&5&6\\2&3&1&5&4&6\end{pmatrix}$ manda $1\mapsto2\mapsto3\mapsto1$ y $4\mapsto5\mapsto4$, y deja fijo el $6$; se escribe $\sigma=(1\ 2\ 3)(4\ 5)$ y los puntos fijos se omiten. Un **ciclo** (*cycle*) de longitud $k$ es un $(a_1\ a_2\ \dots\ a_k)$ que manda cada $a_i$ al siguiente y el último al primero; uno de longitud $2$ se llama **transposición** (*transposition*).

*Diagrama: **Dos filas y ciclos.** Cada flecha es un número que se mueve a su imagen. Los números que se devuelven al punto de partida forman un ciclo; el que no se mueve (el $6$) es un ciclo de longitud $1$ que no se escribe.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-1))

**Ejemplo 4.2** (S₃ no es abeliano). En $S_3$: $(1\ 2)(1\ 3)$ aplica primero $(1\ 3)$ y después $(1\ 2)$: $1\mapsto3\mapsto3$, $3\mapsto1\mapsto2$, $2\mapsto2\mapsto1$, o sea $(1\ 3\ 2)$. En cambio $(1\ 3)(1\ 2)=(1\ 2\ 3)$. Distintos: $S_3$ es el grupo no abeliano más chico. Sus seis elementos son $\mathrm{id}$, tres transposiciones y dos ciclos de longitud $3$, con órdenes $1,2,2,2,3,3$.

*Diagrama: **Componer de derecha a izquierda.** Se sigue cada número por las dos permutaciones, empezando por la de la derecha. Cambiar el orden de los factores cambia el resultado: $(1\ 2)(1\ 3)\ne(1\ 3)(1\ 2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-2))

**Teorema 4.3** (descomposición en ciclos disjuntos). Toda permutación es producto de ciclos disjuntos (sin elementos en común), y esa descomposición es única salvo el orden de los factores. Los ciclos disjuntos conmutan.

La idea: se sigue un número, $i,\sigma(i),\sigma^2(i),\dots$, hasta que vuelve a $i$; lo recorrido es un ciclo.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos).** Escribe $i\sim j$ si $j=\sigma^k(i)$ para algún entero $k$. Es una relación de equivalencia (con $k=0$, $-k$ y la suma de exponentes). La clase de $i$ es $\{i,\sigma(i),\dots,\sigma^{\ell-1}(i)\}$ con $\ell$ el menor entero positivo con $\sigma^\ell(i)=i$: el conjunto es finito, así que una potencia se repite, y por ser $\sigma$ inyectiva la primera repetida es $i$. En esa clase $\sigma$ actúa como el ciclo $(i\ \sigma(i)\ \dots\ \sigma^{\ell-1}(i))$ y deja fijo lo demás. Las clases reparten $\{1,\dots,n\}$, y $\sigma$ es el producto de los ciclos de sus clases. Unicidad: en cualquier descomposición en ciclos disjuntos, el ciclo que contiene a $i$ debe mandar $i\mapsto\sigma(i)\mapsto\sigma^2(i)\dots$, o sea es el de la clase de $i$. Dos ciclos disjuntos mueven conjuntos distintos de números y no se estorban: en cualquier orden, el resultado es el mismo.

∎

**Proposición 4.4** (el orden es el mínimo común múltiplo de las longitudes). Si los ciclos disjuntos de $\sigma$ tienen longitudes $\ell_1,\dots,\ell_k$, entonces $\operatorname{ord}(\sigma)=\operatorname{mcm}(\ell_1,\dots,\ell_k)$, donde mcm es el mínimo común múltiplo (*least common multiple*).

**Demostración · [Proposición 4.4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-orden-mcm).** Como los ciclos conmutan, $\sigma^m=\gamma_1^m\cdots\gamma_k^m$, y al ser disjuntos, $\sigma^m=\mathrm{id}$ si y solo si cada $\gamma_i^m=\mathrm{id}$. Un ciclo de longitud $\ell$ cumple $\gamma^m(a_1)=a_{1+m\bmod\ell}$, así que $\gamma^m=\mathrm{id}\iff\ell\mid m$. Luego $\sigma^m=\mathrm{id}$ si y solo si $m$ es múltiplo de todas las longitudes, y el menor $m>0$ así es el mcm.

∎

Por ejemplo, $(1\ 2\ 3\ 4)(5\ 6\ 7)$ tiene orden $\operatorname{mcm}(4,3)=12$; en $S_5$ el mayor orden es $6$, el de $(1\ 2\ 3)(4\ 5)$; y de los $120$ elementos de $S_5$ hay $20$ de orden $6$, $30$ de orden $4$, $24$ de orden $5$, $20$ de orden $3$, $25$ de orden $2$ y $1$ de orden $1$.

El orden también sirve para calcular potencias enormes. Si $\sigma=(1\ 2\ 3)(4\ 5\ 6\ 7)$ tiene orden $12$, entonces $\sigma^{100}=\sigma^{100\bmod12}=\sigma^4=(1\ 2\ 3)^4(4\ 5\ 6\ 7)^4=(1\ 2\ 3)$, porque el ciclo de longitud $4$ da una vuelta completa a la cuarta potencia.

*Diagrama: **El orden sale de los ciclos.** Tres permutaciones de $S_7$ con sus ciclos como engranajes: cada uno da una vuelta completa cada $\ell$ pasos y todos vuelven a la posición de partida a la vez cuando el paso es múltiplo común de las longitudes.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-3))

**Proposición 4.5** (conjugar renombra). Para $\tau\in S_n$, $\tau\,(a_1\ \dots\ a_k)\,\tau^{-1}=(\tau(a_1)\ \dots\ \tau(a_k))$. Por tanto, dos permutaciones son conjugadas en $S_n$ si y solo si tienen las mismas longitudes de ciclos.

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos).** El lado izquierdo manda $\tau(a_i)\mapsto\tau\big((a_1\ \dots\ a_k)(a_i)\big)=\tau(a_{i+1})$, y deja fijo todo lo que no es $\tau(a_i)$. Aplicando eso a cada ciclo, conjugar es cambiar los nombres de los números. Si dos permutaciones tienen las mismas longitudes de ciclos, existe un $\tau$ que empareja un ciclo con otro de la misma longitud.

∎

Así, en $S_4$ los ciclos $r=(1\ 2\ 3\ 4)$ y $r^3=(1\ 4\ 3\ 2)$ son conjugados, porque ambos tienen longitud $4$. En un subgrupo como $D_4$ las clases de conjugación son más finas, porque solo se puede conjugar con los elementos del subgrupo: $r^2=(1\ 3)(2\ 4)$ y $s=(1\ 4)(2\ 3)$ tienen el mismo tipo, $(2,2)$, y sin embargo no son conjugados en $D_4$ ($r^2$ es del centro y $s$ no). La clasificación de $D_4$ sigue siendo la del [capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html): $\{e\}$, $\{r^2\}$, $\{r,r^3\}$, $\{s,r^2s\}$ y $\{rs,r^3s\}$.

> **Laboratorio interactivo: Ciclos en vivo: arrastra flechas entre $6$ posiciones y mira la permutación en ciclos, su signo y sus potencias**
>
> Arrastra de un número a otro para decir adónde va; la permutación se corrige sola para seguir siendo biyectiva. El laboratorio muestra los ciclos, el orden, el signo y las potencias $\sigma^k$.
>
> Arrastra de una posición a otra para decir adónde va (si ya llegaba otra flecha ahí, esa se corrige para seguir siendo biyección), o usa las listas. Arrastrar una posición sobre sí misma la deja fija.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-1

## Toda permutación es producto de transposiciones

Reordenar una fila de cartas se puede hacer siempre intercambiando de dos en dos. Es el teorema que justifica los algoritmos de ordenamiento.

**Teorema 4.6** (toda permutación es producto de transposiciones). Todo ciclo se escribe como producto de transposiciones:

$$
(a_1\ a_2\ \dots\ a_k)=(a_1\ a_k)\cdots(a_1\ a_3)(a_1\ a_2).\tag{4.1}
$$

Por tanto, toda permutación de $S_n$, $n\ge2$, es producto de transposiciones ($\mathrm{id}=(1\ 2)(1\ 2)$).

La idea: «se lleva el $a_1$ de paseo»: la primera transposición pone $a_2$ en su lugar, la segunda $a_3$, y así sucesivamente.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-transposiciones).** Evalúa el lado derecho, empezando por la derecha. $a_1$ pasa a $a_2$ en el primer factor, y los demás factores no tocan a $a_2$. $a_j$ ($2\le j<k$) no cambia hasta el factor $(a_1\ a_j)$, que lo manda a $a_1$, y el siguiente $(a_1\ a_{j+1})$ lo manda a $a_{j+1}$. $a_k$ solo cambia en el último factor, que lo manda a $a_1$. Son las imágenes de $(a_1\ \dots\ a_k)$. Para una permutación cualquiera, se usa el teorema [Teorema 4.3](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos) y se reemplaza cada ciclo.

∎

*Diagrama: **Un ciclo de longitud 5 en cuatro transposiciones.** Tras cada transposición, otro elemento queda en su lugar. En general, un ciclo de longitud $k$ cuesta $k-1$ transposiciones.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-4))

La descomposición **no es única**: $(1\ 2\ 3)=(1\ 3)(1\ 2)=(1\ 2)(2\ 3)$. Lo que sí se conserva es la paridad, y eso es lo que se demuestra a continuación. Un resultado práctico: bastan las transposiciones de vecinos.

**Corolario 4.7** (transposiciones de vecinos). $S_n$ está generado por $(1\ 2),(2\ 3),\dots,(n-1\ n)$.

**Demostración · [Corolario 4.7](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-adyacentes).** Basta obtener cada $(i\ j)$ con $i<j$. Si $j=i+1$ ya está. Si no, por [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos), $(i\ i{+}1)(i{+}1\ j)(i\ i{+}1)=(i\ j)$, y se sigue por inducción sobre $j-i$.

∎

Es la mecánica de la **ordenación burbuja** (*bubble sort*): cada intercambio de vecinos es un generador.

## El signo y el grupo alternante

Si una permutación se puede hacer con $3$ intercambios, ¿podría también hacerse con $4$? Pregunta con consecuencias: el rompecabezas del 15 y la mitad de las posiciones del cubo dependen de la respuesta.

Para cada permutación $\sigma$ sea $c(\sigma)$ el número de ciclos **contando los puntos fijos** como ciclos de longitud $1$; por ejemplo $c\big((1\ 2\ 3)(4\ 5)\big)=3$ en $S_6$.

**Lema 4.8** (una transposición cambia el número de ciclos en uno). Si $\tau=(a\ b)$, entonces $c(\sigma\tau)=c(\sigma)+1$ si $a$ y $b$ están en el mismo ciclo de $\sigma$, y $c(\sigma\tau)=c(\sigma)-1$ si están en ciclos distintos.

**Demostración · [Lema 4.8](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos-cambian).** Como $\sigma\tau$ aplica primero $\tau$: $(\sigma\tau)(a)=\sigma(b)$, $(\sigma\tau)(b)=\sigma(a)$, y en los demás números coincide con $\sigma$. Si están en el mismo ciclo, escríbelo $(a\ x_1\dots x_p\ b\ y_1\dots y_q)$. Entonces $\sigma\tau$ manda $a\mapsto\sigma(b)=y_1\mapsto\dots\mapsto y_q\mapsto a$ y $b\mapsto\sigma(a)=x_1\mapsto\dots\mapsto x_p\mapsto b$: el ciclo se parte en $(a\ y_1\dots y_q)(b\ x_1\dots x_p)$. Si están en ciclos distintos, $(a\ x_1\dots x_p)$ y $(b\ y_1\dots y_q)$, entonces $\sigma\tau$ recorre $a\mapsto y_1\mapsto\dots\mapsto y_q\mapsto b\mapsto x_1\mapsto\dots\mapsto x_p\mapsto a$: los dos ciclos se funden en uno.

∎

*Diagrama: **Una transposición parte o funde ciclos.** Arriba, $a$ y $b$ en el mismo ciclo: al multiplicar por $(a\ b)$ el ciclo se corta en dos. Abajo, en ciclos distintos: se unen en uno. De cualquier modo cambia en uno el número de ciclos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-5))

**Teorema 4.9** (el signo está bien definido). Para $n\ge2$, la función $\operatorname{sgn}(\sigma)=(-1)^{\,n-c(\sigma)}$ es un homomorfismo $S_n\to\{1,-1\}$, y si $\sigma=\tau_1\cdots\tau_k$ con transposiciones $\tau_i$, entonces $\operatorname{sgn}\sigma=(-1)^k$. En particular, **ningún producto de transposiciones puede ser a la vez de longitud par e impar** para una misma permutación.

La idea: cada transposición cambia $c$ en uno, o sea cambia el signo; y de la identidad ($c=n$, signo $1$) solo se llega a $\sigma$ con un número de pasos de la paridad correcta.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-signo).** Por [Lema 4.8](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos-cambian), $\operatorname{sgn}(\sigma\tau)=-\operatorname{sgn}(\sigma)$ para toda transposición $\tau$. Por inducción, $\operatorname{sgn}(\sigma\tau_1\cdots\tau_k)=(-1)^k\operatorname{sgn}\sigma$. Con $\sigma=\mathrm{id}$ (cuyo signo es $(-1)^{n-n}=1$) queda $\operatorname{sgn}(\tau_1\cdots\tau_k)=(-1)^k$: el número $k$ solo puede tener la paridad de $n-c$. Ahora, para $\rho$ y $\pi=\tau_1\cdots\tau_k$ cualesquiera (existe por [Teorema 4.6](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-transposiciones)): $\operatorname{sgn}(\rho\pi)=(-1)^k\operatorname{sgn}\rho=\operatorname{sgn}\pi\,\operatorname{sgn}\rho$.

∎

Una permutación es **par** (*even*) si su signo es $+1$ e **impar** (*odd*) si es $-1$. Un ciclo de longitud $k$ tiene signo $(-1)^{k-1}$ ($k-1$ transposiciones, figura anterior) y el signo es multiplicativo: $(1\ 2\ 3)(4\ 5)$ es impar. Con $n-c(\sigma)$ se obtiene además el **mínimo** de transposiciones que necesita $\sigma$: $n-c(\sigma)$, y cada ciclo de longitud $k$ aporta $k-1$.

*Diagrama: **Los $24$ elementos de $S_4$ por tipo de ciclos.** Cada columna es un tipo, con cuántas permutaciones lo tienen; en verde las pares ($1+3+8=12$), en rosa las impares ($6+6=12$). El grupo alternante $A_4$ es la mitad de $S_4$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-6))

**Definición 4.10** (grupo alternante). El **grupo alternante** (*alternating group*) $A_n$ es el núcleo del signo: las permutaciones pares de $S_n$.

Por [Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo), $A_n\trianglelefteq S_n$. Como $\operatorname{sgn}(1\ 2)=-1$, el signo es sobre $\{\pm1\}$ y el primer teorema de isomorfismo ([Teorema 3.12](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-primer-iso)) da $S_n/A_n\cong\{\pm1\}$ y $|A_n|=n!/2$. Así, $A_3=\{\mathrm{id},(1\ 2\ 3),(1\ 3\ 2)\}\cong\mathbb Z/3\mathbb Z$, y $A_4$ (orden $12$) tiene la identidad, ocho ciclos de longitud $3$ y tres productos $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$, que con la identidad forman $V_4\trianglelefteq A_4$.

**Ejemplo 4.11** (el rompecabezas del 15). Cada movimiento desliza una ficha al hueco, es decir, intercambia el hueco con una ficha: una transposición. Pintado el tablero como un ajedrez, el hueco cambia de color en cada movimiento; para que vuelva a su casilla hacen falta un número par de movimientos, y por tanto la permutación de las quince fichas es par. Intercambiar solo dos fichas (una transposición, impar) es imposible: la mitad de las posiciones no se alcanzan. Lo demostraron W. W. Johnson y W. E. Story en 1879.

> **Laboratorio interactivo: Ordenar con intercambios: ordena una fila de cartas solo con transposiciones y mira que la paridad del número de pasos no depende de tu estrategia**
>
> Toca dos cartas para intercambiarlas. El laboratorio cuenta tus pasos y su paridad, y muestra que el producto «signo de la fila por $(-1)^{\text{pasos}}$» no cambia nunca; dos estrategias automáticas ordenan con cantidades distintas de pasos y la misma paridad.
>
> Toca una carta y luego otra: se intercambian de lugar (una transposición). La fila es la permutación que lleva cada lugar a su carta; ordenada es la identidad. Los dos botones automáticos ordenan desde la fila actual con estrategias distintas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-3

## El teorema de Cayley: todo grupo finito es un grupo de permutaciones

Las simetrías del cuadrado son permutaciones de los vértices. Cayley notó que **cualquier** grupo se puede ver así, con un truco: hacer que el grupo se permute a sí mismo.

**Teorema 4.12** (Cayley). Todo grupo $G$ es isomorfo a un subgrupo del grupo de permutaciones de $G$. En particular, si $|G|=n$, $G$ es isomorfo a un subgrupo de $S_n$.

La idea: cada $g$ actúa sobre $G$ multiplicando por la izquierda, y esa multiplicación es una permutación de los elementos.

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-cayley).** Para $g\in G$ sea $\lambda_g\colon G\to G$, $\lambda_g(x)=gx$. Es biyectiva, con inversa $\lambda_{g^{-1}}$ (cancelación, [Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias)). Además $\lambda_{gh}(x)=ghx=\lambda_g(\lambda_h(x))$, es decir, $\lambda_{gh}=\lambda_g\circ\lambda_h$: la función $g\mapsto\lambda_g$ es un homomorfismo al grupo de permutaciones de $G$. Es inyectiva: si $\lambda_g=\lambda_h$, entonces $g=\lambda_g(e)=\lambda_h(e)=h$. Por [Proposición 3.3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-propiedades) su imagen es un subgrupo, y $G$ es isomorfo a ella. Al numerar los $n$ elementos de $G$ de $1$ a $n$, el grupo de permutaciones de $G$ es $S_n$.

∎

Mira una tabla de Cayley ([Definición 1.7](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-cayley)): la fila de $g$ contiene los productos $gx$ en el orden de las columnas, que es precisamente la permutación $\lambda_g$. Cada fila es una permutación, y por eso la tabla es un cuadrado latino. En $\mathbb Z/4\mathbb Z$: $\lambda_1=(0\ 1\ 2\ 3)$, $\lambda_2=(0\ 2)(1\ 3)$, $\lambda_3=(0\ 3\ 2\ 1)$. En $V_4=\{e,a,b,c\}$: $\lambda_a=(e\ a)(b\ c)$, $\lambda_b=(e\ b)(a\ c)$, $\lambda_c=(e\ c)(a\ b)$.

*Diagrama: **Cayley para $\mathbb Z/4\mathbb Z$.** Cada fila de la tabla (resaltada la de $1$) se lee como una permutación de los cuatro elementos; a la derecha, los cuatro ciclos. Los cuatro ciclos forman un subgrupo de $S_4$ isomorfo al grupo de partida.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-7))

Cayley lo enunció en 1854, y de ahí sale una manera de pensar: estudiar los subgrupos de los grupos simétricos equivale a estudiar **todos** los grupos finitos. Eso sí, la inmersión no es económica: $S_3$ ya vive en $S_3$, y Cayley lo manda a $S_6$.

> **Laboratorio interactivo: Cayley en acción: elige un grupo pequeño y mira cada elemento convertirse en la permutación de las filas de su tabla**
>
> Elige un grupo y un elemento $g$: se resalta su fila, se dibuja la permutación $\lambda_g$ y se escribe en ciclos. Con un segundo elemento $h$ se comprueba que $\lambda_g\circ\lambda_h=\lambda_{gh}$.
>
> Cada fila de la tabla es una permutación de los elementos (aparece cada color una vez). La flecha va de x a g·x. Todas las filas juntas forman un subgrupo de S_n isomorfo al grupo: eso afirma el teorema de Cayley.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-4

## Representar grupos finitos con matrices de permutación

Una permutación también se puede ver como una matriz que reordena las coordenadas de un vector. Así los grupos entran al álgebra lineal.

**Definición 4.13** (matriz de permutación). La **matriz de permutación** (*permutation matrix*) de $\sigma\in S_n$ es la matriz $P_\sigma$ de $n\times n$ con $P_\sigma\mathbf e_j=\mathbf e_{\sigma(j)}$: tiene un $1$ en la posición $(\sigma(j),j)$ de cada columna $j$ y ceros en los demás sitios. Actúa sobre un vector mandando la coordenada $j$ a la posición $\sigma(j)$.

**Proposición 4.14** (σ ↦ P_σ es un homomorfismo inyectivo). $P_{\sigma\tau}=P_\sigma P_\tau$, $P_{\mathrm{id}}=I$, $P_\sigma^{-1}=P_\sigma^{\mathsf T}=P_{\sigma^{-1}}$ y $\det P_\sigma=\operatorname{sgn}\sigma$. Por tanto $\sigma\mapsto P_\sigma$ es un homomorfismo inyectivo $S_n\to GL_n(\mathbb R)$.

**Demostración · [Proposición 4.14](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-matriz-hom).** $P_\sigma P_\tau\mathbf e_j=P_\sigma\mathbf e_{\tau(j)}=\mathbf e_{\sigma\tau(j)}=P_{\sigma\tau}\mathbf e_j$ para cada $j$. Las columnas de $P_\sigma$ son los $\mathbf e_{\sigma(j)}$, distintos y ortonormales, así que $P_\sigma^{\mathsf T}P_\sigma=I$. Una transposición intercambia dos columnas de $I$, con determinante $-1$ ([determinantes](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)); como $\det$ es multiplicativo, $\det P_{\tau_1\cdots\tau_k}=(-1)^k=\operatorname{sgn}$. Si $P_\sigma=I$ entonces $\sigma(j)=j$ para todo $j$: es inyectivo.

∎

La igualdad $\det P_\sigma=\operatorname{sgn}\sigma$ es una **segunda prueba** de que la paridad está bien definida, pues $\det$ ya está definido y es multiplicativo. Con el teorema de Cayley se obtiene un hecho llamativo: todo grupo finito de orden $n$ es isomorfo a un grupo de matrices $n\times n$. A veces hay representaciones mucho más pequeñas: $D_4$ tiene $8$ elementos pero queda fielmente representado con matrices $2\times2$, $r\mapsto\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ y $s\mapsto\begin{pmatrix}1&0\\0&-1\end{pmatrix}$, que son los giros y reflejos del plano; con matrices de permutación sobre los vértices harían falta $4\times4$.

*Diagrama: **De la permutación a la matriz.** $\sigma=(1\ 2\ 3)$ y su matriz $P_\sigma$: un único $1$ por columna, en la fila de la imagen. Componer permutaciones es multiplicar matrices.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-8))

> **Laboratorio interactivo: Matrices de permutación: elige una permutación y mira su matriz mover las coordenadas de un vector; compón dos y multiplica**
>
> Elige $\sigma$ y $\tau$ en $S_3$ o $S_4$ y un vector. Se muestra $P_\sigma\mathbf v$ y se comprueba que $P_\sigma P_\tau=P_{\sigma\tau}$ y que el determinante es el signo.
>
> Cambia σ y τ con las listas (si repites una imagen, se intercambian para seguir siendo permutación) y el vector con sus casillas. Los unos de cada matriz marcan adónde va cada coordenada.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-5

## El cubo de Rubik como grupo de permutaciones

El cubo es un grupo de permutaciones de verdad. Numeramos las $48$ pegatinas que se mueven (los seis centros no se mueven) del $1$ al $48$ como en el ejemplo de GAP (*Groups, Algorithms, Programming*, el sistema de álgebra computacional para grupos), con el desarrollo de la figura. Con la notación de Singmaster, $U,L,F,R,B,D$ son los giros de un cuarto de vuelta, en sentido horario mirando la cara. Cada uno es una permutación de las $48$ posiciones. Por ejemplo,

$$
U=(1\ 3\ 8\ 6)(2\ 5\ 7\ 4)(9\ 33\ 25\ 17)(10\ 34\ 26\ 18)(11\ 35\ 27\ 19)
$$

tiene **cinco ciclos de longitud $4$**: dos para las ocho pegatinas de la cara y tres para las doce de las caras vecinas. Cada giro es impar.

*Diagrama: **El cubo desplegado y sus 48 posiciones.** Numeración de GAP: arriba (U) $1$–$8$, izquierda (L) $9$–$16$, frente (F) $17$–$24$, derecha (R) $25$–$32$, atrás (B) $33$–$40$ y abajo (D) $41$–$48$. El giro $U$ lleva en ciclos de longitud $4$ las posiciones marcadas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-9))

Una secuencia de giros se lee como se mueve la mano: $RU$ es «primero $R$, después $U$». Con la composición de derecha a izquierda, ese movimiento es el producto $U\cdot R$ (primero $R$). Lo que importa es que el movimiento resultante es una permutación, y se le aplican los resultados anteriores.

**Ejemplo 4.15** (R U y su orden 105). La permutación de $R$ seguida de $U$ tiene ciclos de longitudes $15$, $7$, $7$ y $3$ (los demás $16$ pegatinas quedan en su lugar). Por [Proposición 4.4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-orden-mcm), su orden es $\operatorname{mcm}(15,7,7,3)=105$: repetir $RU$ ciento cinco veces deja el cubo como estaba, y ninguna cantidad menor. Como $15,7,7,3$ son impares, $RU$ es par (cada giro es impar, y dos impares dan par).

El grupo del cubo es el subgrupo $G=\langle U,L,F,R,B,D\rangle$ de $S_{48}$, y tiene

$$
|G|=43\,252\,003\,274\,489\,856\,000=\frac{8!\,12!\,3^8\,2^{12}}{12}=2^{27}3^{14}5^37^211
$$

elementos. El $8!\,12!\,3^8\,2^{12}$ cuenta ordenar y orientar a mano las $8$ esquinas y las $12$ aristas; el $12$ lo ponen tres leyes que el cubo nunca viola: la orientación de las esquinas suma $0$ mod $3$, la de las aristas suma $0$ mod $2$, y las esquinas y las aristas tienen siempre la **misma paridad** de permutación (cada giro mueve cuatro esquinas y cuatro aristas en un ciclo de longitud $4$, ambos impares). Por eso no se puede intercambiar solo dos aristas. Se enuncian sin demostrar.

> **En la práctica.** **Resolver el cubo con computadora.** Nadie lista $4{,}3\times10^{19}$ posiciones: se explota el grupo. El algoritmo de dos fases de Herbert Kociemba (1992) primero lleva el cubo al subgrupo $H=\langle U,D,R^2,L^2,F^2,B^2\rangle$, de $19\,508\,428\,800$ elementos ($2\,217\,093\,120$ veces más chico que $G$), y luego resuelve dentro de $H$ usando solo esos giros; es la base de la mayoría de los resolvedores. En 2010, Tomas Rokicki, Herbert Kociemba, Morley Davidson y John Dethridge demostraron con una búsqueda por computadora que toda posición se resuelve en a lo sumo $20$ giros de cara (contando media vuelta como un giro): el «número de Dios» (*God's number*) es $20$. El método reparte el grupo en clases laterales de $H$, es decir, usa el teorema de Lagrange del [capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html).

> **Laboratorio interactivo: El cubo de Rubik: aplica una secuencia de giros y mira su descomposición en ciclos y su orden**
>
> Escribe una secuencia (por ejemplo $R\ U$) o pulsa los giros; el cubo desplegado muestra cómo quedan las pegatinas. Se calcula la permutación de las $48$ posiciones, sus ciclos y su orden como mcm, y puedes repetir la secuencia para ver el cubo volver al inicio.
>
> Las caras están como en el desplegado del texto: U arriba, L F R B en fila, D abajo. Una pegatina del lugar i va a donde manda la permutación. Con «Colorear por ciclo» cada ciclo de la secuencia tiene su color; los puntos fijos quedan tenues.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-2

### Práctica (en la terminal): El orden de R U en SymPy, con cuidado del orden de composición

Vas a calcular con `sympy.combinatorics` el orden de $RU$ y de otras secuencias, y a ver que SymPy compone al revés que este curso. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `rubik.py` dentro de `algebra-abstracta`.

```
"""Permutaciones y el cubo de Rubik con SymPy.

Ojo: en SymPy, p*q aplica primero p y después q, y numera desde 0.
El texto del curso compone de derecha a izquierda y numera desde 1.

Uso: python rubik.py
"""
from math import lcm

from sympy.combinatorics import Permutation, PermutationGroup
from sympy.combinatorics.generators import rubik_cube_generators

def ciclos(p):
    """Los ciclos de p como en el texto (desde 1)."""
    return [[i + 1 for i in c] for c in p.cyclic_form]

# 1. La convención, con dos transposiciones de S_3
a = Permutation(0, 1)  # (1 2) del texto
b = Permutation(0, 2)  # (1 3) del texto
print("SymPy a*b (primero a):", ciclos(a * b), "  b*a:", ciclos(b * a))
print("Texto (1 2)(1 3) = primero (1 3) = SymPy b*a:", ciclos(b * a))

# 2. El cubo: giros U, L, F, R, B, D numerados como en GAP (desde 0 en SymPy)
U, L, F, R, B, D = rubik_cube_generators()
print("U en ciclos:", ciclos(U))
print("U tiene", U.cycle_structure.get(4), "ciclos de longitud 4")

g = R * U  # SymPy: primero R, después U; es lo mismo que mueve la mano
estructura = g.cycle_structure
print("estructura de R U (longitud: cuántos):", estructura)
print("orden de R U:", g.order(), "  mcm de las longitudes:", lcm(*estructura))

for nombre, h in [("R U2 D' B D'", R * U**2 * D**-1 * B * D**-1),
                  ("R U R' U'", R * U * R**-1 * U**-1)]:
    print("orden de", nombre, "=", h.order())

print("orden del grupo del cubo:", PermutationGroup([U, L, F, R, B, D]).order())
```

2. Córrelo:

```
# Windows
python rubik.py

# macOS y Linux
python3 rubik.py
```

En esta máquina, la salida fue:

```
SymPy a*b (primero a): [[1, 2, 3]]   b*a: [[1, 3, 2]]
Texto (1 2)(1 3) = primero (1 3) = SymPy b*a: [[1, 3, 2]]
U en ciclos: [[1, 3, 8, 6], [2, 5, 7, 4], [9, 33, 25, 17], [10, 34, 26, 18], [11, 35, 27, 19]]
U tiene 5 ciclos de longitud 4
estructura de R U (longitud: cuántos): {15: 1, 7: 2, 3: 1, 1: 16}
orden de R U: 105   mcm de las longitudes: 105
orden de R U2 D' B D' = 1260
orden de R U R' U' = 6
orden del grupo del cubo: 43252003274489856000
```

**Qué observar:** el orden de $RU$ es $105$, el mínimo común múltiplo de las longitudes de ciclos $15,7,7,3$ (la longitud $1$ no aporta); $U$ es producto de cinco ciclos de longitud $4$, y $R\,U\,R'\,U'$ tiene orden $6$. La secuencia $R\,U^2\,D'\,B\,D'$ llega a orden $1260$, el mayor orden que alcanza un elemento del grupo del cubo. SymPy calcula el orden del grupo sin recorrer sus elementos (con el algoritmo de Schreier-Sims). Y $(1\ 2)(1\ 3)$ del texto es `b*a` en SymPy.

## Ejercicios

**Ejercicio 4.1** ★☆☆. En $S_4$ sean $\sigma=(1\ 2\ 3)$ y $\tau=(3\ 4)$. Calcula $\sigma\tau$ y $\tau\sigma$ en ciclos, su orden y su signo.

**Pista.** En $\sigma\tau$ aplica primero $\tau$. Sigue cada número del $1$ al $4$.

**Solución.** $\sigma\tau$: $1\mapsto1\mapsto2$, $2\mapsto2\mapsto3$, $3\mapsto4\mapsto4$, $4\mapsto3\mapsto1$: $\sigma\tau=(1\ 2\ 3\ 4)$. $\tau\sigma$: $1\mapsto2$, $2\mapsto3\mapsto4$, $4\mapsto3$, $3\mapsto1$: $(1\ 2\ 4\ 3)$. Ambas tienen orden $4$ y signo $(-1)^{3}=-1$ (par$\cdot$impar $=$ impar).

**Ejercicio 4.2** ★☆☆. ¿Cuántos elementos de orden $6$ tiene $S_5$? ¿Y de orden $5$?

**Pista.** Orden $6$ exige ciclos de longitudes $3$ y $2$ disjuntos. Cuenta las elecciones de los números de cada ciclo.

**Solución.** Orden $6$: tipo $(3,2)$. Se eligen los $3$ números del ciclo largo ($\binom53=10$), que se ordenan en $2$ ciclos distintos, y los $2$ restantes forman la transposición: $10\cdot2=20$. Orden $5$: los $5$-ciclos, $4!=24$.

**Ejercicio 4.3** ★★☆. Calcula las clases de conjugación de $S_4$ (con sus tamaños) usando [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos). Comprueba que los tamaños suman $24$.

**Pista.** Una clase por cada tipo de ciclos. Cuenta cuántas permutaciones hay de cada tipo.

**Solución.** Tipos: $\mathrm{id}$ ($1$); transposiciones ($\binom42=6$); dos transposiciones disjuntas ($3$); ciclos de longitud $3$ ($4\cdot2=8$); ciclos de longitud $4$ ($3!=6$). Cinco clases con $1+6+3+8+6=24$. Es la figura de $S_4$ por tipo.

**Ejercicio 4.4** ★★☆. Escribe $(1\ 2\ 3\ 4\ 5\ 6)$ como producto de transposiciones. ¿Puede escribirse con $4$? ¿Y con $7$?

**Pista.** Mira la paridad y el mínimo $n-c(\sigma)$.

**Solución.** $(1\ 6)(1\ 5)(1\ 4)(1\ 3)(1\ 2)$, cinco transposiciones. El mínimo es $6-1=5$, así que con $4$ no; y por [Teorema 4.9](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-signo) la cantidad siempre es impar. Con $7$ sí: se añade $(1\ 2)(1\ 2)=\mathrm{id}$ y salen $5+2=7$.

**Ejercicio 4.5** ★★☆. ¿Cuántos ciclos de longitud $3$ hay en $S_5$? ¿Cuántos subgrupos de orden $3$ generan, y cuáles ciclos generan el mismo subgrupo?

**Pista.** Un ciclo de longitud $3$ se elige con tres números y un orden cíclico. ¿Qué otro ciclo está en $\langle(a\ b\ c)\rangle$?

**Solución.** Se eligen los tres números ($\binom53=10$) y para cada trío hay dos ciclos, $(a\ b\ c)$ y $(a\ c\ b)$: en total $20$. El subgrupo $\langle(a\ b\ c)\rangle=\{\mathrm{id},(a\ b\ c),(a\ c\ b)\}$ tiene orden $3$ y contiene exactamente dos ciclos de longitud $3$, un ciclo y su inverso. Por eso cada trío de números da un subgrupo y los $20$ ciclos generan $20/2=10$ subgrupos de orden $3$.

**Ejercicio 4.6** ★★☆. Usa el teorema de Cayley para realizar $V_4=\{e,a,b,c\}$ como un subgrupo de $S_4$ y compruébalo contra la tabla.

**Pista.** Numera $e,a,b,c$ como $1,2,3,4$ y lee las filas de la tabla.

**Solución.** $\lambda_a=(1\ 2)(3\ 4)$, $\lambda_b=(1\ 3)(2\ 4)$, $\lambda_c=(1\ 4)(2\ 3)$, con $\mathrm{id}$: es el subgrupo de $S_4$ que ya vimos dentro de $A_4$. Se comprueba, por ejemplo, $\lambda_a\lambda_b=(1\ 4)(2\ 3)=\lambda_c$ y $ab=c$.

**Ejercicio 4.7** ★★☆. Cada giro de cara del cubo es producto de cinco ciclos de longitud $4$. ¿Cuál es el signo de un giro como permutación de las $48$ pegatinas, cuál el de $RU$, y por qué $RU$ no puede ser un intercambio de dos pegatinas?

**Pista.** Un ciclo de longitud $\ell$ tiene signo $(-1)^{\ell-1}$.

**Solución.** Un $4$-ciclo es impar, y cinco impares dan $(-1)^5=-1$: cada giro es impar. $RU$ es producto de dos impares: par. Una transposición es impar, y por eso $RU$ (par) nunca es un intercambio de dos pegatinas; sus ciclos son de longitudes $15,7,7,3$, todos de longitud impar, otra forma de ver que es par.

**Ejercicio 4.8** ★★★. Demuestra que $S_n$ está generado por $(1\ 2)$ y $(1\ 2\ \dots\ n)$.

**Pista.** Conjuga $(1\ 2)$ por potencias de $\gamma=(1\ 2\ \dots\ n)$ con [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos) y usa [Corolario 4.7](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-adyacentes).

**Solución.** $\gamma(1\ 2)\gamma^{-1}=(\gamma(1)\ \gamma(2))=(2\ 3)$, y en general $\gamma^{i-1}(1\ 2)\gamma^{-(i-1)}=(i\ i{+}1)$. El subgrupo generado contiene todas las transposiciones de vecinos y es $S_n$ por [Corolario 4.7](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-adyacentes).

## Con la IA

### Prompt para la IA: Calcula conmigo y verifica

```
Dame tres pares de permutaciones de $S_5$ en notación de ciclos. Para cada par voy a calcular a mano $\sigma\tau$ (primero $\tau$), su orden y su signo, y tú me dices si acerté sin darme el resultado antes. Si me equivoco, pídeme que siga un número por las dos permutaciones, paso por paso, y luego verifica con `sympy.combinatorics` recordándome que ahí `p*q` aplica primero `p`.
```

### Prompt para la IA: Mi ciclo del cubo

```
Voy a elegir una secuencia de tres giros del cubo de Rubik (como $R\,U\,F'$). Ayúdame a razonar, sin darme la respuesta, cuántas veces hay que repetirla para volver al inicio: ¿qué tengo que calcular? ¿Por qué el orden es un mcm? Después dime cómo comprobarlo con SymPy usando `rubik_cube_generators`.
```

## La idea clave

Toda simetría finita se puede escribir como una permutación, y su orden sale de sus ciclos.

## Pruébate

### Pruébate

- **¿Cómo se compone en este curso?**
  Respuesta: De derecha a izquierda: $\sigma\tau$ es primero $\tau$ y después $\sigma$ (SymPy lo hace al revés).
- **¿Cuántos elementos tiene $S_n$?**
  Respuesta: $n!$.
- **¿Cómo se calcula el orden de una permutación?**
  Respuesta: Con el mcm de las longitudes de sus ciclos disjuntos.
- **¿Por qué $(1\ 2\ 3)(4\ 5)$ tiene orden $6$ y signo $-1$?**
  Respuesta: Orden $\operatorname{mcm}(3,2)=6$; signo $(-1)^{2}\cdot(-1)^{1}=-1$.
- **¿Qué cambia en el número de ciclos al multiplicar por una transposición?**
  Respuesta: Aumenta o disminuye en uno (se parte o se funde un ciclo), y por eso el signo está bien definido.
- **¿Qué es $A_n$ y cuántos elementos tiene?**
  Respuesta: El núcleo del signo, las permutaciones pares; $n!/2$.
- **¿Qué afirma el teorema de Cayley?**
  Respuesta: Que todo grupo de orden $n$ es isomorfo a un subgrupo de $S_n$, por la acción $x\mapsto gx$.
- **¿Qué relaciona $P_\sigma$ con el signo?**
  Respuesta: $\det P_\sigma=\operatorname{sgn}\sigma$.
- **¿Por qué $RU$ en el cubo tiene orden $105$?**
  Respuesta: Sus ciclos tienen longitudes $15,7,7,3$ y $\operatorname{mcm}=105$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de Schreier-Sims y cómo calcula el orden de un grupo de permutaciones con generadores, sin listar sus elementos?
   Pista: busca «Schreier-Sims algorithm stabilizer chain».
2. ¿Qué es una representación de un grupo y cómo se descompone la representación regular de Cayley en piezas irreducibles?
   Pista: busca «regular representation irreducible decomposition».
3. ¿Por qué $A_n$ es simple para $n\ge5$ y qué tiene que ver con que la ecuación de quinto grado no se resuelva con radicales?
   Pista: busca «alternating group simple n≥5».
4. ¿Qué es el índice de ciclos de un grupo de permutaciones y cómo cuenta objetos «salvo simetría»?
   Pista: busca «cycle index Pólya enumeration».
5. ¿Cuántas posiciones del cubo requieren exactamente $20$ giros y qué es la métrica de cuartos de vuelta?
   Pista: busca «God's number quarter turn metric».

## Para saber más

### Para saber más

- [Symmetric group](https://en.wikipedia.org/wiki/Symmetric_group) · ciclos, signo, clases de conjugación y generadores, en inglés
- [Cayley's theorem](https://en.wikipedia.org/wiki/Cayley%27s_theorem) · enunciado, prueba e historia, en inglés
- [Permutation matrix](https://en.wikipedia.org/wiki/Permutation_matrix) · definición y propiedades, en inglés
- [Rubik's Cube group](https://en.wikipedia.org/wiki/Rubik%27s_Cube_group) · el grupo del cubo, su orden y sus subgrupos, en inglés
- [Ejemplo del cubo de Rubik en GAP](https://www.gap-system.org/Doc/Examples/rubik.html) · la numeración de las 48 pegatinas y los giros como permutaciones, en inglés
- [Permutaciones en SymPy](https://docs.sympy.org/latest/modules/combinatorics/permutations.html) · documentación de Permutation, en inglés
- [God's Number is 20](https://www.cube20.org/) · la demostración de 2010 y su historia, en inglés
- [15 puzzle](https://en.wikipedia.org/wiki/15_Puzzle) · por qué la mitad de las posiciones son imposibles, en inglés
