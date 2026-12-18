---
titulo: "Anillos, ideales y anillos cociente"
curso: "Álgebra abstracta"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Anillos, ideales y anillos cociente

*Un grupo tiene una sola operación; los números que usamos todos los días tienen dos, sumar y multiplicar, atadas por la propiedad distributiva. Este capítulo aísla esa estructura, los anillos, y encuentra su versión del subgrupo normal: el ideal, el subconjunto que absorbe los productos y permite cocientar. Con los ideales se explica de golpe por qué los relojes de 5 horas son cuerpos y los de 6 no, qué falla cuando dos matrices no nulas se multiplican a cero y cuándo un cociente conserva la propiedad de «si un producto es cero, uno de los factores lo era».*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Anillos: los enteros, los enteros módulo n, las matrices, los polinomios

En el [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) bastó una operación para definir los grupos. Pero casi nada de lo que se calcula en la vida cotidiana es tan austero. En un reloj de 12 horas se **suma** (las 9 más 5 horas son las 2) y también se **multiplica** (cinco vueltas de 5 horas hacen 25 horas, que son la 1). En una hoja de cálculo se suman y se multiplican números, y en gráficos por computadora se suman y se multiplican matrices. Las dos operaciones van juntas porque se llevan bien entre sí: es la propiedad distributiva.

> **Imagínalo así.** Piensa en una cocina con dos aparatos. La licuadora **mezcla** (suma): admite deshacer lo mezclado y no importa el orden. El horno **escala** (multiplica): duplica o reduce una receta. La regla que los une dice que escalar una mezcla es mezclar las partes ya escaladas, $a(b+c)=ab+ac$. Un anillo es una cocina en la que esas dos máquinas están conectadas así, y nada más se exige.

**Definición 6.1** (anillo). Un **anillo** (*ring*) es un conjunto $R$ con dos operaciones, suma $+$ y producto $\cdot$ (se escribe $ab$), tales que:

(a) $(R,+)$ es un grupo abeliano, con neutro $0$ y opuesto $-a$ de cada $a$;

(b) el producto es asociativo, $a(bc)=(ab)c$, y tiene un neutro $1$: $1a=a1=a$;

(c) el producto distribuye sobre la suma: $a(b+c)=ab+ac$ y $(a+b)c=ac+bc$.

En este curso todo anillo tiene $1$ (los libros que no lo exigen llaman *rng* al que no lo tiene). El único anillo con $1=0$ es $\{0\}$, y se deja aparte. Cuatro ejemplos recorren el capítulo.

- **Los enteros** $\mathbb Z$, con la suma y el producto de siempre.
- **Los enteros módulo $n$**, $\mathbb Z/n\mathbb Z$, con la suma y el producto de restos, como en las [congruencias de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html): $5\cdot5=25=1$ en $\mathbb Z/12\mathbb Z$.
- **Las matrices** $M_n(\mathbb R)$ de $n\times n$ con entradas reales. La suma es entrada por entrada y el producto es el de matrices, que **no es conmutativo**: $AB\ne BA$ en general. El neutro es la identidad $I$.
- **Los polinomios** $R[x]$ con coeficientes en un anillo $R$ (los de [Funciones](https://aaramirez.github.io/mate-funciones/06-polinomios.html), pero sin pensarlos como funciones): se suman por coeficientes y se multiplican distribuyendo, como en la escuela. $\mathbb Z[x]$ y $\mathbb Q[x]$ son los casos de uso.

Contraejemplos: los naturales $\mathbb N$ no son un anillo, porque $(\mathbb N,+)$ no tiene opuestos; los pares $2\mathbb Z$ son cerrados bajo suma y producto, pero no tienen $1$. Y $\mathbb Z/n\mathbb Z$ solo es un anillo porque la suma y el producto de clases no dependen del representante, lo que es el [Teorema 2.11](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-cociente) de los grupos más la compatibilidad con el producto, que se prueba en la tercera sección.

**Proposición 6.2** (reglas elementales). En todo anillo, $0\,a=a\,0=0$ y $(-a)b=a(-b)=-(ab)$. En particular $(-1)a=-a$.

**Demostración · [Proposición 6.2](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-reglas).** $0a=(0+0)a=0a+0a$, y restando $0a$ queda $0a=0$; igual por el otro lado. Luego $ab+(-a)b=(a+(-a))b=0b=0$, así que $(-a)b$ es el opuesto de $ab$. $\blacksquare$

∎

Con una sola operación los grupos de orden pequeño caben en una tabla de Cayley; con dos, cada anillo finito pide dos tablas. La de la suma de $\mathbb Z/n\mathbb Z$ es la del grupo cíclico, que ya se conoce. La del producto cuenta lo nuevo, y por eso se dibuja.

*Diagrama: **Multiplicar en un reloj de 5 horas y en uno de 6.** Dos tablas de multiplicar lado a lado. A la izquierda, $\mathbb Z/5\mathbb Z$, de $0$ a $4$: cada fila no nula es una permutación de $0,1,2,3,4$ y el $0$ solo aparece en la fila y la columna del $0$. A la derecha, $\mathbb Z/6\mathbb Z$, de $0$ a $5$: aparecen ceros dentro, en las casillas $2\cdot3$, $3\cdot2$, $3\cdot4$ y $4\cdot3$, marcados en rojo, y las filas de $2$, $3$ y $4$ repiten valores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-1))

## Clases especiales: conmutativos, con unidad, dominios de integridad, de división y cuerpos

La tabla de $\mathbb Z/6\mathbb Z$ muestra algo que en $\mathbb Z$ no pasa: dos números distintos de cero cuyo producto es cero, $2\cdot3=0$. Es como multiplicar dos cantidades que no se anulan por separado y obtener nada. Los matemáticos le dieron nombre y con él ordenan los anillos.

**Definición 6.3** (clases de anillos). Sea $R$ un anillo (con $1\ne0$). Se dice que es:

- **conmutativo** (*commutative*) si $ab=ba$ para todos $a,b$;
- **dominio de integridad** (*integral domain*) si es conmutativo y $ab=0$ implica $a=0$ o $b=0$;
- **anillo de división** (*division ring*) si todo $a\ne0$ tiene un inverso, un $b$ con $ab=ba=1$;
- **cuerpo** (*field*) si es un anillo de división conmutativo.

Ejemplos: $\mathbb Z$ es un dominio que no es cuerpo (el 2 no tiene inverso); $\mathbb Q$, $\mathbb R$ y $\mathbb C$ son cuerpos; $\mathbb Z/p\mathbb Z$ con $p$ primo también, como se verá. Contraejemplos: $\mathbb Z/6\mathbb Z$ es conmutativo y no es dominio, y $M_2(\mathbb R)$ no es conmutativo. Los **cuaterniones** (*quaternions*) $\mathbb H$ de Hamilton (1843) son un anillo de división que no es conmutativo: en ellos $ij=-ji$.

*Diagrama: **Los anillos se ordenan por cajas.** Una caja grande, «anillos», con dos zonas. A la izquierda, los no conmutativos, como las matrices $M_2(\mathbb R)$, y dentro de ellos una caja pequeña, «de división», con los cuaterniones. A la derecha, los conmutativos, y dentro de ellos, cada vez más pequeñas, los dominios de integridad y los cuerpos. $\mathbb Z/6\mathbb Z$ está en los conmutativos pero fuera de los dominios; $\mathbb Z$ y $\mathbb Z[x]$, en los dominios pero fuera de los cuerpos; $\mathbb Q$, $\mathbb R$, $\mathbb C$ y $\mathbb Z/p\mathbb Z$, en los cuerpos. Una línea punteada une los cuerpos con la caja de división: un cuerpo es un anillo de división conmutativo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-2))

Ahora, el vocabulario de los elementos.

**Definición 6.4** (unidad y divisor de cero). Sea $R$ un anillo. Una **unidad** (*unit*) es un elemento $a$ con inverso, es decir, con un $b$ tal que $ab=ba=1$. El conjunto de las unidades se escribe $R^\times$. Un **divisor de cero** (*zero divisor*) es un $a\ne0$ para el cual existe $b\ne0$ con $ab=0$ o $ba=0$.

Ejemplos: en $\mathbb Z$ las unidades son $1$ y $-1$ y no hay divisores de cero. En $\mathbb Z/6\mathbb Z$, las unidades son $1$ y $5$ y los divisores de cero son $2,3,4$. En $M_2(\mathbb R)$ hay divisores de cero porque

$$
E_{11}E_{22}=\begin{pmatrix}1&0\\0&0\end{pmatrix}\begin{pmatrix}0&0\\0&1\end{pmatrix}=\begin{pmatrix}0&0\\0&0\end{pmatrix},\tag{6.1}
$$

y con $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ se tiene $AE_{11}=O$ pero $E_{11}A=A\ne O$: aquí un lado sí y el otro no.

**Proposición 6.5** (una unidad no es divisor de cero). Si $a$ es una unidad de $R$ y $ab=0$, entonces $b=0$. Por tanto, en un cuerpo no hay divisores de cero, y todo cuerpo es un dominio de integridad. Además, en un dominio se puede **cancelar**: $ab=ac$ con $a\ne0$ implica $b=c$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidad-divisor).** Si $ab=0$ y $a^{-1}$ existe, $b=a^{-1}ab=a^{-1}0=0$. En un cuerpo todo $a\ne0$ es unidad. Para cancelar, $ab=ac$ equivale a $a(b-c)=0$, y como $a\ne0$ no es divisor de cero en un dominio, $b-c=0$. $\blacksquare$

∎

En $\mathbb Z/n\mathbb Z$ se puede decir exactamente quién es quién, con el máximo común divisor y la identidad de Bézout de [Teoría de números](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html).

**Proposición 6.6** (unidades y divisores de cero en Z/nZ). Sea $0<a<n$. Si $\operatorname{mcd}(a,n)=1$, $a$ es una unidad de $\mathbb Z/n\mathbb Z$. Si $\operatorname{mcd}(a,n)=d>1$, $a$ es un divisor de cero. Así, todo elemento no nulo de $\mathbb Z/n\mathbb Z$ es una cosa o la otra.

La idea: Bézout da el inverso cuando el máximo común divisor es 1; cuando no, se multiplica $a$ por $n/d$ y el producto es un múltiplo de $n$.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidades-zn).** Si $\operatorname{mcd}(a,n)=1$, existen enteros $u,v$ con $ua+vn=1$, y módulo $n$ queda $ua=1$. Si $d=\operatorname{mcd}(a,n)>1$, sea $b=n/d$, que cumple $0<b<n$, así que $b\ne0$ en $\mathbb Z/n\mathbb Z$; pero $ab=\frac ad\,n$ es múltiplo de $n$, es decir, $ab=0$. $\blacksquare$

∎

En $\mathbb Z/12\mathbb Z$ las unidades son $1,5,7,11$ y los divisores de cero son $2,3,4,6,8,9,10$: $3\cdot4=0$, $6\cdot2=0$, $8\cdot3=0$. Y de ahí sale lo que se veía en las tablas.

**Corolario 6.7** (cuándo Z/nZ es cuerpo). Para $n\ge2$ son equivalentes: $\mathbb Z/n\mathbb Z$ es un cuerpo, es un dominio de integridad y $n$ es primo.

**Demostración · [Corolario 6.7](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-zn-cuerpo).** Si $n$ es primo, todo $0<a<n$ cumple $\operatorname{mcd}(a,n)=1$ y es unidad. Si $n=ab$ con $1<a,b<n$, entonces $ab=0$ con $a,b\ne0$ y no es dominio. Como todo cuerpo es dominio, las tres afirmaciones son equivalentes. $\blacksquare$

∎

*Diagrama: **Qué es un elemento de Z/nZ.** Un diagrama de decisión. Se parte de un elemento $a$ de $\mathbb Z/n\mathbb Z$. Primera pregunta: ¿$a=0$? Si sí, es el cero. Si no, segunda pregunta: ¿$\operatorname{mcd}(a,n)=1$? Si sí, es una unidad, y su inverso sale de Bézout. Si no, es un divisor de cero, y $n/\operatorname{mcd}(a,n)$ lo anula. Abajo, el ejemplo $n=12$ con las tres cajas llenas: cero $\{0\}$, unidades $\{1,5,7,11\}$ y divisores de cero $\{2,3,4,6,8,9,10\}$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-3))

> **Laboratorio interactivo: Z/nZ por dentro: elige n y mira la tabla de multiplicar; los divisores de cero se iluminan cuando n no es primo**
>
> Elige $n$ de 2 a 30. La tabla muestra el producto $a\cdot b$ en $\mathbb Z/n\mathbb Z$: las casillas con producto 0 entre elementos no nulos se pintan de rojo, las filas de unidades se pintan de azul y se pueden elegir un $a$ y un $b$ para ver su producto. La lectura cuenta las unidades, los divisores de cero y dice si $\mathbb Z/n\mathbb Z$ es dominio o cuerpo, con el producto que lo prueba.
>
> Toca una casilla de la tabla para elegir a (fila) y b (columna), o escribe los valores. Los números se muestran mientras las casillas sean lo bastante grandes.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-1

Hay una consecuencia que parece magia y es un conteo. En un dominio **finito** nadie puede escaparse de ser unidad.

**Teorema 6.8** (un dominio finito es un cuerpo). Todo dominio de integridad finito es un cuerpo.

La idea: multiplicar por $a\ne0$ no repite resultados, y en un conjunto finito una función que no repite alcanza todos los valores, entre ellos el $1$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-dominio-finito).** Sea $D$ un dominio finito y $a\ne0$. La función $m_a\colon D\to D$, $x\mapsto ax$, es inyectiva: $ax=ay$ da $x=y$ por cancelación ([Proposición 6.5](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidad-divisor)). Una función inyectiva de un conjunto finito en sí mismo es sobreyectiva, así que algún $b$ cumple $ab=1$. $\blacksquare$

∎

El hecho recíproco es falso para infinitos: $\mathbb Z$ es un dominio que no es cuerpo. Y el teorema de Wedderburn (1905), que se enuncia sin demostrar, dice que ni siquiera hay anillos de división finitos que no sean conmutativos: los finitos de división ya son cuerpos.

Un anillo no conmutativo esconde divisores de cero a plena vista. Para encontrar dos matrices no nulas que se multiplican a cero conviene mirar adónde manda cada una al plano: $AB=O$ significa que $A$ aplasta todo lo que sale de $B$, es decir, que la imagen de $B$ cabe en el núcleo de $A$.

> **Laboratorio interactivo: Productos nulos: multiplica dos matrices 2×2 no nulas y busca un producto igual a cero; el anillo de matrices no es dominio**
>
> Edita las ocho entradas de $A$ y $B$ (enteros de $-3$ a $3$). La lectura calcula $AB$ y $BA$ y avisa cuando uno es la matriz nula con $A$ y $B$ no nulas. La figura dibuja, en el plano, el núcleo de $A$ y la imagen de $B$: el producto es nulo exactamente cuando la imagen de $B$ queda dentro del núcleo de $A$. Hay ejemplos precargados y un botón «Buscar uno al azar».
>
> AB = O exactamente cuando la imagen de B cabe en el núcleo de A. Cambia las entradas, usa un ejemplo o busca uno al azar (semilla visible, botón «Otra»).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-2

## Ideales y anillos cociente

Para fabricar el grupo cociente $G/N$ ([capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html)) no vale cualquier subgrupo: hay que pedir que sea normal, para que las clases se puedan multiplicar sin depender del representante. En un anillo pasa lo mismo, y la condición es más fuerte porque ahora hay que hacer compatibles la suma **y** el producto.

> **Imagínalo así.** Los números pares son una esponja: sumas dos pares y sigue siendo par, y **multiplicas un par por cualquier entero** y también sale un par. Por eso se puede trabajar en «par o impar» sin mirar los números en sí. En cambio $\mathbb Z$ dentro de $\mathbb Q$ no absorbe: es cerrado bajo suma y producto, pero $\tfrac12\cdot1=\tfrac12$ se sale. Lo que absorbe a todo el anillo, y no solo a sí mismo, es un ideal.

**Definición 6.9** (ideal). Un **ideal** (*ideal*) de un anillo $R$ es un subconjunto $I\subseteq R$ tal que $(I,+)$ es un subgrupo de $(R,+)$ y $I$ **absorbe productos**: $ra\in I$ y $ar\in I$ para todo $r\in R$ y todo $a\in I$.

(En un anillo conmutativo basta una de las dos condiciones. **Desde aquí, salvo aviso, los anillos son conmutativos**, como en el resto del curso.)

Ejemplos: $\{0\}$ y $R$ son ideales de cualquier anillo; $n\mathbb Z$ es un ideal de $\mathbb Z$; los polinomios de $\mathbb Z[x]$ con término constante cero forman un ideal. Contraejemplos: $\mathbb Z$ no es un ideal de $\mathbb Q$ (es un **subanillo**, *subring*, que es otra cosa), y $\{0,1,2\}$ no es ni subgrupo de $\mathbb Z$.

Un ideal es **propio** (*proper ideal*) si es distinto de $R$. Y hay una prueba rápida de cuándo no lo es.

**Proposición 6.10** (un ideal con una unidad es todo el anillo). Un ideal $I$ de $R$ es igual a $R$ si y solo si contiene el $1$, si y solo si contiene alguna unidad. En particular, un cuerpo solo tiene los ideales $\{0\}$ y $R$.

**Demostración · [Proposición 6.10](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal-unidad).** Si $u\in I$ es unidad, $1=u^{-1}u\in I$, y entonces $r=r\cdot1\in I$ para todo $r\in R$. En un cuerpo, un ideal $I\ne\{0\}$ contiene un $a\ne0$, que es unidad. $\blacksquare$

∎

La manera de fabricar ideales es partir de unos elementos y hacerlos absorber todo. El **ideal generado** (*generated ideal*) por $a$ es $(a)=\{ra:r\in R\}$, los múltiplos de $a$, y el generado por $a$ y $b$ es $(a,b)=\{ra+sb:r,s\in R\}$. Un ideal generado por un solo elemento se llama **principal** (*principal ideal*). Se comprueba que son ideales, y que $a\mid b$ equivale a $(b)\subseteq(a)$: dividir es contener al revés.

En $\mathbb Z$ todo es principal, y esa es la forma moderna de la identidad de Bézout.

**Teorema 6.11** (los ideales de Z son principales). Todo ideal de $\mathbb Z$ es de la forma $n\mathbb Z=(n)$ con $n\ge0$. En particular, $(a,b)=(\operatorname{mcd}(a,b))$.

La idea: el menor entero positivo del ideal debe generarlo todo, porque si algo no fuera múltiplo suyo, la división con resto fabricaría un elemento positivo todavía menor.

**Demostración · [Teorema 6.11](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideales-z).** Sea $I\ne\{0\}$ un ideal y $n$ su menor elemento positivo. Todo múltiplo de $n$ está en $I$. Recíprocamente, si $a\in I$, la división con resto da $a=qn+r$ con $0\le r<n$, y $r=a-qn\in I$; como $n$ es el menor positivo, $r=0$. Entonces $I=(n)$. Para $(a,b)=(n)$: como $a,b\in(n)$, $n$ divide a ambos, así que $n\mid d$ con $d=\operatorname{mcd}(a,b)$; y $n=ra+sb$ es un múltiplo de $d$, de modo que $d\mid n$. Luego $n=d$. $\blacksquare$

∎

Ejemplo: $(12,18)=(6)$, porque $6=18-12$, $12=2\cdot6$ y $18=3\cdot6$. En cambio, en $\mathbb Z[x]$ el ideal $(2,x)$, los polinomios con término constante par, **no** es principal: ningún polinomio lo genera. Eso se demuestra en el [capítulo 8](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html), y es la diferencia entre $\mathbb Z$ y $\mathbb Z[x]$.

*Diagrama: **El ideal generado por 12 y 18 es el de 6.** Tres rectas de enteros, de $-36$ a $36$, una encima de otra. La primera marca los múltiplos de 12 ($12\mathbb Z$) en azul; la segunda, los múltiplos de 18 ($18\mathbb Z$) en rosa; la tercera, los múltiplos de 6 en verde. Líneas finas muestran que cada marca de las dos primeras cae sobre una de la tercera, y que sumando una de cada una se llega a todas las marcas de la tercera: $6=18-12$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-4))

> **Laboratorio interactivo: Ideales de Z: elige números y mira el ideal que generan como los múltiplos de su máximo común divisor**
>
> Elige dos o tres enteros $a$, $b$ y $c$ (el tercero puede ser 0). Sobre la recta de los enteros se marcan sus múltiplos y, en verde, el ideal que generan. La lectura da el generador, el mcd, una combinación $ua+vb=d$ obtenida con Euclides y comprueba que $d$ divide a cada elemento del ideal que se prueba.
>
> El ideal (a, b, c) es el conjunto de todas las combinaciones ra + sb + tc. La recta verde muestra que son exactamente los múltiplos de un solo número.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-3

Y ahora, el cociente.

**Definición 6.12** (anillo cociente). Sea $I$ un ideal de $R$. El **anillo cociente** (*quotient ring*) $R/I$ es el conjunto de las clases $a+I$ con las operaciones

$$
(a+I)+(b+I)=(a+b)+I,\qquad (a+I)(b+I)=ab+I.\tag{6.2}
$$

Su cero es $0+I=I$ y su uno es $1+I$. Se tiene $a+I=b+I$ si y solo si $a-b\in I$.

Dos clases coinciden cuando difieren en un elemento del ideal: es la congruencia módulo $I$ del [capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html), aplicada al grupo $(R,+)$.

**Teorema 6.13** (R/I es un anillo). Las operaciones de [(6.2)](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#eq:c06-operaciones) están bien definidas y hacen de $R/I$ un anillo. Si $R$ es conmutativo, $R/I$ lo es.

La idea: la suma funciona porque $I$ es subgrupo de un grupo abeliano; el producto, porque $I$ absorbe.

**Demostración · [Teorema 6.13](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-anillo).** Para la suma ya está en [Teorema 2.11](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-cociente), porque en un grupo abeliano todo subgrupo es normal. Para el producto, supón $a+I=a'+I$ y $b+I=b'+I$, es decir, $a'=a+i$ y $b'=b+j$ con $i,j\in I$. Entonces

$$
a'b'=ab+aj+ib+ij,
$$

y los tres últimos sumandos están en $I$ porque $I$ absorbe: $aj\in I$, $ib\in I$, $ij\in I$. Así $a'b'-ab\in I$. Los axiomas de anillo (asociativa, distributiva, $1+I$ neutro) se heredan de $R$ porque cada identidad en $R/I$ es la identidad de $R$ entre representantes. $\blacksquare$

∎

Ejemplos. Con $R=\mathbb Z$ e $I=(n)$ sale **$\mathbb Z/n\mathbb Z$**: el anillo de los relojes es un cociente. Con $R=\mathbb Z[x]$ e $I=(2)$ las clases son los polinomios con los coeficientes tomados módulo 2, es decir, polinomios con coeficientes en $\mathbb Z/2\mathbb Z$. El cociente $\mathbb R[x]/(x^2+1)$ es el que, en el [capítulo 9](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html), resulta ser $\mathbb C$: se obliga a $x^2=-1$.

*Diagrama: **Las clases de $\mathbb Z/(6)$.** Los enteros de $-6$ a $11$ escritos en seis columnas, una por cada resto $0,1,2,3,4,5$; cada columna es una clase $a+(6)$ y tiene su color. Debajo, un ejemplo de buena definición: $7$ y $1$ están en la misma columna, $9$ y $3$ también; $7+9=16$ y $1+3=4$ caen en la misma columna (la del 4), y $7\cdot9=63$ y $1\cdot3=3$ caen ambos en la del 3.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-5))

## Homomorfismos de anillos y el teorema de isomorfismo

Los homomorfismos de grupos ([capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)) son las funciones que respetan la operación. Los de anillos respetan las dos y el uno. Aquí aparece la razón profunda de los ideales: son exactamente los núcleos, y de ahí sale el **teorema de isomorfismo** (*isomorphism theorem*).

**Definición 6.14** (homomorfismo de anillos). Un **homomorfismo de anillos** (*ring homomorphism*) es una función $f\colon R\to S$ con $f(a+b)=f(a)+f(b)$, $f(ab)=f(a)f(b)$ y $f(1)=1$. Su **núcleo** es $\ker f=\{a:f(a)=0\}$ y su **imagen** $\operatorname{Im}f=f(R)$. Un **isomorfismo** es un homomorfismo biyectivo, y se escribe $R\cong S$.

La condición $f(1)=1$ no es un capricho: la función $\mathbb Z\to\mathbb Z\times\mathbb Z$, $n\mapsto(n,0)$ respeta suma y producto y no es un homomorfismo de anillos, porque $1\mapsto(1,0)\ne(1,1)$.

Ejemplos: la reducción $\mathbb Z\to\mathbb Z/n\mathbb Z$, con núcleo $(n)$; la evaluación $\mathbb Z[x]\to\mathbb Z$, $f\mapsto f(0)$, con núcleo $(x)$; y $x\mapsto x\bmod4$ de $\mathbb Z/12\mathbb Z$ a $\mathbb Z/4\mathbb Z$, el mismo homomorfismo del [capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) ahora con su producto, con núcleo $\{0,4,8\}$. Un contraejemplo: $f(x)=x^2$ de $\mathbb Z$ en sí mismo respeta el producto, pero $(a+b)^2\ne a^2+b^2$.

**Proposición 6.15** (el núcleo es un ideal). El núcleo de un homomorfismo de anillos $f\colon R\to S$ es un ideal de $R$, y la imagen es un subanillo de $S$. Además, $f$ es inyectivo si y solo si $\ker f=\{0\}$.

**Demostración · [Proposición 6.15](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-nucleo-ideal).** $\ker f$ es subgrupo de $(R,+)$ por [Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo). Si $a\in\ker f$ y $r\in R$, $f(ra)=f(r)f(a)=f(r)\cdot0=0$, así que $ra\in\ker f$. La imagen es cerrada bajo suma y producto y contiene a $f(1)=1$. Y $f(a)=f(b)\iff a-b\in\ker f$. $\blacksquare$

∎

Recíprocamente, **todo ideal es un núcleo**: el de la reducción $R\to R/I$, $a\mapsto a+I$. Los ideales son, ni más ni menos, los núcleos de los homomorfismos.

**Teorema 6.16** (teorema de isomorfismo para anillos). Si $f\colon R\to S$ es un homomorfismo de anillos, entonces

$$
R/\ker f\;\cong\;\operatorname{Im}f,\qquad a+\ker f\;\longmapsto\;f(a).
$$

La idea: $f$ no distingue elementos que difieren en el núcleo, y eso es exactamente lo que el cociente identifica.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-iso-anillos).** Sea $K=\ker f$ y $\bar f(a+K)=f(a)$. Está bien definida e inyectiva a la vez: $a+K=b+K\iff a-b\in K\iff f(a)=f(b)$. Es sobreyectiva sobre $\operatorname{Im}f$ por definición. Respeta suma y producto porque $f$ lo hace: $\bar f((a+K)(b+K))=f(ab)=f(a)f(b)$, y $\bar f(1+K)=1$. $\blacksquare$

∎

Dos consecuencias. La evaluación en cero, $\mathbb Z[x]\to\mathbb Z$, es sobreyectiva con núcleo $(x)$, así que $\mathbb Z[x]/(x)\cong\mathbb Z$: apagar $x$ deja los enteros. Y la reducción $\mathbb Z/12\mathbb Z\to\mathbb Z/4\mathbb Z$ da $(\mathbb Z/12\mathbb Z)/\{0,4,8\}\cong\mathbb Z/4\mathbb Z$, el primer y el tercer teoremas de isomorfismo ([capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)) en pequeño.

*Diagrama: **El triángulo del teorema de isomorfismo.** Un triángulo de tres anillos. Arriba a la izquierda, $R$; abajo a la izquierda, $R/\ker f$; a la derecha, $S$. Una flecha horizontal larga, $f$, va de $R$ a $S$; una flecha vertical, $\pi$ («reducir»), baja de $R$ a $R/\ker f$; una flecha inclinada, $\bar f$, va de $R/\ker f$ a $S$ y es inyectiva. Abajo, el caso $R=\mathbb Z[x]$, $f=$ evaluar en 0, $S=\mathbb Z$, $\ker f=(x)$, así que $\bar f\colon\mathbb Z[x]/(x)\to\mathbb Z$ es un isomorfismo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-6))

**Proposición 6.17** (un homomorfismo desde un cuerpo es inyectivo). Si $f\colon K\to S$ es un homomorfismo de anillos, $K$ es un cuerpo y $S\ne\{0\}$, entonces $f$ es inyectivo.

**Demostración · [Proposición 6.17](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cuerpo-inyectivo).** $\ker f$ es un ideal de $K$ ([Proposición 6.15](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-nucleo-ideal)), así que es $\{0\}$ o $K$ ([Proposición 6.10](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal-unidad)). No es $K$, porque $f(1)=1\ne0$ en $S\ne\{0\}$. Luego $\ker f=\{0\}$ y $f$ es inyectivo, de nuevo por [Proposición 6.15](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-nucleo-ideal). $\blacksquare$

∎

> **Laboratorio interactivo: Un homomorfismo de anillos: manda cada matriz triangular a su diagonal y mira que el núcleo, las estrictamente triangulares, absorbe los productos**
>
> Las matrices triangulares superiores $\begin{pmatrix}a&b\\0&d\end{pmatrix}$ forman un anillo $T$. Elige dos y la función $f(M)=(a,d)$, que las manda a su diagonal. La lectura comprueba que $f(MM')=f(M)f(M')$ y que $f(M+M')=f(M)+f(M')$. Después elige una matriz del núcleo, con diagonal 0, y mira que al multiplicarla por cualquier otra, por la izquierda o por la derecha, el resultado sigue en el núcleo.
>
> Cambia las entradas de M y M′ (enteros de −3 a 3). La función f toma la diagonal (a, d) de una matriz triangular superior.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-4

## Ideales primos e ideales maximales

En $\mathbb Z$, $(6)$ y $(5)$ se comportan distinto. El 6 se puede partir: $2\cdot3\in(6)$ sin que 2 ni 3 estén en $(6)$. El 5 no: si 5 divide a un producto, divide a un factor, el lema de Euclides. Eso se vuelve una definición. Hay una segunda propiedad, de otra clase: el $(6)$ está dentro de $(2)$ y de $(3)$, así que todavía quedan ideales más grandes por encima; el $(5)$ solo tiene encima al total, $(1)=\mathbb Z$.

**Definición 6.18** (ideal primo e ideal maximal). Sea $R$ conmutativo. Un ideal $P$ es **primo** (*prime ideal*) si $P\ne R$ y, siempre que $ab\in P$, se tiene $a\in P$ o $b\in P$. Un ideal $M$ es **maximal** (*maximal ideal*) si $M\ne R$ y no hay ningún ideal $J$ con $M\subsetneq J\subsetneq R$.

Ejemplos en $\mathbb Z$. $(p)$ con $p$ primo es primo (lema de Euclides) y maximal: los ideales que lo contienen son $(d)$ con $d\mid p$, o sea $(1)$ y $(p)$. $(6)$ no es primo ($2\cdot3\in(6)$) ni maximal ($(6)\subsetneq(2)\subsetneq\mathbb Z$). $(0)$ sí es primo, porque $\mathbb Z$ no tiene divisores de cero, y no es maximal, porque $(0)\subsetneq(2)$. En general, en $\mathbb Z$, $(n)$ es maximal si y solo si $n$ es primo.

*Diagrama: **Los ideales de Z que contienen a $(30)$.** Un diagrama de Hasse de ideales ordenados por inclusión, con el más grande arriba. Arriba, $(1)=\mathbb Z$. En el segundo nivel, los maximales $(2)$, $(3)$ y $(5)$. En el tercero, $(6)$, $(10)$ y $(15)$. Abajo, $(30)$. Cada línea es una inclusión, y se lee como la divisibilidad al revés: $(6)\subset(2)$ porque $2\mid6$. Los tres ideales de la fila de los maximales van resaltados.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-7))

En $\mathbb Z[x]$ los dos conceptos se separan. $(x)$ es **primo**: si $fg$ tiene término constante cero, alguno de los dos factores lo tiene. Pero **no es maximal**:

$$
(x)\subsetneq(2,x)\subsetneq\mathbb Z[x],
$$

porque $2\in(2,x)\setminus(x)$ y $1\notin(2,x)$ (todos sus polinomios tienen término constante par). En cambio, $(2,x)$ sí es maximal, como se verá en un momento.

## R/I es dominio si I es primo, y cuerpo si I es maximal

Las dos propiedades del ideal se leen en el cociente, y es la respuesta a la pregunta con que empezó el capítulo.

**Teorema 6.19** (el cociente de un ideal primo o maximal). Sea $R$ un anillo conmutativo e $I\ne R$ un ideal. Entonces:

(a) $R/I$ es un dominio de integridad si y solo si $I$ es primo;

(b) $R/I$ es un cuerpo si y solo si $I$ es maximal.

La idea: en $R/I$, «$ab=0$» quiere decir «$ab\in I$»; si esto fuerza «$a\in I$ o $b\in I$», el cociente no tiene divisores de cero. Y para el inverso, si $a\notin I$, el ideal $I+(a)$ es mayor que $I$ y, por maximalidad, contiene al $1$: eso es un inverso.

**Demostración · [Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal).** (a) $R/I$ es conmutativo con $1+I\ne0+I$ porque $1\notin I$. Además $(a+I)(b+I)=0+I$ significa $ab\in I$. Entonces «$ab\in I\Rightarrow a\in I$ o $b\in I$» dice exactamente «$(a+I)(b+I)=0\Rightarrow a+I=0$ o $b+I=0$».

(b) Si $I$ es maximal y $a+I\ne0$, es decir $a\notin I$, el conjunto $J=\{i+ra:i\in I,\ r\in R\}$ es un ideal que contiene a $I$ y a $a$, así que $I\subsetneq J$ y, por maximalidad, $J=R$. Luego $1=i+ra$ y $(r+I)(a+I)=ra+I=1+I$: $a+I$ tiene inverso. Recíprocamente, supón que $R/I$ es un cuerpo y que $I\subsetneq J$ con $J$ un ideal. Sea $a\in J\setminus I$. Como $a+I\ne0$ tiene inverso, hay un $b$ con $ab-1\in I\subseteq J$; y $ab\in J$. Entonces $1=ab-(ab-1)\in J$, y $J=R$ por [Proposición 6.10](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal-unidad). Así $I$ es maximal. $\blacksquare$

∎

**Corolario 6.20** (maximal implica primo). Todo ideal maximal de un anillo conmutativo es primo.

**Demostración · [Corolario 6.20](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-maximal-primo).** Si $I$ es maximal, $R/I$ es un cuerpo por (b), y todo cuerpo es un dominio ([Proposición 6.5](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidad-divisor)), así que $I$ es primo por (a). $\blacksquare$

∎

Con el teorema, los ejemplos del capítulo quedan en una sola línea.

- $\mathbb Z/n\mathbb Z$ es dominio $\iff$ $(n)$ es primo $\iff$ $n$ es primo (o $n=0$); es cuerpo $\iff$ $(n)$ es maximal $\iff$ $n$ es primo. Es el [Corolario 6.7](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-zn-cuerpo), con otra demostración.
- $\mathbb Z[x]/(x)\cong\mathbb Z$ es un dominio que no es cuerpo: $(x)$ es primo y no maximal.
- $\mathbb Z[x]/(2,x)\cong\mathbb Z/2\mathbb Z$, porque $f\mapsto f(0)\bmod2$ es sobreyectiva con núcleo $(2,x)$: un cuerpo, así que $(2,x)$ es maximal.
- $\mathbb Z[x]/(6)\cong(\mathbb Z/6\mathbb Z)[x]$ tiene divisores de cero: $(6)$ no es primo.

*Diagrama: **Qué implica qué.** Un esquema de cuatro cajas con flechas. En la fila de arriba, «$I$ maximal» a la izquierda y «$I$ primo» a la derecha; en la de abajo, «$R/I$ cuerpo» y «$R/I$ dominio». Flechas dobles verticales $\Leftrightarrow$ unen cada ideal con su cociente. Una flecha horizontal $\Rightarrow$ une «maximal» con «primo», y otra, «cuerpo» con «dominio». Un recuadro dice que la recíproca falla, con el ejemplo $(x)\subset\mathbb Z[x]$. Debajo, el caso de $\mathbb Z$: $(0)$ es primo, $(p)$ es maximal, $(6)$ no es ninguno.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-8))

> **Laboratorio interactivo: ¿Primo o maximal? Elige un ideal y mira el cociente; el laboratorio dice si es dominio, cuerpo o ninguno**
>
> Elige un anillo ($\mathbb Z$, $\mathbb Z[x]$ o $\mathbb R[x]$) y un ideal. Para $\mathbb Z$ se elige $n$ y se dibujan los ideales que contienen a $(n)$. La lectura identifica el cociente, dice si es dominio y si es cuerpo, y da el producto $ab\in I$ con $a,b\notin I$ cuando el ideal no es primo, o el ideal intermedio cuando no es maximal.
>
> Cada línea es una inclusión (el de abajo cabe en el de arriba). Un ideal es maximal si está justo debajo de todo el anillo; es primo si el cociente es un dominio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-5

> **En la práctica.** **La aritmética de la máquina es aritmética de un anillo.** Un entero sin signo de 64 bits suma y multiplica módulo $2^{64}$: sus valores son $\mathbb Z/2^{64}\mathbb Z$. El «desbordamiento» (*overflow*) no es un error de cálculo, sino el anillo funcionando. Como $2^{64}$ solo tiene el factor primo 2, por [Proposición 6.6](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidades-zn) las unidades son exactamente los **impares**, y los pares distintos de cero son divisores de cero: $2\cdot2^{63}=0$. Que los impares tengan inverso se aprovecha: los compiladores sustituyen una división exacta entre una constante impar por una multiplicación por su inverso módulo $2^{64}$, mucho más barata (la idea está en un artículo de Granlund y Montgomery de 1994). Y como $\mathbb Z/2^{64}\mathbb Z$ no es dominio, de $ab=0$ no se concluye $a=0$ o $b=0$, y hay que tenerlo presente al razonar sobre sumas de comprobación (*checksums*) y funciones de dispersión (*hash functions*).

### Práctica (en la terminal): Qué relojes son cuerpos, y los enteros de 64 bits

Vas a recorrer $\mathbb Z/n\mathbb Z$ para $n$ de 2 a 30 y marcar cuándo todo elemento no nulo tiene inverso, y después a mirar el anillo $\mathbb Z/2^{64}\mathbb Z$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `anillos.py` dentro de `algebra-abstracta`.

```
"""Z/nZ: unidades, divisores de cero y cuándo es cuerpo. Uso: python anillos.py"""
from math import gcd
from sympy import isprime

print(" n  unidades  divisores_de_cero  cuerpo  n_primo")
for n in range(2, 31):
    unidades = [a for a in range(1, n) if any(a * b % n == 1 for b in range(1, n))]
    divisores = [a for a in range(1, n) if any(a * b % n == 0 for b in range(1, n))]
    cuerpo = len(unidades) == n - 1
    print(f"{n:2d}  {len(unidades):8d}  {len(divisores):17d}  {str(cuerpo):6}  {isprime(n)}")
    assert cuerpo == isprime(n)
    assert set(unidades) == {a for a in range(1, n) if gcd(a, n) == 1}
    assert len(unidades) + len(divisores) == n - 1

m = 2 ** 64
inv3 = pow(3, -1, m)
print("inverso de 3 módulo 2^64:", inv3, " 3 * inverso =", 3 * inv3 % m)
print("21 / 3 con una multiplicación:", 21 * inv3 % m)
print("divisor de cero: 2 * 2^63 =", 2 * 2 ** 63 % m)
```

2. Córrelo:

```
# Windows
python anillos.py

# macOS y Linux
python3 anillos.py
```

**Qué observar:** en la columna «cuerpo» sale `True` exactamente cuando `n_primo` es `True` (y los `assert` no fallan): $\mathbb Z/n\mathbb Z$ es cuerpo si y solo si $n$ es primo, es decir, si y solo si $n\mathbb Z$ es maximal. Cuando $n$ no es primo, las unidades son las que cumplen $\operatorname{mcd}(a,n)=1$ y todo lo demás es un divisor de cero (por eso unidades y divisores de cero suman siempre $n-1$). En $\mathbb Z/2^{64}\mathbb Z$ el 3 tiene inverso y dividir $21$ entre 3 es multiplicar por él, mientras que $2\cdot2^{63}$ da 0: un par distinto de cero que anula a otro.

El nombre «ideal» es una herencia de la historia: la factorización única se pierde en algunos anillos de enteros, y Kummer la recuperó inventando números «ideales» que no estaban en el anillo. Dedekind vio que lo que importaba era el conjunto de múltiplos de un número ideal, y ese conjunto es un ideal.

*Diagrama: **De los números ideales a los anillos.** Una línea de tiempo con cuatro hitos: en 1846-47, Kummer introduce los «números ideales» para rescatar la factorización única en los enteros ciclotómicos; en 1871, Dedekind los reemplaza por los conjuntos de números que hoy se llaman ideales; en 1897, Hilbert usa la palabra «anillo» (*Zahlring*) en su informe sobre los números algebraicos; en 1921, Emmy Noether publica «Teoría de ideales en dominios de anillos» y pone los ideales en el centro del álgebra abstracta.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-9))

## Ejercicios

**Ejercicio 6.1** ★☆☆. Halla las unidades y los divisores de cero de $\mathbb Z/15\mathbb Z$, y un producto $ab=0$ con $a,b\ne0$.

**Pista.** Una clase $a$ es unidad si $\operatorname{mcd}(a,15)=1$; para el divisor, multiplica por $15/\operatorname{mcd}(a,15)$.

**Solución.** Las unidades son los $a$ con $\operatorname{mcd}(a,15)=1$: $1,2,4,7,8,11,13,14$ (ocho). Los divisores de cero son los demás distintos de 0: $3,5,6,9,10,12$. Por ejemplo $3\cdot5=15=0$ y $6\cdot10=60=0$.

**Ejercicio 6.2** ★☆☆. Con $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ y $B=\begin{pmatrix}1&0\\0&0\end{pmatrix}$, calcula $AB$ y $BA$. ¿Qué dice esto del anillo $M_2(\mathbb R)$?

**Solución.** $AB=O$ y $BA=\begin{pmatrix}0&1\\0&0\end{pmatrix}=A\ne O$. $M_2(\mathbb R)$ tiene divisores de cero y no es conmutativo: no es dominio ni cuerpo.

**Ejercicio 6.3** ★★☆. En un anillo conmutativo, $(a+b)^2=a^2+2ab+b^2$. Da un contraejemplo en $M_2(\mathbb R)$ con $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ y $B=\begin{pmatrix}0&0\\1&0\end{pmatrix}$.

**Pista.** Calcula $A^2$, $B^2$, $AB$ y $BA$ por separado; el desarrollo correcto es $A^2+AB+BA+B^2$.

**Solución.** $A^2=B^2=O$, $AB=\begin{pmatrix}1&0\\0&0\end{pmatrix}$, $BA=\begin{pmatrix}0&0\\0&1\end{pmatrix}$. Luego $(A+B)^2=AB+BA=I$, mientras que $A^2+2AB+B^2=2AB=\begin{pmatrix}2&0\\0&0\end{pmatrix}\ne I$. Falla porque $AB\ne BA$.

**Ejercicio 6.4** ★★☆. Halla todos los ideales de $\mathbb Z/12\mathbb Z$ y señala cuáles son primos y cuáles maximales.

**Pista.** En $\mathbb Z/12\mathbb Z$ multiplicar por $r$ es sumar $r$ veces, así que todo subgrupo aditivo es ideal. Los subgrupos del cíclico son uno por cada divisor de 12 ([Teorema 1.16](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-subgrupos-ciclico)).

**Solución.** Hay seis: $(0)$, $(6)=\{0,6\}$, $(4)=\{0,4,8\}$, $(3)=\{0,3,6,9\}$, $(2)=\{0,2,4,6,8,10\}$ y $(1)$, todo el anillo. Los cocientes son $\mathbb Z/12$, $\mathbb Z/6$, $\mathbb Z/4$, $\mathbb Z/3$, $\mathbb Z/2$ y $0$. Son primos $(2)$ y $(3)$ (los cocientes $\mathbb Z/2$ y $\mathbb Z/3$ son cuerpos), y también son los maximales. $(0)$, $(4)$ y $(6)$ no son primos: $3\cdot4=0\in(0)$, $2\cdot2=4\in(4)$ sin que $2\in(4)$, y $2\cdot3=6\in(6)$.

**Ejercicio 6.5** ★★☆. Demuestra que la suma $I+J=\{a+b:a\in I,b\in J\}$ y la intersección $I\cap J$ de dos ideales son ideales. Halla $(2)\cap(3)$ y $(2)+(3)$ en $\mathbb Z$.

**Solución.** Ambos contienen a 0 y son cerrados bajo diferencia. Si $r\in R$: $r(a+b)=ra+rb\in I+J$, y si $x\in I\cap J$, $rx$ está en $I$ y en $J$. Un entero está en $(2)\cap(3)$ si es múltiplo de 2 y de 3, es decir, de 6: $(2)\cap(3)=(6)$. Y $(2)+(3)=(\operatorname{mcd}(2,3))=(1)=\mathbb Z$, porque $1=3-2$.

**Ejercicio 6.6** ★★☆. Usa [Proposición 6.17](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cuerpo-inyectivo) para demostrar que no existe ningún homomorfismo de anillos $\mathbb Q\to\mathbb Z/7\mathbb Z$ ni $\mathbb R\to\mathbb Q$.

**Pista.** Un homomorfismo que sale de un cuerpo es inyectivo: compara los tamaños de los dos conjuntos.

**Solución.** Un homomorfismo $\mathbb Q\to\mathbb Z/7\mathbb Z$ sería inyectivo, pero $\mathbb Q$ es infinito y $\mathbb Z/7\mathbb Z$ tiene $7$ elementos. Uno $\mathbb R\to\mathbb Q$ también sería inyectivo, pero $\mathbb R$ no es numerable y $\mathbb Q$ sí.

**Ejercicio 6.7** ★★★. Demuestra que en $\mathbb Z/n\mathbb Z$ todo ideal primo es maximal.

**Pista.** Si $P$ es primo en $R=\mathbb Z/n\mathbb Z$, ¿cómo es $R/P$? ¿Es finito? Usa [Teorema 6.8](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-dominio-finito).

**Solución.** Si $P$ es primo, $R/P$ es un dominio de integridad ([Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal)(a)). Como $R$ es finito, $R/P$ es finito, y un dominio finito es un cuerpo ([Teorema 6.8](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-dominio-finito)). Por (b), $P$ es maximal.

**Ejercicio 6.8** ★★★. Demuestra que $\mathbb Z/6\mathbb Z\cong\mathbb Z/2\mathbb Z\times\mathbb Z/3\mathbb Z$ como anillos, con las operaciones por coordenadas, y que el producto tiene divisores de cero aunque ambos factores son cuerpos.

**Pista.** Define $f(a)=(a\bmod2,\ a\bmod3)$. ¿Está bien definida? ¿Cuál es su núcleo? Cuenta elementos.

**Solución.** $f(a)=(a\bmod2,a\bmod3)$ está bien definida en $\mathbb Z/6\mathbb Z$ porque $2\mid6$ y $3\mid6$, y es un homomorfismo de anillos con $f(1)=(1,1)$. Su núcleo son los $a$ con $2\mid a$ y $3\mid a$, es decir, múltiplos de 6: solo el $0$. Es inyectiva, y como los dos conjuntos tienen 6 elementos, es biyectiva. En el producto, $(1,0)\cdot(0,1)=(0,0)$ con los dos factores distintos de cero.

## Con la IA

### Prompt para la IA: Ideales con contraejemplos

```
Dame cinco subconjuntos de $\mathbb Z[x]$ y pregúntame, sin justificar, si son ideales. Yo respondo y justifico; tú revisas mis razones. Incluye uno que sea subanillo y no ideal, uno que sea ideal primo y no maximal, y uno que sea maximal. Si me equivoco, no me des la respuesta: pídeme un elemento concreto que rompa la condición.
```

### Prompt para la IA: Cocientes que no conozco

```
Explícame con una analogía de la vida diaria por qué $\mathbb Z/n\mathbb Z$ es cuerpo solo si $n$ es primo, y luego propón tres anillos cociente de $\mathbb Z[x]$ para que yo diga, sin cálculos largos, si son dominio, cuerpo o ninguno. Después revísame con el teorema del capítulo.
```

## La idea clave

Los ideales son a los anillos lo que los subgrupos normales a los grupos: permiten cocientar.

## Pruébate

### Pruébate

- **¿Qué hace que un subconjunto de un anillo sea un ideal y no solo un subanillo?**
  Respuesta: Que absorba productos: $ra\in I$ para todo $r\in R$ y $a\in I$.
- **¿Cuándo es $a$ una unidad de $\mathbb Z/n\mathbb Z$?**
  Respuesta: Cuando $\operatorname{mcd}(a,n)=1$; si no, es un divisor de cero.
- **¿Qué ideal genera $(12,18)$ en $\mathbb Z$?**
  Respuesta: $(6)$, el generado por el máximo común divisor.
- **¿Qué dice el teorema de isomorfismo para anillos?**
  Respuesta: $R/\ker f\cong\operatorname{Im}f$.
- **¿Cuál es la diferencia entre ideal primo e ideal maximal?**
  Respuesta: Primo: $ab\in P$ implica $a\in P$ o $b\in P$. Maximal: no cabe un ideal propio más grande. Maximal implica primo y no al revés.
- **¿Cuándo es $R/I$ un dominio y cuándo un cuerpo?**
  Respuesta: Dominio si $I$ es primo, cuerpo si $I$ es maximal.
- **¿Por qué un dominio finito es un cuerpo?**
  Respuesta: Multiplicar por $a\ne0$ es inyectivo, luego sobreyectivo en un conjunto finito, y alcanza el 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los cuaterniones y por qué forman un anillo de división sin ser un cuerpo?
   Pista: busca «quaternions division ring Hamilton».
2. ¿Qué dice el teorema chino del resto en lenguaje de ideales (ideales comaximales)?
   Pista: busca «Chinese remainder theorem ring ideals coprime».
3. ¿Qué es el espectro primo $\operatorname{Spec}R$ de un anillo y por qué los ideales primos se tratan como «puntos»?
   Pista: busca «spectrum of a ring prime ideals Zariski topology».
4. ¿Cómo calcula un compilador el inverso de un impar módulo $2^{64}$ sin dividir?
   Pista: busca «modular multiplicative inverse Newton iteration power of two».
5. ¿Qué dice el teorema de Wedderburn–Artin sobre los anillos semisimples y por qué en él aparecen anillos de matrices?
   Pista: busca «Artin–Wedderburn theorem semisimple ring matrix».

## Para saber más

### Para saber más

- [Anillo (matemática)](https://es.wikipedia.org/wiki/Anillo_(matem%C3%A1tica)) · definición, ejemplos y clases de anillos, en español
- [Ideal (ring theory)](https://en.wikipedia.org/wiki/Ideal_(ring_theory)) · ideales, ideales generados y su historia, en inglés
- [Quotient ring](https://en.wikipedia.org/wiki/Quotient_ring) · anillos cociente y los teoremas de isomorfismo, en inglés
- [Prime ideal](https://en.wikipedia.org/wiki/Prime_ideal) · ideales primos y maximales y su relación con los cocientes, en inglés
- [Division by invariant integers using multiplication](https://gmplib.org/~tege/divcnst-pldi94.pdf) · Granlund y Montgomery, 1994, sobre dividir con multiplicaciones, en inglés
- [Ring (mathematics)](https://en.wikipedia.org/wiki/Ring_(mathematics)) · definición, ejemplos e historia de los anillos, en inglés
