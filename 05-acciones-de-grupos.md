---
titulo: "Acciones de grupos y conteo"
curso: "Álgebra abstracta"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Acciones de grupos y conteo

*Hasta aquí un grupo era una tabla. Ahora es algo que mueve cosas: las simetrías del cuadrado mueven sus vértices, los giros de un cubo mueven sus caras, las rotaciones del plano mueven los puntos. Esa mirada, la acción de un grupo, da dos herramientas de conteo sorprendentes: el teorema órbita-estabilizador y el lema de Burnside, que cuenta los collares distintos sin listar ninguno. Con la misma idea salen la ecuación de clases, el hecho de que un grupo de orden potencia de primo nunca es «sin centro» y los teoremas de Sylow.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Acciones de un grupo sobre un conjunto

En el [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) las ocho simetrías del cuadrado eran movimientos: girar, reflejar, componer. Pero un movimiento mueve *algo*: el cuadrado entero, sus cuatro vértices, sus dos diagonales. Hasta ahora estudiamos el grupo por dentro, con su tabla. Este capítulo lo estudia por lo que hace por fuera, sobre un conjunto. Con esa mirada se cuenta mucho más rápido.

> **Imagínalo así.** Un grupo que actúa es como un reglamento de baile: cada paso del reglamento (el elemento del grupo) reubica a los bailarines (los puntos del conjunto), dos pasos seguidos equivalen a un solo paso del reglamento y el paso «quedarse quieto» no mueve a nadie.

**Definición 5.1** (acción de un grupo). Una **acción** (*group action*) de un grupo $G$ sobre un conjunto $X$ es una función $G\times X\to X$, $(g,x)\mapsto g\cdot x$, con dos propiedades: $e\cdot x=x$ para todo $x$, y $g\cdot(h\cdot x)=(gh)\cdot x$ para todo $g,h\in G$ y $x\in X$. Se dice que $G$ **actúa** sobre $X$.

El ejemplo guía es $D_4$ actuando sobre los vértices $1,2,3,4$ del cuadrado: $g\cdot v$ es el vértice adonde $g$ lleva a $v$. La segunda propiedad es justo la regla de composición de derecha a izquierda del curso: $h$ primero y $g$ después. Por ejemplo, $r\cdot1=2$, $s\cdot1=4$ y $(rs)\cdot1=r\cdot(s\cdot1)=r\cdot4=1$, que coincide con $rs=(2\ 4)$, la permutación que deja fijo el vértice $1$.

*Diagrama: **El cuadrado como conjunto sobre el que actúa $D_4$.** Cada simetría lleva cada vértice a otro; el reflejo $rs$ deja fijos los vértices 1 y 3 y cambia el 2 con el 4.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-1))

No toda fórmula plausible es una acción. En $S_3$, la regla $g\cdot x=xg$ (multiplicar a la derecha) falla: $g\cdot(h\cdot x)=xhg$, pero $(gh)\cdot x=xgh$, y esos productos difieren si $g$ y $h$ no conmutan. Arreglarla cuesta un inverso: $g\cdot x=xg^{-1}$ sí es una acción.

**Proposición 5.2** (una acción es un homomorfismo a las permutaciones). Si $G$ actúa sobre $X$, cada $\rho_g\colon x\mapsto g\cdot x$ es una biyección de $X$ y $\rho\colon G\to\operatorname{Sym}(X)$, $g\mapsto\rho_g$, es un homomorfismo ([Definición 3.1](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-homomorfismo)), donde $\operatorname{Sym}(X)$ es el grupo de las biyecciones de $X$ (es $S_n$ si $X=\{1,\dots,n\}$, [Definición 4.1](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-permutacion)). Recíprocamente, todo homomorfismo $\rho\colon G\to\operatorname{Sym}(X)$ define una acción con $g\cdot x=\rho(g)(x)$.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-accion-hom).** Por la segunda propiedad de [Definición 5.1](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-accion), $\rho_g\circ\rho_h=\rho_{gh}$ y $\rho_e=\mathrm{id}$. Entonces $\rho_g\circ\rho_{g^{-1}}=\rho_e=\mathrm{id}$ y $\rho_{g^{-1}}\circ\rho_g=\mathrm{id}$: cada $\rho_g$ es biyectiva, con inversa $\rho_{g^{-1}}$, y $\rho$ respeta el producto. Para el recíproco, que $\rho$ sea homomorfismo da $\rho(e)=\mathrm{id}$ y $\rho(gh)=\rho(g)\circ\rho(h)$, que son las dos propiedades. $\blacksquare$

∎

Así, actuar es lo mismo que «representar $G$ como permutaciones de $X$». El núcleo de $\rho$ son los elementos que no mueven nada; la acción es **fiel** (*faithful*) si ese núcleo es $\{e\}$. El teorema de Cayley ([Teorema 4.12](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-cayley)) es el caso en que $G$ actúa sobre sí mismo.

*Diagrama: **Cinco acciones, un mismo marco.** Para cada acción: quién actúa, sobre qué, cuántas órbitas deja y qué elementos no mueven nada (el núcleo del homomorfismo a las permutaciones).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-2))

Tres de esas acciones son fundamentales. Por **traslación**, $G$ actúa sobre sí mismo con $g\cdot x=gx$. Por **conjugación** ([Definición 3.16](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-conjugacion)), con $g\cdot x=gxg^{-1}$: es una acción porque $g(hxh^{-1})g^{-1}=(gh)x(gh)^{-1}$. Y sobre las clases laterales ([Definición 2.1](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-clase)) de un subgrupo $H$, con $g\cdot(xH)=(gx)H$.

## Órbitas y estabilizadores

**Definición 5.3** (órbita, estabilizador y puntos fijos). Sea $G$ actuando sobre $X$ y $x\in X$. La **órbita** (*orbit*) de $x$ es $G\cdot x=\{g\cdot x: g\in G\}$, el conjunto de los lugares adonde $G$ puede llevarlo. El **estabilizador** (*stabilizer*) de $x$ es $G_x=\{g\in G: g\cdot x=x\}$. Para $g\in G$, $\operatorname{Fix}(g)=\{x\in X: g\cdot x=x\}$ es el conjunto de **puntos fijos** (*fixed points*) de $g$. El conjunto de órbitas se escribe $X/G$ y su tamaño, $|X/G|$. La acción es **transitiva** (*transitive*) si hay una sola órbita.

**Proposición 5.4** (las órbitas parten el conjunto). Las órbitas son las clases de la relación de equivalencia $x\sim y\iff y=g\cdot x$ para algún $g$ (ver [relaciones de equivalencia](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)), así que $X$ es unión disjunta de sus órbitas. Además cada $G_x$ es un subgrupo de $G$.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-particion).** Reflexiva: $x=e\cdot x$. Simétrica: si $y=g\cdot x$, entonces $g^{-1}\cdot y=(g^{-1}g)\cdot x=x$. Transitiva: si $y=g\cdot x$ y $z=h\cdot y$, entonces $z=(hg)\cdot x$. Sobre $G_x$: $e\in G_x$; si $g,h\in G_x$, $(gh)\cdot x=g\cdot(h\cdot x)=x$; y $g^{-1}\cdot x=g^{-1}\cdot(g\cdot x)=x$. $\blacksquare$

∎

En $D_4$ sobre los vértices hay una sola órbita, $G\cdot1=\{1,2,3,4\}$, y $G_1=\{e,rs\}$, porque $rs=(2\ 4)$ deja fijo el $1$. Los puntos fijos de las ocho simetrías son: $4$ para $e$, $2$ para $rs$ y para $r^3s$ (los vértices $\{1,3\}$ y $\{2,4\}$), y ninguno para los otros cinco. Las cuentas $4+2+2=8$ y $8/8=1$ órbita volverán en la sección de Burnside.

Un ejemplo con órbitas más variadas: $D_4$ (o solo los giros $\langle r\rangle$) actúa sobre las $16$ maneras de pintar los vértices de blanco o negro, rotando la pintura. Las órbitas son las pinturas «iguales salvo girar»: seis en total.

*Diagrama: **Dieciséis pinturas, seis órbitas.** Los giros de $\langle r\rangle$ reparten las pinturas de cuatro vértices en seis familias de tamaños $1,1,4,4,4,2$; cada una es una órbita y suman $16$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-3))

> **Laboratorio interactivo: Una acción en vivo: las rotaciones del plano actúan sobre los puntos; mira las órbitas como círculos y el origen como punto fijo**
>
> Arrastra el punto $P$ y elige qué rotaciones forman el grupo (todas, o solo los múltiplos de un ángulo). Se dibuja la órbita de $P$, el punto $g\cdot P$ para el giro $g$ elegido y se leen la órbita, el estabilizador y los puntos fijos de $g$.
>
> Arrastra el punto P por el plano, o usa los deslizadores. Las órbitas son circunferencias con centro en el origen; el origen es la única órbita de un solo punto.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-2

## El teorema órbita-estabilizador

La órbita de $x$ y su estabilizador no son independientes: cuanto más grande es uno, más chico es el otro. El producto de sus tamaños es siempre el mismo, y eso es el **teorema órbita-estabilizador** (*orbit-stabilizer theorem*).

**Teorema 5.5** (órbita-estabilizador). Sea $G$ actuando sobre $X$ y $x\in X$. La función $\beta\colon G/G_x\to G\cdot x$, $gG_x\mapsto g\cdot x$ es una biyección entre las clases laterales de $G_x$ y la órbita de $x$. Por tanto $|G\cdot x|=[G:G_x]$, y si $G$ es finito,

$$
|G|=|G\cdot x|\,|G_x|.\tag{5.1}
$$

La idea: dos elementos mandan $x$ al mismo lugar si y solo si «difieren» por un elemento que deja fijo $x$, y eso es estar en la misma clase lateral.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador).** $gG_x=hG_x\iff h^{-1}g\in G_x\iff(h^{-1}g)\cdot x=x\iff g\cdot x=h\cdot x$. La implicación hacia la derecha dice que $\beta$ está bien definida; hacia la izquierda, que es inyectiva. Es sobreyectiva porque todo punto de la órbita es $g\cdot x$ para algún $g$. La fórmula para $G$ finito es el teorema de Lagrange, [Teorema 2.4](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-lagrange). $\blacksquare$

∎

*Diagrama: **La biyección del teorema.** Las cuatro clases laterales de $G_1=\{e,rs\}$ en $D_4$ corresponden a los cuatro vértices: cada clase reúne las simetrías que mandan el vértice 1 al mismo lugar.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-4))

Con $D_4$ y el vértice $1$ la cuenta es $|G|=4\cdot2=8$. De regalo, el tamaño de toda órbita divide al orden del grupo.

El teorema sirve para *contar el grupo* sin listarlo. Sea $G$ el grupo de giros del cubo, los movimientos rígidos que lo dejan ocupando su lugar. Los giros que dejan fijo un vértice son los del eje que pasa por ese vértice y el opuesto: $3$ (de $0^\circ$, $120^\circ$ y $240^\circ$). Hay giros que llevan cualquier vértice a cualquier otro, así que la órbita tiene $8$ vértices y $|G|=8\cdot3=24$. Con las aristas sale $12\cdot2$ y con las caras $6\cdot4$: otra vez $24$. Los $24$ giros se reparten por su eje: la identidad, $9$ giros de caras opuestas ($3$ ejes por $90^\circ$, $180^\circ$ y $270^\circ$), $8$ de vértices opuestos ($4$ ejes por $120^\circ$ y $240^\circ$) y $6$ de aristas opuestas ($6$ ejes por $180^\circ$): $1+9+8+6=24$.

*Diagrama: **Los 24 giros del cubo, por su eje.** Tres ejes por los centros de caras opuestas, cuatro por vértices opuestos y seis por los puntos medios de aristas opuestas. A la derecha, la cuenta de ciclos de cada tipo sobre las seis caras, que se usa en la sección de Burnside.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-5))

> **Laboratorio interactivo: Órbita y estabilizador en el cubo: toca un vértice, una arista o una cara y mira su órbita, su estabilizador y que el producto de sus tamaños da 24**
>
> Elige el tipo de elemento y toca uno de los puntos del cubo (o elígelo en la lista). El laboratorio calcula con los 24 giros la órbita y el estabilizador del elemento y comprueba la fórmula $|G|=|G\cdot x|\,|G_x|$.
>
> Toca un punto del cubo para elegirlo, o usa la lista. Arrastra en un lugar vacío para girar la vista. Los giros siguen la regla de la mano derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-3

## El lema de Burnside: contar collares y coloraciones

¿Cuántos collares (*necklaces*) distintos se pueden armar con $6$ cuentas de $3$ colores, si dos collares son el mismo cuando uno es el otro girado? Hay $3^6=729$ maneras de pintar las posiciones, pero muchas son el mismo collar. Contar órbitas a mano es tedioso; el lema de Burnside lo hace mirando solo los puntos fijos.

**Teorema 5.6** (lema de Burnside). Si un grupo finito $G$ actúa sobre un conjunto finito $X$, el número de órbitas es el promedio de los puntos fijos:

$$
|X/G|=\frac1{|G|}\sum_{g\in G}|\operatorname{Fix}(g)|.\tag{5.2}
$$

La idea: se cuentan de dos maneras los pares $(g,x)$ con $g\cdot x=x$. Por $g$, cada uno aporta $|\operatorname{Fix}(g)|$; por $x$, aporta $|G_x|$, que según el teorema anterior es $|G|/|G\cdot x|$, y cada órbita suma exactamente $|G|$.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-burnside).** Sea $P=\{(g,x)\in G\times X: g\cdot x=x\}$. Contando por $g$, $|P|=\sum_g|\operatorname{Fix}(g)|$; contando por $x$, $|P|=\sum_x|G_x|$. Por [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador), $|G_x|=|G|/|G\cdot x|$, de modo que $|P|=|G|\sum_{x\in X}1/|G\cdot x|$. Si $O$ es una órbita, $|G\cdot x|=|O|$ para todos sus $|O|$ puntos, y estos suman $|O|\cdot\frac1{|O|}=1$. Cada órbita contribuye $1$ a la suma, así que $|P|=|G|\,|X/G|$. $\blacksquare$

∎

Verificación con $D_4$ sobre los vértices: los puntos fijos eran $4,0,0,0,0,2,0,2$ y $\frac18(4+2+2)=1$ órbita, como se vio. Sobre las $16$ pinturas con los giros de $\langle r\rangle$: el giro $r$ deja fijas las $2$ pinturas de un solo color, $r^2$ deja fijas $4$ (colores iguales en vértices opuestos), $r^3$ otra vez $2$ y $e$ las $16$; $\frac14(16+2+4+2)=6$.

Para los collares hay que saber cuántas pinturas fija cada giro, y eso depende del *máximo común divisor*.

**Proposición 5.7** (collares de n cuentas y k colores). Sea $\rho$ el giro de un lugar de $n$ posiciones en círculo. El giro $\rho^j$ ($0\le j<n$) fija exactamente $k^{\operatorname{mcd}(j,n)}$ de las $k^n$ pinturas, con $\operatorname{mcd}(0,n)=n$. Por tanto el número de collares es

$$
\frac1n\sum_{j=0}^{n-1}k^{\operatorname{mcd}(j,n)}.\tag{5.3}
$$

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-gcd).** La permutación $i\mapsto i+j$ de $\mathbb Z/n\mathbb Z$ tiene por ciclos las clases de $i$ módulo $d=\operatorname{mcd}(j,n)$: el subgrupo generado por $j$ en $\mathbb Z/n\mathbb Z$ es el de los múltiplos de $d$ ([Teorema 1.16](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-subgrupos-ciclico)). Hay $d$ ciclos. Una pintura queda fija si y solo si es constante en cada ciclo, lo que deja $k$ opciones por ciclo. Se aplica [Teorema 5.6](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-burnside). $\blacksquare$

∎

**Ejemplo 5.8** (130 collares). Con $n=6$ y $k=3$ los giros $\rho^0,\dots,\rho^5$ fijan $3^6,3^1,3^2,3^3,3^2,3^1$ pinturas, es decir, $729,3,9,27,9,3$. La suma es $780$ y $780/6=130$ collares. Con $n=4$ y $k=2$: $\frac14(16+2+4+2)=6$, las seis familias de pinturas de la figura de las dieciséis pinturas.

*Diagrama: **Burnside en una tabla.** Para cada uno de los seis giros de un collar de 6 cuentas, el número de ciclos, las pinturas que fija con tres colores y el total que da $130$ collares.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-6))

Los mismos puntos fijos sirven para cualquier objeto con simetrías. Para pintar las seis caras de un cubo con $k$ colores, salvo girar el cubo, hay que contar los ciclos que cada giro hace sobre las caras (la figura de los 24 giros): la identidad tiene $6$, un giro de $90^\circ$ por un eje de caras $3$ (dos caras fijas y un ciclo de cuatro), uno de $180^\circ$ por un eje de caras $4$, uno de $120^\circ$ por un eje de vértices $2$ y uno de $180^\circ$ por un eje de aristas $3$. Con dos colores,

$$
\tfrac1{24}\bigl(2^6+6\cdot2^3+3\cdot2^4+8\cdot2^2+6\cdot2^3\bigr)=\tfrac{240}{24}=10.
$$

Hay $10$ cubos distintos de dos colores.

> **Laboratorio interactivo: Collares distintos: colorea las cuentas de un collar y mira qué coloraciones son la misma al girarlo; compara con Burnside**
>
> Elige el número de cuentas y de colores y pinta las cuentas. Se muestran los giros de tu collar, cuántos collares distintos hay contados por fuerza bruta y por la fórmula de Burnside.
>
> Cada pintura de arriba es un punto del conjunto X de las k^n pinturas; los giros son el grupo que actúa. Las pinturas sin atenuar son la órbita de tu collar.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-1

### Práctica (en la terminal): Collares: fuerza bruta contra Burnside

Vas a contar los collares de $n$ cuentas y $k$ colores de dos maneras: generando todas las pinturas y quedándote con una por órbita, y con la fórmula de Burnside. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `collares.py` dentro de `algebra-abstracta`. SymPy numera las posiciones desde 0, no desde 1.

```
"""Collares de n cuentas y k colores: fuerza bruta contra el lema de Burnside.

Uso: python collares.py
"""
from itertools import product
from math import gcd

from sympy.combinatorics.named_groups import CyclicGroup

def canon(c):
    """El representante de la órbita: la menor de todas las rotaciones."""
    return min(c[i:] + c[:i] for i in range(len(c)))

def fuerza_bruta(n, k):
    return len({canon(c) for c in product(range(k), repeat=n)})

def burnside(n, k):
    fijos = [k ** gcd(j, n) for j in range(n)]
    return fijos, sum(fijos) // n

for n, k in [(4, 2), (5, 3), (6, 3), (8, 4)]:
    fijos, b = burnside(n, k)
    print(f"n={n} k={k}: fuerza bruta {fuerza_bruta(n, k)}, Burnside {b}, puntos fijos {fijos}")

# Los ciclos de cada rotación (SymPy numera las posiciones desde 0)
g = CyclicGroup(6).generators[0]
for j in range(6):
    print(f"giro {j}: {(g**j).cyclic_form}  ciclos con los puntos fijos: {(g**j).cycles}  gcd({j}, 6) = {gcd(j, 6)}")
```

2. Córrelo:

```
# Windows
python collares.py

# macOS y Linux
python3 collares.py
```

En esta máquina, la salida fue:

```
n=4 k=2: fuerza bruta 6, Burnside 6, puntos fijos [16, 2, 4, 2]
n=5 k=3: fuerza bruta 51, Burnside 51, puntos fijos [243, 3, 3, 3, 3]
n=6 k=3: fuerza bruta 130, Burnside 130, puntos fijos [729, 3, 9, 27, 9, 3]
n=8 k=4: fuerza bruta 8230, Burnside 8230, puntos fijos [65536, 4, 16, 4, 256, 4, 16, 4]
giro 0: []  ciclos con los puntos fijos: 6  gcd(0, 6) = 6
giro 1: [[0, 1, 2, 3, 4, 5]]  ciclos con los puntos fijos: 1  gcd(1, 6) = 1
giro 2: [[0, 2, 4], [1, 3, 5]]  ciclos con los puntos fijos: 2  gcd(2, 6) = 2
giro 3: [[0, 3], [1, 4], [2, 5]]  ciclos con los puntos fijos: 3  gcd(3, 6) = 3
giro 4: [[0, 4, 2], [1, 5, 3]]  ciclos con los puntos fijos: 2  gcd(4, 6) = 2
giro 5: [[0, 5, 4, 3, 2, 1]]  ciclos con los puntos fijos: 1  gcd(5, 6) = 1
```

**Qué observar:** los dos métodos dan lo mismo en los cuatro casos, y para $n=6$, $k=3$ ambos dan $130$. La fuerza bruta recorre $3^6=729$ pinturas (o $4^8=65\,536$ en el último caso); Burnside solo suma seis potencias. La última parte muestra por qué: el giro $j$ tiene $\operatorname{mcd}(j,6)$ ciclos y fija $3^{\operatorname{mcd}(j,6)}$ pinturas. Para contar pulseras (*bracelets*: collares que además se pueden voltear), se agregan los reflejos al grupo y se divide entre $2n$.

En una pulsera el grupo pasa de los giros a $D_n$ (los giros y los reflejos) y se pierde el atajo de $\operatorname{mcd}$. La versión con pesos, que cuenta por colores usados, es el teorema de Pólya con el **índice de ciclos** (*cycle index*); ambos viven en [Combinatoria algebraica](https://aaramirez.github.io/mate-combinatoria-algebraica/temario.html).

## La ecuación de clases y el centro de un p-grupo

Hay una acción que todo grupo tiene: la conjugación sobre sí mismo ([capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)). Sus órbitas son las **clases de conjugación** (*conjugacy classes*) $\operatorname{cl}(x)=\{gxg^{-1}: g\in G\}$; el estabilizador de $x$ es el **centralizador** (*centralizer*) $C_G(x)=\{g: gx=xg\}$; y los puntos que quedan fijos por todo el grupo son los que conmutan con todos: el **centro** (*center*) $Z(G)$. Con [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador) sale de inmediato que $|\operatorname{cl}(x)|=[G:C_G(x)]$, y que las clases de tamaño $1$ son los elementos centrales. Sumar los tamaños de todas las clases da la **ecuación de clases** (*class equation*).

**Teorema 5.9** (ecuación de clases). Sea $G$ un grupo finito y $x_1,\dots,x_m$ un representante de cada clase de conjugación con más de un elemento. Entonces

$$
|G|=|Z(G)|+\sum_{i=1}^m[G:C_G(x_i)],\tag{5.4}
$$

y cada índice $[G:C_G(x_i)]$ es mayor que $1$ y divide a $|G|$.

**Demostración · [Teorema 5.9](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-ecuacion-clases).** Las clases de conjugación son las órbitas de la conjugación y parten $G$ ([Proposición 5.4](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-particion)). Las de un solo elemento son los $x$ con $gxg^{-1}=x$ para todo $g$, es decir, $Z(G)$. Cada una de las otras tiene $[G:C_G(x_i)]$ elementos por órbita-estabilizador, un número mayor que $1$ que divide a $|G|$ por Lagrange. Se suman los tamaños. $\blacksquare$

∎

En $D_4$: el centro es $\{e,r^2\}$ y las otras clases son $\{r,r^3\}$, $\{s,r^2s\}$ y $\{rs,r^3s\}$; la ecuación es $8=2+2+2+2$, o separando el centro, $8=1+1+2+2+2$. En $S_3$ las clases son $\{e\}$, los dos $3$-ciclos y las tres transposiciones: $6=1+2+3$. En $A_4$: $12=1+3+4+4$. En $S_4$: $24=1+3+6+6+8$.

*Diagrama: **La ecuación de clases en cuatro grupos.** Cada barra es el grupo y cada bloque, una clase de conjugación. Los bloques de tamaño $1$ (en verde) son el centro.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-7))

> **Laboratorio interactivo: La ecuación de clases: parte un grupo pequeño en clases de conjugación y mira los tamaños sumar el orden del grupo**
>
> Elige un grupo de permutaciones. El laboratorio calcula sus clases de conjugación, el centro y el centralizador de cada clase, y comprueba que $|G|=|Z(G)|+\sum[G:C_G(x_i)]$.
>
> Toca un bloque para ver los elementos de esa clase, su representante y su centralizador. Las permutaciones se componen de derecha a izquierda; D₄ usa los nombres r y s del capítulo 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-4

La ecuación tiene una consecuencia fuerte cuando el orden del grupo es potencia de un primo. Un grupo así se llama **$p$-grupo** (*$p$-group*). Primero un lema sobre acciones.

**Lema 5.10** (puntos fijos de un p-grupo). Si un $p$-grupo $P$ actúa sobre un conjunto finito $X$ y $X^P=\{x: g\cdot x=x\ \forall g\}$ es el conjunto de puntos que ningún elemento mueve, entonces $|X|\equiv|X^P|\pmod p$.

**Demostración · [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo).** Por [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador) el tamaño de cada órbita divide a $|P|=p^n$, así que es $1$ o múltiplo de $p$. Las órbitas de tamaño $1$ son los puntos de $X^P$. Sumando todas las órbitas, $|X|=|X^P|+(\text{múltiplo de }p)$. $\blacksquare$

∎

**Teorema 5.11** (el centro de un p-grupo). Si $|G|=p^n$ con $n\ge1$, entonces $p$ divide a $|Z(G)|$; en particular $Z(G)\ne\{e\}$.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-p-grupo).** Se aplica [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo) a $G$ actuando sobre sí mismo por conjugación: el conjunto de puntos fijos es $Z(G)$ y $|G|\equiv|Z(G)|\pmod p$. Como $p\mid|G|$, también $p\mid|Z(G)|$, y $|Z(G)|\ge1$ porque $e$ es central; luego $|Z(G)|\ge p$. $\blacksquare$

∎

**Corolario 5.12** (orden p²). Todo grupo de orden $p^2$ es abeliano.

**Demostración · [Corolario 5.12](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-p2).** Por [Teorema 5.11](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-p-grupo), $|Z(G)|$ es $p$ o $p^2$. Si fuera $p$, el cociente $G/Z(G)$ tendría orden $p$ y sería cíclico ([Corolario 2.6](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-primo)). Por [Ejercicio 2.7](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-ejr-7), un grupo cuyo cociente por el centro es cíclico es abeliano, así que $G$ sería abeliano y $Z(G)=G$, contradicción. Por tanto $|Z(G)|=p^2$, es decir, $Z(G)=G$ y $G$ es abeliano. $\blacksquare$

∎

*Diagrama: **Por qué un p-grupo tiene centro.** De la conjugación a la ecuación de clases y de ahí a que $p$ divida al centro.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-8))

La misma técnica prueba que, si un primo divide al orden, hay un elemento de ese orden.

**Teorema 5.13** (Cauchy). Si $p$ es un primo que divide a $|G|$, $G$ tiene un elemento de orden $p$.

La idea es de James McKay: se hace actuar $\mathbb Z/p\mathbb Z$ por desplazamiento sobre las $p$-tuplas de producto $e$ y se cuentan sus puntos fijos con el lema.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-cauchy).** Sea $X=\{(g_1,\dots,g_p)\in G^p: g_1g_2\cdots g_p=e\}$. Las primeras $p-1$ entradas son libres y la última queda determinada, así que $|X|=|G|^{p-1}$, múltiplo de $p$. El desplazamiento $(g_1,\dots,g_p)\mapsto(g_2,\dots,g_p,g_1)$ deja a $X$ en sí mismo, porque $g_2\cdots g_pg_1=g_1^{-1}(g_1\cdots g_p)g_1=e$, y es una acción de $\mathbb Z/p\mathbb Z$. Por [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo), el número de puntos fijos es congruente con $|X|$ módulo $p$, o sea múltiplo de $p$. Un punto fijo es una tupla constante $(g,\dots,g)$ con $g^p=e$, y $(e,\dots,e)$ es uno. Como el número de puntos fijos es un múltiplo de $p$ que es al menos $1$, es al menos $p\ge2$: hay $g\ne e$ con $g^p=e$, y su orden divide a $p$ sin ser $1$, luego es $p$. $\blacksquare$

∎

## Los teoremas de Sylow: enunciados y usos

El teorema de Lagrange dice que el orden de un subgrupo *divide* al del grupo, pero no dice si existe. Cauchy da subgrupos de orden primo. Sylow (1872) da el subgrupo más grande posible de cada primo.

**Definición 5.14** (subgrupo de Sylow). Si $|G|=p^am$ con $p$ primo y $p\nmid m$, un **$p$-subgrupo de Sylow** (*Sylow $p$-subgroup*) es un subgrupo de orden $p^a$. Se escribe $n_p$ el número de $p$-subgrupos de Sylow de $G$.

**Teorema 5.15** (teoremas de Sylow). Sea $G$ finito con $|G|=p^am$, $p\nmid m$. Entonces: (a) existe un $p$-subgrupo de Sylow; (b) todos los $p$-subgrupos de Sylow son conjugados entre sí, y todo $p$-subgrupo está contenido en uno; (c) $n_p\equiv1\pmod p$ y $n_p$ divide a $m$. En particular, $n_p=1$ si y solo si el $p$-subgrupo de Sylow es normal.

La demostración completa es de un curso de teoría de grupos; la idea usa justo lo de este capítulo. Para (a) se hace inducción sobre $|G|$ con la ecuación de clases: si $p\nmid|Z(G)|$, algún índice $[G:C_G(x_i)]$ no es múltiplo de $p$, y entonces $C_G(x_i)$, un grupo menor, contiene un subgrupo de orden $p^a$; si $p\mid|Z(G)|$, Cauchy da un subgrupo normal $N$ de orden $p$, se toma un subgrupo de Sylow de $G/N$ y se levanta. Para (b) y (c) se hace actuar un $p$-subgrupo de Sylow $P$ por conjugación sobre el conjunto de todos ellos: por [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo), el número de puntos fijos es congruente con $n_p$ módulo $p$, y el único punto fijo es el propio $P$.

*Diagrama: **Sylow como filtro.** Para un orden dado, $n_p$ debe dividir a $m$ y ser $1$ módulo $p$; en cada caso se muestran las opciones y los grupos conocidos que las realizan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-9))

Los usos son del tipo «el orden obliga»:

**Ejemplo 5.16** (todo grupo de orden 15 es cíclico). Sea $|G|=15=3\cdot5$. Entonces $n_5$ divide a $3$ y es $1$ módulo $5$: $n_5=1$. Y $n_3$ divide a $5$ y es $1$ módulo $3$; como $5\equiv2$, $n_3=1$. Los dos subgrupos de Sylow, $P$ de orden $5$ y $Q$ de orden $3$, son normales y se cortan solo en $e$. Para $a\in P$, $b\in Q$, el conmutador $aba^{-1}b^{-1}$ está en $P\cap Q=\{e\}$, así que $G=PQ\cong\mathbb Z/5\mathbb Z\times\mathbb Z/3\mathbb Z\cong\mathbb Z/15\mathbb Z$ (teorema chino del resto, [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)).

**Ejemplo 5.17** (un grupo de orden 12 siempre tiene un Sylow normal). Si $|G|=12=2^2\cdot3$: $n_3\in\{1,4\}$ y $n_2\in\{1,3\}$. Supón $n_3=4$. Los cuatro subgrupos de orden $3$ se cortan de a dos en $\{e\}$, así que aportan $4\cdot2=8$ elementos de orden $3$. Quedan $12-8=4$ elementos, que deben formar el único $2$-subgrupo de Sylow: $n_2=1$. Entonces o $n_3=1$ o $n_2=1$, y $G$ tiene un subgrupo normal propio. Ejemplos: $A_4$ tiene $n_3=4$ y $n_2=1$ (el normal es $V_4$); $D_6$ tiene $n_3=1$ y $n_2=3$.

Un grupo es **simple** (*simple group*) si $G\ne\{e\}$ y sus únicos subgrupos normales son $\{e\}$ y $G$; no se puede «partir» en un cociente más chico. Los $\mathbb Z/p\mathbb Z$ con $p$ primo son simples (no tienen más subgrupos, [Corolario 2.6](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-primo)). Para probar que un grupo **no** es simple basta mostrar un subgrupo normal propio, uno que no sea $\{e\}$ ni $G$, y Sylow suele darlo: es lo que hizo el ejemplo del orden $12$.

Hay un uso que reaparece en el [capítulo 14](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html): el grupo $A_5$, de orden $60$, tiene $n_5\in\{1,6\}$, y en realidad son $6$, que dan $6\cdot4=24$ elementos de orden $5$ (los $5$-ciclos). Sylow no resuelve nada solo, pero siempre limita las opciones.

> **Laboratorio interactivo: Sylow como calculadora: elige el orden de un grupo y mira las opciones posibles para el número de p-subgrupos de Sylow**
>
> Escribe un orden $n$. El laboratorio lo factoriza, lista para cada primo las opciones de $n_p$ que permiten los teoremas de Sylow y comprueba si una elección cabe: los subgrupos de orden primo se cortan solo en $e$, así que contar sus elementos puede ser imposible.
>
> Para cada primo, n_p divide a m y es 1 módulo p. Elige un valor de n_p por primo y mira si los elementos que obliga a contar caben en un grupo de orden n.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-5

> **En la práctica.** **Grupos de automorfismos en la práctica.** Un grafo (una red social, una molécula, un circuito) tiene un grupo de simetrías: las permutaciones de sus vértices que respetan las aristas. Los programas **nauty** y **Traces**, de Brendan McKay y Adolfo Piperno, calculan ese grupo y una *etiqueta canónica* (*canonical label*) del grafo: dos grafos son isomorfos si y solo si tienen la misma etiqueta. Bajo el capó es este capítulo: las órbitas de los vértices dicen cuáles son indistinguibles y, por órbita-estabilizador, el orden del grupo es el producto de los tamaños de las órbitas a lo largo de una cadena de estabilizadores, sin listar ninguna simetría. En Python hay un envoltorio, `pynauty`.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Comprueba que $g\cdot x=gxg^{-1}$ es una acción de $G$ sobre $G$ y que el núcleo de la acción es $Z(G)$.

**Pista.** Para la segunda propiedad, calcula $g\cdot(h\cdot x)$. El núcleo son los $g$ que fijan todos los $x$.

**Solución.** $e\cdot x=x$ y $g\cdot(h\cdot x)=g(hxh^{-1})g^{-1}=(gh)x(gh)^{-1}=(gh)\cdot x$. Un $g$ actúa trivialmente si $gxg^{-1}=x$, es decir $gx=xg$, para todo $x$: eso es $g\in Z(G)$.

**Ejercicio 5.2** ★☆☆. $S_3$ actúa sobre $\{1,2,3\}$. Halla la órbita y el estabilizador de $1$ y comprueba [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador).

**Pista.** El estabilizador son las permutaciones que dejan fijo el $1$.

**Solución.** La órbita es $\{1,2,3\}$ (hay una transposición que lleva $1$ a cada otro punto), de tamaño $3$. El estabilizador es $\{\mathrm{id},(2\ 3)\}$, de tamaño $2$. Y $3\cdot2=6=|S_3|$.

**Ejercicio 5.3** ★★☆. Calcula con [Proposición 5.7](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-gcd) los collares de $5$ cuentas con $3$ colores, y los de $6$ cuentas con $2$ colores.

**Pista.** Para $n=5$, $\operatorname{mcd}(j,5)=1$ si $j\ne0$. Para $n=6$ usa los mcd de la tabla de la sección.

**Solución.** Para $n=5$, $k=3$: $\frac15(3^5+4\cdot3)=\frac{255}5=51$. Para $n=6$, $k=2$: $\frac16(2^6+2+2^2+2^3+2^2+2)=\frac{84}6=14$.

**Ejercicio 5.4** ★★☆. ¿De cuántas maneras se pintan las seis caras de un cubo con $3$ colores, si dos pinturas que se obtienen girando el cubo son la misma?

**Pista.** Usa los ciclos sobre las caras de la figura de los 24 giros: $6,3,4,2,3$ ciclos, con $1,6,3,8,6$ giros.

**Solución.** $\frac1{24}(3^6+6\cdot3^3+3\cdot3^4+8\cdot3^2+6\cdot3^3)=\frac{729+162+243+72+162}{24}=\frac{1368}{24}=57$.

**Ejercicio 5.5** ★★☆. Halla las clases de conjugación de $D_5$ (orden $10$, con $r$ de orden $5$) y comprueba la ecuación de clases.

**Pista.** $sr^ks^{-1}=r^{-k}$, así que $r^k$ y $r^{-k}$ son conjugados. Los cinco reflejos están todos en una clase, porque $5$ es impar.

**Solución.** Las clases son $\{e\}$, $\{r,r^4\}$, $\{r^2,r^3\}$ y los cinco reflejos. El centro es $\{e\}$ y $10=1+2+2+5$. Cada tamaño divide a $10$.

**Ejercicio 5.6** ★★☆. Cuenta con Burnside las pinturas de los vértices de un cuadrado con $2$ colores, salvo las ocho simetrías de $D_4$, y compara con las seis salvo giros.

**Pista.** Cuenta los ciclos de cada simetría sobre los vértices: $e$, $4$; $r$ y $r^3$, $1$; $r^2$, $2$; los reflejos por diagonales, $3$; los otros dos reflejos, $2$.

**Solución.** $\frac18(2^4+2+2^2+2+2^2+2^3+2^2+2^3)=\frac{48}8=6$. Con $D_4$ hay también $6$: cada órbita de los giros ya contiene los reflejos de sus pinturas.

**Ejercicio 5.7** ★★★. Demuestra que un grupo de orden $56$ no es simple.

**Pista.** $56=2^3\cdot7$. Mira $n_7$ y cuenta los elementos de orden $7$ si $n_7\ne1$.

**Solución.** $n_7$ divide a $8$ y es $1$ módulo $7$: $n_7\in\{1,8\}$. Si $n_7=1$, el subgrupo de orden $7$ es normal y propio. Si $n_7=8$, los ocho subgrupos de orden $7$ se cortan de a dos en $\{e\}$ y aportan $8\cdot6=48$ elementos de orden $7$. Quedan $56-48=8$ elementos, que deben formar el único $2$-subgrupo de Sylow (de orden $8$): $n_2=1$, un subgrupo normal propio. En ambos casos $G$ no es simple.

**Ejercicio 5.8** ★★★. Con $p$ primo, demuestra que hay $\frac1p(k^p+(p-1)k)$ collares de $p$ cuentas con $k$ colores y deduce el pequeño teorema de Fermat: $p\mid k^p-k$.

**Pista.** $\operatorname{mcd}(j,p)=1$ para $0<j<p$. El número de collares es un entero.

**Solución.** Por [Proposición 5.7](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-gcd), $\frac1p(k^p+(p-1)k)$. Es un entero, así que $p\mid k^p+(p-1)k=(k^p-k)+pk$, y por tanto $p\mid k^p-k$. Es una prueba distinta de la de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html) (permutación de restos) y de la del capítulo 2 (Lagrange).

## Con la IA

### Prompt para la IA: Burnside paso a paso

```
Quiero contar cuántas maneras hay de pintar las aristas de un tetraedro con dos colores, salvo girar el tetraedro. No me des la respuesta: dime qué grupo actúa y sobre qué conjunto, y guíame a calcular los puntos fijos de cada tipo de giro, uno por uno. Al final dime el resultado para que lo compare con el mío y, si no coincide, ayúdame a encontrar el giro mal contado.
```

### Prompt para la IA: Sylow con un orden mío

```
Elige un orden $n$ entre $30$ y $100$ que no sea potencia de primo y dame, sin resolverlo, el problema «demuestra que un grupo de orden $n$ no es simple». Guíame con preguntas: qué dicen los teoremas de Sylow para cada primo, qué pasa si todos los $n_p$ son mayores que $1$ y cuántos elementos se cuentan. Después revisa si olvidé algún caso.
```

## La idea clave

El tamaño de una órbita por el de su estabilizador es el orden del grupo.

## Pruébate

### Pruébate

- **¿Qué es una acción de un grupo sobre un conjunto?**
  Respuesta: Una regla $g\cdot x$ con $e\cdot x=x$ y $g\cdot(h\cdot x)=(gh)\cdot x$; equivale a un homomorfismo de $G$ en las permutaciones de $X$.
- **¿Qué son la órbita y el estabilizador de $x$?**
  Respuesta: La órbita son los puntos adonde $G$ lleva a $x$; el estabilizador, los elementos que lo dejan fijo (un subgrupo).
- **¿Cuál es la relación entre sus tamaños?**
  Respuesta: $|G|=|G\cdot x|\,|G_x|$.
- **¿Qué dice el lema de Burnside?**
  Respuesta: El número de órbitas es el promedio, sobre $g\in G$, de los puntos fijos de $g$.
- **¿Cuántos collares de $6$ cuentas y $3$ colores hay?**
  Respuesta: $130$, porque $\frac16(3^6+3+3^2+3^3+3^2+3)=130$.
- **¿Qué dice la ecuación de clases?**
  Respuesta: $|G|=|Z(G)|+\sum[G:C_G(x_i)]$, con un representante de cada clase de más de un elemento.
- **¿Qué se concluye si $|G|=p^n$?**
  Respuesta: Que $p$ divide a $|Z(G)|$, así que el centro no es trivial.
- **¿Qué restricciones pone Sylow a $n_p$?**
  Respuesta: $n_p\equiv1\pmod p$ y $n_p$ divide a $m$, el cofactor de $p^a$ en $|G|$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el índice de ciclos de un grupo de permutaciones y cómo el teorema de Pólya cuenta coloraciones con una cantidad dada de cada color?
   Pista: busca «Pólya enumeration theorem cycle index».
2. ¿Qué son los grupos cristalográficos (los 17 del plano y los 230 del espacio) y cómo se usan acciones de grupos para clasificar cristales y papeles tapiz?
   Pista: busca «wallpaper group crystallographic group classification».
3. ¿Qué es el normalizador $N_G(H)$ de un subgrupo y por qué $n_p=[G:N_G(P)]$?
   Pista: busca «normalizer of a subgroup Sylow».
4. ¿Por qué el lema de Burnside se llama a veces lema de Cauchy–Frobenius, y de quién es en realidad?
   Pista: busca «Burnside lemma Cauchy Frobenius history».
5. ¿Qué es un grupo de Frobenius, una acción transitiva en la que ningún elemento distinto de la identidad fija más de un punto, y qué dice el teorema de Frobenius sobre su núcleo?
   Pista: busca «Frobenius group Frobenius kernel theorem».

## Para saber más

### Para saber más

- [Group action](https://en.wikipedia.org/wiki/Group_action) · definiciones, ejemplos y el teorema órbita-estabilizador, en inglés
- [Burnside's lemma](https://en.wikipedia.org/wiki/Burnside%27s_lemma) · enunciado, demostración y ejemplos con collares y cubos, en inglés
- [Sylow theorems](https://en.wikipedia.org/wiki/Sylow_theorems) · enunciados, demostraciones y aplicaciones, en inglés
- [Conjugacy class](https://en.wikipedia.org/wiki/Conjugacy_class) · clases de conjugación, ecuación de clases y su uso en los p-grupos, en inglés
- [nauty y Traces](https://pallini.di.uniroma1.it/) · el programa y la documentación del grupo de automorfismos de grafos, en inglés
- [Grupos de permutaciones en SymPy](https://docs.sympy.org/latest/modules/combinatorics/perm_groups.html) · PermutationGroup, órbitas, estabilizadores y subgrupos de Sylow, en inglés
