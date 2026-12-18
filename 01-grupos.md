---
titulo: "Grupos, subgrupos y grupos cíclicos"
curso: "Álgebra abstracta"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/mate-algebra/01-grupos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Grupos, subgrupos y grupos cíclicos

*Gira un cuadrado de cartón 90 grados, o dale la vuelta: cabe en el mismo hueco. Hay ocho maneras de hacerlo, y se pueden encadenar, no hacer nada o deshacer la última. Esas tres propiedades, dichas con cuidado, son la definición de grupo, la estructura que aparece en las simetrías, en el reloj, en las matrices invertibles y en las barajadas de un mazo. Este capítulo parte del cuadrado, extrae los axiomas, prueba lo que se deduce de ellos y estudia los grupos más sencillos: los que se generan con un solo elemento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/01-grupos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Las simetrías del cuadrado: girar y reflejar

Toma un cuadrado de cartón y apóyalo en un hueco que tiene justo su forma. Escribe un 1 en la esquina superior derecha y sigue en sentido antihorario: 2, 3, 4. Dibuja además una F en el centro: es una marca sin simetría, para notar cuándo el cuadrado se ha reflejado y no solo girado. Una **simetría** (*symmetry*) del cuadrado es cualquier manera de levantarlo y volver a ponerlo en el hueco: el cuadrado ocupa el mismo lugar aunque los números hayan cambiado de esquina.

Hay exactamente ocho. El vértice 1 puede ir a cualquiera de las 4 esquinas, y entonces el 2 solo puede quedar en una de las dos contiguas (los vecinos tienen que seguir siendo vecinos): $4\times2=8$. Cuatro son giros: $e$ (no hacer nada), $r$ (un giro de $90^\circ$ antihorario), $r^2$ y $r^3$. Las otras cuatro son reflejos: $s$ (en el eje horizontal), $rs$ (en la diagonal que pasa por los vértices 1 y 3), $r^2s$ (en el eje vertical) y $r^3s$ (en la diagonal que pasa por 2 y 4).

*Diagrama: **Los ocho movimientos.** Cuatro giros (fila de arriba) y cuatro reflejos (fila de abajo, con su eje punteado). Debajo de cada uno, su nombre y su permutación de los vértices.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-1))

Dos símbolos bastan para escribirlas todas: $r$ y $s$. Aquí hay una convención que dura todo el curso: **se compone de derecha a izquierda**, igual que las funciones. Así, $rs$ significa «primero $s$, después $r$».

> **Laboratorio interactivo: El cuadrado que se mueve: aplica giros y reflexiones, compón dos y mira cuál de las ocho simetrías resulta**
>
> Elige la primera y la segunda simetría. El laboratorio dibuja el cuadrado después de cada una, dice cuál de las ocho es el resultado y qué pasa si se invierte el orden.
>
> Elige la primera y la segunda simetría con los botones: el cuadrado del centro muestra lo que hace la primera y el de la derecha lo que hacen las dos. «Intercambiar el orden» prueba la composición al revés: si el resultado cambia, esas dos simetrías no conmutan.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-1

**Ejemplo 1.1** (rs y sr). Se sigue cada vértice. Para $rs$: $s$ manda $1\mapsto4$ y después $r$ manda $4\mapsto1$, así que el 1 queda quieto; $2\mapsto3\mapsto4$; $3\mapsto2\mapsto3$; $4\mapsto1\mapsto2$. El resultado es el reflejo $(2\ 4)$, el de la diagonal que pasa por 1 y 3. Para $sr$, el orden contrario: $1\mapsto2\mapsto3$, $3\mapsto4\mapsto1$, $2\mapsto3\mapsto2$ y $4\mapsto1\mapsto4$, que es $(1\ 3)=r^3s$. Entonces $rs\neq sr$.

*Diagrama: **El orden importa.** Los mismos dos movimientos en orden distinto dan reflejos distintos: $rs=(2\ 4)$ y $sr=(1\ 3)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-2))

Mira lo que ya se cumple sin haber dicho nada más. Dos simetrías compuestas dan otra de las ocho; hay una que no mueve nada, $e$; y cada una se deshace con otra ($r$ con $r^3$, y cada reflejo consigo mismo). En cambio, no se cumple que el orden no importe. Las relaciones $r^4=s^2=e$ y $sr=r^{-1}s=r^3s$ lo resumen todo: cualquier producto de $r$ y $s$ se reduce a una de las ocho formas $r^ks^j$.

Este conjunto de ocho simetrías con la composición se llama aquí $D_4$, el **grupo diedral** (*dihedral group*) del cuadrado. En general $D_n$ es el grupo de simetrías de un polígono regular de $n$ lados y tiene $2n$ elementos. Muchos libros lo llaman $D_{2n}$ y en ese caso el cuadrado sería $D_8$; aquí el subíndice cuenta los lados.

## Los axiomas de grupo y primeras consecuencias

El cuadrado no es especial: en las simetrías de un triángulo, en las horas de un reloj o en las matrices invertibles se cumplen las mismas propiedades. Para hablar de todos a la vez, hay que decir qué se necesita y nada más.

**Definición 1.2** (operación binaria). Una **operación binaria** (*binary operation*) en un conjunto $G$ es una regla que a cada par ordenado $(a,b)$ de elementos de $G$ le asigna un elemento $ab$ de $G$. Que el resultado esté otra vez en $G$ se llama **clausura** (*closure*) o cierre.

**Definición 1.3** (grupo). Un **grupo** (*group*) es un conjunto $G$ con una operación binaria que cumple:

1. **Asociatividad** (*associativity*): $(ab)c=a(bc)$ para todos $a,b,c\in G$.
2. **Neutro** (*identity element*): existe $e\in G$ con $ea=ae=a$ para todo $a\in G$.
3. **Inversos** (*inverse*): para cada $a\in G$ existe $a^{-1}\in G$ con $aa^{-1}=a^{-1}a=e$.

**Definición 1.4** (grupo abeliano). Un grupo es **abeliano** o conmutativo (*abelian group*, por Niels Henrik Abel) si además $ab=ba$ para todos $a,b$.

$D_4$ es un grupo no abeliano: $rs\ne sr$. Cuando la operación es una suma se escribe $a+b$, el neutro es $0$ y el inverso es $-a$; en ese caso $ka$ hace el papel de $a^k$. Los grupos aditivos son casi siempre abelianos.

Los tres axiomas parecen poco, pero alcanzan para que el cálculo con grupos funcione como el de siempre, con una excepción: no se puede cambiar el orden de los factores.

**Teorema 1.5** (primeras consecuencias). En un grupo $G$:

1. El neutro es único.
2. Cada elemento tiene un único inverso.
3. $(a^{-1})^{-1}=a$ y $(ab)^{-1}=b^{-1}a^{-1}$.
4. **Cancelación:** si $ab=ac$ entonces $b=c$; si $ba=ca$ entonces $b=c$.
5. Para $a,b\in G$, la ecuación $ax=b$ tiene una única solución, $x=a^{-1}b$ (y $xa=b$ tiene la suya, $x=ba^{-1}$).

La idea es siempre la misma: si dos objetos cumplen la misma propiedad, se comparan con un tercero. La regla $(ab)^{-1}=b^{-1}a^{-1}$ es la de los calcetines y los zapatos: te pones primero el calcetín y luego el zapato, y para deshacerlo se saca primero el zapato.

**Demostración · [Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias).** (1) Si $e$ y $e'$ son neutros, $e=ee'=e'$. (2) Si $b$ y $c$ son inversos de $a$, entonces $b=be=b(ac)=(ba)c=ec=c$. (3) La igualdad $a^{-1}a=aa^{-1}=e$ dice que $a$ es un inverso de $a^{-1}$, y por (2) es el único. Además $(ab)(b^{-1}a^{-1})=a(bb^{-1})a^{-1}=aa^{-1}=e$, y de la misma manera $(b^{-1}a^{-1})(ab)=e$: por (2), $b^{-1}a^{-1}$ es el inverso de $ab$. (4) Si $ab=ac$, se multiplica por $a^{-1}$ a la izquierda: $b=a^{-1}(ab)=a^{-1}(ac)=c$; el otro caso es simétrico. (5) $a(a^{-1}b)=b$, así que $x=a^{-1}b$ es solución; si $ax=b$ también, $ax=a(a^{-1}b)$ y la cancelación da $x=a^{-1}b$. $\blacksquare$

∎

**Ejemplo 1.6** (resolver una ecuación en D₄). ¿Qué simetría $x$ cumple $rx=s$? Por el punto 5, $x=r^{-1}s=r^3s$, y se comprueba con la figura: primero el reflejo $r^3s=(1\ 3)$ y después el giro $r$ dan $(1\ 4)(2\ 3)=s$. Es la misma idea que despejar en $\mathbb R$, pero hay que multiplicar por $r^{-1}$ *por la izquierda* y el resultado es $r^{-1}s$, no $sr^{-1}$ (que valdría $rs$).

*Diagrama: **Los axiomas con el cuadrado.** Cada axioma con su ejemplo en $D_4$, y lo que no se pide: que $ab=ba$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-3))

Un conjunto con una operación puede fallar de varias maneras. La resta de enteros no es asociativa ($(5-3)-2=0$ pero $5-(3-2)=4$) y no tiene neutro; el producto de $\mathbb Z/6\mathbb Z$ tiene neutro (el 1) pero el 2 no tiene inverso, porque $2b$ nunca vale 1 módulo 6. El laboratorio prueba los axiomas en varios casos y muestra el cálculo que rompe el que falla.

> **Laboratorio interactivo: ¿Es grupo? Elige un conjunto y una operación (la resta en Z, el producto en Z/6Z) y mira al laboratorio encontrar el axioma que falla**
>
> Elige una estructura de la lista. El laboratorio prueba clausura, asociatividad, neutro e inversos y, si uno falla, muestra el cálculo concreto que lo rompe.
>
> Elige una estructura. El laboratorio prueba los cuatro axiomas con todos los elementos del conjunto (o, si es infinito, con los de una ventana) y cuando uno falla muestra el cálculo que lo rompe.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-3

## Ejemplos: enteros, enteros módulo n, matrices invertibles, permutaciones

**Los enteros.** $(\mathbb Z,+)$ es un grupo abeliano infinito: el neutro es $0$ y el inverso de $a$ es $-a$. Los naturales $0,1,2,\dots$ con la suma no lo son: el 1 no tiene inverso.

**Los enteros módulo $n$.** Piensa en un reloj de $n$ horas. Sus elementos son $0,1,\dots,n-1$ y la suma es «sumar y volver al principio si te pasas»: es el resto de dividir la suma entre $n$. Se escribe $\mathbb Z/n\mathbb Z$ (*integers modulo n*); la construcción formal con clases de congruencia está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html). Es un grupo abeliano de orden $n$ con neutro $0$ e inverso $-a=n-a$. En $\mathbb Z/12\mathbb Z$, $8+7=15=3$.

Es el mismo grupo que las rotaciones de un reloj: girar $k$ veces $360^\circ/n$ y volver a empezar. Las rotaciones de un polígono regular de $n$ lados se componen igual que las horas del reloj, y por eso se dirá que son «el mismo grupo» (el capítulo 3 precisa qué significa).

**Las unidades módulo $n$.** El producto no da grupo en todo $\mathbb Z/n\mathbb Z$, porque el $0$ no tiene inverso (ni el 2 en $\mathbb Z/6\mathbb Z$). Pero sí en las **unidades** (*units*) $(\mathbb Z/n\mathbb Z)^\times$: las clases $a$ cuyo máximo común divisor (mcd, *greatest common divisor*) con $n$ es 1, $\operatorname{mcd}(a,n)=1$. Tienen inverso por la identidad de Bézout ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)), y el producto de dos unidades es unidad porque $(ab)^{-1}=b^{-1}a^{-1}$. Por ejemplo $(\mathbb Z/8\mathbb Z)^\times=\{1,3,5,7\}$: $3\cdot3=5\cdot5=7\cdot7=1$ y $3\cdot5=7$. Su orden es $\varphi(n)$, donde $\varphi$ es la función de Euler (*Euler's totient function*), que cuenta los enteros de 1 a $n$ primos con $n$.

**El grupo de Klein** (*Klein four-group*)**.** $V_4=\{e,a,b,c\}$ tiene $a^2=b^2=c^2=e$ y el producto de dos distintos da el tercero. Es el grupo $\mathbb Z/2\mathbb Z\times\mathbb Z/2\mathbb Z$ (pares con suma por coordenadas, el **producto directo**, *direct product*), y tiene la misma estructura que $(\mathbb Z/8\mathbb Z)^\times$.

**Matrices invertibles.** Las matrices $n\times n$ invertibles con coeficientes reales y el producto forman el **grupo lineal** $GL_n(\mathbb R)$ (*general linear group*): el neutro es la identidad, el inverso es la matriz inversa y la clausura sale de $(AB)^{-1}=B^{-1}A^{-1}$. Las de determinante 1 forman $SL_n(\mathbb R)$ ([Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html): el determinante del producto es el producto de determinantes). Para $n\ge2$ no son abelianos:

$$
\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}1&0\\1&1\end{pmatrix}=\begin{pmatrix}2&1\\1&1\end{pmatrix}\neq\begin{pmatrix}1&1\\1&2\end{pmatrix}=\begin{pmatrix}1&0\\1&1\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix}.
$$

**Permutaciones.** Una permutación de $\{1,\dots,n\}$ es una biyección de ese conjunto en sí mismo. Con la composición forman el **grupo simétrico** $S_n$ (*symmetric group*), con $n!$ elementos; el [capítulo 4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html) lo estudia a fondo. En $S_3$, componiendo de derecha a izquierda, $(1\ 2)(2\ 3)=(1\ 2\ 3)$ pero $(2\ 3)(1\ 2)=(1\ 3\ 2)$: es no abeliano, y con seis elementos es el menor grupo no abeliano. El cubo de Rubik es también un grupo de permutaciones: los seis giros de cara generan un grupo con $43\,252\,003\,274\,489\,856\,000$ elementos.

*Diagrama: **Dónde viven los grupos.** Los ejemplos del capítulo según dos preguntas: finito o infinito, abeliano o no.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-4))

> **En la práctica.** **Cómo guarda un grupo una computadora.** Nadie lista los $4{,}3\times10^{19}$ elementos del grupo del cubo: el programa guarda solo los seis generadores. GAP (*Groups, Algorithms, Programming*), el sistema de álgebra computacional para grupos, y el módulo `sympy.combinatorics` describen un grupo de permutaciones con un conjunto pequeño de generadores y usan el algoritmo de Schreier-Sims, que construye una cadena de estabilizadores. Con ella se calcula el orden, se decide si una permutación pertenece al grupo y se listan elementos sin recorrerlo todo. En SymPy, `PermutationGroup(rubik_cube_generators()).order()` da el número de arriba en una fracción de segundo.

## La tabla de Cayley

Para un grupo finito hay una manera de ver toda la operación de un vistazo, igual que la tabla de multiplicar.

**Definición 1.7** (tabla de Cayley). La **tabla de Cayley** (*Cayley table*) de un grupo finito $G=\{g_1,\dots,g_n\}$ es la tabla de $n\times n$ cuya entrada en la fila $g_i$ y la columna $g_j$ es el producto $g_ig_j$.

La tabla de $\mathbb Z/4\mathbb Z$ y la de $V_4$ son los dos grupos de orden 4. Coloreadas, cada resultado con su color, se ve a simple vista que son distintas: en $\mathbb Z/4\mathbb Z$ la diagonal alterna $0,2,0,2$; en $V_4$ la diagonal es toda $e$.

*Diagrama: **Dos grupos de orden 4.** Las tablas de $\mathbb Z/4\mathbb Z$ y de $V_4$ con un color por elemento. Las dos son cuadrados latinos (*Latin squares*: cada elemento aparece una vez por fila y por columna) y simétricas, pero sus diagonales las distinguen.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-5))

**Proposición 1.8** (la tabla es un cuadrado latino). En la tabla de Cayley de un grupo cada elemento aparece exactamente una vez en cada fila y una vez en cada columna. El grupo es abeliano si y solo si la tabla es simétrica respecto de la diagonal.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-latino).** En la fila de $a$ aparece $b$ exactamente cuando $ax=b$ para alguna columna $x$, y por [Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias) esa ecuación tiene una única solución: $b$ aparece una vez. Con las columnas es igual, con $xa=b$. La entrada $(a,b)$ es $ab$ y la $(b,a)$ es $ba$; son iguales para todo par si y solo si la tabla es simétrica. $\blacksquare$

∎

El recíproco no vale: hay cuadrados latinos que no son tablas de grupo. La tabla de la resta en $\mathbb Z/3\mathbb Z$ es un cuadrado latino, pero la resta no es asociativa. La tabla sirve para ver y para pequeños casos; para grupos grandes ni cabe: la del grupo del cubo tendría más de $10^{39}$ entradas. En el laboratorio se ve con $\mathbb Z/6\mathbb Z$, $S_3$, $D_4$, $(\mathbb Z/8\mathbb Z)^\times$ y $A_4$, y la opción «por bloques» anticipa los subgrupos de la sección siguiente.

> **Laboratorio interactivo: Tablas de Cayley coloreadas: elige un grupo pequeño y mira sus subgrupos como bloques de color**
>
> Elige un grupo y colorea cada celda por el elemento que contiene. Con «por bloques», elige un subgrupo H y mira la tabla reordenada: H forma un cuadro cerrado en una esquina.
>
> Cada celda es el producto «fila · columna». Con «por elemento», cada elemento tiene su color (hay hasta 8 colores: en A₄ se repiten, y el nombre escrito en cada celda desambigua): en un grupo, cada elemento aparece una vez por fila y por columna. Con «por bloques», filas y columnas se reordenan con H primero y el cuadro superior izquierdo (H × H, con borde) muestra que H se queda dentro de sí mismo; el color de cada celda es el bloque de H al que pertenece el producto.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-2

## Subgrupos y el criterio para reconocerlos

Dentro de un grupo suele haber grupos más pequeños. Los giros del cuadrado, $\{e,r,r^2,r^3\}$, se componen entre sí sin salir del conjunto, tienen neutro y se deshacen: son un grupo dentro de $D_4$.

**Definición 1.9** (subgrupo). Un subconjunto $H$ de un grupo $G$ es un **subgrupo** (*subgroup*) si, con la operación de $G$, es un grupo. Se escribe $H\le G$. Siempre son subgrupos $\{e\}$ y $G$ (los **triviales**).

Algunos ejemplos: los pares son un subgrupo de $(\mathbb Z,+)$ y, más en general, los múltiplos $n\mathbb Z$; $\{e,s\}$ es un subgrupo de $D_4$; $SL_n(\mathbb R)\le GL_n(\mathbb R)$. No lo son los impares en $\mathbb Z$ (la suma de dos impares es par) ni $\{e,r,s\}$ en $D_4$ (porque $rs\notin\{e,r,s\}$).

Comprobar los tres axiomas cada vez es innecesario: asociatividad se hereda de $G$. Basta una sola condición.

**Teorema 1.10** (criterio del subgrupo). Un subconjunto $H$ de un grupo $G$ es un subgrupo si y solo si $H\ne\varnothing$ y $ab^{-1}\in H$ para todos $a,b\in H$. Si $H$ es finito y no vacío, basta que $ab\in H$ para todos $a,b\in H$.

La idea: con $a=b$ sale el neutro, con $a=e$ salen los inversos y, con inversos, el producto.

**Demostración · [Teorema 1.10](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-criterio).** ($\Rightarrow$) Si $H$ es subgrupo y $a,b\in H$, entonces $b^{-1}\in H$ y $ab^{-1}\in H$ por clausura. ($\Leftarrow$) Como $H\ne\varnothing$, hay un $a\in H$ y $e=aa^{-1}\in H$. Para $b\in H$, $b^{-1}=eb^{-1}\in H$. Para $a,b\in H$, $b^{-1}\in H$ y $ab=a(b^{-1})^{-1}\in H$. La asociatividad la hereda de $G$. Versión finita: si $a\in H$, las potencias $a,a^2,a^3,\dots$ están en $H$, que es finito, así que $a^i=a^j$ con $i<j$ y cancelando $a^{j-i}=e$. Entonces $e\in H$ y $a^{-1}=a^{j-i-1}\in H$ (si $j-i=1$, $a=e$ y $a^{-1}=e$). Con la clausura de $H$, el criterio se cumple. $\blacksquare$

∎

*Diagrama: **El criterio como proceso.** Se elige un par cualquiera y se calcula $ab^{-1}$; un solo par que se salga basta para descartar a $H$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-6))

Si $S$ es un conjunto de elementos de $G$, el menor subgrupo que lo contiene es el **subgrupo generado** por $S$, $\langle S\rangle$ (*generated subgroup*): todos los productos de elementos de $S$ y de sus inversos. Con ello se pueden listar los subgrupos de $D_4$. Hay diez, y la figura los ordena por inclusión.

**Ejemplo 1.11** (el centro de un grupo). El **centro** (*center*) de $G$ es $Z(G)=\{z\in G: zg=gz\text{ para todo }g\in G\}$. Es un subgrupo: $e\in Z(G)$ y, si $a,b\in Z(G)$, también $b^{-1}\in Z(G)$ (de $bg=gb$ se llega a $gb^{-1}=b^{-1}g$), de modo que $ab^{-1}g=a\,gb^{-1}=g\,ab^{-1}$ para todo $g$. Un grupo es abeliano si y solo si $Z(G)=G$. En $D_4$, solo $e$ y $r^2$ conmutan con los ocho elementos: $Z(D_4)=\{e,r^2\}$, el giro de media vuelta. La práctica de la sección siguiente lo confirma.

*Diagrama: **Los diez subgrupos de $D_4$**, de arriba hacia abajo según su tamaño. Una línea une un subgrupo con el que contiene directamente.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-7))

Los tamaños que aparecen son 1, 2, 4 y 8, y ninguno es 3, 5, 6 o 7. No es casualidad y el [capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html) lo demuestra.

## Orden de un elemento

Si se aplica $r$ una y otra vez, el cuadrado vuelve al inicio a la cuarta vez. Si se aplica $s$, vuelve a la segunda. Ese número de pasos es el orden.

**Definición 1.12** (orden de un elemento). Las **potencias** de $g$ se definen por $g^0=e$, $g^{k+1}=g^kg$ y $g^{-k}=(g^{-1})^k$, y cumplen $g^mg^n=g^{m+n}$ y $(g^m)^n=g^{mn}$. El **orden** (*order*) de $g$, $\operatorname{ord}(g)$, es el menor entero $k\ge1$ con $g^k=e$; si no existe, se dice que $g$ tiene orden infinito. El **orden del grupo** $|G|$ es el número de sus elementos.

En $D_4$: $\operatorname{ord}(e)=1$, $\operatorname{ord}(r)=\operatorname{ord}(r^3)=4$ y los otros cinco ($r^2,s,rs,r^2s,r^3s$) tienen orden 2. En $\mathbb Z/12\mathbb Z$, con la suma, el orden de $8$ es 3 ($8,16=4,12=0$). En $(\mathbb Z,+)$ todo elemento distinto de 0 tiene orden infinito.

El orden de un producto no se deduce de los órdenes de los factores. En $D_4$, $s$ y $rs$ tienen orden 2 y su producto $s(rs)=r^3$ tiene orden 4. Si los factores conmutan hay más control, pero en general $\operatorname{ord}(ab)$ puede ser cualquier cosa.

*Diagrama: **Las potencias de $r$ y de $s$.** $r$ recorre cuatro posiciones y vuelve; $s$ recorre dos. Abajo, los ocho elementos clasificados por su orden.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-8))

**Proposición 1.13** (potencias y orden). Sea $g$ un elemento de orden finito $n$. Entonces $g^k=e$ si y solo si $n\mid k$. Por tanto $g^i=g^j$ si y solo si $n\mid i-j$, y $e,g,\dots,g^{n-1}$ son distintos y son todas las potencias de $g$. En un grupo finito todo elemento tiene orden finito.

**Demostración · [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop).** Se divide: $k=qn+t$ con $0\le t<n$. Entonces $g^k=(g^n)^qg^t=g^t$, que es $e$ solo si $t=0$, porque $n$ es el menor exponente positivo con $g^n=e$. Para $g^i=g^j$ se multiplica por $g^{-j}$ y se aplica lo anterior a $k=i-j$. Las potencias $g^0,\dots,g^{n-1}$ son distintas por esto, y cualquier otra, $g^k=g^t$ con $t$ el resto. Si $G$ es finito, las potencias $g,g^2,g^3,\dots$ se repiten: $g^i=g^j$ con $i<j$, así que $g^{j-i}=e$. $\blacksquare$

∎

> **Laboratorio interactivo: El orden de un elemento: elige un elemento de Z/12Z o de las simetrías del cuadrado y mira sus potencias girar hasta volver a la identidad**
>
> Elige el grupo y un elemento $g$. El laboratorio dibuja $g,g^2,g^3,\dots$ hasta volver a la identidad y compara el orden con el del grupo.
>
> Elige un elemento y mueve k (o pulsa «Avanzar»): cada flecha aplica g una vez más. El orden es el primer k ≥ 1 en que se vuelve al punto de partida.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-4

### Práctica (en la terminal): Los elementos de D₄ y su orden con SymPy

Vas a construir $D_4$ con `DihedralGroup(4)`, listar sus ocho elementos con su orden y comprobar que cada orden divide a 8. Necesitas Python 3.10 o más reciente. Los comandos crean la carpeta `algebra-abstracta`, con un entorno virtual, que usan también las prácticas de los demás capítulos.

```
# Windows
mkdir $HOME\algebra-abstracta
cd $HOME\algebra-abstracta
python -m venv .venv
.venv\Scripts\activate
pip install sympy numpy

# macOS y Linux
mkdir ~/algebra-abstracta
cd ~/algebra-abstracta
python3 -m venv .venv
source .venv/bin/activate
pip install sympy numpy
```

1. Guarda este programa como `d4.py` dentro de `algebra-abstracta`.

```
"""Las ocho simetrías del cuadrado con sympy.combinatorics.

Uso: python d4.py
"""
from sympy.combinatorics import Permutation
from sympy.combinatorics.named_groups import DihedralGroup

def ciclos(p):
    """Notación de ciclos sin los puntos fijos; la identidad se escribe id."""
    return "".join("(" + " ".join(map(str, c)) + ")" for c in p.cyclic_form) or "id"

G = DihedralGroup(4)
print("orden de D4:", G.order(), "  abeliano:", G.is_abelian)
print("elementos (permutaciones de los vértices 0, 1, 2, 3) y su orden:")
for g in sorted(G.elements, key=lambda p: (p.order(), p.array_form)):
    print("  ", ciclos(g).ljust(12), "orden", g.order())
print("todos los órdenes dividen a", G.order(), ":", all(G.order() % g.order() == 0 for g in G.elements))

# SymPy numera desde 0 y p*q aplica primero p y después q. El producto «r s» del texto
# (primero s, después r) se escribe entonces s*r.
r = Permutation(0, 1, 2, 3)
s = Permutation(0, 3)(1, 2)
print("r s =", ciclos(s * r), "  s r =", ciclos(r * s))
print("centro:", [ciclos(g) for g in G.center().elements])
```

2. Córrelo:

```
# Windows
python d4.py

# macOS y Linux
python3 d4.py
```

En esta máquina, la salida fue:

```
orden de D4: 8   abeliano: False
elementos (permutaciones de los vértices 0, 1, 2, 3) y su orden:
   id           orden 1
   (1 3)        orden 2
   (0 1)(2 3)   orden 2
   (0 2)        orden 2
   (0 2)(1 3)   orden 2
   (0 3)(1 2)   orden 2
   (0 1 2 3)    orden 4
   (0 3 2 1)    orden 4
todos los órdenes dividen a 8 : True
r s = (1 3)   s r = (0 2)
centro: ['id', '(0 2)(1 3)']
```

**Qué observar:** hay un elemento de orden 1, cinco de orden 2 y dos de orden 4, y los tres números (1, 2, 4) dividen a 8. SymPy numera los vértices desde 0, así que $(0\ 1\ 2\ 3)$ es el $r=(1\ 2\ 3\ 4)$ del texto, y $r s=(2\ 4)$ aparece como $(1\ 3)$. El centro, los elementos que conmutan con todos, es $\{e,r^2\}$. Y como $r s\ne s r$, el grupo no es abeliano.

## Grupos cíclicos y sus subgrupos, con demostración

El grupo más simple es el que se arma con un solo elemento: sus potencias.

**Definición 1.14** (grupo cíclico). Un grupo $G$ es **cíclico** (*cyclic group*) si existe $g\in G$ con $G=\langle g\rangle=\{g^k:k\in\mathbb Z\}$. Ese $g$ es un **generador** (*generator*).

Los giros $\{e,r,r^2,r^3\}=\langle r\rangle$ son cíclicos; $\mathbb Z=\langle1\rangle$ también (y $-1$ es otro generador); $\mathbb Z/n\mathbb Z=\langle1\rangle$. $V_4$ y $D_4$ no son cíclicos: ningún elemento tiene orden 4 en $V_4$ ni orden 8 en $D_4$. Si $\operatorname{ord}(g)=n$, [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop) dice que $\langle g\rangle$ tiene exactamente $n$ elementos. Todo grupo cíclico es abeliano, porque $g^ig^j=g^{i+j}=g^jg^i$.

¿Qué elementos de $\mathbb Z/12\mathbb Z$ generan todo? El 1, claro, pero el 5 también ($5,10,3,8,1,6,11,4,9,2,7,0$), y el 2 no ($2,4,\dots,10,0$ solo alcanza seis).

**Lema 1.15** (el orden de una potencia). Si $\operatorname{ord}(g)=n$ y $d=\operatorname{mcd}(n,k)$, entonces $\operatorname{ord}(g^k)=n/d$. En particular, en $\mathbb Z/n\mathbb Z$ el elemento $k$ tiene orden $n/\operatorname{mcd}(n,k)$ y es generador si y solo si $\operatorname{mcd}(k,n)=1$: hay $\varphi(n)$ generadores.

**Demostración · [Lema 1.15](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-potencia).** Por [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop), $(g^k)^m=e$ si y solo si $n\mid km$, es decir, $\tfrac nd\mid\tfrac kd\,m$. Como $\tfrac nd$ y $\tfrac kd$ son primos entre sí, por el lema de Euclides ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)) esto equivale a $\tfrac nd\mid m$. El menor $m\ge1$ es $n/d$. Para $\mathbb Z/n\mathbb Z$ se toma $g=1$, de orden $n$. $\blacksquare$

∎

Un ejemplo que se usará en el capítulo siguiente: $(\mathbb Z/7\mathbb Z)^\times=\{1,\dots,6\}$ es cíclico, porque las potencias de $3$ son $3,2,6,4,5,1$ y recorren las seis unidades. En cambio $(\mathbb Z/8\mathbb Z)^\times$ no lo es: cada elemento al cuadrado da $1$.

Ahora el resultado central del capítulo. Dice que dentro de un grupo cíclico no hay sorpresas: todos los subgrupos son cíclicos y están en correspondencia con los divisores del orden.

**Teorema 1.16** (subgrupos de un grupo cíclico). Sea $G=\langle g\rangle$ cíclico.

1. Todo subgrupo de $G$ es cíclico.
2. Si $|G|=n$, para cada divisor $d$ de $n$ hay exactamente un subgrupo de orden $d$, el $\langle g^{n/d}\rangle$, y no hay otros subgrupos. Por tanto $\mathbb Z/n\mathbb Z$ tiene tantos subgrupos como divisores tiene $n$.
3. Los subgrupos de $(\mathbb Z,+)$ son los $n\mathbb Z=\langle n\rangle$, con $n\ge0$.

La idea: en un subgrupo $H$ se toma la menor potencia positiva de $g$ que cae en $H$, y se ve, dividiendo, que todas las demás son múltiplos suyos.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-subgrupos-ciclico).** (1) Sea $H\le G$. Si $H=\{e\}$, es $\langle e\rangle$. Si no, hay una potencia $g^k\in H$ con $k\ne0$, y como $g^{-k}\in H$ también, hay potencias positivas en $H$: sea $m$ el menor exponente positivo con $g^m\in H$. Claro que $\langle g^m\rangle\subseteq H$. Recíprocamente, si $g^k\in H$, se divide $k=qm+t$ con $0\le t<m$: $g^t=g^k(g^m)^{-q}\in H$, y por minimalidad de $m$ debe ser $t=0$, así que $g^k=(g^m)^q$. Entonces $H=\langle g^m\rangle$. (2) Con $|G|=n$ se tiene $g^n=e\in H$, y el mismo argumento con $k=n$ da $m\mid n$. El subgrupo $\langle g^m\rangle$ tiene orden $n/m$ por [Lema 1.15](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-potencia) (con $\operatorname{mcd}(n,m)=m$). Así, un subgrupo de orden $d$ cumple $n/m=d$, o sea $m=n/d$: es $\langle g^{n/d}\rangle$, y este existe para todo $d\mid n$. (3) Es el mismo argumento con $G=\mathbb Z$: $m$ es el menor entero positivo en $H$ y $H=m\mathbb Z$; el único otro caso es $H=\{0\}=0\mathbb Z$. $\blacksquare$

∎

*Diagrama: **Los seis subgrupos de $\mathbb Z/12\mathbb Z$**, uno por cada divisor de 12, con sus elementos y sus generadores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-9))

> **Laboratorio interactivo: Subgrupos de un cíclico: elige n y mira el diagrama de subgrupos de Z/nZ, uno por cada divisor de n**
>
> Elige $n$ y toca un nodo del diagrama. El laboratorio muestra los elementos del subgrupo, sus generadores y cuáles subgrupos contiene o están dentro de él.
>
> Mueve n y toca un nodo (o usa la lista) para ver sus elementos. Hay un nodo por cada divisor de n y ninguno más: ningún otro subconjunto de ℤ/nℤ es subgrupo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-5

Un corolario que se verá reaparecer en los cuerpos finitos: contando cada elemento de $\mathbb Z/n\mathbb Z$ según el subgrupo que genera,

$$
\sum_{d\mid n}\varphi(d)=n.\tag{1.1}
$$

En efecto, cada uno de los $n$ elementos genera un único subgrupo cíclico; el subgrupo de orden $d$ tiene $\varphi(d)$ generadores por el lema y no comparte generadores con los otros. Con $n=12$: $\varphi(1)+\varphi(2)+\varphi(3)+\varphi(4)+\varphi(6)+\varphi(12)=1+1+2+2+2+4=12$.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Halla el orden de $6$ en $\mathbb Z/15\mathbb Z$ y el de $4$ en $\mathbb Z/10\mathbb Z$ (con la suma). ¿Cuál es generador?

**Pista.** Usa $\operatorname{ord}(k)=n/\operatorname{mcd}(n,k)$.

**Solución.** $\operatorname{ord}(6)=15/\operatorname{mcd}(15,6)=15/3=5$ y $\operatorname{ord}(4)=10/\operatorname{mcd}(10,4)=10/2=5$. Ninguno es generador (haría falta orden $15$ y $10$).

**Ejercicio 1.2** ★☆☆. En $D_4$ calcula $rsr^{-1}$ y $srs$, con la composición de derecha a izquierda.

**Pista.** Usa $sr=r^{-1}s$ y, en general, $sr^k=r^{-k}s$.

**Solución.** $rsr^{-1}=r(sr^3)=r(rs)=r^2s$, porque $sr^3=r^{-3}s=rs$. Y $srs=(sr)s=r^{-1}s\,s=r^{-1}=r^3$.

**Ejercicio 1.3** ★★☆. Demuestra que si $g^2=e$ para todo $g$ de un grupo $G$, entonces $G$ es abeliano.

**Pista.** Cada elemento es su propio inverso. Mira $(ab)^{-1}$.

**Solución.** Para $a,b\in G$: $ab=(ab)^{-1}=b^{-1}a^{-1}=ba$, porque cada elemento coincide con su inverso.

**Ejercicio 1.4** ★★☆. Demuestra que $(ab)^2=a^2b^2$ si y solo si $ab=ba$.

**Pista.** Escribe $(ab)^2=abab$ y cancela.

**Solución.** $abab=aabb$ equivale, cancelando $a$ a la izquierda y $b$ a la derecha, a $ba=ab$.

**Ejercicio 1.5** ★★☆. En $\mathbb R$ se define $a*b=a+b+1$. Demuestra que $(\mathbb R,*)$ es un grupo. ¿Cuál es el neutro y el inverso de $3$?

**Pista.** Busca $e$ con $a*e=a$ y despeja el inverso de $a*x=e$.

**Solución.** Es asociativa: $(a*b)*c=a+b+c+2=a*(b*c)$. Como $a*e=a+e+1=a$ da $e=-1$ (y conmuta, así que vale por los dos lados), el neutro es $-1$. El inverso de $a$ cumple $a+x+1=-1$, es decir $x=-a-2$; el de $3$ es $-5$, y en efecto $3*(-5)=-1$.

**Ejercicio 1.6** ★★☆. Lista todos los subgrupos de $\mathbb Z/20\mathbb Z$ con su orden y sus generadores.

**Pista.** Hay uno por cada divisor de $20$; el de orden $d$ es $\langle 20/d\rangle$.

**Solución.** Divisores de $20$: $1,2,4,5,10,20$. Los subgrupos son $\langle0\rangle$ (orden 1), $\langle10\rangle$ (orden 2), $\langle5\rangle=\{0,5,10,15\}$ (orden 4), $\langle4\rangle$ (orden 5), $\langle2\rangle$ (orden 10) y $\langle1\rangle$ (orden 20). Sus generadores son, por ejemplo, $5,15$ para el de orden 4, y $1,3,7,9,11,13,17,19$ para el total.

**Ejercicio 1.7** ★★★. Demuestra que la unión de dos subgrupos $H,K$ de $G$ es un subgrupo si y solo si $H\subseteq K$ o $K\subseteq H$.

**Pista.** Si ninguno contiene al otro, toma $h\in H\setminus K$ y $k\in K\setminus H$ y mira $hk$.

**Solución.** Si uno contiene al otro, la unión es el mayor, un subgrupo. Supón $H\cup K$ subgrupo con $h\in H\setminus K$ y $k\in K\setminus H$. Entonces $hk\in H\cup K$. Si $hk\in H$, $k=h^{-1}(hk)\in H$, absurdo; si $hk\in K$, $h=(hk)k^{-1}\in K$, absurdo.

**Ejercicio 1.8** ★★★. Demuestra que un grupo finito de orden par tiene un elemento de orden $2$.

**Pista.** Agrupa cada elemento con su inverso. ¿Cuántos son su propio inverso?

**Solución.** Los elementos con $g\ne g^{-1}$ se reparten en parejas $\{g,g^{-1}\}$, así que su cantidad es par. Como $|G|$ es par, la cantidad de elementos con $g=g^{-1}$, es decir con $g^2=e$, también es par. Uno de ellos es $e$, luego hay otro $g\ne e$ con $g^2=e$: orden $2$.

## Con la IA

### Prompt para la IA: Axiomas y contraejemplos

```
Dame diez pares (conjunto, operación) y y pídeme que decida yo cuáles son grupos. No me digas la respuesta: para cada uno, pídeme que pruebe asociatividad, neutro e inversos y que, si uno falla, dé un cálculo concreto que lo rompa. Después revisa mis respuestas y señálame dónde hice trampa.
```

### Prompt para la IA: Revisar una demostración de subgrupos

```
Voy a escribir mi demostración de que los subgrupos de un grupo cíclico son cíclicos. Léela como un profesor estricto: marca cada paso que no justifiqué (la división con resto, la minimalidad del exponente) y dime qué falta, sin escribirla tú por mí.
```

## La idea clave

Un grupo es un conjunto de acciones que se componen, tienen neutro y se pueden deshacer.

## Pruébate

### Pruébate

- **¿Cuáles son los tres axiomas de un grupo?**
  Respuesta: Asociatividad, un neutro $e$ y un inverso para cada elemento.
- **¿Qué se puede decir de $(ab)^{-1}$?**
  Respuesta: Es $b^{-1}a^{-1}$, con el orden invertido.
- **¿Cómo reconoce una tabla de Cayley que el grupo es abeliano?**
  Respuesta: Es simétrica respecto de la diagonal.
- **¿Qué criterio basta para reconocer un subgrupo?**
  Respuesta: $H\ne\varnothing$ y $ab^{-1}\in H$ para todos $a,b\in H$.
- **¿Cuál es el orden de $r$ en $D_4$? ¿Y de $s$?**
  Respuesta: $\operatorname{ord}(r)=4$ y $\operatorname{ord}(s)=2$.
- **¿Cuántos subgrupos tiene $\mathbb Z/12\mathbb Z$?**
  Respuesta: Seis, uno por cada divisor de 12.
- **¿Por qué $V_4$ no es cíclico?**
  Respuesta: Todos sus elementos distintos de $e$ tienen orden 2: ninguno genera el grupo de orden 4.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una presentación de un grupo, $\langle r,s\mid r^4,s^2,srsr\rangle$, y cómo se obtiene $D_4$ de ella?
   Pista: busca «presentation of a group generators and relations».
2. ¿Qué es un semigrupo o un monoide, y qué pasa con los axiomas si se pierden los inversos?
   Pista: busca «semigroup monoid group difference».
3. ¿Qué es un conjunto generador fuerte y una base de un grupo de permutaciones, y por qué permiten decidir si una permutación está en el grupo?
   Pista: busca «base and strong generating set permutation group».
4. ¿Qué son los 17 grupos de papel tapiz y los 230 grupos espaciales de los cristales?
   Pista: busca «wallpaper group» y «space group crystallography».
5. ¿Qué es la clasificación de los grupos finitos simples y por qué su demostración ocupa miles de páginas?
   Pista: busca «classification of finite simple groups».

## Para saber más

### Para saber más

- [Group (mathematics)](https://en.wikipedia.org/wiki/Group_(mathematics)) · definición, ejemplos y breve historia del concepto, en inglés
- [Cayley table](https://en.wikipedia.org/wiki/Cayley_table) · las tablas de los grupos pequeños y el cuadrado latino, en inglés
- [Dihedral group](https://en.wikipedia.org/wiki/Dihedral_group) · las simetrías de los polígonos regulares, en inglés
- [Group Explorer](https://nathancarter.github.io/group-explorer/) · programa en el navegador que dibuja tablas de Cayley y diagramas de subgrupos, en inglés
- [Grupos con nombre en SymPy](https://docs.sympy.org/latest/modules/combinatorics/named_groups.html) · DihedralGroup, CyclicGroup y los demás, en inglés
- [Abstract algebra](https://en.wikipedia.org/wiki/Abstract_algebra) · panorama de las estructuras del curso, en inglés
