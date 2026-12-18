---
titulo: "Polinomios en varias variables"
curso: "Álgebra abstracta"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Polinomios en varias variables

*En $K[x]$ todo ideal es principal: la división de polinomios lo resuelve todo. Con dos variables la historia cambia, porque el ideal $(x,y)$ ya no tiene un solo generador, y aparecen tres preguntas: ¿se puede ordenar los términos?, ¿cualquier ideal se escribe con un número finito de generadores? y, si es así, ¿cómo se calcula con ellos? Este capítulo responde con los órdenes de monomios, el teorema de la base de Hilbert y las bases de Gröbner, que resuelven un sistema de ecuaciones polinomiales como la eliminación de Gauss resuelve uno lineal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Polinomios en varias variables y órdenes de monomios

En $K[x]$ cada polinomio tiene un primer término evidente, el de mayor grado, y de eso vive todo lo del [capítulo 9](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html): la división con resto, el algoritmo de Euclides y el hecho de que todo ideal es principal. Con dos variables ya no es evidente: ¿quién va primero, $x^2$ o $y^3$? ¿Y $xy^2$ o $x^2y$? Para dividir polinomios hay que **decidir** un orden, y la decisión importa.

La analogía es el diccionario. Para ordenar palabras se compara la primera letra, y solo si empatan se mira la segunda. Para ordenar monomios se compara el exponente de la primera variable y, si empatan, el de la segunda. Pero también se puede ordenar por «largo» primero, como en un crucigrama: primero las palabras cortas, luego las largas. Esas dos ideas dan los dos órdenes básicos.

**Definición 10.1** (polinomio en varias variables). Sea $K$ un cuerpo. Un **monomio** (*monomial*) en las variables $x_1,\dots,x_n$ es un producto $x^\alpha=x_1^{\alpha_1}\cdots x_n^{\alpha_n}$ con $\alpha=(\alpha_1,\dots,\alpha_n)\in\mathbb N^n$; su **grado total** (*total degree*) es $|\alpha|=\alpha_1+\cdots+\alpha_n$. Un **polinomio** es una combinación lineal finita $f=\sum_\alpha c_\alpha x^\alpha$ con $c_\alpha\in K$. Estos polinomios forman el anillo $K[x_1,\dots,x_n]$, que se construye paso a paso como $K[x_1,\dots,x_{n-1}][x_n]$.

Un polinomio es, entonces, una lista finita de monomios con coeficientes, y un monomio es un punto de la red $\mathbb N^n$ de exponentes. Ordenar monomios es ordenar los puntos de esa red.

**Definición 10.2** (orden de monomios). Un **orden de monomios** (*monomial order*) es un orden total $>$ sobre los monomios de $K[x_1,\dots,x_n]$ tal que (i) respeta el producto: si $x^\alpha>x^\beta$ entonces $x^\alpha x^\gamma>x^\beta x^\gamma$ para todo monomio $x^\gamma$, y (ii) es un buen orden: no hay cadenas infinitas decrecientes $x^{\alpha_1}>x^{\alpha_2}>\cdots$. Con un orden fijado, el **término principal** (*leading term*) $\operatorname{TP}(f)$ de $f\ne0$ es el monomio mayor de $f$ con su coeficiente.

Tres órdenes bastan para todo el capítulo. Se dan por los exponentes $\alpha,\beta\in\mathbb N^n$:

- **Lexicográfico** (*lex*): $x^\alpha>x^\beta$ si la primera entrada no nula de $\alpha-\beta$ es positiva. Es el orden del diccionario, con $x_1>x_2>\cdots>x_n$.
- **Lexicográfico graduado** (*grlex*, *graded lex*): $x^\alpha>x^\beta$ si $|\alpha|>|\beta|$, o si $|\alpha|=|\beta|$ y $x^\alpha>x^\beta$ en lex. Primero el grado total, el diccionario solo desempata.
- **Lexicográfico graduado inverso** (*grevlex*, *graded reverse lex*): $x^\alpha>x^\beta$ si $|\alpha|>|\beta|$, o si $|\alpha|=|\beta|$ y la **última** entrada no nula de $\alpha-\beta$ es **negativa**. Entre dos monomios del mismo grado gana el que tiene **menos** de la última variable.

*Diagrama: **Tres maneras de ordenar los monomios de $K[x,y]$ de grado hasta 3.** Cada punto es un monomio $x^ay^b$ en la red de exponentes; la flecha va del menor al mayor. En lex se recorre columna por columna, en grlex capa por capa de grado total. Con dos variables grlex y grevlex dan el mismo orden; la diferencia aparece con tres.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-1))

**Proposición 10.3** (lex, grlex y grevlex son órdenes de monomios). Los tres órdenes son totales, respetan el producto y son buenos órdenes.

**Demostración · [Proposición 10.3](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-orden-bueno).** Que son totales y que respetan el producto sale de que comparan $\alpha$ y $\beta$ mediante $\alpha-\beta$, que no cambia al sumar $\gamma$ a ambos. Buen orden en lex: una cadena decreciente $\alpha^{(1)}>\alpha^{(2)}>\cdots$ tiene primeras entradas que no crecen, así que a partir de un lugar son constantes; entonces las segundas entradas no crecen y a partir de otro lugar son constantes, y así hasta la última: tras $n$ etapas la cadena es constante, contra la desigualdad estricta. Buen orden en grlex y grevlex: los grados totales no crecen y de un lugar en adelante son constantes, y en cada grado hay solo un número finito de monomios, así que la cadena no puede seguir bajando. $\blacksquare$

∎

Con tres variables los tres órdenes ya se separan. Tomemos $f=3x^2+2xyz-y^3+z^2$, con los monomios $x^2$ (exponentes $(2,0,0)$), $xyz$ ($(1,1,1)$), $y^3$ ($(0,3,0)$) y $z^2$ ($(0,0,2)$):

**Ejemplo 10.4** (un polinomio, tres términos principales). En **lex** gana el que tiene más $x$: el orden es $x^2>xyz>y^3>z^2$ y $\operatorname{TP}(f)=3x^2$. En **grlex** pesa primero el grado: $xyz$ y $y^3$ tienen grado 3, y entre ellos gana $xyz$ (más $x$), luego $x^2$ y $z^2$, de grado 2: $xyz>y^3>x^2>z^2$ y $\operatorname{TP}(f)=2xyz$. En **grevlex** los dos de grado 3 se desempatan por la última variable: $y^3$ tiene $z^0$ y $xyz$ tiene $z^1$, así que gana $y^3$: $y^3>xyz>x^2>z^2$ y $\operatorname{TP}(f)=-y^3$. Tres órdenes, tres términos principales distintos.

*Diagrama: **El mismo polinomio, tres órdenes.** Los términos de $f=3x^2+2xyz-y^3+z^2$ ordenados de mayor a menor en lex, grlex y grevlex. El término principal (arriba) cambia de $x^2$ a $xyz$ y a $y^3$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-2))

> **Laboratorio interactivo: Órdenes de monomios: ordena los términos de un polinomio en lex, grlex y grevlex y mira cambiar el término principal**
>
> Escribe un polinomio en $x$, $y$, $z$ (por ejemplo `3x^2+2xyz-y^3+z^2`) o elige uno de los ejemplos. El laboratorio ordena sus términos en los tres órdenes y marca el término principal de cada uno; cada término es un punto en una hilera por orden, y las líneas muestran dónde cambia de lugar.
>
> Cada color es un término del polinomio. Si las líneas se cruzan entre dos hileras, esos órdenes comparan distinto. El punto con anillo (el de más a la derecha) es el término principal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-lab-2

El término principal es multiplicativo, como el grado en $K[x]$:

**Proposición 10.5** (el término principal del producto). Para $f,g\ne0$ y cualquier orden de monomios, $\operatorname{TP}(fg)=\operatorname{TP}(f)\operatorname{TP}(g)$.

**Demostración · [Proposición 10.5](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-tp-producto).** Sean $x^\alpha$ y $x^\beta$ los monomios principales de $f$ y de $g$. Un monomio $x^{\alpha'}x^{\beta'}$ con $x^{\alpha'}$ de $f$ y $x^{\beta'}$ de $g$ cumple $x^{\alpha'}x^{\beta'}\le x^\alpha x^{\beta'}\le x^\alpha x^\beta$ por respetar el producto, y la primera igualdad solo vale si $x^{\alpha'}=x^\alpha$ y la segunda solo si $x^{\beta'}=x^\beta$. Luego $x^{\alpha+\beta}$ aparece en $fg$ una sola vez, con coeficiente $c_\alpha d_\beta\ne0$ ($K$ es cuerpo), y es el mayor. $\blacksquare$

∎

## K[x, y] es de factorización única pero no de ideales principales

La cadena del [capítulo 8](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html) era dominio euclídeo $\Rightarrow$ dominio de ideales principales (DIP) $\Rightarrow$ dominio de factorización única (DFU), y $K[x]$ estaba en lo más alto: es euclídeo ([Teorema 9.1](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclideo)). Ahora sube una variable. Lo bueno de $K[x,y]=K[x][y]$ es que sigue factorizando de manera única, porque eso lo hereda de $K[x]$:

**Teorema 10.6** (Gauss: D[x] es DFU si D lo es). Si $D$ es un dominio de factorización única, $D[x]$ también lo es. En consecuencia $K[x_1,\dots,x_n]$ es un DFU para todo cuerpo $K$ y todo $n$.

La idea es la del lema de Gauss ([Teorema 9.8](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-gauss)): un polinomio de $D[x]$ se escribe como contenido por parte primitiva. El contenido se factoriza en $D$ por hipótesis; la parte primitiva se factoriza en $\operatorname{Frac}(D)[x]$, que es euclídeo, y el lema de Gauss baja esa factorización a $D[x]$. La inducción sobre $n$ da $K[x_1,\dots,x_n]=K[x_1,\dots,x_{n-1}][x_n]$. Lo que se pierde en el camino es otra cosa:

**Teorema 10.7** (K[x, y] no es un dominio de ideales principales). El ideal $(x,y)$ de $K[x,y]$ no es principal. Por tanto $K[x,y]$ es un DFU que no es un DIP.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-no-dip).** Los elementos de $(x,y)$ son los polinomios $xa+yb$, es decir, exactamente los de **término constante cero** (evaluar en $(0,0)$ da $0$). Supón $(x,y)=(g)$. Como $x\in(g)$ y $y\in(g)$, $g$ divide a $x$ y a $y$. Ahora $x$ es irreducible (su grado total es 1, y un producto de dos no constantes tiene grado total al menos 2), así que sus divisores son las constantes y los múltiplos $cx$ de $x$; lo mismo con $y$. Si $g$ no fuera constante tendría que ser a la vez $cx$ y $c'y$, y eso es imposible porque $x$ e $y$ no son asociados. Entonces $g=c\ne0$ y $(g)=K[x,y]$. Pero $1\notin(x,y)$, porque $1$ tiene término constante distinto de cero. Contradicción. $\blacksquare$

∎

Dos observaciones. Primera: $x$ y $y$ son coprimos, $\operatorname{mcd}(x,y)=1$, y aun así **no** hay $a,b$ con $ax+by=1$. En $K[x]$, Bézout dice que el mcd siempre es combinación de los dos ([Definición 9.4](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-mcd)); aquí esa propiedad se rompe, y de eso se trata «no ser DIP». Segunda: evaluar en el origen es un homomorfismo sobreyectivo $K[x,y]\to K$ de núcleo $(x,y)$, así que $K[x,y]/(x,y)\cong K$ es un cuerpo y $(x,y)$ es un **ideal maximal** (*maximal ideal*) ([Definición 6.18](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-primo-maximal)) que necesita dos generadores. Lo mismo pasa con $(2,x)$ en $\mathbb Z[x]$, el ejemplo del capítulo 8.

*Diagrama: **Dónde queda $K[x,y]$.** Cuerpos $\subset$ dominios euclídeos $\subset$ DIP $\subset$ DFU $\subset$ dominios de integridad, con un ejemplo en cada anillo: $K$, $K[x]$ y $\mathbb Z[i]$, $\mathbb Z$, $K[x,y]$ y $\mathbb Z[x]$ en la corona de los DFU que no son DIP, y $\mathbb Z[\sqrt{-5}]$ fuera de los DFU.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-3))

*Diagrama: **El ideal $(x,y)$ en la red de exponentes.** Todos los monomios salvo $1$ están en él. Un solo generador $g$ solo alcanza los monomios que $\operatorname{TP}(g)$ divide: con $g=x$ falta $y$, con $g=y$ falta $x$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-4))

En la figura, los múltiplos de $x$ ocupan la columna de los monomios con $x$ y los de $y$ la fila de los que tienen $y$; ninguna cubre a la otra.

> **Laboratorio interactivo: (x, y) no es principal: propón un generador y mira qué elemento del ideal se queda fuera de sus múltiplos**
>
> Escribe un polinomio $g$ (por ejemplo `x`, `x+y`, `x^2+y`). El laboratorio divide $x$ y $y$ entre $g$ y dice cuál de los dos no es múltiplo suyo; si $g$ ni siquiera está en $(x,y)$, lo señala. Además dibuja en la red de exponentes qué monomios alcanza el término principal de $g$.
>
> Cada círculo es un monomio x^a·y^b de (x, y). Relleno: lo alcanza el término principal de algún múltiplo de g. Con anillo: se queda fuera. Prueba con x, con y, con x+y y con una constante.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-lab-3

Un ideal de $K[x,y]$ puede necesitar más de dos generadores. Para $k\ge1$, el ideal $(x,y)^k=(x^k,x^{k-1}y,\dots,y^k)$ de los polinomios cuyos términos tienen grado total al menos $k$ se genera con los $k+1$ monomios de grado $k$, y ninguno de ellos divide a otro, así que ninguno sobra. La lista de generadores crece con $k$. La pregunta natural es si algún ideal necesitaría **infinitos** generadores. La respuesta, que es una de las más importantes del álgebra, es que no.

## El teorema de la base de Hilbert: enunciado e idea

La propiedad que falta tiene dos caras equivalentes. Una dice que los ideales son finitos de describir, la otra que no se puede escalar para siempre.

**Definición 10.8** (anillo noetheriano). Un anillo conmutativo $R$ es **noetheriano** (*Noetherian*, por Emmy Noether) si toda cadena ascendente de ideales $I_1\subseteq I_2\subseteq I_3\subseteq\cdots$ se **estaciona**: existe $m$ con $I_m=I_{m+1}=\cdots$.

**Proposición 10.9** (noetheriano equivale a ideales finitamente generados). Un anillo conmutativo $R$ es noetheriano si y solo si todo ideal de $R$ está generado por un número finito de elementos.

**Demostración · [Proposición 10.9](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-cadenas).** ($\Leftarrow$) Dada una cadena $I_1\subseteq I_2\subseteq\cdots$, la unión $I=\bigcup I_k$ es un ideal (dos elementos están en un mismo $I_k$). Está generado por $a_1,\dots,a_r$, y cada $a_j$ cae en algún $I_{k_j}$; con $m=\max k_j$ todos están en $I_m$, de modo que $I\subseteq I_m\subseteq I_{m+1}\subseteq\cdots\subseteq I$. ($\Rightarrow$) Si un ideal $I$ no fuera finitamente generado, se elige $a_1\in I$, luego $a_2\in I\setminus(a_1)$, luego $a_3\in I\setminus(a_1,a_2)$ y así siempre (nunca se agota $I$, porque ningún conjunto finito lo genera). Resulta $(a_1)\subsetneq(a_1,a_2)\subsetneq\cdots$, una cadena que no se estaciona. $\blacksquare$

∎

Los ejemplos más viejos ya lo eran: un cuerpo (sus únicos ideales son $0$ y $K$), y todo DIP, porque cada ideal tiene un solo generador, como $\mathbb Z$ o $K[x]$. No lo es el anillo $K[x_1,x_2,x_3,\dots]$ con infinitas variables: la cadena $(x_1)\subsetneq(x_1,x_2)\subsetneq(x_1,x_2,x_3)\subsetneq\cdots$ no se detiene. La pregunta es si agregar variables **finitas** rompe la propiedad.

**Teorema 10.10** (base de Hilbert). Si $R$ es un anillo noetheriano, también lo es $R[x]$. En consecuencia $K[x_1,\dots,x_n]$ y $\mathbb Z[x_1,\dots,x_n]$ son noetherianos: todo ideal tiene un conjunto **finito** de generadores, una **base** (*basis*) del ideal.

*La idea.* David Hilbert demostró en 1890 este **teorema de la base de Hilbert** (*Hilbert's basis theorem*), al estudiar los invariantes de las formas algebraicas. Se mira un ideal $I\subseteq R[x]$ por «capas de grado». Los **coeficientes principales** de los polinomios de $I$ de grado $\le d$ forman un ideal $L_d$ de $R$, y los $L_0\subseteq L_1\subseteq L_2\subseteq\cdots$ forman una cadena en $R$, que se estaciona por hipótesis, digamos desde $d=N$. Cada $L_d$ es finitamente generado, y por cada generador se elige un polinomio de $I$ con ese coeficiente principal. Esos polinomios finitos, de grado $\le N$, generan $I$: dado $f\in I$ de grado alto, se le resta una combinación de ellos que le cancela el coeficiente principal, y se repite hasta que baje de grado $N$; los de grado $\le N$ se cubren capa por capa con los mismos polinomios. La demostración completa es de una página; lo esencial es convertir una cadena de ideales de $R[x]$ en otra de $R$.

*Diagrama: **La idea de Hilbert.** Ideal $I\subseteq R[x]$ $\to$ coeficientes principales por capas $L_0\subseteq L_1\subseteq\cdots$ $\to$ la cadena se estaciona en $R$ $\to$ un número finito de polinomios de $I$ basta para generar cada capa $\to$ generan todo $I$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-5))

Para ver cadenas que se detienen sin la maquinaria completa, basta mirar los ideales que se escriben con monomios. Un **ideal monomial** (*monomial ideal*) es el generado por monomios; sus monomios forman una «escalera» en la red de exponentes: si $x^ay^b$ está, también están los que lo tienen como divisor. Que siempre bastan finitos generadores es el **lema de Dickson** (*Dickson's lemma*), aquí en dos variables.

**Proposición 10.11** (Dickson, en dos variables). Todo ideal monomial de $K[x,y]$ está generado por un número finito de monomios, y toda cadena ascendente de ideales monomiales se estaciona.

**Demostración · [Proposición 10.11](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-dickson).** Sea $I$ un ideal monomial y, para cada $b\ge0$, sea $m(b)$ el menor $a$ tal que $x^ay^b\in I$ (o $\infty$ si ninguno). Como $x^ay^b\in I$ implica $x^ay^{b+1}\in I$, la sucesión $m(0)\ge m(1)\ge m(2)\ge\cdots$ no crece. Una sucesión de naturales que no crece **se estaciona** (de lo contrario bajaría infinitas veces y llegaría a un número negativo): digamos $m(b)=m(b_0)$ para $b\ge b_0$. Los monomios $x^{m(b)}y^b$ con $b\le b_0$ y finitos generan $I$: son las esquinas de la escalera, y un monomio en $I$ está por encima de alguna de ellas. Para la cadena $I_1\subseteq I_2\subseteq\cdots$, la unión es un ideal monomial finitamente generado y se aplica el argumento de la proposición anterior. $\blacksquare$

∎

*Diagrama: **Una cadena que se detiene.** Cuatro ideales monomiales de $K[x,y]$ como escaleras en la red de exponentes: $I_1=(x^3,y^3)$, $I_2=I_1+(x^2y)$ e $I_3=I_2+(xy^2)$ crecen; $I_4=I_3+(x^3y)$ no cambia nada, porque $x^3y$ ya estaba en $(x^3)$. Los círculos grandes son los generadores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-6))

> **Laboratorio interactivo: Cadenas que se detienen: agrega generadores a un ideal y mira cómo, a partir de un momento, los nuevos ya estaban dentro**
>
> Elige el exponente $(a,b)$ de un monomio y agrégalo como generador; la escalera de la red de exponentes crece o no. Un botón agrega generadores al azar y cuenta cuántas veces el ideal creció de verdad. Para contrastar, con infinitas variables cada generador nuevo hace crecer el ideal y la cadena nunca se detiene.
>
> La escalera de la izquierda es el ideal I_k. La gráfica cuenta cuántos monomios de la ventana están en él después de cada generador: sube mientras el ideal crece y se aplana cuando los nuevos ya estaban dentro. En el anillo de infinitas variables nunca se aplana.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-lab-4

Hilbert tiene un precio filosófico: demuestra que existe una base **finita** sin decir cómo hallarla. Eso lo repara la última sección, con las bases de Gröbner. Antes, la geometría: ¿qué ven los ideales?

## Ideales y conjuntos de ceros: curvas y superficies algebraicas

Una ecuación $f(x,y)=0$ dibuja una curva; dos ecuaciones a la vez dibujan los puntos donde las curvas se cortan; en tres variables, una ecuación dibuja una superficie, y dos una curva en el espacio. La geometría algebraica empieza por una idea: **la geometría está en el ideal**, no en las ecuaciones que lo generan.

**Definición 10.12** (conjunto de ceros). Sea $S\subseteq K[x_1,\dots,x_n]$. Su **conjunto de ceros** (*zero set*, *algebraic set*) es $V(S)=\{p\in K^n: f(p)=0\text{ para todo }f\in S\}$. Para $f_1,\dots,f_k$ se escribe $V(f_1,\dots,f_k)$. Un conjunto de la forma $V(S)$ es una **variedad algebraica** (*algebraic variety*).

Ejemplos con $K=\mathbb R$: $V(x^2+y^2-1)$ es la circunferencia; $V(xy)$ son los dos ejes (un producto vale cero si un factor vale cero); $V(x,y)$ es el origen; $V(x^2+y^2+z^2-1)$ es la esfera en $\mathbb R^3$, y $V(y-x^2,\,z-x^3)$, intersección de dos superficies, es la cúbica alabeada $(t,t^2,t^3)$. Pero cuidado con el cuerpo: $V(x^2+1)$ es vacío en $\mathbb R$ y tiene dos puntos, $\pm i$, en $\mathbb C$.

**Proposición 10.13** (V solo depende del ideal). Sean $S,T$ subconjuntos de $K[x_1,\dots,x_n]$ e $I,J$ ideales. Entonces: (i) si $S\subseteq T$, $V(T)\subseteq V(S)$; (ii) $V(S)=V\big((S)\big)$, donde $(S)$ es el ideal generado por $S$; (iii) $V(I)\cap V(J)=V(I+J)$; (iv) $V(I)\cup V(J)=V(IJ)$.

**Demostración · [Proposición 10.13](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-v-propiedades).** (i) Más condiciones, menos puntos. (ii) Si $f_1,\dots,f_k$ se anulan en $p$, también $\sum h_if_i$. Y recíprocamente $S\subseteq(S)$ da la otra inclusión por (i). (iii) $I+J$ está generado por $I\cup J$; se aplica (ii). (iv) Si $p\in V(I)$ y $fg\in IJ$ con $f\in I$, entonces $f(p)=0$ y $(fg)(p)=0$; igual si $p\in V(J)$. Recíprocamente, si $p\notin V(I)\cup V(J)$ hay $f\in I$ con $f(p)\ne0$ y $g\in J$ con $g(p)\ne0$, y $fg\in IJ$ no se anula en $p$ (es un producto en un cuerpo). $\blacksquare$

∎

De (ii) sale una libertad práctica: se puede **cambiar de generadores sin cambiar la figura**. Si $f$ y $g$ definen una pareja de curvas, $f+tg$ pasa por los mismos puntos de corte para todo $t$, porque está en el ideal $(f,g)$. El laboratorio de esta sección dibuja la familia $f+tg$ para verlo. Y, por el teorema de Hilbert, toda variedad, aun si se definió con infinitas ecuaciones, es el conjunto de ceros de **finitas**.

La flecha contraria también existe. Para un conjunto $X\subseteq K^n$, $I(X)$ es el ideal de los polinomios que se anulan en todo $X$. Siempre $I\subseteq I(V(I))$, pero puede ser estricto: con $I=(x^2)$ en $K[x]$, $V(I)=\{0\}$ y $I(V(I))=(x)\supsetneq(x^2)$. Hilbert dio la medida exacta cuando $K$ es algebraicamente cerrado, como $\mathbb C$:

**Teorema 10.14** (Nullstellensatz de Hilbert (enunciado)). Sea $K$ algebraicamente cerrado e $I$ un ideal de $K[x_1,\dots,x_n]$. Entonces $I\big(V(I)\big)=\sqrt I=\{f: f^m\in I\text{ para algún }m\ge1\}$. En particular $V(I)=\varnothing$ si y solo si $1\in I$.

(*Nullstellensatz* es «teorema de los ceros» en alemán, 1893.) Se enuncia sin demostrar: la prueba usa que $K[x_1,\dots,x_n]/\mathfrak m$ es una extensión finita de $K$ para todo maximal $\mathfrak m$, el *lema de Zariski* (*Zariski's lemma*), que no se demuestra aquí. Su consecuencia es un diccionario entre dos mundos: variedades en $\mathbb C^n$ por un lado, ideales radicales (*radical ideals*, los que cumplen $\sqrt I=I$) por el otro, con las inclusiones al revés.

*Diagrama: **El diccionario ideales y figuras.** $I\mapsto V(I)$ invierte las inclusiones, suma de ideales corresponde a intersección de figuras y producto a unión; $X\mapsto I(X)$ viene de vuelta. Con $K=\mathbb C$ y $I$ radical, las dos flechas son inversas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-7))

> **Laboratorio interactivo: Ceros de un ideal: escribe dos polinomios en x e y y mira sus curvas y los puntos donde se cortan**
>
> Escribe $f$ y $g$ (por ejemplo `x^2+y^2-1` y `y-x^2`). El laboratorio dibuja $V(f)$, $V(g)$ y los puntos reales de $V(f,g)$, con sus coordenadas, y puede dibujar también la curva $f+tg$ de la familia, que pasa por los mismos puntos. Si hay menos puntos reales de los que dice el grado, la lectura recuerda que faltan los complejos.
>
> Escribe polinomios con x e y (potencias con ^, por ejemplo x^2+y^2-1; el producto es x*y). Los puntos verdes son V(f, g). Activa f + t·g y mueve t: la curva cambia, pero siempre pasa por esos puntos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-lab-1

## Bases de Gröbner para resolver sistemas polinomiales

Resolver $f_1=\cdots=f_k=0$ es calcular $V(f_1,\dots,f_k)$, y por [Proposición 10.13](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-v-propiedades) solo importa el ideal $I=(f_1,\dots,f_k)$. Con ecuaciones **lineales** el método es la eliminación de Gauss ([capítulo 1 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)): se ordenan las incógnitas, se usa la primera ecuación para eliminar la primera incógnita de las demás y se queda un sistema triangular que se resuelve de atrás hacia adelante. La idea de Bruno Buchberger (1965, en su tesis dirigida por Wolfgang Gröbner) fue hacer lo mismo con polinomios, con los términos principales en el papel de los pivotes.

La primera pieza es la división, ahora con varios divisores. El orden de monomios decide qué término «va primero» en cada paso.

**Teorema 10.15** (algoritmo de división en varias variables). Fijado un orden de monomios, sean $f_1,\dots,f_s$ polinomios no nulos. Todo $f\in K[x_1,\dots,x_n]$ se escribe $f=q_1f_1+\cdots+q_sf_s+r$, donde ningún término de $r$ es divisible por algún $\operatorname{TP}(f_i)$ y $\operatorname{TP}(q_if_i)\le\operatorname{TP}(f)$ cuando $q_i\ne0$. Se llama $r$ el **resto**. El algoritmo: $p:=f$, $r:=0$; mientras $p\ne0$: si $\operatorname{TP}(f_i)$ divide a $\operatorname{TP}(p)$ para algún $i$ (el primero), se hace $p:=p-\dfrac{\operatorname{TP}(p)}{\operatorname{TP}(f_i)}f_i$ y se suma ese cociente a $q_i$; si ninguno lo divide, se pasa $\operatorname{TP}(p)$ a $r$ y se quita de $p$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-division).** En cada vuelta $f=\sum q_if_i+p+r$ se conserva. Cuando se resta, el término $\operatorname{TP}(p)$ se cancela y lo que se agrega es menor, de modo que $\operatorname{TP}(p)$ baja estrictamente; cuando se pasa a $r$, $p$ pierde su término principal y baja también. Como el orden es un buen orden, los términos principales de $p$ no pueden bajar para siempre: el algoritmo termina con $p=0$. Los cocientes cumplen la cota porque cada término agregado a $q_i$ es menor o igual que $\operatorname{TP}(f)$ (el $\operatorname{TP}(p)$ solo baja), y el resto cumple su condición por construcción. $\blacksquare$

∎

*Diagrama: **La división con varios divisores.** El ciclo: tomar $\operatorname{TP}(p)$; si algún $\operatorname{TP}(f_i)$ lo divide, restar un múltiplo de $f_i$; si no, mandar el término al resto. El orden de monomios garantiza que el ciclo termina.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-8))

En una variable, el resto es cero si y solo si $f$ es múltiplo del divisor. Con varios divisores eso falla, y el ejemplo siguiente es el obstáculo que Buchberger resolvió.

**Ejemplo 10.16** (un polinomio del ideal con resto distinto de cero). En lex con $x>y$, sea $f=xy^2-x$, $f_1=xy+1$, $f_2=y^2-1$. Como $f=x\,f_2$, **está** en el ideal $(f_1,f_2)$. Si se divide primero por $f_1$ (el orden $f_1,f_2$): $\operatorname{TP}(f)=xy^2$ es divisible por $xy$, y $f-y\,f_1=-x-y$; ahora $-x$ no es divisible por $xy$ ni por $y^2$, pasa al resto, y $-y$ también. Resto $-x-y\ne0$. Si se prueba primero $f_2$ (el orden $f_2,f_1$): $f-x\,f_2=0$, resto $0$. El resto depende del orden de los divisores, y un resto distinto de cero no prueba que $f\notin I$.

La causa: $f_1$ y $f_2$ tienen una combinación, $y\,f_1-x\,f_2=x+y$, cuyo término principal $x$ **no** es divisible por $xy$ ni por $y^2$. Los términos principales del ideal no se ven en los de los generadores. Eso se corrige pidiendo una buena base.

**Definición 10.17** (base de Gröbner). Sea $I$ un ideal no nulo. Sea $\operatorname{TP}(I)$ el ideal generado por los términos principales de **todos** los elementos de $I$. Un conjunto finito $G=\{g_1,\dots,g_t\}\subseteq I$ es una **base de Gröbner** (*Gröbner basis*) de $I$ para el orden fijado si $\big(\operatorname{TP}(g_1),\dots,\operatorname{TP}(g_t)\big)=\operatorname{TP}(I)$.

**Teorema 10.18** (existencia y propiedades). Todo ideal no nulo tiene una base de Gröbner, y toda base de Gröbner $G$ de $I$ genera $I$. Dividido entre $G$, cada $f$ tiene **un único resto**, y $f\in I$ si y solo si ese resto es $0$.

**Demostración · [Teorema 10.18](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-grobner-existe).** Existencia: el ideal $\operatorname{TP}(I)$ es finitamente generado por [Teorema 10.10](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-hilbert), y como está generado por el conjunto de los $\operatorname{TP}(f)$, bastan finitos de ellos (cada generador es combinación de finitos de ese conjunto): $\operatorname{TP}(g_1),\dots,\operatorname{TP}(g_t)$ con $g_i\in I$. Generación y resto: sea $f\in I$ y $f=\sum q_ig_i+r$ la división ([Teorema 10.15](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-division)). Entonces $r=f-\sum q_ig_i\in I$. Si $r\ne0$, $\operatorname{TP}(r)\in\operatorname{TP}(I)=(\operatorname{TP}(g_i))$, y un monomio de un ideal generado por monomios es divisible por alguno de ellos: contradice que ningún término de $r$ sea divisible por un $\operatorname{TP}(g_i)$. Luego $r=0$ y $f=\sum q_ig_i\in(G)$. Unicidad: dos restos $r,r'$ de $f$ dan $r-r'\in I$ con ningún término divisible por los $\operatorname{TP}(g_i)$; por el mismo argumento $r-r'=0$. $\blacksquare$

∎

La existencia es un buen ejemplo de cómo Hilbert se usa; lo que falta es una receta para **construir** $G$. Buchberger la dio con una pieza más: cancelar los términos principales de una pareja.

**Definición 10.19** (polinomio S). Para $f,g\ne0$, sea $L=\operatorname{mcm}\big(\operatorname{TP}(f),\operatorname{TP}(g)\big)$, tomado como monomio. El **polinomio S** (*S-polynomial*) es $S(f,g)=\dfrac{L}{\operatorname{TP}(f)}\,f-\dfrac{L}{\operatorname{TP}(g)}\,g$: los dos términos principales se igualan en $L$ y se cancelan.

**Teorema 10.20** (criterio y algoritmo de Buchberger). Un conjunto finito $G$ que genera $I$ es una base de Gröbner si y solo si el resto de $S(g,g')$ al dividir entre $G$ es $0$ para todas las parejas $g,g'\in G$. El **algoritmo de Buchberger** parte de los generadores y, mientras alguna pareja tenga un resto no nulo, lo agrega a $G$; termina siempre y da una base de Gröbner.

*La idea.* Un elemento de $I$ es $\sum h_ig_i$, y el único modo en que su término principal puede no estar entre los de los $g_i$ es que los términos principales de los sumandos más altos se cancelen. Esa cancelación es, para cada pareja, un múltiplo de $S(g,g')$, y pedir que $S$ se reduzca a cero es pedir que la cancelación no cree términos principales nuevos. El algoritmo termina porque cada resto no nulo agrega a $\operatorname{TP}(G)$ un monomio que no estaba, la cadena de ideales $\operatorname{TP}(G_1)\subsetneq\operatorname{TP}(G_2)\subsetneq\cdots$ debe estacionarse por [Teorema 10.10](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-hilbert). (La demostración completa del criterio se encuentra en cualquier texto de la bibliografía.)

*Diagrama: **Buchberger y eliminación.** A la izquierda, el algoritmo: tomar pareja, calcular $S$, dividirla entre $G$, agregar el resto si es no nulo. A la derecha, el resultado en lex: una base triangular en la que el último polinomio solo tiene la última variable.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-diagrama-9))

**Ejemplo 10.21** (la circunferencia y la parábola). Resolver $x^2+y^2-1=0$ e $y-x^2=0$ en lex con $x>y$. Con $f_1=x^2+y^2-1$ y $f_2=x^2-y$ (los dos tienen término principal $x^2$), $S(f_1,f_2)=f_1-f_2=y^2+y-1$, cuyo término principal $y^2$ no es divisible por $x^2$: es su propio resto y se agrega como $f_3$. Las otras parejas tienen términos principales sin factores comunes ($x^2$ e $y^2$) y se reducen a cero. Queda la base **reducida** ($f_1=f_2+f_3$ sobra; cada término principal es 1 y ningún otro término es divisible por un término principal de la base)

$$
G=\{x^2-y,\ y^2+y-1\}.
$$

El último polinomio solo tiene $y$: $y=\tfrac{-1\pm\sqrt5}{2}$. Se sustituye en el primero, $x^2=y$: con $y=\frac{-1+\sqrt5}{2}\approx0{,}618$ salen $x=\pm0{,}786$; con $y=\frac{-1-\sqrt5}{2}\approx-1{,}618$ ningún $x$ real, solo dos complejos puros. Son cuatro soluciones en $\mathbb C^2$ y dos en $\mathbb R^2$, que es lo que muestra el laboratorio 1 de la sección anterior: la circunferencia corta a la parábola en dos puntos reales.

Eso es un caso general de una propiedad de lex que es la razón de todo esto:

**Teorema 10.22** (eliminación). Sea $G$ una base de Gröbner de $I\subseteq K[x_1,\dots,x_n]$ para lex con $x_1>x_2>\cdots>x_n$ y $0\le k<n$. Entonces $G_k=G\cap K[x_{k+1},\dots,x_n]$ es una base de Gröbner del **ideal de eliminación** (*elimination ideal*) $I_k=I\cap K[x_{k+1},\dots,x_n]$. En particular $G_k$ genera $I_k$: los polinomios de $I$ que ya no involucran $x_1,\dots,x_k$.

**Demostración · [Teorema 10.22](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-eliminacion).** Sea $f\in I_k$, $f\ne0$. Como $G$ es de Gröbner, $\operatorname{TP}(f)$ es divisible por algún $\operatorname{TP}(g)$, $g\in G$. Como $\operatorname{TP}(f)$ solo tiene $x_{k+1},\dots,x_n$, también $\operatorname{TP}(g)$. Si $g$ tuviera un término con alguna de $x_1,\dots,x_k$, ese término sería **mayor** que $\operatorname{TP}(g)$ en lex (tiene un exponente positivo donde $\operatorname{TP}(g)$ tiene cero en las primeras entradas), contra la definición de término principal. Luego $g\in K[x_{k+1},\dots,x_n]$, o sea $g\in G_k$. Así los términos principales de $I_k$ están generados por los de $G_k$. $\blacksquare$

∎

Con esto se resuelve un sistema como se resuelve uno lineal: la base de Gröbner en lex es el sistema «escalonado». El último polinomio solo tiene $x_n$ y se resuelve; se sustituye en el penúltimo, que solo tiene $x_{n-1}$ y $x_n$; y así hacia atrás. Si resulta $G=\{1\}$, el sistema no tiene solución (es el $1\in I$ del Nullstellensatz); un ejemplo es $\{xy-1,\ x\}$.

> **Laboratorio interactivo: Gröbner paso a paso: elimina una variable de un sistema de dos ecuaciones y mira la base triangular que se resuelve por sustitución**
>
> Elige un sistema (la circunferencia y la parábola, una circunferencia y una recta, uno sin solución) o escribe el tuyo. El laboratorio hace el algoritmo de Buchberger en lex con aritmética exacta, muestra cada pareja, su polinomio S y su resto, la base reducida y la resolución por sustitución hacia atrás.
>
> Orden lexicográfico con x > y. Cada paso toma una pareja de polinomios, calcula su polinomio S y lo divide entre la base. Al final, el último polinomio solo tiene y: sus raíces dan las rectas horizontales punteadas, y x sale por sustitución.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#10-lab-5

### Práctica (en la terminal): Un sistema polinomial con sympy.groebner

Vas a resolver la circunferencia y la parábola de este capítulo con una base de Gröbner y a comprobar que el último polinomio solo depende de $y$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `grobner.py` dentro de `algebra-abstracta`.

```
"""Bases de Gröbner con SymPy: eliminar una variable.

Uso: python grobner.py
"""
from sympy import symbols, groebner, solve, reduced

x, y = symbols("x y")
sistema = [x**2 + y**2 - 1, y - x**2]

G = groebner(sistema, x, y, order="lex")
print("lex    :", list(G.exprs))
otro = [x**2 + y**2 - 4, x*y - 1]
print("otro, lex    :", list(groebner(otro, x, y, order="lex").exprs))
print("otro, grevlex:", list(groebner(otro, x, y, order="grevlex").exprs))

# El último polinomio de la base lex solo tiene y
print("solo y:", [g for g in G.exprs if not g.has(x)])
print("soluciones:", solve(sistema, [x, y]))

# Un polinomio del ideal con resto cero, y la división que falla
f, f1, f2 = x*y**2 - x, x*y + 1, y**2 - 1
print("f / (f1, f2):", reduced(f, [f1, f2], x, y, order="lex")[1])
print("f / (f2, f1):", reduced(f, [f2, f1], x, y, order="lex")[1])
print("base de (f1, f2):", list(groebner([f1, f2], x, y, order="lex").exprs))
print("resto de f con esa base:", groebner([f1, f2], x, y, order="lex").reduce(f)[1])
print("sin solucion:", list(groebner([x*y - 1, x], x, y, order="lex").exprs))
```

2. Córrelo:

```
# Windows
python grobner.py

# macOS y Linux
python3 grobner.py
```

En esta máquina, la salida fue (el orden de las cuatro soluciones puede variar):

```
lex    : [x**2 - y, y**2 + y - 1]
otro, lex    : [x + y**3 - 4*y, y**4 - 4*y**2 + 1]
otro, grevlex: [x + y**3 - 4*y, x**2 + y**2 - 4, x*y - 1]
solo y: [y**2 + y - 1]
soluciones: [(-sqrt(-1/2 + sqrt(5)/2), -1/2 + sqrt(5)/2), (sqrt(-1/2 + sqrt(5)/2), -1/2 + sqrt(5)/2), (-sqrt(-sqrt(5)/2 - 1/2), -sqrt(5)/2 - 1/2), (sqrt(-sqrt(5)/2 - 1/2), -sqrt(5)/2 - 1/2)]
f / (f1, f2): -x - y
f / (f2, f1): 0
base de (f1, f2): [x + y, y**2 - 1]
resto de f con esa base: 0
sin solucion: [1]
```

**Qué observar:** la base lex de la circunferencia y la parábola tiene un polinomio que solo depende de $y$, $y^2+y-1$, igual que el que se calculó a mano, y el otro es $x^2-y$; `solve` devuelve las cuatro soluciones, dos reales y dos con raíz de un número negativo. Para el segundo sistema, $x^2+y^2=4$ y $xy=1$, la base lex es triangular ($x+y^3-4y$ y un polinomio de grado 4 en $y$) y la grevlex es otra, con tres polinomios, aunque genera el mismo ideal. El resto de $f=xy^2-x$ cambia de $-x-y$ a $0$ según el orden de los divisores, y con la base de Gröbner es $0$ de las dos maneras. Y $\{xy-1,\,x\}$ da la base $\{1\}$: sin solución.

> **En la práctica.** **Brazos de robot y sistemas polinomiales.** Para decidir qué ángulos deben tener las articulaciones de un brazo robótico para que su mano llegue a un punto (la **cinemática inversa**, *inverse kinematics*), se escribe la posición con senos y cosenos de los ángulos y se agregan las relaciones $c_i^2+s_i^2=1$: queda un sistema polinomial cuyas soluciones son las posturas posibles. Las bases de Gröbner lo triangulan y cuentan cuántas posturas hay. Los programas que lo hacen, como Singular y Macaulay2 (de código abierto) y los sistemas de álgebra computacional, usan variantes más rápidas del algoritmo de Buchberger, como F4 y F5 de Jean-Charles Faugère, y suelen calcular en grevlex, que es más barato, y convertir después a lex. El costo en el peor caso es enorme (doble exponencial en el número de variables), así que se usa para sistemas pequeños o muy estructurados; `sympy.groebner` es lo bastante bueno para aprender y para sistemas chicos.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Ordena los monomios de $g=xy^2+2x^2z-3y^3+z^3+4$ en lex, grlex y grevlex (con $x>y>z$) y da $\operatorname{TP}(g)$ en cada orden.

**Pista.** Los cuatro primeros monomios tienen grado 3. En grevlex gana, entre los del mismo grado, el que tiene menos $z$, y si empatan, menos $y$.

**Solución.** En lex y en grlex: $x^2z>xy^2>y^3>z^3>1$, con $\operatorname{TP}=2x^2z$. En grevlex: $xy^2>y^3>x^2z>z^3>1$ (las dos primeras tienen $z^0$ y desempata $y$; luego $z^1$, luego $z^3$), con $\operatorname{TP}=xy^2$.

**Ejercicio 10.2** ★★☆. Sea $K$ un cuerpo de característica distinta de 2. Demuestra que $(x+y,\,x-y)=(x,y)$. ¿Qué pasa si $K=\mathbb F_2$?

**Pista.** Despeja $x$ e $y$ de las dos sumas. En característica 2, $x-y=x+y$.

**Solución.** $x=\tfrac12\big((x+y)+(x-y)\big)$ y $y=\tfrac12\big((x+y)-(x-y)\big)$ están en $(x+y,x-y)$, y recíprocamente $x+y$ y $x-y$ están en $(x,y)$. En $\mathbb F_2$, $x-y=x+y$, de modo que $(x+y,x-y)=(x+y)$ es principal; no puede ser igual a $(x,y)$, que no lo es por [Teorema 10.7](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-no-dip) (la demostración vale en cualquier cuerpo), y $x\notin(x+y)$.

**Ejercicio 10.3** ★★☆. En lex con $x>y$, divide $f=x^2y+xy^2+y^2$ entre $f_1=xy-1$ y $f_2=y^2-1$ en ese orden y da cocientes y resto. Después divide en el orden $f_2,f_1$ y compara los restos. ¿Pertenece $f$ al ideal $(f_1,f_2)$?

**Pista.** La base de Gröbner de $(f_1,f_2)$ en lex es $\{x-y,\ y^2-1\}$ (se obtiene de $S(f_1,f_2)=x-y$). Divide cada resto entre ella.

**Solución.** Orden $f_1,f_2$: $f=(x+y)f_1+1\cdot f_2+(x+y+1)$, resto $x+y+1$. Orden $f_2,f_1$: $f=(x+1)f_2+x\,f_1+(2x+1)$, resto $2x+1$ (se verifica expandiendo). Los restos son distintos, y los dos se reducen a $2y+1$ al dividir entre $\{x-y,y^2-1\}$, que es $\ne0$: $f\notin(f_1,f_2)$.

**Ejercicio 10.4** ★★☆. Describe $V(xy,\ x^2+y^2-1)$ en $\mathbb R^2$ y en $\mathbb C^2$. ¿Cuántos puntos tiene? Verifica que $V(xy)\cap V(x^2+y^2-1)=V\big((xy,\,x^2+y^2-1)\big)$.

**Pista.** $xy=0$ significa $x=0$ o $y=0$. Reemplaza cada caso en la circunferencia.

**Solución.** Si $x=0$, $y^2=1$: $(0,\pm1)$. Si $y=0$, $x^2=1$: $(\pm1,0)$. Son cuatro puntos, todos reales, y son los mismos en $\mathbb C^2$ porque las ecuaciones resultantes ($y^2=1$, $x^2=1$) no tienen otras soluciones. La igualdad es [Proposición 10.13](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-v-propiedades) (iii) con los ideales $(xy)$ y $(x^2+y^2-1)$.

**Ejercicio 10.5** ★★☆. Sea $I=(x^2,xy,y^2)\subseteq\mathbb C[x,y]$. Calcula $V(I)$, $I\big(V(I)\big)$ y $\sqrt I$, y comprueba el Nullstellensatz.

**Pista.** $V(I)$ es el origen. Un polinomio que se anula en el origen tiene término constante $0$.

**Solución.** $V(I)=\{(0,0)\}$ e $I(V(I))=(x,y)$, el ideal de los polinomios sin término constante. Además $x^2\in I$ y $y^2\in I$, luego $x,y\in\sqrt I$ y $\sqrt I\supseteq(x,y)$; recíprocamente $\sqrt I\subseteq I(V(I))=(x,y)$ porque $f^m\in I$ se anula en el origen. Así $\sqrt I=(x,y)=I(V(I))$, como dice el teorema, y $I\subsetneq(x,y)$ ($x\notin I$).

**Ejercicio 10.6** ★★☆. Calcula a mano, en lex con $x>y$, una base de Gröbner reducida de $I=(x^2-y,\ xy-1)$ y resuelve el sistema en $\mathbb C^2$.

**Pista.** $S(x^2-y,\ xy-1)=y(x^2-y)-x(xy-1)$. Reduce el resultado.

**Solución.** $S=x-y^2$, con $\operatorname{TP}=x$, que no es divisible por $x^2$ ni por $xy$: se agrega. Ahora $x^2-y$ y $xy-1$ se reducen con $x-y^2$: $x^2-y\to y^4-y$ y $xy-1\to y^3-1$; como $y^4-y=y(y^3-1)$, la base reducida es $G=\{x-y^2,\ y^3-1\}$. Entonces $y^3=1$ y $x=y^2$: tres soluciones $(\zeta^2,\zeta)$ con $\zeta^3=1$ (una real, $(1,1)$).

**Ejercicio 10.7** ★★★. **Implicitización.** La curva con cúspide se parametriza por $x=t^2$, $y=t^3$. Elimina $t$ en el ideal $(x-t^2,\ y-t^3)\subseteq K[t,x,y]$ con lex y $t>x>y$ para hallar su ecuación en $x,y$.

**Pista.** Usa [Teorema 10.22](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-eliminacion) con $k=1$: busca en la base el polinomio que no tiene $t$. Comprueba con SymPy: `groebner([x-t**2, y-t**3], t, x, y, order='lex')`.

**Solución.** La base es $\{t^2-x,\ ty-x^2,\ tx-y,\ y^2-x^3\}$ y el único polinomio sin $t$ es $y^2-x^3$ (de $y^2=t^6=x^3$): la curva es $V(y^2-x^3)$, la cúspide.

**Ejercicio 10.8** ★★★. Demuestra que $K[x_1,x_2,\dots]$, con infinitas variables, no es noetheriano. ¿Cuántas ecuaciones hacen falta para describir el origen de $K^{\infty}$ como conjunto de ceros?

**Pista.** La cadena $(x_1)\subsetneq(x_1,x_2)\subsetneq\cdots$; y el conjunto de ceros de infinitas ecuaciones.

**Solución.** La cadena $(x_1)\subsetneq(x_1,x_2)\subsetneq\cdots$ es estrictamente creciente porque $x_{m+1}\notin(x_1,\dots,x_m)$ (al evaluar $x_1=\cdots=x_m=0$ queda $x_{m+1}$, que no es cero). No se estaciona, y por [Proposición 10.9](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-cadenas) el ideal $(x_1,x_2,\dots)$ no es finitamente generado. Para describir el origen hacen falta **infinitas** ecuaciones $x_i=0$: ningún conjunto finito de polinomios lo define, algo que en un anillo noetheriano, por [Teorema 10.10](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-hilbert), no puede pasar.

## Con la IA

### Prompt para la IA: Mi demostración de que (x, y) no es principal

```
Te pego mi demostración de que el ideal $(x,y)$ de $K[x,y]$ no es principal. No la reescribas: dime si justifico que $x$ es irreducible, si uso bien que los elementos del ideal son los de término constante cero y si cubro el caso de un generador de grado alto. Señala el paso más débil y pídeme que lo arregle yo.
```

### Prompt para la IA: Gröbner con un sistema nuevo

```
Dame un sistema de dos ecuaciones polinomiales en $x$ e $y$ con solución racional. Yo calculo a mano el polinomio $S$ y la base de Gröbner en lex; tú me dices si el resultado es correcto, sin darme la base antes, y si me equivoco me haces una pregunta que me ayude a encontrar el error.
```

## La idea clave

Las bases de Gröbner hacen con sistemas polinomiales lo que la eliminación de Gauss hace con los lineales.

Un orden de monomios elige el término principal, el algoritmo de Buchberger agrega los polinomios $S$ necesarios y el resultado, en lex, es un sistema escalonado que se resuelve de atrás hacia adelante, con la garantía del teorema de Hilbert de que todo ideal tiene una base finita.

## Pruébate

### Pruébate

- **¿Por qué con dos variables hace falta fijar un orden de monomios?**
  Respuesta: Porque no hay un «mayor grado» natural: $x^2$ y $y^3$ no se comparan solos; el orden decide qué término es el principal en la división.
- **¿En qué orden de monomios ganan los de mayor grado total y, si empatan, los que tienen menos de la última variable?**
  Respuesta: En grevlex.
- **¿Por qué $(x,y)$ no es principal en $K[x,y]$?**
  Respuesta: Un generador tendría que dividir a $x$ y a $y$, así que sería una constante, pero $1\notin(x,y)$ (los elementos del ideal tienen término constante cero).
- **¿Qué dice el teorema de la base de Hilbert?**
  Respuesta: Que si $R$ es noetheriano también lo es $R[x]$; en particular todo ideal de $K[x_1,\dots,x_n]$ tiene un conjunto finito de generadores.
- **¿Cuál es $V(x^2+1)$ en $\mathbb R$ y en $\mathbb C$?**
  Respuesta: Vacío en $\mathbb R$; $\{i,-i\}$ en $\mathbb C$.
- **¿Para qué sirve el polinomio $S(f,g)$ y qué dice el criterio de Buchberger?**
  Respuesta: Cancela los términos principales de $f$ y $g$; $G$ es base de Gröbner si y solo si todos los $S(g,g')$ se reducen a $0$ entre $G$.
- **¿Qué propiedad de la base de Gröbner en lex permite resolver un sistema por sustitución hacia atrás?**
  Respuesta: Que $G\cap K[x_{k+1},\dots,x_n]$ genera el ideal de eliminación: hay un polinomio solo en la última variable, otro en las dos últimas, etc.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra el Nullstellensatz de Hilbert, y por qué falla sobre $\mathbb R$?
   Pista: busca «Zariski lemma proof Nullstellensatz» y «Rabinowitsch trick».
2. ¿Qué son los algoritmos F4 y F5 y por qué calculan bases de Gröbner mucho más rápido que Buchberger?
   Pista: busca «Faugère F4 F5 algorithm Gröbner basis linear algebra».
3. ¿Qué es el algoritmo FGLM y por qué conviene calcular en grevlex y convertir a lex?
   Pista: busca «FGLM change of ordering Gröbner».
4. ¿Qué es el polinomio de Hilbert de un ideal y qué dice de la dimensión de una variedad?
   Pista: busca «Hilbert function Hilbert polynomial dimension of variety».
5. ¿Qué dice exactamente el teorema de Bézout sobre dos curvas planas de grados $d$ y $e$, y por qué hay que contar puntos en el infinito y multiplicidades para que den $de$?
   Pista: busca «Bézout theorem plane curves intersection multiplicity projective».

## Para saber más

### Para saber más

- [Gröbner basis](https://en.wikipedia.org/wiki/Gr%C3%B6bner_basis) · definición, el algoritmo de Buchberger y la complejidad, en inglés
- [Hilbert's basis theorem](https://en.wikipedia.org/wiki/Hilbert%27s_basis_theorem) · enunciado y demostraciones, en inglés
- [Hilbert's Nullstellensatz](https://en.wikipedia.org/wiki/Hilbert%27s_Nullstellensatz) · el diccionario entre ideales y variedades, en inglés
- [sympy.groebner](https://docs.sympy.org/latest/modules/polys/reference.html#sympy.polys.polytools.groebner) · la función de la práctica, en inglés
- [Singular](https://www.singular.uni-kl.de/) · sistema de álgebra computacional para bases de Gröbner, en inglés
- [Macaulay2](https://macaulay2.com/) · otro sistema de código abierto para álgebra conmutativa y geometría algebraica, en inglés
