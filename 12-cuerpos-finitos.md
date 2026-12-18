---
titulo: "Cuerpos finitos"
curso: "Álgebra abstracta"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuerpos finitos

*En un reloj de siete horas se suma, se resta, se multiplica y se divide entre todo lo que no es cero, como con los números racionales, pero con solo siete números. ¿Hay relojes así de otros tamaños? De cuatro, de ocho y de nueve horas, sí; de seis, no. Este capítulo muestra que un cuerpo finito siempre tiene una potencia de primo de elementos, que para cada tamaño hay uno solo, que todos sus elementos no nulos son potencias de uno, y que elevar a la p lo mueve sin romper nada. Con ellos funcionan el cifrado AES, las curvas elípticas y los códigos que corrigen un disco rayado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Los cuerpos Z/pZ

Un reloj de siete horas suma y resta sin problema, como cualquier reloj. Lo especial del reloj de siete es que también se puede dividir: para cada hora distinta de cero hay otra que la deshace al multiplicar. Un **cuerpo** (*field*) es justo eso: un anillo conmutativo con $1\neq0$ donde todo elemento no nulo tiene inverso ([Definición 6.3](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-clases)). Los cuerpos conocidos, $\mathbb Q$, $\mathbb R$ y $\mathbb C$, tienen infinitos elementos. Aquí interesan los que tienen un número finito.

**Definición 12.1** (el cuerpo $\mathbb F_p$). Para un primo $p$, el conjunto $\mathbb F_p=\mathbb Z/p\mathbb Z=\{0,1,\dots,p-1\}$ con la suma y el producto módulo $p$ es el **cuerpo primo** (*prime field*) de $p$ elementos.

**Proposición 12.2**. Para todo primo $p$, $\mathbb F_p$ es un cuerpo.

La idea: el inverso de $a$ sale de la identidad de Bézout.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-fp-cuerpo).** $\mathbb Z/p\mathbb Z$ es un anillo conmutativo con $1\neq0$, así que solo falta el inverso. Sea $0<a<p$. Como $p$ es primo, $\operatorname{mcd}(a,p)=1$, y por Bézout ([capítulo 12 de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)) hay enteros $u,v$ con $ua+vp=1$. Módulo $p$ queda $ua\equiv1$: $u$ es el inverso de $a$ ([capítulo 13](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)). Es el caso $R=\mathbb Z$ de [Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal): $p\mathbb Z$ es maximal. $\blacksquare$

∎

En $\mathbb F_7$ cada número tiene su pareja: $2\cdot4=8\equiv1$, $3\cdot5=15\equiv1$, y $1$ y $6$ son su propio inverso ($6\cdot6=36\equiv1$). Solo el $0$ se queda sin inverso, como en todo cuerpo.

*Diagrama: **El reloj de siete horas.** Cada hora no nula se une con su inverso. Como $7$ es primo, no sobra ninguna.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-1))

En $\mathbb F_2=\{0,1\}$ la suma es el «o exclusivo» (*exclusive or*, XOR) de los bits y el producto es la «y» (*and*, AND): el cuerpo más pequeño es la aritmética de un bit. En cambio $\mathbb Z/6\mathbb Z$ no es cuerpo: $2\cdot3=0$ con $2,3\neq0$, es decir, tiene **divisores de cero** (*zero divisors*: números no nulos cuyo producto es $0$; [Definición 6.4](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-divisor-cero)). Y $\mathbb Z/4\mathbb Z$ tampoco: $2\cdot2=0$. ¿Hay otro cuerpo de cuatro elementos, que no sea el reloj de cuatro horas? Lo hay, pero se construye distinto, como se verá en la sección 3.

## El orden de un cuerpo finito es una potencia de primo

Una analogía: las direcciones de un edificio. Si cada dato necesita $n$ coordenadas y cada coordenada toma $p$ valores, hay $p^n$ datos posibles. Un cuerpo finito se comporta así: sus elementos son $n$-adas de elementos de $\mathbb F_p$. La razón es que sumar $1$ muchas veces tiene que terminar en $0$, y eso fija el $p$.

**Teorema 12.3** (el orden de un cuerpo finito). Sea $F$ un cuerpo finito. Entonces la **característica** (*characteristic*: el menor $m>0$ con $m\cdot1=0$) $\operatorname{car}(F)=p$ es un primo y $\lvert F\rvert=p^n$, donde $n=[F:\mathbb F_p]$ es la dimensión de $F$ como espacio vectorial sobre $\mathbb F_p$.

La idea: $F$ contiene a $\mathbb F_p$, y un espacio vectorial de dimensión $n$ sobre un cuerpo de $p$ elementos tiene $p^n$ vectores.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-orden).** Como $F$ es finito, los múltiplos $1,\ 1+1,\ 1+1+1,\dots$ no pueden ser todos distintos: hay $m>0$ con $m\cdot1=0$. La característica es entonces un entero positivo, y es un primo $p$ por [Definición 11.16](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-caracteristica). El homomorfismo $\mathbb Z\to F$, $k\mapsto k\cdot1$, tiene núcleo $p\mathbb Z$, y su imagen es una copia de $\mathbb Z/p\mathbb Z=\mathbb F_p$ dentro de $F$ ([Definición 6.14](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-homomorfismo)); la identificamos con $\mathbb F_p$. Multiplicar elementos de $F$ por escalares de $\mathbb F_p$ hace de $F$ un espacio vectorial sobre $\mathbb F_p$, de dimensión finita $n$ porque $F$ es finito. Una base $e_1,\dots,e_n$ da una correspondencia uno a uno entre $F$ y $\mathbb F_p^n$, $a_1e_1+\cdots+a_ne_n\leftrightarrow(a_1,\dots,a_n)$ ([bases y dimensión](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)). Por tanto $\lvert F\rvert=p^n$. $\blacksquare$

∎

El teorema descarta tamaños: no hay cuerpos de $6$, $10$, $12$, $14$ ni $15$ elementos, porque ninguno es potencia de un primo. Y todos los elementos no nulos de $F$ tienen orden aditivo $p$ ($p\cdot a=(p\cdot1)a=0$): la suma de un cuerpo finito es siempre la de $\mathbb F_p^n$, por muy raro que parezca el producto. Tamaños como $4$, $8$, $9$, $16$, $25$ y $27$ son candidatos; que de verdad existan es el tema de las secciones 3 y 5.

> **Laboratorio interactivo: Un cuerpo de 6 elementos: mira la tabla del producto de Z/6Z y descubre qué axioma se rompe**
>
> Elige $q$ de 2 a 16 y mira la tabla del producto de $\mathbb Z/q\mathbb Z$: las filas sin 1 (elementos sin inverso) y los productos 0 de números no nulos. Con $q=6$ se rompe el inverso; con $q=4$, $8$ o $9$ a la derecha aparece el cuerpo que sí existe.
>
> Se intenta construir un cuerpo con q elementos usando las clases módulo q. Una fila marcada con ✗ no contiene ningún 1: ese elemento no tiene inverso. Si q es potencia de primo, a la derecha aparece el cuerpo que sí existe, con otra tabla.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-lab-3

## Construir GF(pⁿ) como Z/pZ[x]/(f)

Para fabricar $\mathbb C$ se le agrega a $\mathbb R$ una raíz del polinomio irreducible $x^2+1$: $\mathbb C\cong\mathbb R[x]/(x^2+1)$ ([Teorema 9.17](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-complejos)). El truco sirve en cualquier cuerpo, incluidos los finitos.

**Teorema 12.4** (construcción de $\mathbb F_{p^n}$). Sea $f\in\mathbb F_p[x]$ irreducible de grado $n$. Entonces $F=\mathbb F_p[x]/(f)$ es un cuerpo con $p^n$ elementos. Si $\alpha$ es la clase de $x$, cada elemento de $F$ se escribe de una sola manera como $a_0+a_1\alpha+\cdots+a_{n-1}\alpha^{n-1}$ con $a_i\in\mathbb F_p$, y $f(\alpha)=0$.

**Demostración · [Teorema 12.4](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-construccion).** Que $F$ es un cuerpo es [Teorema 9.15](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-cociente-cuerpo). Por el algoritmo de la división ([Teorema 9.1](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclideo)), cada clase tiene un único representante de grado menor que $n$: $a_0+\cdots+a_{n-1}x^{n-1}$, con $n$ coeficientes de $p$ valores cada uno. Hay $p^n$ clases. Y $f(\alpha)$ es la clase de $f(x)$, que es $0$. $\blacksquare$

∎

Se escribe $\mathrm{GF}(p^n)$ por el cuerpo de Galois (*Galois field*); en la sección 5 se verá que no hace falta decir cuál $f$. Tres ejemplos, que son los de este capítulo.

**Ejemplo 12.5** (GF(4)). $f=x^2+x+1$ es irreducible sobre $\mathbb F_2$ (no vale $0$ en $0$ ni en $1$). Con $\omega$ la clase de $x$, $\mathrm{GF}(4)=\{0,1,\omega,\omega+1\}$ y $\omega^2=\omega+1$. Entonces $\omega(\omega+1)=\omega^2+\omega=1$: $\omega$ y $\omega+1$ son inversos. Es el reloj de cuatro elementos que $\mathbb Z/4\mathbb Z$ no era.

**Ejemplo 12.6** (GF(8)). $f=x^3+x+1$ es irreducible sobre $\mathbb F_2$: un cúbico sin raíces no se factoriza ([Proposición 9.13](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-grado-23)), y $f(0)=f(1)=1$. Con $\alpha^3=\alpha+1$, las potencias de $\alpha$ son $\alpha^0=1$, $\alpha^1=\alpha$, $\alpha^2$, $\alpha^3=\alpha+1$, $\alpha^4=\alpha^2+\alpha$, $\alpha^5=\alpha^2+\alpha+1$, $\alpha^6=\alpha^2+1$, y $\alpha^7=1$. Para multiplicar se expande y se reduce: $(\alpha^2+1)(\alpha+1)=\alpha^3+\alpha^2+\alpha+1=(\alpha+1)+\alpha^2+\alpha+1=\alpha^2$. Con potencias es más corto: $\alpha^6\cdot\alpha^3=\alpha^9=\alpha^2$. El inverso de $\alpha$ es $\alpha^6=\alpha^2+1$, porque $\alpha(\alpha^2+1)=\alpha^3+\alpha=1$.

**Ejemplo 12.7** (GF(9)). $x^2+1$ es irreducible sobre $\mathbb F_3$ (los cuadrados de $\mathbb F_3$ son $0$ y $1$, nunca $-1=2$). Con $i^2=-1$, $\mathrm{GF}(9)=\{a+bi:a,b\in\mathbb F_3\}$: son los enteros de Gauss módulo $3$ ($3\equiv3\pmod4$ sigue siendo primo en $\mathbb Z[i]$, [Definición 8.4](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-gauss)). Se calcula como con los complejos: $(1+i)^2=1+2i+i^2=2i$.

*Diagrama: **GF(8) como espacio de dimensión 3.** Cada elemento es $a_0+a_1\alpha+a_2\alpha^2$ con coeficientes $0$ o $1$: ocho vértices de un cubo. Sumar $1$, $\alpha$ o $\alpha^2$ es mover un vértice a lo largo de una arista.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-2))

*Diagrama: **Las potencias de $\alpha$ en GF(8).** Multiplicar por $\alpha$ es dar un paso por el círculo; a los siete pasos se vuelve a $1$. El $0$ queda aparte.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-3))

*Diagrama: **Multiplicar en GF(8).** Se multiplica como polinomios, se reduce con $\alpha^3=\alpha+1$ y se comprueba con las potencias.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-4))

> **Laboratorio interactivo: GF(8) por dentro: elige un polinomio irreducible de grado 3 y mira las tablas de suma y producto**
>
> Elige $f$ de grado 3 sobre $\mathbb Z/2\mathbb Z$ y mira las tablas de $\mathrm{GF}(8)$. El producto se explica paso a paso; con un polinomio reducible aparecen divisores de cero. Con el otro irreducible sale otra tabla del mismo cuerpo.
>
> Cada elemento es un código del 0 al 7 (los coeficientes de 1, α y α² leídos como un número en base 2). Toca una casilla para elegir a y b. Una casilla con borde naranja es un producto 0 de dos números distintos de cero: con ese polinomio no hay cuerpo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-lab-1

El inverso de un elemento no se busca a ciegas: es el algoritmo de Euclides de siempre. Si $a(\alpha)\neq0$ y $f$ es irreducible, $\operatorname{mcd}(a,f)=1$ y Bézout para polinomios ([Definición 9.4](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-mcd)) da $u,v$ con $ua+vf=1$; al sustituir $x=\alpha$ queda $u(\alpha)a(\alpha)=1$, porque $f(\alpha)=0$. Es lo que hace `invert` en la práctica del final. A mano, cuando se conocen las potencias, es más corto: en $\mathrm{GF}(8)$, $\alpha+1=\alpha^3$ y entonces $(\alpha+1)^{-1}=\alpha^{-3}=\alpha^4=\alpha^2+\alpha$.

*Diagrama: **El inverso por Euclides.** Se divide $f$ entre $a=\alpha+1$, se despeja el resto $1$ y se sustituye $x=\alpha$: el inverso de $\alpha+1$ en $\mathrm{GF}(8)$ es $\alpha^2+\alpha$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-10))

Que $f$ sea irreducible es necesario. Con $f=x^2+1$ sobre $\mathbb F_2$, que se factoriza como $(x+1)^2$, el cociente $\mathbb F_2[x]/(x^2+1)$ tiene cuatro elementos, pero $(\alpha+1)^2=\alpha^2+1=0$ con $\alpha+1\neq0$: tiene divisores de cero y no es un cuerpo.

¿Cómo se sabe que $f$ es irreducible? En grado $2$ y $3$ basta ver que no tiene raíces ([Proposición 9.13](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-grado-23)): un factor propio tendría grado $1$. En grado $4$ ya no basta: $x^4+x^2+1=(x^2+x+1)^2$ sobre $\mathbb F_2$ no tiene raíces y no es irreducible. El laboratorio de abajo prueba todos los polinomios de grado $2$ a $4$.

> **Laboratorio interactivo: ¿Irreducible módulo p? Prueba polinomios de grado 2 y 3 sobre Z/2Z y Z/3Z buscando raíces y mira cuántos quedan**
>
> Elige $p$ y el grado y mira todos los polinomios mónicos: en verde los irreducibles y en naranja los que se factorizan. Toca uno para ver sus valores y su factorización. Hay uno de grado 2 sobre $\mathbb Z/2\mathbb Z$, dos de grado 3, tres de grado 2 y ocho de grado 3 sobre $\mathbb Z/3\mathbb Z$.
>
> Cada casilla es un polinomio mónico. Toca una para ver sus valores en Z/pZ (¿tiene raíces?) y su factorización. Con grado 4 aparecen polinomios sin raíces que aun así se factorizan.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-lab-4

## El grupo multiplicativo es cíclico: elementos primitivos

En $\mathrm{GF}(8)$ los siete elementos no nulos son $\alpha^0,\dots,\alpha^6$: un solo elemento los genera a todos, como la manecilla de un reloj que, de paso en paso, visita todas las horas. En $\mathbb F_7$ pasa lo mismo con el $3$: sus potencias son $3,2,6,4,5,1$. Esto vale en todo cuerpo finito, y la razón es la cuenta de cuántos elementos tiene cada orden.

**Definición 12.8** (elemento primitivo). Un **elemento primitivo** (*primitive element*) de un cuerpo finito $F$ es un generador del grupo multiplicativo $F^\times=F\setminus\{0\}$: un $\gamma$ cuyas potencias recorren todos los elementos no nulos. Un polinomio irreducible $f$ es **primitivo** (*primitive polynomial*) si la clase de $x$ en $\mathbb F_p[x]/(f)$ es un elemento primitivo.

Para la cuenta hace falta una identidad sobre la función $\varphi$ de Euler.

**Lema 12.9** (suma de $\varphi$ sobre los divisores). Para todo $N\ge1$, $\sum_{d\mid N}\varphi(d)=N$.

**Demostración · [Lema 12.9](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-suma-phi).** Se escriben las $N$ fracciones $k/N$ con $1\le k\le N$ y cada una se simplifica a la forma $a/d$ con $\operatorname{mcd}(a,d)=1$. El denominador $d$ divide a $N$, y para cada $d\mid N$ hay exactamente $\varphi(d)$ numeradores $a$ posibles (con $1\le a\le d$ coprimo con $d$). Contar las fracciones de las dos maneras da $N=\sum_{d\mid N}\varphi(d)$. $\blacksquare$

∎

**Teorema 12.10** (el grupo multiplicativo es cíclico). Para todo cuerpo finito $F$, el grupo $F^\times$ es cíclico. En particular, $F$ tiene un elemento primitivo, y tiene exactamente $\varphi(q-1)$, con $q=\lvert F\rvert$.

La idea: un polinomio $x^d-1$ tiene a lo sumo $d$ raíces en un cuerpo, así que no puede haber más de $\varphi(d)$ elementos de orden $d$. Pero la suma de todos esos $\varphi(d)$ ya da el total, de modo que ninguno puede faltar.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-ciclico).** Sea $N=q-1=\lvert F^\times\rvert$. Para cada $d\mid N$ sea $\psi(d)$ la cantidad de elementos de $F^\times$ de orden $d$. Se afirma que $\psi(d)\le\varphi(d)$. Si $\psi(d)=0$ no hay nada que probar. Si no, sea $a$ de orden $d$. Las potencias $1,a,\dots,a^{d-1}$ son $d$ raíces distintas de $x^d-1$, que tiene a lo sumo $d$ raíces en un cuerpo ([Teorema 9.7](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-raices)): son todas. Un elemento de orden $d$ es raíz de $x^d-1$, luego es $a^k$ para algún $k$, y $a^k$ tiene orden $d/\operatorname{mcd}(k,d)$, que es $d$ si y solo si $\operatorname{mcd}(k,d)=1$. Hay $\varphi(d)$ valores de $k$ así. Ahora bien, el orden de cada elemento divide a $N$ ([Corolario 2.5](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-divide)), así que $\sum_{d\mid N}\psi(d)=N=\sum_{d\mid N}\varphi(d)$ por [Lema 12.9](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-suma-phi). Como $\psi(d)\le\varphi(d)$ para todo $d$, la igualdad de las sumas obliga a $\psi(d)=\varphi(d)$ para todo $d$. En particular $\psi(N)=\varphi(N)\ge1$: hay elementos de orden $N$, y $F^\times$ es cíclico. $\blacksquare$

∎

**Ejemplo 12.11** (cuántos primitivos). En $\mathrm{GF}(8)$ hay $\varphi(7)=6$ elementos primitivos: todos menos $0$ y $1$. En $\mathrm{GF}(9)$ hay $\varphi(8)=4$: $1+i$, $1+2i$, $2+i$ y $2+2i$, de orden $8$, mientras $i$ tiene orden $4$ y $2=-1$ tiene orden $2$. En $\mathrm{GF}(256)$ hay $\varphi(255)=128$.

Ser irreducible no basta para que $\alpha$ sea primitivo. Sobre $\mathbb F_2$, tanto $x^4+x+1$ como $x^4+x^3+x^2+x+1$ son irreducibles de grado $4$ y dan $\mathrm{GF}(16)$. Con el primero $\alpha$ tiene orden $15$, y con el segundo orden $5$, porque $x^5-1=(x-1)(x^4+x^3+x^2+x+1)$ y entonces $\alpha^5=1$. El polinomio del cifrado AES (*Advanced Encryption Standard*), $x^8+x^4+x^3+x+1$, es otro ejemplo: es irreducible, pero $x$ tiene orden $51$; el elemento $x+1$ (el byte `0x03`) sí tiene orden $255$.

*Diagrama: **Irreducible no es primitivo.** Dos formas de construir GF(16): con $x^4+x+1$ las potencias de $\alpha$ dan una sola vuelta de $15$; con $x^4+x^3+x^2+x+1$ dan vueltas de $5$ y quedan tres.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-5))

> **Laboratorio interactivo: Elemento primitivo: eleva un elemento a potencias sucesivas y mira si recorre todo el cuerpo**
>
> Elige un cuerpo y un elemento. Los no nulos se colocan en un círculo en el orden de las potencias de un elemento primitivo, y las potencias del elemento elegido se unen con flechas: si no es primitivo, forman un polígono regular. La lectura cuenta cuántos elementos hay de cada orden.
>
> Los números dentro de los puntos son el exponente j de aʲ. Toca un punto para elegir ese elemento, o usa la lista. Con el deslizador reproduces las potencias una a una.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-lab-2

Por ejemplo, en $\mathbb F_7$ con $\gamma=3$ las potencias son $3^0,\dots,3^5=1,3,2,6,4,5$ (y $3^6=1$), y $5\cdot4=3^5\cdot3^4=3^9=3^3=6$, que es $20\bmod7$. Un elemento primitivo $\gamma$ convierte el producto en suma: si $a=\gamma^i$ y $b=\gamma^j$, entonces $ab=\gamma^{i+j}$, y el exponente solo cuenta módulo $q-1$. Una tabla de logaritmos (de $i$ a $\gamma^i$ y al revés) multiplica en un cuerpo finito con una suma y dos consultas. Calcular el exponente $i$ dado $a$ es el **logaritmo discreto** (*discrete logarithm*), la dificultad en que se apoya Diffie-Hellman ([Criptografía](https://aaramirez.github.io/criptografia/06-diffie-hellman.html)).

## Existencia y unicidad de GF(pⁿ)

Quedan dos preguntas: ¿existe un cuerpo de $p^n$ elementos para todo $p$ y todo $n$, y puede haber dos distintos del mismo tamaño? La respuesta a la segunda es la que justifica escribir «el» cuerpo $\mathrm{GF}(p^n)$. Hace falta un lema que en característica $p$ simplifica todo.

**Lema 12.12** (el sueño del novato). En un anillo conmutativo de característica $p$ primo, $(a+b)^p=a^p+b^p$, y entonces $(a+b)^{p^k}=a^{p^k}+b^{p^k}$ para todo $k\ge1$.

**Demostración · [Lema 12.12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-novato).** Por el binomio, $(a+b)^p=\sum_{j=0}^p\binom pj a^jb^{p-j}$, y para $0<j<p$ el coeficiente $\binom pj=\frac{p!}{j!(p-j)!}$ es divisible por $p$ (el $p$ del numerador no se cancela con ningún factor del denominador). Esos términos valen $0$. Para $p^k$ se repite el argumento $k$ veces. $\blacksquare$

∎

Se le llama el **sueño del novato** (*freshman's dream*) porque es lo que un estudiante cree que pasa siempre, y en característica $p$ es verdad.

**Teorema 12.13** (existencia y unicidad de $\mathbb F_{p^n}$). Para cada primo $p$ y cada $n\ge1$ existe un cuerpo con $q=p^n$ elementos, y dos cuerpos con $q$ elementos son isomorfos.

La idea: un cuerpo de $q$ elementos es exactamente el conjunto de raíces de $x^q-x$. Se toma el cuerpo de descomposición (*splitting field*: el cuerpo más chico donde el polinomio se parte en factores lineales) de ese polinomio sobre $\mathbb F_p$ y se queda uno con sus raíces.

**Demostración · [Teorema 12.13](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-existencia).** *Existencia.* Sea $L$ un cuerpo de descomposición de $g=x^q-x$ sobre $\mathbb F_p$ ([Definición 11.12](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-descomposicion)). Como $g'=qx^{q-1}-1=-1$ (porque $p\mid q$), $g$ no tiene raíces repetidas: si $(x-a)^2$ dividiera a $g$, $g'(a)$ sería $0$, y no lo es. Entonces $g$ tiene $q$ raíces distintas en $L$. Sea $E$ el conjunto de esas raíces. Si $a^q=a$ y $b^q=b$, por [Lema 12.12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-novato) $(a-b)^q=a^q-b^q=a-b$, y además $(ab)^q=ab$ y $(a^{-1})^q=a^{-1}$; también $0,1\in E$. Así $E$ es un **subcuerpo** (*subfield*: un subconjunto que es un cuerpo con las mismas operaciones) de $L$ con $q$ elementos.

*Unicidad.* Sea $F$ un cuerpo con $q$ elementos. Su grupo $F^\times$ tiene orden $q-1$, de modo que $a^{q-1}=1$ para todo $a\ne0$ ([Corolario 2.5](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-divide)) y $a^q=a$ para todo $a\in F$. Entonces $g=x^q-x$ tiene $q$ raíces en $F$, todas las de $F$, y $g=\prod_{a\in F}(x-a)$ se descompone en $F$ y $F$ está generado por sus raíces: es un cuerpo de descomposición de $g$ sobre $\mathbb F_p$. Los cuerpos de descomposición son únicos salvo isomorfismo ([Definición 11.12](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-descomposicion)). $\blacksquare$

∎

En particular, distintos polinomios irreducibles del mismo grado dan el mismo cuerpo, con otro disfraz. Los dos irreducibles cúbicos de $\mathbb F_2$ construyen $\mathrm{GF}(8)$: si $\alpha$ cumple $\alpha^3=\alpha+1$, las raíces de $x^3+x^2+1$ son $\alpha^{-1}=\alpha^6$, $\alpha^5$ y $\alpha^3$, y $\beta\mapsto\alpha^6$ lleva un cuerpo en el otro (el laboratorio 1 la muestra).

Tres consecuencias. Primera, existen polinomios irreducibles de todo grado sobre $\mathbb F_p$: si $\gamma$ es un elemento primitivo de $\mathrm{GF}(p^n)$, entonces $\mathrm{GF}(p^n)=\mathbb F_p(\gamma)$ y el minimal de $\gamma$ tiene grado $n$ ([Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple)).

**Proposición 12.14** (subcuerpos de $\mathbb F_{p^n}$). $\mathrm{GF}(p^n)$ contiene un subcuerpo con $p^m$ elementos si y solo si $m\mid n$, y entonces es único: el conjunto $\{a:a^{p^m}=a\}$.

**Demostración · [Proposición 12.14](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-subcuerpos).** Si $K\subseteq F=\mathrm{GF}(p^n)$ tiene $p^m$ elementos, la ley de la torre ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)) da $n=[F:\mathbb F_p]=[F:K]\,[K:\mathbb F_p]=[F:K]\,m$, de modo que $m\mid n$. Recíprocamente, sea $m\mid n$ y $S=\{a\in F:a^{p^m}=a\}$. Por [Lema 12.12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-novato) $S$ es un subcuerpo, y tiene $p^m$ elementos: $x^{p^m-1}-1$ divide a $x^{p^n-1}-1$ cuando $m\mid n$, luego $x^{p^m}-x$ divide a $x^{p^n}-x$, que tiene $p^n$ raíces distintas en $F$ por la demostración anterior, y todas las raíces de $x^{p^m}-x$ están entre ellas. Un subcuerpo con $p^m$ elementos cumple $a^{p^m}=a$ para todos sus elementos, así que está dentro de $S$ y, por tener el mismo número de elementos, es igual a $S$. $\blacksquare$

∎

*Diagrama: **Subcuerpos de GF(2¹²).** Uno por cada divisor de $12$, ordenados por divisibilidad: $\mathrm{GF}(2^m)\subseteq\mathrm{GF}(2^n)$ si y solo si $m\mid n$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-6))

Tercera consecuencia: $x^{p^n}-x$ es el producto de todos los mónicos irreducibles de $\mathbb F_p[x]$ cuyo grado divide a $n$ (cada uno una sola vez). Si $N_d$ es la cantidad de irreducibles mónicos de grado $d$, comparando grados sale $p^n=\sum_{d\mid n}d\,N_d$. Con $p=3$: $9=1\cdot3+2N_2$ da $N_2=3$, y $27=1\cdot3+3N_3$ da $N_3=8$. Con $p=2$: $8=1\cdot2+3N_3$ da $N_3=2$, y $16=2+2\cdot1+4N_4$ da $N_4=3$. Son los conteos del laboratorio 4.

## El automorfismo de Frobenius

Un cuerpo finito tiene una simetría que no existe en $\mathbb R$: elevar a la $p$. Aplicarla a una suma es repartirla ([Lema 12.12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-novato)), y aplicarla a un producto también, de modo que no rompe la estructura. Es el análogo de la conjugación en $\mathbb C$, que cambia $i$ por $-i$ sin tocar los reales.

**Definición 12.15** (Frobenius). El **automorfismo de Frobenius** (*Frobenius endomorphism*) de un cuerpo $F$ de característica $p$ es $\operatorname{Frob}\colon F\to F$, $\operatorname{Frob}(a)=a^p$.

**Teorema 12.16** (el automorfismo de Frobenius). Sea $F=\mathrm{GF}(p^n)$. Entonces $\operatorname{Frob}$ es un isomorfismo de $F$ en sí mismo que deja fijos exactamente los elementos de $\mathbb F_p$, y $\operatorname{Frob}^k=\mathrm{id}$ si y solo si $n\mid k$: genera un grupo cíclico de orden $n$.

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-frobenius).** Conserva el producto, $(ab)^p=a^pb^p$, la suma por [Lema 12.12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-novato) y $\operatorname{Frob}(1)=1$: es un homomorfismo de cuerpos. Es inyectivo (su núcleo es un ideal propio del cuerpo $F$, luego $\{0\}$) y, como $F$ es finito, también sobreyectivo. Un elemento queda fijo si $a^p=a$, es decir, si es raíz de $x^p-x$, que tiene a lo sumo $p$ raíces ([Teorema 9.7](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-raices)); los $p$ elementos de $\mathbb F_p$ lo son por [Teorema 2.8](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-fermat-euler), luego son todas. Por último, $\operatorname{Frob}^k(a)=a^{p^k}$, y $\operatorname{Frob}^k=\mathrm{id}$ significa que los $p^n$ elementos de $F$ son raíces de $x^{p^k}-x$: eso exige $p^n\le p^k$, es decir, $k\ge n$. Y $\operatorname{Frob}^n=\mathrm{id}$ porque $a^{p^n}=a$ en $F$ (sección 5). Entonces $\operatorname{Frob}^k=\mathrm{id}$ si y solo si $n\mid k$: si $k=sn+r$ con $0\le r<n$, $\operatorname{Frob}^k=\operatorname{Frob}^r$, que solo es la identidad si $r=0$. $\blacksquare$

∎

**Ejemplo 12.17** (Frobenius en GF(9)). Como $p=3$, $\operatorname{Frob}(a+bi)=(a+bi)^3=a^3+b^3i^3=a-bi$ (porque $a^3=a$, $b^3=b$ en $\mathbb F_3$ y $i^3=-i$). Deja fijos $0,1,2$, y como permutación de los nueve elementos es $(i\ \ 2i)(1+i\ \ 1+2i)(2+i\ \ 2+2i)$, de orden $2=n$. Es la conjugación compleja de $\mathrm{GF}(9)$ sobre $\mathbb F_3$.

*Diagrama: **Frobenius en GF(9).** Fija los tres elementos de $\mathbb F_3$ e intercambia los otros seis por parejas, igual que la conjugación en $\mathbb C$ fija a $\mathbb R$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-7))

Frobenius mueve las raíces de un polinomio entre sí: si $f\in\mathbb F_p[x]$ y $f(\beta)=0$, entonces $f(\beta^p)=f(\beta)^p=0$ (porque los coeficientes de $f$ son fijos). En $\mathrm{GF}(8)$, $\alpha$, $\alpha^2$ y $\alpha^4$ son las tres raíces de $x^3+x+1$ y $\alpha^3,\alpha^6,\alpha^5$ las de $x^3+x^2+1$: Frobenius las recorre en ciclo. Esos «conjugados» y el grupo que forman son la entrada al [capítulo 14](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html), donde $\operatorname{Gal}(\mathrm{GF}(p^n)/\mathbb F_p)$ resulta ser este mismo grupo cíclico de orden $n$.

> **Laboratorio interactivo: Frobenius: aplica x ↦ xᵖ a cada elemento de GF(9) y mira la permutación que deja fijo a Z/3Z**
>
> Elige un cuerpo y la potencia $k$: se dibuja la permutación $a\mapsto a^{p^k}$. Con $\mathrm{GF}(9)$ y $k=1$ se ve la permutación del ejemplo. Los elementos fijos son el subcuerpo $\mathrm{GF}(p^{\operatorname{mcd}(k,n)})$, y la órbita de un elemento da las raíces de su polinomio minimal.
>
> Frob(a) = aᵖ. La potencia k aplica Frob k veces: a ↦ a^(pᵏ). Con k = n, el grado del cuerpo, todo vuelve a su lugar. Toca un punto para elegir a.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-lab-5

## Donde se usan: AES y curvas elípticas (en Criptografía) y códigos correctores (en Teoría de la información)

Los cuerpos finitos nacieron en la teoría de números y llegaron a la computadora en el siglo XX.

*Diagrama: **Cinco fechas.** De Fermat a AES: el grupo de $\mathbb Z/p\mathbb Z$, la idea de Galois, la clasificación de Moore, los códigos de Reed y Solomon y el estándar de cifrado.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-8))

Hoy son la aritmética de la computadora, porque un byte es un elemento de $\mathrm{GF}(2^8)$ con solo reinterpretar sus bits. El cifrado AES trata cada byte como un polinomio de grado a lo sumo $7$ sobre $\mathbb F_2$ y multiplica módulo $x^8+x^4+x^3+x+1$ (el byte `0x11B`). Su **caja S** (*S-box*: la tabla fija que sustituye cada byte) empieza invirtiendo cada byte en ese cuerpo, y el ejemplo de la especificación es que el inverso de `0x53` es `0xCA`. El resto de AES se explica en [Criptografía](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html). Las curvas elípticas son ecuaciones cuyos puntos tienen coordenadas en $\mathbb F_p$ (con $p$ grande) o en $\mathrm{GF}(2^m)$, y sus operaciones usan inversos en el cuerpo; se tratan en [el capítulo de curvas elípticas](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html). Los códigos Reed-Solomon, que corrigen errores en códigos QR (*quick response*), discos ópticos y sistemas RAID (*redundant array of independent disks*) de nivel 6, trabajan con símbolos de $\mathrm{GF}(2^8)$ y con palabras que son polinomios; están en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html).

*Diagrama: **Un mismo objeto, tres usos.** En el centro, los cuerpos finitos; alrededor, tres lugares donde se calcula con ellos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#12-diagrama-9))

> **En la práctica.** **Multiplicar en GF(2⁸) rápido.** Multiplicar dos bytes como polinomios y reducir cuesta unas cuantas operaciones. Las implementaciones de software usan el elemento primitivo de la sección 4: guardan una tabla de potencias $\gamma^i$ y otra de logaritmos, y $ab=\gamma^{(\log a+\log b)\bmod255}$ se reduce a dos consultas y una suma. Los procesadores modernos llevan el cálculo en el circuito: las instrucciones AES-NI (*AES new instructions*) aplican una ronda de AES completa (incluida la inversión de la caja S), y PCLMULQDQ hace el producto «sin acarreo» de polinomios sobre $\mathbb F_2$, que es la multiplicación de $\mathrm{GF}(2^{128})$ con la que funciona el modo GCM (*Galois/Counter Mode*) de autenticación (con el polinomio $x^{128}+x^7+x^2+x+1$). Todos los estándares usan cuerpos isomorfos por la sección 5, aunque con otro polinomio: AES usa `0x11B` y los códigos QR y RAID 6 suelen usar `0x11D`, que corresponde a $x^8+x^4+x^3+x^2+1$. El cifrado en sí está en Criptografía.

### Práctica (en la terminal): GF(2⁸) con el polinomio de AES: el inverso de 0x53

Vas a construir $\mathrm{GF}(2^8)$ con SymPy, invertir el byte `0x53`, repetir el cálculo con una potencia, aplicar la transformación afín de la caja S y comparar los órdenes de `0x02` y `0x03`. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala (instala `sympy` y `numpy`). Existe también el paquete `galois`, que hace esto mismo con tablas, pero aquí se usa solo SymPy.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `gf256.py` dentro de `algebra-abstracta`.

```
"""GF(2^8) con el polinomio de AES: el inverso de 0x53, la caja S y el orden de 0x02 y 0x03.

Uso: python gf256.py
"""
from sympy import Poly, invert, symbols

x = symbols("x")
AES = Poly(x**8 + x**4 + x**3 + x + 1, x, modulus=2)
print("x^8 + x^4 + x^3 + x + 1 es irreducible sobre Z/2Z:", AES.is_irreducible)

def poly(b):
    """El byte 0x53 = 01010011 es el polinomio x^6 + x^4 + x + 1."""
    return Poly(sum(((b >> i) & 1) * x**i for i in range(8)), x, modulus=2)

def byte(p):
    return sum(int(c) << i for i, c in enumerate(reversed(p.all_coeffs())))

def mul(a, b):
    return (a * b).rem(AES)

a = poly(0x53)
inv = invert(a, AES)
print("inverso de 0x53:", hex(byte(inv)))
print("0x53 * inverso =", mul(a, inv).as_expr())

# El mismo inverso por otro camino: a^254 = a^(-1), porque a^255 = 1
r, base, e = poly(1), a, 254
while e:
    if e & 1:
        r = mul(r, base)
    base = mul(base, base)
    e >>= 1
print("0x53^254:", hex(byte(r)))

def sbox(b):
    """La caja S de AES: el inverso en GF(2^8) y después una transformación afín."""
    v = byte(invert(poly(b), AES)) if b else 0
    rot = lambda w, k: ((w << k) | (w >> (8 - k))) & 0xFF
    return v ^ rot(v, 1) ^ rot(v, 2) ^ rot(v, 3) ^ rot(v, 4) ^ 0x63

print("S(0x53) =", hex(sbox(0x53)))

def orden(b):
    k, c = 1, poly(b)
    while c != poly(1):
        c = mul(c, poly(b))
        k += 1
    return k

print("orden de 0x02 (la clase de x):", orden(0x02))
print("orden de 0x03 (x + 1):", orden(0x03))
```

2. Córrelo:

```
# Windows
python gf256.py

# macOS y Linux
python3 gf256.py
```

En esta máquina, la salida fue:

```
x^8 + x^4 + x^3 + x + 1 es irreducible sobre Z/2Z: True
inverso de 0x53: 0xca
0x53 * inverso = 1
0x53^254: 0xca
S(0x53) = 0xed
orden de 0x02 (la clase de x): 51
orden de 0x03 (x + 1): 255
```

**Qué observar:** el polinomio de AES es irreducible, así que $\mathbb F_2[x]/(f)$ es un cuerpo de $256$ elementos; el inverso de `0x53` es `0xCA` (el ejemplo de FIPS (*Federal Information Processing Standards*) 197) y se obtiene también como $a^{254}$, porque $a^{255}=1$ por Lagrange. La caja S manda `0x53` a `0xED` después de la transformación afín: el cálculo del inverso es la parte del cuerpo finito, y la afín es lineal. Y `0x02` tiene orden $51$, mientras que `0x03` tiene orden $255$: el polinomio es irreducible pero no primitivo, como en el ejemplo de $\mathrm{GF}(16)$.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Halla el inverso de $5$ en $\mathbb F_{13}$ y resuelve $5x+3=1$ en $\mathbb F_{13}$.

**Pista.** Busca $u$ con $5u\equiv1\pmod{13}$ mirando la lista $1,14,27,40,\dots$ (sumas de $13$ a partir de $1$) hasta hallar un múltiplo de $5$.

**Solución.** $5\cdot8=40=3\cdot13+1$, así que $5^{-1}=8$. De $5x=1-3=-2=11$ sale $x=11\cdot8=88\equiv10$. Comprobación: $5\cdot10+3=53=4\cdot13+1$.

**Ejercicio 12.2** ★☆☆. ¿Cuáles de estos tamaños pueden ser el orden de un cuerpo finito: $12$, $16$, $27$, $49$, $100$, $121$? En los que sí, di $p$ y $n$.

**Pista.** Factoriza cada número: debe ser potencia de un solo primo.

**Solución.** Sí: $16=2^4$, $27=3^3$, $49=7^2$, $121=11^2$. No: $12=2^2\cdot3$ y $100=2^2\cdot5^2$ no son potencias de un primo.

**Ejercicio 12.3** ★★☆. En $\mathrm{GF}(8)=\mathbb F_2[x]/(x^3+x+1)$ calcula $(\alpha^2+\alpha)(\alpha^2+1)$ y el inverso de $\alpha^2+\alpha$.

**Pista.** Escribe los elementos como potencias de $\alpha$: $\alpha^2+\alpha=\alpha^4$ y $\alpha^2+1=\alpha^6$.

**Solución.** El producto es $\alpha^{10}=\alpha^3=\alpha+1$. El inverso de $\alpha^4$ es $\alpha^{-4}=\alpha^3=\alpha+1$. Comprobación: $(\alpha^2+\alpha)(\alpha+1)=\alpha^3+\alpha^2+\alpha^2+\alpha=\alpha^3+\alpha=1$.

**Ejercicio 12.4** ★★☆. Decide cuáles de $x^2+1$, $x^2+x+1$ y $x^2+x+2$ dan un cuerpo de $9$ elementos al hacer el cociente de $\mathbb F_3[x]$. Para el que no lo da, halla un divisor de cero.

**Pista.** En grado $2$ basta buscar raíces en $\mathbb F_3$.

**Solución.** $x^2+1$: valores $1,2,2$, irreducible. $x^2+x+2$: valores $2,1,2$, irreducible. $x^2+x+1$: valores $1,0,1$, tiene la raíz $x=1$, y es $(x-1)^2$ módulo $3$. En el cociente, $\alpha-1\neq0$ cumple $(\alpha-1)^2=0$: divisor de cero (nilpotente).

**Ejercicio 12.5** ★★☆. En $\mathrm{GF}(16)=\mathbb F_2[x]/(x^4+x+1)$ comprueba que $\alpha^5=\alpha^2+\alpha$, que $\omega=\alpha^5$ cumple $\omega^2+\omega+1=0$, y deduce que $\{0,1,\alpha^5,\alpha^{10}\}$ es un subcuerpo con $4$ elementos.

**Pista.** $\alpha^4=\alpha+1$, luego $\alpha^5=\alpha^2+\alpha$. Para $\omega^2$, eleva al cuadrado término a término (sueño del novato).

**Solución.** $\alpha^5=\alpha\cdot\alpha^4=\alpha^2+\alpha$. $\omega^2=\alpha^4+\alpha^2=\alpha^2+\alpha+1$, así que $\omega^2+\omega+1=(\alpha^2+\alpha+1)+(\alpha^2+\alpha)+1=0$. Entonces $\omega$ es raíz de $x^2+x+1$ y $\mathbb F_2(\omega)\cong\mathrm{GF}(4)$ tiene $4$ elementos; son $0$, $1$, $\omega=\alpha^5$ y $\omega^2=\alpha^{10}$. Concuerda con [Proposición 12.14](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-subcuerpos): $2\mid4$.

**Ejercicio 12.6** ★★★. Demuestra el teorema de Wilson, $(p-1)!\equiv-1\pmod p$, escribiendo $x^{p-1}-1$ como producto en $\mathbb F_p[x]$.

**Pista.** Los elementos de $\mathbb F_p^\times$ son las raíces de $x^{p-1}-1$ (Fermat). Compara los términos constantes.

**Solución.** Por Fermat los $p-1$ elementos de $\mathbb F_p^\times$ son raíces de $x^{p-1}-1$, de grado $p-1$, mónico: $x^{p-1}-1=\prod_{a=1}^{p-1}(x-a)$. El término constante del producto es $(-1)^{p-1}(p-1)!$ y el del polinomio es $-1$. Si $p$ es impar, $(-1)^{p-1}=1$ y $(p-1)!=-1$. Si $p=2$, $1!=1=-1$ en $\mathbb F_2$.

**Ejercicio 12.7** ★★★. Sea $\beta$ una raíz de $x^3+x+1$ en $\mathrm{GF}(8)$. Demuestra que $\beta^2$ y $\beta^4$ también son raíces, y que $\beta^8=\beta$.

**Pista.** Para el primero, usa que $f(\beta^2)=f(\beta)^2$ por [Lema 12.12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-novato) y que los coeficientes de $f$ valen $0$ o $1$.

**Solución.** En $\mathbb F_2$, $(\beta^3+\beta+1)^2=\beta^6+\beta^2+1=f(\beta^2)$ por el sueño del novato (y $1^2=1$). Como $f(\beta)=0$, $f(\beta^2)=0$; igual con $\beta^2$ y se obtiene $f(\beta^4)=0$. Además $\beta^8=\beta$ porque $\beta^7=1$ ($\beta\neq0$ en un cuerpo con $8$ elementos). Son tres raíces: $\beta,\beta^2,\beta^4$, y como $f$ tiene grado $3$, son todas.

**Ejercicio 12.8** ★★★. Cuenta cuántos polinomios mónicos irreducibles de grado $4$ hay sobre $\mathbb F_3$.

**Pista.** Usa $p^n=\sum_{d\mid n}d\,N_d$ con $p=3$, $n=4$, y los valores de $N_1$ y $N_2$.

**Solución.** $N_1=3$ ($x$, $x+1$, $x+2$) y $N_2=3$ (de $9=3+2N_2$). Entonces $81=1\cdot3+2\cdot3+4N_4$, es decir $4N_4=72$ y $N_4=18$.

## Con la IA

### Prompt para la IA: Construir un cuerpo a mano

```
Quiero construir $\mathrm{GF}(9)$ con el polinomio $x^2+x+2$ sobre $\mathbb F_3$ y no con $x^2+1$. Guíame sin darme las respuestas: pídeme primero comprobar que es irreducible, después hacer la tabla de potencias de $\alpha$ y por último buscar el isomorfismo con $\mathbb F_3[i]$ (una raíz de $x^2+x+2$ dentro de $\mathbb F_3[i]$). Luego verifica mi tabla con SymPy.
```

### Prompt para la IA: Primitivo o no

```
Dame tres polinomios irreducibles de grado $4$ sobre $\mathbb F_2$ y, sin decirme cuáles son primitivos, pídeme calcular el orden de $\alpha$ en cada uno. Corrige mis cuentas y explícame con el teorema de Lagrange por qué solo pueden salir los órdenes $5$ o $15$ (y no $3$), y qué cambiaría si el cuerpo fuera $\mathrm{GF}(32)$.
```

## La idea clave

Hay un único cuerpo de $p^n$ elementos, y en él todo elemento no nulo es potencia de uno solo.

## Pruébate

### Pruébate

- **¿Cuántos elementos puede tener un cuerpo finito?**
  Respuesta: Una potencia de un primo, $p^n$, donde $p$ es la característica y $n$ la dimensión sobre $\mathbb F_p$.
- **¿Cuándo es $\mathbb Z/n\mathbb Z$ un cuerpo?**
  Respuesta: Cuando $n$ es primo; si no, tiene divisores de cero.
- **¿Cómo se construye $\mathrm{GF}(p^n)$?**
  Respuesta: Como $\mathbb F_p[x]/(f)$ con $f$ irreducible de grado $n$ sobre $\mathbb F_p$.
- **¿Qué es un elemento primitivo, y cuántos hay?**
  Respuesta: Un generador de $F^\times$; hay $\varphi(q-1)$ en un cuerpo de $q$ elementos.
- **¿Por qué hay un solo cuerpo de $p^n$ elementos salvo isomorfismo?**
  Respuesta: Es el cuerpo de descomposición de $x^{p^n}-x$ sobre $\mathbb F_p$, y esos son únicos.
- **¿Qué hace Frobenius y qué deja fijo?**
  Respuesta: $a\mapsto a^p$ es un automorfismo de orden $n$ de $\mathrm{GF}(p^n)$ que deja fijo exactamente a $\mathbb F_p$.
- **¿Qué subcuerpos tiene $\mathrm{GF}(p^n)$?**
  Respuesta: Uno de $p^m$ elementos por cada divisor $m$ de $n$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un registro de desplazamiento con retroalimentación lineal (*linear-feedback shift register*, LFSR) y por qué su polinomio de retroalimentación tiene que ser primitivo para que el periodo sea máximo?
   Pista: busca «LFSR primitive polynomial maximal period».
2. ¿Cómo se reduce el producto de $255$ bits módulo $x^{128}+x^7+x^2+x+1$ para volver a $128$ bits en la autenticación de GCM (la función llamada *Galois hash*)?
   Pista: busca «GCM galois hash reduction carry-less multiplication».
3. ¿Qué es un polinomio de Conway y por qué se usa para que los $\mathrm{GF}(p^m)$ queden metidos de forma compatible dentro de los $\mathrm{GF}(p^n)$?
   Pista: busca «Conway polynomials finite fields compatible embeddings».
4. ¿Cómo se calcula el logaritmo discreto en un cuerpo finito y por qué los de característica pequeña son más vulnerables?
   Pista: busca «function field sieve quasi-polynomial discrete logarithm».
5. ¿Qué cuenta la hipótesis de Riemann para curvas sobre cuerpos finitos que demostró Weil?
   Pista: busca «Weil conjectures curves over finite fields Hasse bound».

## Para saber más

### Para saber más

- [Finite field](https://en.wikipedia.org/wiki/Finite_field) · definición, construcción, clasificación y aplicaciones, en inglés
- [Finite field arithmetic](https://en.wikipedia.org/wiki/Finite_field_arithmetic) · suma y producto en \mathrm{GF}(2^n) con tablas de logaritmos, en inglés
- [Frobenius endomorphism](https://en.wikipedia.org/wiki/Frobenius_endomorphism) · el automorfismo a\mapsto a^p y sus propiedades, en inglés
- [FIPS 197, el estándar AES](https://csrc.nist.gov/pubs/fips/197/final) · la especificación del NIST (National Institute of Standards and Technology), con el cuerpo \mathrm{GF}(2^8) y el ejemplo del inverso, en inglés
- [Reed–Solomon error correction](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction) · los códigos sobre cuerpos finitos, en inglés
- [Polinomios con módulo en SymPy](https://docs.sympy.org/latest/modules/polys/basics.html) · Poly, invert y los dominios finitos, en inglés
- [El paquete galois](https://mhostetter.github.io/galois/latest/) · cuerpos finitos en Python con NumPy, en inglés
