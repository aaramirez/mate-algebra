---
titulo: "El anillo de polinomios K[x]"
curso: "Álgebra abstracta"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El anillo de polinomios K[x]

*Los polinomios con coeficientes en un cuerpo se comportan como los números enteros: se dividen con resto, tienen máximo común divisor, se rompen en irreducibles de una sola manera. Y el parecido sirve para algo más grande: así como Z/pZ es un cuerpo cuando p es primo, K[x] dividido por un polinomio irreducible es un cuerpo. Con esa construcción los números complejos salen de R sin inventar una raíz de −1: x² + 1 la fabrica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html.

El material de Matemática está en proceso de curado: puede tener errores.

## K[x] es un dominio euclídeo

En el curso de [Funciones](https://aaramirez.github.io/mate-funciones/06-polinomios.html) un polinomio es una función: se evalúa, se grafica, se le buscan raíces. Aquí el punto de vista cambia. Un polinomio es una **expresión formal**: una lista finita de coeficientes $a_0,a_1,\dots,a_n$ que se suma y se multiplica con las reglas de siempre, y $x$ es solo un símbolo que ayuda a escribir. La diferencia será importante en la sección siguiente (hay polinomios distintos que dan la misma función). Sea $K$ un cuerpo; $K[x]$ es el anillo de los polinomios con coeficientes en $K$ ([Definición 6.1](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-anillo)).

El **grado** $\deg f$ es el mayor exponente con coeficiente no nulo, y el coeficiente de $x^{\deg f}$ es el **coeficiente principal** (*leading coefficient*); un polinomio es **mónico** (*monic*) si ese coeficiente vale 1. Como $K$ no tiene divisores de cero, el término principal de un producto es el producto de los términos principales: $\deg(fg)=\deg f+\deg g$ para $f,g\ne0$. De ahí salen dos hechos: $K[x]$ es un dominio de integridad, y sus unidades son las constantes no nulas $K^\times$. Dos polinomios son asociados cuando uno es múltiplo constante del otro, así que cada clase de asociados tiene **un único representante mónico**.

**Teorema 9.1** ($K[x]$ es un dominio euclídeo). Sean $f,g\in K[x]$ con $g\ne0$. Existen únicos $q,r\in K[x]$ con $f=gq+r$ y $r=0$ o $\deg r<\deg g$. En consecuencia, $K[x]$ es un dominio euclídeo ([Definición 8.3](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-euclideo)) con la norma $N(f)=\deg f$.

La idea es la división larga de la escuela: se mata el término principal restando un múltiplo de $g$, y se repite mientras el grado de lo que queda no baje de $\deg g$.

**Demostración · [Teorema 9.1](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclideo).** *Existencia*, por inducción sobre $\deg f$. Si $f=0$ o $\deg f<\deg g$, se toma $q=0$ y $r=f$. Si $\deg f=n\ge m=\deg g$, sean $a$ y $b$ los coeficientes principales de $f$ y $g$ (invertible $b$, porque $K$ es un cuerpo). Entonces $f_1=f-ab^{-1}x^{n-m}g$ tiene grado menor que $n$ (el término de $x^n$ se cancela), y por hipótesis $f_1=gq_1+r$ con $r=0$ o $\deg r<m$. Luego $f=g\,(q_1+ab^{-1}x^{n-m})+r$. *Unicidad*: si $gq+r=gq'+r'$, entonces $g(q-q')=r'-r$. Si $q\ne q'$ el lado izquierdo tiene grado al menos $m$ y el derecho menos de $m$: imposible. Así $q=q'$ y $r=r'$.

∎

**Ejemplo 9.2** (dividir con resto). Sean $f=x^4-x^3-4x^2-3x-1$ y $g=x^3-x^2-3x-1$. El primer término del cociente es $x$ (porque $x^4/x^3=x$) y $f-xg=-x^2-2x-1$, que ya tiene grado menor que $3$. Luego $q=x$ y $r=-x^2-2x-1$, y se comprueba que $xg+r=x^4-x^3-3x^2-x-x^2-2x-1=f$.

*Diagrama: **Dividir polinomios paso a paso.** Se mata el término principal de $f$ con un múltiplo de $g$ y se repite hasta que el grado del resto sea menor que el de $g$. Aquí basta un paso: $q=x$, $r=-x^2-2x-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-1))

La división exige invertir el coeficiente principal de $g$: por eso **sobre $\mathbb Z$ no hay división con resto** (no se puede dividir $x$ entre $2x+1$ y dejar un resto constante con coeficientes enteros) y, como ya vimos en el [capítulo 8](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html), $\mathbb Z[x]$ ni siquiera es un dominio de ideales principales (DIP). Del capítulo 8 llegan de regalo tres consecuencias, sin esfuerzo extra:

**Corolario 9.3** ($K[x]$ es DIP (*PID*) y DFU (*UFD*)). Todo ideal de $K[x]$ es $(f)$ para un único $f$ mónico o $0$, y todo polinomio no constante se escribe, de una sola manera salvo el orden, como un coeficiente por un producto de polinomios mónicos irreducibles.

**Demostración · [Corolario 9.3](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-dip-dfu).** Un DE es DIP ([Teorema 8.13](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-de-dip)) y un DIP es DFU ([Teorema 8.15](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-dip-dfu)). El generador del ideal es único salvo asociados, y se normaliza a mónico.

∎

*Diagrama: **$\mathbb Z$ y $K[x]$, lado a lado.** Cada pieza de la aritmética de los enteros tiene su gemela: el tamaño es el grado, los primos son los irreducibles mónicos, los restos de dividir entre $n$ son los restos de dividir entre $p$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-2))

## Máximo común divisor y el algoritmo de Euclides para polinomios

Como en $\mathbb Z$, el máximo común divisor se define por el ideal. Dados $f,g$ no ambos nulos, el ideal $(f,g)$ es principal por el corolario anterior, y su único generador mónico es el mcd.

**Definición 9.4** (máximo común divisor). El **máximo común divisor** (*greatest common divisor*, $\operatorname{mcd}(f,g)$) de $f,g\in K[x]$ (no ambos nulos) es el polinomio mónico $d$ con $(f,g)=(d)$. Equivale a: $d$ divide a $f$ y a $g$, y todo divisor común de $f$ y $g$ divide a $d$. Se dice que $f$ y $g$ son **primos relativos** (*coprime*) si $\operatorname{mcd}(f,g)=1$.

**Teorema 9.5** (algoritmo de Euclides e identidad de Bézout). Sean $f,g\in K[x]$, $g\ne0$. Se dividen sucesivamente $f=gq_1+r_1$, $g=r_1q_2+r_2$, $r_1=r_2q_3+r_3,\dots$ hasta que un resto sea $0$. Esto ocurre en a lo sumo $\deg g+1$ pasos, y el último resto no nulo, hecho mónico, es $\operatorname{mcd}(f,g)$. Además existen $u,v\in K[x]$ con $uf+vg=\operatorname{mcd}(f,g)$ (*Bézout's identity*).

**Demostración · [Teorema 9.5](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclides).** Como $f=gq+r$, los ideales $(f,g)$ y $(g,r)$ son iguales (cada generador se escribe con los del otro), y por eso tienen el mismo mcd. Los grados $\deg g>\deg r_1>\deg r_2>\cdots$ bajan, así que se llega a un resto $0$, en a lo sumo $\deg g+1$ pasos. Entonces $(f,g)=(g,r_1)=\cdots=(r_k,0)=(r_k)$, y $r_k$ (hecho mónico) es el mcd. Para $u,v$, se despeja cada resto hacia atrás: $r_1=f-gq_1$ es combinación de $f$ y $g$, luego $r_2=g-r_1q_2$ también, y así hasta $r_k$.

∎

**Ejemplo 9.6** (Euclides con $f$ y $g$). Con $f=x^4-x^3-4x^2-3x-1$ y $g=x^3-x^2-3x-1$ (los de arriba): $f=xg+(-x^2-2x-1)$; $g=(3-x)(-x^2-2x-1)+(2x+2)$; y $-x^2-2x-1=\bigl(-\tfrac12x-\tfrac12\bigr)(2x+2)$ con resto $0$. El último resto no nulo es $2x+2$, y el mcd mónico es $x+1$. Despejando: $2x+2=g-(3-x)r_1=g-(3-x)(f-xg)$, de donde

$$
x+1=\tfrac12(x-3)\,f+\tfrac12(-x^2+3x+1)\,g.
$$

*Diagrama: **Euclides con polinomios.** Los grados de los restos bajan $4,3,2,1$ hasta que un resto divide al anterior: ese es el mcd (salvo una constante). Debajo, la identidad de Bézout se obtiene subiendo por la cadena.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-3))

> **Laboratorio interactivo: Euclides con polinomios: divide paso a paso y mira bajar el grado hasta el máximo común divisor**
>
> Escribe dos polinomios con coeficientes racionales (o elige uno de los ejemplos). Se muestran todas las divisiones del algoritmo, con las fracciones exactas, el grado de cada resto en una gráfica que baja hasta cero, el mcd mónico y la identidad de Bézout.
>
> Escribe tus propios polinomios o elige un ejemplo. La gráfica muestra el grado de f, de g y de cada resto: baja siempre, y el último resto no nulo es el mcd (hecho mónico).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-lab-1

Dos observaciones prácticas. Primera: el mcd **no cambia al agrandar el cuerpo**, porque Euclides solo usa sumas, productos y divisiones en $K$. Así, $f,g\in\mathbb Q[x]$ son primos relativos en $\mathbb Q[x]$ si y solo si no comparten ninguna raíz compleja, y esa es la manera de saberlo sin hallar raíces. Segunda: en característica $0$ (por ejemplo sobre $\mathbb Q$), un polinomio tiene un factor repetido si y solo si comparte un factor con su derivada; por ejemplo, para $h=(x-1)^2(x+2)$ se tiene $\operatorname{mcd}(h,h')=x-1$, que delata la raíz doble.

## Raíces y factores (como funciones, en Funciones)

El teorema del factor y el del resto, la regla de Ruffini y la cota de raíces se estudian en [Funciones](https://aaramirez.github.io/mate-funciones/06-polinomios.html): $f(a)=0$ si y solo si $(x-a)\mid f$. Aquí lo único que cambia es la razón por la que funciona: es la división con resto de $K[x]$, con $g=x-a$ y resto constante igual a $f(a)$. Lo que aporta el anillo es la consecuencia contable, que ya se probó allá y aquí se enuncia para un cuerpo cualquiera.

**Teorema 9.7** (a lo sumo $n$ raíces). Un polinomio no nulo $f\in K[x]$ de grado $n$ tiene a lo sumo $n$ raíces en el cuerpo $K$ (contadas sin multiplicidad).

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-raices).** Es la de [Funciones](https://aaramirez.github.io/mate-funciones/06-polinomios.html): inducción sobre $n$ con el teorema del factor, y solo usa que $K$ no tiene divisores de cero.

∎

El teorema pide un cuerpo (basta un dominio) y falla en cuanto hay divisores de cero: en $\mathbb Z/8\mathbb Z$ el polinomio $x^2-1$ tiene **cuatro** raíces, $1,3,5,7$, porque $(x-1)(x+1)=0$ no obliga a que un factor sea cero. Hay otra lección: sobre un cuerpo finito, **polinomio y función no son lo mismo**. En $\mathbb F_p$ el polinomio $x^p-x$ no es cero (tiene grado $p$) pero su función sí lo es: vale $0$ en todo $a\in\mathbb F_p$, que es el pequeño teorema de Fermat ([capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html), [Teorema 2.8](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-fermat-euler)). Sobre un cuerpo infinito, en cambio, dos polinomios que dan la misma función son iguales: su diferencia tendría infinitas raíces.

*Diagrama: **Cuántas raíces cabe esperar.** Sobre $\mathbb R$, $x^2-1$ tiene $2$ raíces. Sobre $\mathbb Z/8\mathbb Z$ tiene $4$, porque ese anillo no es dominio. Y sobre $\mathbb F_5$ el polinomio $x^5-x$ vale cero en cinco puntos aunque no es el polinomio cero.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-4))

## Irreducibilidad: el lema de Gauss y el criterio de Eisenstein

Un polinomio de grado 1 siempre es irreducible. Para los demás, la pregunta depende del cuerpo, y sobre $\mathbb Q$ es difícil: hay infinitos candidatos a factores, con coeficientes en fracciones. El **lema de Gauss** (*Gauss's lemma*) la reduce a los enteros, donde se puede razonar módulo un primo.

Para $f\in\mathbb Z[x]$ no nulo, el **contenido** (*content*) $\operatorname{cont}(f)$ es el mcd de sus coeficientes, y $f$ es **primitivo** (*primitive*) si $\operatorname{cont}(f)=1$. Todo $f\in\mathbb Q[x]$ no nulo se escribe $f=c\,f_0$ con $c\in\mathbb Q^\times$ y $f_0\in\mathbb Z[x]$ primitivo, único salvo signo: se multiplica por un denominador común y se divide entre el contenido.

**Teorema 9.8** (lema de Gauss). (a) El producto de dos polinomios primitivos de $\mathbb Z[x]$ es primitivo. (b) Si $f\in\mathbb Z[x]$ es primitivo y $f=gh$ con $g,h\in\mathbb Q[x]$, existen $g_0,h_0\in\mathbb Z[x]$ primitivos, múltiplos de $g$ y $h$ por constantes racionales, con $f=\pm g_0h_0$. En particular, un polinomio primitivo es irreducible en $\mathbb Z[x]$ si y solo si lo es en $\mathbb Q[x]$.

La idea es reducir módulo $p$: $\mathbb F_p[x]$ es un dominio, y un primo que dividiera a todos los coeficientes de un producto de primitivos dejaría un producto de polinomios no nulos igual a cero.

**Demostración · [Teorema 9.8](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-gauss).** (a) Sean $f,g$ primitivos y supongamos que un primo $p$ divide a todos los coeficientes de $fg$. Reduciendo módulo $p$, $\bar f\,\bar g=0$ en $\mathbb F_p[x]$, que es un dominio, luego $\bar f=0$ o $\bar g=0$: $p$ divide a todos los coeficientes de $f$ o de $g$, contra la hipótesis. (b) Se escribe $g=c\,g_0$ y $h=d\,h_0$ con $g_0,h_0$ primitivos y $c,d\in\mathbb Q$. Entonces $f=cd\,g_0h_0$ con $g_0h_0$ primitivo por (a). Pero $f$ también es primitivo, y comparando contenidos, $\lvert cd\rvert=1$. La última afirmación sale de aquí: una factorización racional con factores de grado menor da otra con enteros, y recíprocamente.

∎

**Ejemplo 9.9** (del racional al entero). Sobre $\mathbb Q$, $x^2+\tfrac16x-\tfrac13=\bigl(x+\tfrac23\bigr)\bigl(x-\tfrac12\bigr)$. Multiplicando por $6$ se obtiene el polinomio primitivo $6x^2+x-2$, y los factores se llevan a enteros, $3x+2$ y $2x-1$: $6x^2+x-2=(3x+2)(2x-1)$. Las fracciones se reparten entre los factores: $\tfrac16=\tfrac13\cdot\tfrac12$.

> **Laboratorio interactivo: El lema de Gauss: factoriza un polinomio con coeficientes racionales y mira cómo se lleva a una factorización con enteros**
>
> Elige un polinomio de grado 2 o 3 con coeficientes racionales. El laboratorio saca el denominador común, el contenido y el polinomio primitivo, factoriza (si se puede) sobre $\mathbb Q$ y muestra cómo las fracciones de los factores se juntan en una sola constante $\pm1$.
>
> Se saca el denominador común y el contenido para llegar a un polinomio primitivo con coeficientes enteros; sus factores racionales se buscan entre las raíces ±d/e (d divide al término constante, e al coeficiente principal) y resultan ser primitivos con coeficientes enteros.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-lab-3

*Diagrama: **El camino del lema de Gauss.** De $f\in\mathbb Q[x]$ se pasa a un primitivo de $\mathbb Z[x]$, cuyas factorizaciones racionales se pueden llevar a enteros: factorizar sobre $\mathbb Q$ y sobre $\mathbb Z$ es lo mismo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-5))

El lema abre la puerta al **criterio de Eisenstein** (*Eisenstein's criterion*), el más usado para probar que un polinomio es irreducible.

**Teorema 9.10** (criterio de Eisenstein). Sea $f=a_nx^n+\cdots+a_1x+a_0\in\mathbb Z[x]$ y $p$ un primo con $p\nmid a_n$, $p\mid a_i$ para todo $i<n$ y $p^2\nmid a_0$. Entonces $f$ es irreducible en $\mathbb Q[x]$ (si $f$ es primitivo, también en $\mathbb Z[x]$).

**Demostración · [Teorema 9.10](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-eisenstein).** Sea $f$ primitivo (se divide por el contenido si no). Si $f=gh$ con $g,h\in\mathbb Q[x]$ de grado $\ge1$, por el lema de Gauss se puede suponer $g=b_rx^r+\cdots+b_0$ y $h=c_sx^s+\cdots+c_0$ en $\mathbb Z[x]$, con $r,s\ge1$. Módulo $p$, $\bar f=\bar a_nx^n$, así que $\bar g\bar h=\bar a_nx^n$ en $\mathbb F_p[x]$. Como $p\nmid a_n=b_rc_s$, $\deg\bar g=r$ y $\deg\bar h=s$. Por la factorización única en $\mathbb F_p[x]$, el único irreducible mónico que divide a $x^n$ es $x$, luego $\bar g=\bar b_rx^r$ y $\bar h=\bar c_sx^s$: sus términos de menor grado se anulan módulo $p$. Como $r,s\ge1$, $p\mid b_0$ y $p\mid c_0$, y entonces $p^2\mid b_0c_0=a_0$: contradicción.

∎

**Ejemplo 9.11** (tres usos de Eisenstein). (1) $x^n-2$ es irreducible sobre $\mathbb Q$ para todo $n\ge1$ (con $p=2$). (2) $x^5-4x+2$ también, con $p=2$ (es el polinomio del [capítulo 14](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html)). (3) Con un **truco**: $f$ es irreducible si y solo si $f(x+1)$ lo es (cambiar $x$ por $x+1$ es un isomorfismo de anillos). Para $x^4+x^3+x^2+x+1$ no hay primo que funcione, pero $f(x+1)=x^4+5x^3+10x^2+10x+5$ cumple Eisenstein con $p=5$. Y con $x^4+1$: $f(x+1)=x^4+4x^3+6x^2+4x+2$, con $p=2$. Así que **$x^4+1$ es irreducible sobre $\mathbb Q$**, aunque no tiene ninguna raíz racional... ni siquiera real.

Eisenstein es suficiente, no necesario: $x^3+x+1$ es irreducible sobre $\mathbb Q$ (no tiene raíces racionales $\pm1$) y ningún desplazamiento $x\mapsto x+a$ le da un primo de Eisenstein.

> **Laboratorio interactivo: Eisenstein: elige un primo y los coeficientes y mira si el criterio garantiza la irreducibilidad**
>
> Escribe los coeficientes de un polinomio de grado hasta 5 y elige un primo $p$ (y un desplazamiento $x\mapsto x+a$ si quieres). Cada coeficiente se pinta según se cumple o no la condición, y la lectura dice si el criterio garantiza la irreducibilidad o si el resultado queda abierto.
>
> Cada casilla es un coeficiente del polinomio (ya desplazado). Verde: cumple lo que Eisenstein pide en ese lugar. Naranja: no lo cumple. El criterio garantiza la irreducibilidad solo si las tres condiciones son verdes a la vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-lab-2

*Diagrama: **Cómo se lee Eisenstein.** El primo $p$ no divide al coeficiente principal, divide a todos los demás, y $p^2$ no divide al término constante. Módulo $p$, el polinomio queda reducido a $\bar a_nx^n$, y de ahí sale el choque.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-6))

## Irreducibles sobre Q, R, C y Z/pZ

La irreducibilidad **depende del cuerpo**: $x^2+1$ es irreducible sobre $\mathbb R$ y se parte sobre $\mathbb C$. Esto es lo que se sabe en cada cuerpo.

**Proposición 9.12** (irreducibles sobre $\mathbb C$, $\mathbb R$, $\mathbb Q$ y $\mathbb F_p$). 1. Sobre $\mathbb C$, los irreducibles son exactamente los de grado $1$. (Es el **teorema fundamental del álgebra** (*fundamental theorem of algebra*): todo polinomio no constante tiene una raíz compleja; no se demuestra aquí.)
2. Sobre $\mathbb R$, los irreducibles son los de grado $1$ y los de grado $2$ con discriminante negativo.
3. Sobre $\mathbb Q$ hay irreducibles de **todo** grado $n\ge1$, por ejemplo $x^n-2$.
4. Sobre $\mathbb F_p$ hay irreducibles de todo grado $n$ (el [capítulo 12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html) lo demuestra, [Teorema 12.13](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-existencia)).

**Demostración · [Proposición 9.12](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-irreducibles).** (2) Sea $f\in\mathbb R[x]$ no constante. Por (1) tiene una raíz $z\in\mathbb C$. Si $z$ es real, $(x-z)\mid f$. Si no, $\bar z$ también es raíz de $f$ (los coeficientes son reales) y $(x-z)(x-\bar z)=x^2-2\operatorname{Re}(z)x+\lvert z\rvert^2$ es un polinomio real de grado $2$ que divide a $f$. Entonces un irreducible real tiene grado $1$ o $2$; y uno de grado $2$ no tiene raíces reales: su discriminante es negativo. (3) Eisenstein con $p=2$. (4) Es el teorema citado.

∎

**Proposición 9.13** (grado 2 o 3: basta buscar raíces). Un polinomio $f\in K[x]$ de grado $2$ o $3$ es irreducible si y solo si no tiene raíces en $K$.

**Demostración · [Proposición 9.13](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-grado-23).** Si tiene raíz $a$, $(x-a)$ es un factor propio. Recíprocamente, si $f=gh$ con factores de grado $\ge1$, la suma de los grados es $2$ o $3$, así que uno de los dos tiene grado $1$, es decir, $f$ tiene una raíz en $K$.

∎

Para grado 4 o más **no basta**: $x^4+4=(x^2-2x+2)(x^2+2x+2)$ no tiene raíces racionales y es reducible. Con la proposición se listan los irreducibles pequeños sobre $\mathbb F_p$: sobre $\mathbb F_2$ el único irreducible mónico de grado 2 es $x^2+x+1$ (los otros tres cuadráticos, $x^2$, $x^2+1=(x+1)^2$ y $x^2+x=x(x+1)$, tienen raíz), y los de grado 3 son $x^3+x+1$ y $x^3+x^2+1$. Sobre $\mathbb F_3$ hay $3$ de grado 2 ($x^2+1$, $x^2+x-1$, $x^2-x-1$) y $8$ de grado 3.

También hay un criterio de reducción: si $f\in\mathbb Z[x]$ es mónico y su reducción módulo algún primo $p$ es irreducible (del mismo grado), entonces $f$ es irreducible en $\mathbb Q[x]$. El recíproco es **falso**, y el ejemplo es el de siempre.

**Ejemplo 9.14** ($x^4+1$ en todos los cuerpos). Sobre $\mathbb Q$ es irreducible (Eisenstein con el desplazamiento). Sobre $\mathbb R$ se parte en dos cuadráticos, $x^4+1=(x^2+\sqrt2x+1)(x^2-\sqrt2x+1)$, y sobre $\mathbb C$ en cuatro lineales. Módulo $p$ se parte para **todo primo**: módulo $2$ es $(x+1)^4$; módulo $3$, $(x^2+x-1)(x^2-x-1)$; módulo $5$, $(x^2+2)(x^2-2)$; módulo $7$, $(x^2+3x+1)(x^2-3x+1)$. Por eso la reducción módulo $p$ **no** decide: $x^4+1$ es irreducible sobre $\mathbb Q$ aunque módulo ningún primo lo sea. Y $x^2+1$: irreducible sobre $\mathbb Q$, $\mathbb R$ y $\mathbb F_3$; reducible sobre $\mathbb C$ ($(x-i)(x+i)$), $\mathbb F_2$ ($(x+1)^2$) y $\mathbb F_5$ ($(x-2)(x+2)$).

*Diagrama: **La factorización depende del cuerpo.** $x^4+1$ y $x^2+1$ sobre $\mathbb Q$, $\mathbb R$, $\mathbb C$ y algunos $\mathbb F_p$: el mismo polinomio, factorizaciones distintas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-7))

> **Laboratorio interactivo: Irreducible depende del cuerpo: elige x⁴ + 1 o x² + 1 y mira su factorización sobre Q, R, C y Z/pZ lado a lado**
>
> Elige el polinomio ($x^4+1$ o $x^2+1$) y un primo $p$. Se muestra la factorización sobre $\mathbb Q$, $\mathbb R$, $\mathbb C$ y $\mathbb F_p$, y para $\mathbb F_p$ el cálculo exacto: la lista de raíces y de factores cuadráticos que dividen al polinomio.
>
> Arriba, el mismo polinomio sobre cuatro cuerpos. Debajo, todos los primos hasta 61 con la forma en que el polinomio se factoriza módulo cada uno: toca uno para verlo con detalle.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-lab-4

> **En la práctica.** **Factorizar polinomios en el software.** Los programas de álgebra computacional factorizan sobre $\mathbb Q$ en tres pasos. Primero factorizan el polinomio módulo un primo con el algoritmo de **Berlekamp** (1967) o el de **Cantor y Zassenhaus** (1981), que trabajan con $x^{p^d}-x$ y mcd, justo como esta sección. Luego **levantan** esa factorización a módulo $p^k$ con el lema de Hensel (idea de Zassenhaus, 1969). Y por último recombinan los factores módulo $p^k$ hasta hallar los que son factores verdaderos sobre $\mathbb Z$; ese paso puede ser exponencial, y el algoritmo **LLL** (Lenstra, Lenstra y Lovász, 1982) y la recombinación de van Hoeij (2002) lo hacen polinomial. Es lo que corre dentro de bibliotecas como FLINT, de PARI/GP y de SymPy (`factor_list`). La práctica de abajo muestra el primer paso en pequeño.

### Práctica (en la terminal): División, mcd y factorización de polinomios con SymPy

Vas a dividir con resto, calcular el mcd y la identidad de Bézout de los polinomios de este capítulo, y a factorizar $x^4+1$ sobre $\mathbb Q$ y módulo varios primos. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `polinomios.py` dentro de `algebra-abstracta`.

```
"""División, máximo común divisor y factorización de polinomios con SymPy.

Uso: python polinomios.py
"""
import warnings
from itertools import product

from sympy import Poly, div, factor_list, gcd, gcdex, primerange, symbols

warnings.filterwarnings("ignore")  # SymPy avisa de un cambio futuro al ordenar factores módulo p
x = symbols("x")

# 1. División, mcd e identidad de Bézout sobre Q
f = Poly(x**4 - x**3 - 4 * x**2 - 3 * x - 1, x)
g = Poly(x**3 - x**2 - 3 * x - 1, x)
q, r = div(f, g)
print("cociente:", q.as_expr(), "  resto:", r.as_expr())
print("mcd(f, g):", gcd(f, g).as_expr())
s, t, d = gcdex(f, g)
print("Bezout:  (", s.as_expr(), ") f + (", t.as_expr(), ") g =", d.as_expr())

# 2. x^4 + 1: irreducible sobre Q, pero reducible módulo todo primo
h = x**4 + 1
print("sobre Q:", factor_list(h))
for p in primerange(2, 14):
    print("mod", p, ":", factor_list(h, modulus=p))

# 3. Irreducibles mónicos de grado n sobre F_p, por fuerza bruta
def irreducibles(p, n):
    todos = (Poly([1, *c], x, modulus=p) for c in product(range(p), repeat=n))
    return [m.as_expr() for m in todos if m.is_irreducible]

print("grado 2 sobre F_2:", irreducibles(2, 2))
print("grado 3 sobre F_2:", irreducibles(2, 3))
print("grado 2 sobre F_3:", irreducibles(3, 2))
print("grado 3 sobre F_3:", len(irreducibles(3, 3)), "polinomios")
```

2. Córrelo:

```
# Windows
python polinomios.py

# macOS y Linux
python3 polinomios.py
```

En esta máquina, la salida fue:

```
cociente: x   resto: -x**2 - 2*x - 1
mcd(f, g): x + 1
Bezout:  ( x/2 - 3/2 ) f + ( -x**2/2 + 3*x/2 + 1/2 ) g = x + 1
sobre Q: (1, [(x**4 + 1, 1)])
mod 2 : (1, [(x + 1, 4)])
mod 3 : (1, [(x**2 + x - 1, 1), (x**2 - x - 1, 1)])
mod 5 : (1, [(x**2 + 2, 1), (x**2 - 2, 1)])
mod 7 : (1, [(x**2 + 3*x + 1, 1), (x**2 - 3*x + 1, 1)])
mod 11 : (1, [(x**2 + 3*x - 1, 1), (x**2 - 3*x - 1, 1)])
mod 13 : (1, [(x**2 + 5, 1), (x**2 - 5, 1)])
grado 2 sobre F_2: [x**2 + x + 1]
grado 3 sobre F_2: [x**3 + x + 1, x**3 + x**2 + 1]
grado 2 sobre F_3: [x**2 + 1, x**2 + x - 1, x**2 - x - 1]
grado 3 sobre F_3: 8 polinomios
```

**Qué observar:** el cociente y el resto son los del ejemplo del texto, el mcd es $x+1$ y los coeficientes de Bézout, $\tfrac12(x-3)$ y $\tfrac12(-x^2+3x+1)$, son los mismos que se obtuvieron a mano. $x^4+1$ es irreducible sobre $\mathbb Q$ (un solo factor) pero se factoriza **módulo todo primo** de la lista: en $(x+1)^4$ módulo $2$, y en dos cuadráticos módulo los demás. Las cuentas por fuerza bruta confirman que hay $1$, $2$, $3$ y $8$ irreducibles mónicos de los grados indicados.

## K[x]/(p) es un cuerpo si p es irreducible

En $\mathbb Z$, $\mathbb Z/n\mathbb Z$ es un cuerpo cuando $n$ es primo ([Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal)). En $K[x]$, el papel de $n$ lo hace un polinomio $p$ y el de «primo», un irreducible. El anillo cociente (*quotient ring*) $K[x]/(p)$ (ideales y cocientes: [Definición 6.12](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente)) tiene como elementos las clases de polinomios módulo $p$; y cada clase tiene un **único** representante de grado menor que $d=\deg p$, el resto de dividir entre $p$.

**Teorema 9.15** ($K[x]/(p)$ es cuerpo si y solo si $p$ es irreducible). Sea $K$ un cuerpo y $p\in K[x]$ de grado $d\ge1$. Entonces $K[x]/(p)$ es un cuerpo si y solo si $p$ es irreducible. En ese caso, las clases de $1,x,\dots,x^{d-1}$ forman una base de $K[x]/(p)$ como espacio vectorial sobre $K$ (dimensión $d$), y la clase $\bar x$ es una raíz de $p$ en ese cuerpo.

**Demostración · [Teorema 9.15](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-cociente-cuerpo).** ($\Leftarrow$) Sea $p$ irreducible y $\bar f\ne0$, es decir $p\nmid f$. Entonces $\operatorname{mcd}(f,p)$ divide a $p$, y es $1$ o $p$ (salvo constante); no puede ser $p$, porque $p\nmid f$. Por Bézout ([Teorema 9.5](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclides)) $uf+vp=1$, y módulo $p$, $\bar u\bar f=\bar1$: $\bar f$ es invertible. ($\Rightarrow$) Si $p=ab$ con $\deg a,\deg b<d$, entonces $\bar a,\bar b\ne0$ (por grado, $p$ no los divide) pero $\bar a\bar b=\bar p=0$: hay divisores de cero y no es cuerpo. La base: todo resto de grado menor que $d$ es combinación de $1,x,\dots,x^{d-1}$, de manera única (por la unicidad de [Teorema 9.1](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclideo)). Por último, $p(\bar x)=\overline{p(x)}=\bar0$.

∎

Es la versión polinomial de «$p$ primo $\Rightarrow$ $\mathbb Z/p\mathbb Z$ es cuerpo», y el inverso sale de Euclides, como el inverso modular. El teorema equivale a que $(p)$ es maximal, la caracterización general de [Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal).

**Ejemplo 9.16** (tres cuerpos fabricados con polinomios). (1) $\mathbb Q[x]/(x^2-2)$ tiene base $1,\bar x$ y $\bar x^2=2$: es $\mathbb Q(\sqrt2)=\{a+b\sqrt2\}$. El inverso de $1+\bar x$ sale de $(1+x)(x-1)=x^2-1\equiv1$: es $\bar x-1$, o sea $\frac1{1+\sqrt2}=\sqrt2-1$. (2) $\mathbb F_2[x]/(x^2+x+1)$ tiene exactamente cuatro elementos, $0,1,\bar x,\bar x+1$, y $\bar x(\bar x+1)=\bar x^2+\bar x=1$: es un cuerpo de $4$ elementos, que no es $\mathbb Z/4\mathbb Z$ (el [capítulo 12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html) lo estudia). (3) En cambio $\mathbb F_2[x]/(x^2+1)$ **no** es cuerpo: $x^2+1=(x+1)^2$ y $(\bar x+1)^2=0$.

*Diagrama: **El cociente $K[x]/(p)$.** Todo polinomio se reduce a su resto de grado menor que $\deg p$. Si $p$ es irreducible, cada resto no nulo tiene inverso, y el símbolo $x$ se vuelve una raíz de $p$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-8))

En otras palabras, **todo polinomio irreducible tiene una raíz en algún cuerpo más grande**, y ese cuerpo se construye. Es la semilla del [capítulo 11](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html) ([Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple)).

## Construir los complejos como R[x]/(x² + 1)

El polinomio $x^2+1$ es irreducible sobre $\mathbb R$ (no tiene raíces reales: [Proposición 9.13](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-grado-23)). El teorema anterior da entonces un cuerpo de dimensión $2$ sobre $\mathbb R$ donde $x^2+1$ tiene una raíz. Es el de los complejos.

**Teorema 9.17** ($\mathbb C\cong\mathbb R[x]/(x^2+1)$). La función $\mathbb R[x]/(x^2+1)\to\mathbb C$ que manda la clase $a+b\bar x$ a $a+bi$ es un isomorfismo de cuerpos.

**Demostración · [Teorema 9.17](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-complejos).** Por [Teorema 9.15](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-cociente-cuerpo), cada elemento se escribe de una sola manera como $a+b\bar x$ con $a,b\in\mathbb R$, así que la función está bien definida y es biyectiva. Conserva la suma, coordenada a coordenada. Para el producto, $(a+b\bar x)(c+d\bar x)=ac+(ad+bc)\bar x+bd\,\bar x^2$ y, como $\bar x^2=-1$ en el cociente, esto es $(ac-bd)+(ad+bc)\bar x$, que va a $(ac-bd)+(ad+bc)i=(a+bi)(c+di)$.

∎

La construcción **no supone que exista $\sqrt{-1}$**: la fabrica. Con ella la regla $i^2=-1$ deja de ser un truco y es la reducción módulo $x^2+1$ ([Sistemas numéricos](https://aaramirez.github.io/mate-numeros/10-complejos.html) construyó los complejos como pares de reales; es lo mismo, escrito con polinomios). Con otros polinomios cuadráticos sale lo que se espera: $\mathbb R[x]/(x^2-1)\cong\mathbb R\times\mathbb R$ (se parte: $x^2-1=(x-1)(x+1)$) y $\mathbb R[x]/(x^2)$, los números duales (*dual numbers*), que tiene un elemento $\bar x\ne0$ con $\bar x^2=0$.

*Diagrama: **Dos maneras de multiplicar lo mismo.** A la izquierda, $(1+2x)(3+x)$ en $\mathbb R[x]$ y su reducción módulo $x^2+1$; a la derecha, $(1+2i)(3+i)$. El resultado, $1+7x$ o $1+7i$, es el mismo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-diagrama-9))

> **Laboratorio interactivo: C como R[x]/(x² + 1): multiplica dos polinomios lineales, reduce módulo x² + 1 y compara con el producto de los complejos**
>
> Elige $a+bx$ y $c+dx$. Se multiplican como polinomios, se reduce el $x^2$ con la división entre $x^2+1$ y se compara con el producto de $a+bi$ y $c+di$ en el plano complejo. (Un selector extra deja cambiar el módulo a $x^2-1$ o $x^2$, para ver qué se rompe.)
>
> (a + bx)(c + dx) se multiplica como polinomios y se reduce con la división entre el módulo. Si el módulo es x² + 1, el resultado cae exactamente en el producto de los complejos (a + bi)(c + di). Con otros módulos, no.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#09-lab-5

## Ejercicios

**Ejercicio 9.1** ★☆☆. Divide $f=2x^4-x^3+3x-5$ entre $g=x^2-x+1$ sobre $\mathbb Q$. Da cociente y resto y comprueba $f=gq+r$.

**Pista.** Mata el término principal con $2x^2\cdot g$ y sigue con lo que quede.

**Solución.** $2x^2\cdot g=2x^4-2x^3+2x^2$, y queda $x^3-2x^2+3x-5$; luego $x\cdot g=x^3-x^2+x$ y queda $-x^2+2x-5$; luego $-1\cdot g$ y queda $x-4$, de grado menor que $2$. Entonces $q=2x^2+x-1$ y $r=x-4$. Se comprueba: $(x^2-x+1)(2x^2+x-1)=2x^4-x^3+2x-1$, y sumando $x-4$ se recupera $f$.

**Ejercicio 9.2** ★☆☆. Calcula $\operatorname{mcd}(x^4-1,\ x^3-1)$ sobre $\mathbb Q$ con el algoritmo de Euclides.

**Pista.** $x^4-1=x(x^3-1)+(x-1)$.

**Solución.** $x^4-1=x\,(x^3-1)+(x-1)$ y $x^3-1=(x^2+x+1)(x-1)$, resto $0$. El último resto no nulo es $x-1$: $\operatorname{mcd}=x-1$. Es la única raíz común.

**Ejercicio 9.3** ★☆☆. Decide si $x^3+x+1$ y $x^3+x^2+1$ son irreducibles sobre $\mathbb F_2$, y si $x^2+1$ lo es sobre $\mathbb F_3$ y sobre $\mathbb F_5$.

**Pista.** Grado 2 o 3: basta buscar raíces ([Proposición 9.13](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-grado-23)).

**Solución.** Sobre $\mathbb F_2$, $x^3+x+1$ vale $1$ en $0$ y en $1$ ($1+1+1=1$): sin raíces, irreducible. Igual $x^3+x^2+1$ (vale $1$ en $0$ y $1+1+1=1$ en $1$). Sobre $\mathbb F_3$, $x^2+1$ vale $1,2,2$ en $0,1,2$: irreducible. Sobre $\mathbb F_5$, $2^2+1=5=0$: reducible, $(x-2)(x+2)$.

**Ejercicio 9.4** ★★☆. Demuestra con Eisenstein que $x^4+x^3+x^2+x+1$ es irreducible sobre $\mathbb Q$ y, más en general, que $\Phi_p(x)=x^{p-1}+\cdots+x+1$ lo es para todo primo $p$.

**Pista.** Sustituye $x\mapsto x+1$ y usa $\Phi_p(x)=\frac{x^p-1}{x-1}$; los coeficientes de $(x+1)^p-1$ son $\binom pk$.

**Solución.** $\Phi_p(x+1)=\frac{(x+1)^p-1}{x}=\sum_{k=1}^{p}\binom pk x^{k-1}=x^{p-1}+\binom p{p-1}x^{p-2}+\cdots+\binom p2x+p$. Todos los coeficientes salvo el principal son múltiplos de $p$ (porque $p\mid\binom pk$ si $0<k<p$) y el término constante es $p$, no múltiplo de $p^2$. Eisenstein con $p$.

**Ejercicio 9.5** ★★☆. Factoriza $6x^2+x-2$ en $\mathbb Z[x]$ y explica con el lema de Gauss qué le pasa a $x^2+\tfrac16x-\tfrac13$ sobre $\mathbb Q$.

**Pista.** Busca dos enteros que sumen $1$ y multipliquen $-12$.

**Solución.** $6x^2+x-2=6x^2+4x-3x-2=(3x+2)(2x-1)$. Dividiendo entre $6$: $x^2+\tfrac16x-\tfrac13=(x+\tfrac23)(x-\tfrac12)$. Es primitivo y se factoriza sobre $\mathbb Q$, luego sobre $\mathbb Z$ con factores $3x+2$ y $2x-1$ ([Teorema 9.8](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-gauss)).

**Ejercicio 9.6** ★★☆. En $\mathbb Q[x]/(x^2-2)$, calcula el inverso de $3+\bar x$ con el algoritmo de Euclides.

**Pista.** Busca $u$ con $u\,(3+x)\equiv1\pmod{x^2-2}$. Divide $x^2-2$ entre $x+3$.

**Solución.** $x^2-2=(x+3)(x-3)+7$, así que $(x+3)(3-x)=9-x^2=7-(x^2-2)\equiv7$. Entonces $(3+\bar x)\cdot\frac{3-\bar x}7=1$: el inverso es $\frac{3-\bar x}{7}$, o sea $\frac1{3+\sqrt2}=\frac{3-\sqrt2}{7}$.

**Ejercicio 9.7** ★★★. Demuestra que $\mathbb R[x]/(x^2-1)$ no es un cuerpo y que es isomorfo a $\mathbb R\times\mathbb R$.

**Pista.** Manda la clase de $f$ a $(f(1),f(-1))$.

**Solución.** $\bar x-1$ y $\bar x+1$ son no nulos y su producto es $\bar x^2-1=0$: hay divisores de cero. La función $\bar f\mapsto(f(1),f(-1))$ está bien definida (si $(x^2-1)\mid f-g$ entonces $f-g$ vale cero en $\pm1$), conserva sumas y productos, y es biyectiva: $a+b\bar x\mapsto(a+b,a-b)$ tiene inversa $(s,t)\mapsto\frac{s+t}2+\frac{s-t}2\bar x$.

**Ejercicio 9.8** ★★★. Sea $p$ un primo y $f\in\mathbb Z[x]$ mónico. Demuestra que si $f$ módulo $p$ es irreducible en $\mathbb F_p[x]$ entonces $f$ es irreducible en $\mathbb Q[x]$, y usa $x^3+x+1$ para un caso concreto.

**Pista.** Una factorización de $f$ sobre $\mathbb Z$ (por Gauss) se reduce módulo $p$ conservando los grados, porque $f$ es mónico.

**Solución.** Si $f=gh$ en $\mathbb Q[x]$ con grados menores, por Gauss se puede suponer $g,h\in\mathbb Z[x]$ y, como $f$ es mónico, mónicos. Reduciendo módulo $p$ queda $\bar f=\bar g\bar h$ con grados iguales a los originales: factorización propia en $\mathbb F_p[x]$, contra la hipótesis. Para $x^3+x+1$ módulo $2$ (irreducible por [Proposición 9.13](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-grado-23)), es irreducible sobre $\mathbb Q$.

## Con la IA

### Prompt para la IA: Euclides y Bézout con verificación

```
Dame dos polinomios de grado 4 y 3 con coeficientes enteros que tengan un factor común. Yo calculo el mcd y la identidad de Bézout a mano, sin que me adelantes la respuesta; luego comprueba cada paso, y si me equivoqué, dime en qué división. Al final pídeme que lo verifique con `gcdex` de SymPy.
```

### Prompt para la IA: ¿Eisenstein sirve aquí?

```
Propón cinco polinomios con coeficientes enteros y para cada uno pídeme que diga si Eisenstein con algún primo (con o sin desplazar $x\mapsto x+a$) garantiza la irreducibilidad sobre $\mathbb Q$. No me des la respuesta: guíame con preguntas, y en los casos donde falla pídeme que pruebe con raíces racionales o con la reducción módulo $p$.
```

## La idea clave

Cocientar K[x] por un polinomio irreducible fabrica un cuerpo donde ese polinomio tiene raíz.

## Pruébate

### Pruébate

- **¿Por qué $K[x]$ es un dominio euclídeo?**
  Respuesta: Porque se puede dividir con resto, $f=gq+r$ con $r=0$ o $\deg r<\deg g$, usando que $K$ es cuerpo para invertir el coeficiente principal.
- **¿Qué dice la identidad de Bézout para polinomios?**
  Respuesta: $\operatorname{mcd}(f,g)=uf+vg$ para algunos $u,v\in K[x]$, que salen de subir por el algoritmo de Euclides.
- **¿Cuántas raíces puede tener un polinomio de grado $n$ sobre un cuerpo?**
  Respuesta: A lo sumo $n$; en $\mathbb Z/8\mathbb Z$ falla porque no es dominio ($x^2-1$ tiene cuatro raíces).
- **¿Qué afirma el lema de Gauss?**
  Respuesta: Un polinomio con coeficientes enteros primitivo es irreducible sobre $\mathbb Z$ si y solo si lo es sobre $\mathbb Q$ (el producto de primitivos es primitivo).
- **¿Cuándo garantiza Eisenstein la irreducibilidad?**
  Respuesta: Si $p$ no divide al coeficiente principal, divide a todos los demás y $p^2$ no divide al término constante.
- **¿Cuándo basta buscar raíces para decidir la irreducibilidad?**
  Respuesta: En grado $2$ o $3$; en grado $4$ o más no basta ($x^4+4$ no tiene raíces racionales y es reducible).
- **¿Por qué $\mathbb C\cong\mathbb R[x]/(x^2+1)$?**
  Respuesta: Porque $x^2+1$ es irreducible sobre $\mathbb R$, así que el cociente es un cuerpo de dimensión $2$ donde $\bar x^2=-1$, que se identifica con $a+bi$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra el teorema fundamental del álgebra y por qué todas las demostraciones usan algo de análisis?
   Pista: busca «fundamental theorem of algebra proof Liouville topological».
2. ¿Qué es el resultante de dos polinomios y qué relación tiene con su mcd?
   Pista: busca «resultant Sylvester matrix gcd».
3. ¿Por qué el polinomio ciclotómico $\Phi_n(x)$ es irreducible sobre $\mathbb Q$ para todo $n$ y no solo para $n$ primo?
   Pista: busca «cyclotomic polynomial irreducibility proof».
4. ¿Qué es la factorización libre de cuadrados y por qué es el primer paso de los programas que factorizan?
   Pista: busca «square-free factorization polynomial gcd derivative».
5. ¿Cuántos polinomios mónicos irreducibles de grado $n$ hay sobre $\mathbb F_p$, y cómo se cuentan con la fórmula de Gauss y la inversión de Möbius?
   Pista: busca «number of irreducible polynomials over finite field Moebius».

## Para saber más

### Para saber más

- [Polynomial greatest common divisor](https://en.wikipedia.org/wiki/Polynomial_greatest_common_divisor) · el algoritmo de Euclides para polinomios y sus variantes, en inglés
- [Gauss's lemma (polynomials)](https://en.wikipedia.org/wiki/Gauss%27s_lemma_(polynomial)) · los enunciados sobre contenido y primitivos, en inglés
- [Eisenstein's criterion](https://en.wikipedia.org/wiki/Eisenstein%27s_criterion) · el criterio, la demostración y el truco del desplazamiento, en inglés
- [Factorization of polynomials](https://en.wikipedia.org/wiki/Factorization_of_polynomials) · Berlekamp, Cantor-Zassenhaus, Hensel y LLL, en inglés
- [Polinomios en SymPy](https://docs.sympy.org/latest/modules/polys/basics.html) · documentación de Poly, gcd y factor_list, en inglés
- [FLINT](https://flintlib.org/) · la biblioteca que factoriza polinomios sobre enteros y cuerpos finitos, en inglés
- [Polynomial ring, en Wikipedia](https://en.wikipedia.org/wiki/Polynomial_ring) · anillos de polinomios, división y factorización, en inglés
