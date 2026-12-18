---
titulo: "Construcciones con regla y compás"
curso: "Álgebra abstracta"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Construcciones con regla y compás

*Los geómetras griegos solo permitían dos herramientas: una regla sin marcas y un compás. Con ellas dibujaron triángulos, pentágonos y bisectrices, pero tres problemas se les resistieron durante dos mil años: duplicar un cubo, dividir un ángulo en tres partes iguales y construir un cuadrado con el área de un círculo. La respuesta llegó en el siglo XIX, y no vino de la geometría sino del álgebra: cada paso de una construcción agrega a lo sumo una raíz cuadrada, así que solo se alcanzan números cuyo grado es una potencia de 2. Con esa idea se demuestra que los tres problemas son imposibles y se sabe exactamente qué polígonos regulares se pueden dibujar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Las reglas del juego griego

Imagina un juego con dos herramientas y una hoja con dos puntos marcados. La **regla** (*straightedge*) no tiene números: solo dibuja la recta que pasa por dos puntos que ya existen. El **compás** (*compass*) dibuja la circunferencia con centro en un punto que ya existe y que pasa por otro. Nada de medir, nada de transportar ángulos con transportador. Lo único que se puede hacer con lo dibujado es fijarse en dónde se cortan las líneas, y esos cortes son los puntos nuevos.

**Definición 13.1** (punto y número construible). Se parte de los dos puntos $O=(0,0)$ y $U=(1,0)$, que son **construibles** (*constructible*). Una **recta construible** es la que pasa por dos puntos construibles distintos. Una **circunferencia construible** es la que tiene por centro un punto construible y pasa por otro punto construible. Un punto es construible si es $O$, $U$ o una intersección de dos rectas o circunferencias construibles distintas. Un número real $a$ es **construible** si el punto $(a,0)$ lo es.

Las tres jugadas posibles son las de la figura: cortar dos rectas (un punto), una recta con una circunferencia (hasta dos puntos) y dos circunferencias (hasta dos puntos). El compás de Euclides «se cierra» al levantarlo y no sirve para transportar una distancia, pero eso no limita nada: con él se puede copiar cualquier longitud, como se verá en la sección siguiente.

*Diagrama: **Tres jugadas.** Los puntos nuevos siempre son intersecciones: recta con recta, recta con circunferencia y circunferencia con circunferencia.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-1))

Un primer ejemplo: las circunferencias con centro en $O$ por $U$ y con centro en $U$ por $O$ se cortan en $\left(\tfrac12,\pm\tfrac{\sqrt3}{2}\right)$. La recta que une esos dos puntos es la vertical $x=\tfrac12$ y corta al eje en $\left(\tfrac12,0\right)$. Salió el punto medio de $OU$ y, de paso, el número $\sqrt3/2$.

> **Laboratorio interactivo: Construye con regla y compás: traza rectas y círculos y mira qué longitudes alcanzas a partir de 0 y 1**
>
> Elige dos puntos y una herramienta, o usa una construcción lista (el punto medio, $\sqrt3$, $\sqrt2$ o la razón áurea, *golden ratio*). Cada intersección nueva se agrega sola, con sus coordenadas exactas, y la lectura enumera las longitudes que ya tienes.
>
> Toca dos puntos del dibujo (o usa las listas) y elige la herramienta. Los puntos nuevos aparecen solos donde se cortan las rectas y los círculos. Los botones de abajo hacen una construcción completa que luego puedes seguir.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-lab-1

Falta una pieza: pasar de puntos a números. Un punto es construible justo cuando sus dos coordenadas lo son.

**Lema 13.2** (coordenadas de un punto construible). Un punto $(x,y)$ es construible si y solo si $x$ y $y$ son números construibles.

**Demostración · [Lema 13.2](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-coordenadas).** Dados un punto $P$ y una recta construible $\ell$, la perpendicular a $\ell$ por $P$ es construible: se corta $\ell$ con una circunferencia de centro $P$ en dos puntos $A$ y $B$, y las circunferencias de centro $A$ por $B$ y de centro $B$ por $A$ se cortan en dos puntos cuya recta es la mediatriz de $AB$, que pasa por $P$ (si $P$ está en $\ell$, se usa cualquier otro punto $A$ de $\ell$ y su simétrico $B$). Con esto, la perpendicular desde $(x,y)$ al eje $x$ da $(x,0)$, y la perpendicular a $OU$ por $O$ da el eje $y$ y, de la misma manera, $(0,y)$. La circunferencia de centro $O$ por $(0,y)$ corta al eje $x$ en $(y,0)$. Al revés, si $(x,0)$ y $(y,0)$ son construibles, las perpendiculares a los ejes por $(x,0)$ y por $(0,y)$ se cortan en $(x,y)$. $\blacksquare$

∎

## Números construibles: un cuerpo cerrado bajo raíces cuadradas

Con suma y resta basta copiar longitudes con el compás. Lo bonito es que también se multiplica, se divide y se sacan raíces cuadradas, todo con triángulos semejantes. Eso hace de los construibles un **cuerpo** (*field*): un conjunto donde se suma, se resta, se multiplica y se divide entre lo no nulo como en $\mathbb Q$ o $\mathbb R$ ([capítulo 6](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html)).

**Teorema 13.3** (los construibles son un cuerpo cerrado bajo raíces cuadradas). El conjunto $\mathcal K$ de los números construibles es un subcuerpo de $\mathbb R$ que contiene a $\mathbb Q$ y, si $a\in\mathcal K$ y $a>0$, entonces $\sqrt a\in\mathcal K$.

La idea: cada operación es una proporción entre lados de triángulos semejantes, y la raíz sale de la altura de un triángulo rectángulo.

**Demostración · [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo).** *Suma y resta.* Si $(a,0)$ y $(b,0)$ son construibles, la circunferencia de centro $(a,0)$ y radio $b$ corta al eje $x$ en $a+b$ y en $a-b$. (Para copiar el radio $b$ sin mover el compás, se traza por $(a,0)$ la paralela a la recta de $O$ a $(b,0)$, y se completa un paralelogramo con dos circunferencias.) *Producto.* Sobre dos rayos desde $O$ se marcan $1$ y $a$ en uno, y $b$ en el otro. La paralela a la recta que une la marca $1$ (el punto $E$ de la figura) con $b$, trazada por el punto $a$, corta al segundo rayo en un punto $P$ con $OP/Ob=Oa/OE$, es decir, $OP=ab$. *Cociente.* Se marcan $b$ y $a$ en un rayo y $1$ en el otro; la paralela a la recta de $b$ a $1$ por $a$ corta al segundo rayo en $a/b$. *Raíz.* Se marca $1$ y luego $1+a$ en el eje, y se traza la semicircunferencia de diámetro $1+a$. La perpendicular en $1$ la corta a altura $h$. El triángulo con ese diámetro es rectángulo, y la altura sobre la hipotenusa cumple $h^2=1\cdot a$. Como $1\in\mathcal K$, sale que $\mathcal K$ contiene a $\mathbb Z$ y, por cociente, a $\mathbb Q$. $\blacksquare$

∎

*Diagrama: **Producto, cociente y raíz.** Dos rayos y una paralela dan $ab$ y $a/b$; un semicírculo de diámetro $1+a$ da $\sqrt a$ como altura.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-2))

> **Laboratorio interactivo: Operaciones construibles: dados segmentos de largo a y b, mira la construcción de a·b, a/b y √a con triángulos semejantes**
>
> Elige la operación y mueve $a$ y $b$. El dibujo marca las longitudes que se usan y la lectura compara lo medido sobre el dibujo con el cálculo exacto, con la proporción de triángulos que lo justifica.
>
> Mueve a y b (de 0,5 a 4 en pasos de 0,1). El resultado sale solo de trazar rectas, paralelas y un semicírculo, no de multiplicar: la lectura compara la longitud medida en el dibujo con el cálculo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-lab-3

Así, cualquier número que salga de $0$ y $1$ con sumas, restas, productos, cocientes y raíces cuadradas de positivos es construible: por ejemplo $\sqrt{2+\sqrt3}$, o $\frac{1+\sqrt5}{2}$, la razón áurea. En el laboratorio de la sección 1, la razón áurea sale con unos pocos trazos.

## Construible implica grado potencia de 2

El recíproco del teorema anterior es la mitad difícil: ¿se puede llegar a algo más que a esas raíces apiladas? No. Todo lo que hace una construcción con regla y compás es resolver ecuaciones de grado 1 o 2, de modo que cada paso agrega a lo sumo una raíz cuadrada y se obtiene una **torre de extensiones** (*tower of extensions*): una cadena de cuerpos, cada uno dentro del siguiente. Su tamaño se mide con el **grado** (*degree*) $[\mathbb Q(a):\mathbb Q]$ del número $a$ sobre $\mathbb Q$ ([capítulo 11](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html)), que es el grado de su **polinomio minimal** (*minimal polynomial*): el polinomio mónico de menor grado con coeficientes racionales que se anula en $a$.

Sea $K$ un cuerpo con $\mathbb Q\subseteq K\subseteq\mathbb R$. Una recta que pasa por dos puntos con coordenadas en $K$ tiene una ecuación $ax+by+c=0$ con $a,b,c\in K$, y una circunferencia con centro en $K^2$ por un punto de $K^2$ tiene una ecuación $x^2+y^2+dx+ey+f=0$ con $d,e,f\in K$. Para cada tipo de intersección:

- *Recta con recta*: el sistema de dos ecuaciones lineales se resuelve por la regla de Cramer, con sumas y cocientes. El punto está en $K^2$.
- *Recta con circunferencia*: se despeja una variable de la recta y se sustituye en la circunferencia. Queda una ecuación cuadrática con coeficientes en $K$, de discriminante $\delta\in K$. Las coordenadas están en $K(\sqrt\delta)$.
- *Circunferencia con circunferencia*: se restan las dos ecuaciones y queda una recta, que se corta con una de las circunferencias. Es el caso anterior.

**Teorema 13.4** (construible implica grado potencia de 2). Si $a$ es un número construible, existe una torre $\mathbb Q=K_0\subseteq K_1\subseteq\cdots\subseteq K_m\subseteq\mathbb R$ con $[K_{i+1}:K_i]\le2$ y $a\in K_m$. En particular $[\mathbb Q(a):\mathbb Q]$ es una potencia de $2$.

La idea: cada punto nuevo agrega, a lo más, una raíz cuadrada a las coordenadas, así que el cuerpo crece en pisos de grado 1 o 2, y los grados se multiplican.

**Demostración · [Teorema 13.4](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-grado).** Se ordenan los puntos de una construcción en el orden en que aparecen, $P_1,P_2,\dots$ (los dos puntos de una intersección van seguidos). Se define $K_0=\mathbb Q$, y se va agregando la raíz $\sqrt\delta$ de cada intersección en la que aparece, de modo que, por el análisis de arriba, las coordenadas de $P_j$ están en el cuerpo $K$ actual con a lo más un piso nuevo $K(\sqrt\delta)$ de grado $\le2$, y real porque el punto es real. Por inducción, todas las coordenadas de todos los puntos están en el último cuerpo $K_m$ de la torre. Por [Lema 13.2](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-coordenadas), $a\in K_m$. La ley de la torre [Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre) da $[K_m:\mathbb Q]=2^s$ con $s\le m$, y como $\mathbb Q\subseteq\mathbb Q(a)\subseteq K_m$, de nuevo por [Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre), $[\mathbb Q(a):\mathbb Q]$ divide a $2^s$: es una potencia de 2. $\blacksquare$

∎

*Diagrama: **Torres de grado 2.** Cada piso agrega una raíz cuadrada y duplica el grado. El número $\sqrt[3]2$ tiene grado 3 y no cabe en ninguna.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-3))

*Diagrama: **Qué hace cada paso.** Recta con recta deja el grado igual, y recta con circunferencia o circunferencia con circunferencia lo duplican a lo sumo. Por eso el grado de todo número construible es una potencia de 2.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-4))

Hay que leer bien el enunciado. Se prueba que *construible* implica *grado $2^k$*. El recíproco, grado $2^k$ implica construible, es falso: el polinomio $x^4-x-1$ es irreducible, así que sus raíces tienen grado 4, pero su grupo de Galois es $S_4$, de orden 24, y sus raíces no están en ninguna torre de extensiones cuadráticas, así que no son construibles. La condición exacta (que el cuerpo de descomposición de su polinomio minimal tenga grado potencia de 2) es el criterio de [Teorema 14.15](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-construible). Para lo que sigue basta la implicación que se probó: para mostrar que algo **no** se puede construir, se calcula su grado y se ve que no es una potencia de 2.

## La duplicación del cubo es imposible

Cuenta la leyenda que un oráculo pidió a los habitantes de Delos duplicar el altar cúbico de Apolo. Un cubo de arista $1$ tiene volumen $1$; uno de volumen $2$ tiene arista $\sqrt[3]2\approx1{,}26$. Duplicar el cubo es construir $\sqrt[3]2$ con regla y compás desde un segmento de longitud $1$.

**Teorema 13.5** (la duplicación del cubo es imposible). El número $\sqrt[3]2$ no es construible.

**Demostración · [Teorema 13.5](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-duplicacion).** El polinomio $x^3-2$ es irreducible sobre $\mathbb Q$ por el criterio de Eisenstein (*Eisenstein's criterion*, [Teorema 9.10](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-eisenstein)) con $p=2$: $2$ divide a los coeficientes $0$, $0$ y $-2$, no divide al coeficiente principal $1$, y $4$ no divide a $-2$. Por [Teorema 11.7](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-minimal) es el polinomio minimal de $\sqrt[3]2$, así que $[\mathbb Q(\sqrt[3]2):\mathbb Q]=3$ ([Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple)). Como $3$ no es una potencia de $2$, [Teorema 13.4](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-grado) dice que $\sqrt[3]2$ no es construible. $\blacksquare$

∎

*Diagrama: **Por qué no se duplica el cubo.** El lado necesario, $\sqrt[3]2$, tiene grado 3; el grado de un número construible es una potencia de 2.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-5))

> **Laboratorio interactivo: Duplicar el cubo: construye números a partir de 0 y 1 y mira el grado sobre Q de cada uno, siempre una potencia de 2, mientras ∛2 tiene grado 3**
>
> Parte de $1$ y combina números con suma, resta, producto, cociente y raíz cuadrada de racionales positivos. La tabla da el grado de cada resultado, la lectura da el polinomio minimal del último número, y el gráfico compara los grados con el 3 de $\sqrt[3]2$.
>
> Se parte de 1. Con las cuatro operaciones y la raíz cuadrada de racionales positivos se llega a números como √2 + √3. El grado es el del polinomio minimal: se calcula con todos los conjugados (cambiando el signo de cada raíz).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-lab-4

## La trisección del ángulo es imposible en general

Dividir un ángulo en dos partes iguales es fácil con regla y compás: la bisectriz. Dividirlo en tres es otra cosa. Un ángulo $\theta$ es **construible** si el punto $(\cos\theta,\sin\theta)$ lo es, y por [Lema 13.2](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-coordenadas) eso pasa si y solo si $\cos\theta$ y $\sin\theta$ lo son, es decir (como $\sin\theta=\sqrt{1-\cos^2\theta}$ y [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo)) si y solo si $\cos\theta$ es construible. Trisecar $\theta$ es construir $\cos(\theta/3)$ a partir de $\cos\theta$.

La relación entre los dos es la fórmula del ángulo triple, $\cos3\varphi=4\cos^3\varphi-3\cos\varphi$. Con $x=\cos(\theta/3)$ y $c=\cos\theta$, $x$ es raíz del cúbico $4x^3-3x-c$.

**Teorema 13.6** (el ángulo de $60^\circ$ no se puede trisecar). El ángulo de $20^\circ$ no es construible. Por tanto el de $60^\circ$, que sí lo es, no se puede dividir en tres partes iguales con regla y compás.

**Demostración · [Teorema 13.6](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-triseccion).** Con $\varphi=20^\circ$ y $\cos60^\circ=\tfrac12$, la fórmula da $4x^3-3x=\tfrac12$ para $x=\cos20^\circ$. Con $y=2x$ queda $y^3-3y-1=0$. Un cúbico mónico con coeficientes enteros que tiene una raíz racional la tiene entera y divisora del término constante, es decir, $\pm1$, y ninguna sirve: $1-3-1=-3$ y $-1+3-1=1$. Sin raíces racionales, un cúbico es irreducible. Entonces $\cos20^\circ$ tiene grado $3$ (su polinomio minimal es $8x^3-6x-1$), que no es una potencia de $2$, y [Teorema 13.4](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-grado) dice que $\cos20^\circ$ no es construible. $\blacksquare$

∎

*Diagrama: **La cúbica de la trisección de 60°.** Los cortes de $y=4x^3-3x$ con $y=\tfrac12$ son $\cos20^\circ$, $\cos140^\circ$ y $\cos260^\circ$. Ninguno es racional ni construible.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-6))

No se dice que ningún ángulo se pueda trisecar: $90^\circ$ sí, porque $30^\circ$ es construible. El criterio exacto es una pregunta sobre una raíz racional.

**Proposición 13.7** (criterio de trisección). Sea $\theta$ un ángulo con $c=\cos\theta$ racional. Entonces $\theta$ se puede trisecar con regla y compás si y solo si el cúbico $4x^3-3x-c$ tiene una raíz racional.

**Demostración · [Proposición 13.7](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-criterio).** Si tiene una raíz racional $r$, se factoriza como $(x-r)$ por un cuadrático con coeficientes racionales, cuyas raíces reales están a lo más en $\mathbb Q(\sqrt\delta)$: son construibles por [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo), y entre ellas está $\cos(\theta/3)$. Si no tiene raíces racionales, es irreducible, $\cos(\theta/3)$ tiene grado $3$ y [Teorema 13.4](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-grado) lo descarta. $\blacksquare$

∎

Con $c=0$ la raíz es $0$ (se triseca $90^\circ$). Con $c=-1$ el cúbico es $(x+1)(2x-1)^2$ (se triseca $180^\circ$: $60^\circ$ es construible). Con $c=\tfrac12$ no hay raíces racionales, y $60^\circ$ queda sin trisecar.

> **Laboratorio interactivo: ¿Se triseca? Elige un ángulo y mira el polinomio cúbico de cos(θ/3): 90° se triseca, 60° no**
>
> Elige $\cos\theta=a/b$ y mira el cúbico, sus tres raíces en la gráfica y en el círculo, y la prueba de las raíces racionales hecha con enteros. Si hay una, el cúbico se factoriza y el ángulo se triseca; si no, tiene grado 3 y no.
>
> Las tres raíces de 4x³ − 3x = cos θ son cos(θ/3), cos(θ/3 + 120°) y cos(θ/3 + 240°). Con cos θ racional, θ se triseca si y solo si el cúbico tiene una raíz racional (si no, es irreducible y de grado 3).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-lab-5

## La cuadratura del círculo y la trascendencia de π (enunciado)

El tercer problema pide construir un cuadrado con el área de un círculo dado. Con un círculo de radio $1$ y área $\pi$, hay que construir un lado de longitud $\sqrt\pi$. Si $\sqrt\pi$ fuera construible, $\pi=(\sqrt\pi)^2$ también lo sería por [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo), y sería algebraico de grado potencia de 2. Pero no es ni algebraico.

Un número es **algebraico** (*algebraic*) si es raíz de un polinomio no nulo con coeficientes racionales, y **trascendente** (*transcendental*) si no ([Definición 11.5](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-algebraico)). Los trascendentes son la mayoría (los algebraicos se pueden contar uno a uno y los reales no), pero probar que un número concreto lo es es difícil: Liouville probó en 1844 que existen y dio su constante en 1851, Hermite probó que $e$ lo es en 1873 y Lindemann hizo lo mismo con $\pi$ en 1882.

**Teorema 13.8** (Lindemann: $\pi$ es trascendente). El número $\pi$ no es raíz de ningún polinomio no nulo con coeficientes racionales. En consecuencia, $\sqrt\pi$ no es construible y el círculo no se puede cuadrar con regla y compás.

La demostración de Lindemann, que extiende la de Hermite para $e$, usa análisis y no cabe aquí; el curso solo usa el enunciado. La parte que sí es del curso es la consecuencia: si $\sqrt\pi$ fuera construible, [Teorema 13.4](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-grado) haría de $\pi$ un número algebraico, contra el teorema.

*Diagrama: **Cinco fechas.** De Euclides a Lindemann: veinte siglos para pasar de preguntar a demostrar que no se puede.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-7))

## Polígonos regulares construibles: Gauss y Wantzel

Un polígono regular de $n$ lados se construye si y solo si el ángulo $2\pi/n$ es construible, es decir, $\cos(2\pi/n)$ lo es. Los griegos sabían hacer el triángulo, el cuadrado, el pentágono y el hexágono, y los que salen de ellos duplicando lados. Durante dos mil años nadie añadió uno nuevo, hasta que Gauss, con solo dieciocho años, construyó en 1796 el polígono de $17$ lados, el **heptadecágono** (*heptadecagon*).

La clave está en los **primos de Fermat** (*Fermat primes*), los primos de la forma $2^{2^m}+1$: $3$, $5$, $17$, $257$ y $65537$. No se conoce otro.

**Teorema 13.9** (Gauss y Wantzel: polígonos construibles). El polígono regular de $n$ lados se puede construir con regla y compás si y solo si $n=2^k\,p_1\cdots p_r$, donde $k\ge0$ y los $p_i$ son primos de Fermat distintos.

*Diagrama: **Qué polígonos se pueden.** De $3$ a $42$ lados, los verdes son los que se construyen. El caso general es $n=2^k$ por primos de Fermat distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-8))

La demostración tiene dos mitades: por qué solo estos $n$ (necesidad) y por qué estos sí (suficiencia).

**Demostración · [Teorema 13.9](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-poligonos).** *Necesidad.* Sea $p$ un primo impar y $\zeta=e^{2\pi i/p}$. El polinomio $\Phi_p(x)=x^{p-1}+\cdots+x+1$ es irreducible: $\Phi_p(x+1)$ cumple Eisenstein con $p$ [Teorema 9.10](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-eisenstein). Así $[\mathbb Q(\zeta):\mathbb Q]=p-1$. Como $\zeta$ es raíz de $x^2-2\cos(2\pi/p)\,x+1$ y no es real, $[\mathbb Q(\zeta):\mathbb Q(\cos(2\pi/p))]=2$. Entonces $\cos(2\pi/p)$ tiene grado $(p-1)/2$. Si el $p$-ágono se construye, $p-1$ es una potencia de $2$, es decir, $p=2^m+1$, y si $m$ tuviera un factor impar $b>1$, $2^{m/b}+1$ dividiría a $p$: $m$ es una potencia de 2, y $p$ es de Fermat. Lo mismo, con $\Phi_{p^2}(x)=\Phi_p(x^p)$, da grado $p(p-1)/2$ para $\cos(2\pi/p^2)$, que es divisible por el impar $p$: un primo no se repite. Y si el $n$-ágono se construye, también el $d$-ágono para cada divisor $d$ de $n$, tomando un vértice de cada $n/d$.

*Suficiencia.* Se puede dividir un ángulo a la mitad, y si $\gcd(m,n)=1$, de $um+vn=1$ sale $\frac{2\pi}{mn}=u\,\frac{2\pi}{n}+v\,\frac{2\pi}{m}$: del $m$-ágono y del $n$-ágono sale el $mn$-ágono. Falta cada primo de Fermat $p=2^{2^s}+1$. El grupo $(\mathbb Z/p\mathbb Z)^\times$ es cíclico de orden $2^{2^s}$ por [Teorema 12.10](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html#c12-ciclico), con un generador $g$. Sus subgrupos forman una cadena en la que cada uno tiene índice 2 en el siguiente. Agrupando las potencias $\zeta^{g^k}$ según esa cadena (los **períodos de Gauss**, *Gaussian periods*) se obtienen sumas cada vez más cortas, y cada una es raíz de una ecuación cuadrática con coeficientes en el cuerpo de las anteriores. Al final queda $\cos(2\pi/p)$, a $s$ pisos de grado 2, y [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo) lo hace construible. El ejemplo $p=17$ se hace entero a continuación. $\blacksquare$

∎

Para $p=17$ el grupo $(\mathbb Z/17\mathbb Z)^\times$ tiene orden $16$ y el $3$ es un generador. Sea $\zeta=e^{2\pi i/17}$ y $v_r=\zeta^{3^r}+\zeta^{-3^r}=2\cos(2\pi\cdot3^r/17)$. Se agrupan las $16$ potencias de $\zeta$ de la forma $\zeta^{3^k}$ por el resto de $k$ al dividir entre $2$, y luego entre $4$, y por último de $8$ en $8$:

1. Los dos períodos de ocho términos, $\eta_0$ y $\eta_1$, cumplen $\eta_0+\eta_1=-1$ y $\eta_0\eta_1=-4$: son raíces de $x^2+x-4$, es decir, $\eta_0=\frac{-1+\sqrt{17}}2\approx1{,}5616$ y $\eta_1\approx-2{,}5616$.
2. Los cuatro períodos de cuatro términos, $\gamma_0,\dots,\gamma_3$: cada pareja con suma $\eta$ tiene producto $-1$, así que son raíces de $x^2-\eta x-1$. Con $\eta_0$ salen $\gamma_0\approx2{,}0495$ y $\gamma_2\approx-0{,}4879$, y con $\eta_1$, $\gamma_1\approx0{,}3442$ y $\gamma_3\approx-2{,}9057$.
3. Cada $\gamma_r$ es suma de dos $v$: $\gamma_0=v_0+v_4$ y $v_0v_4=\gamma_1$, así que $v_0$ es raíz de $x^2-\gamma_0x+\gamma_1$: $v_0=2\cos\frac{2\pi}{17}\approx1{,}8649$.

Tres ecuaciones cuadráticas, ninguna de grado 3: $\cos\frac{2\pi}{17}$ tiene grado $8=2^3$. Cada ecuación $x^2-sx+p=0$ se resuelve en el plano con la circunferencia de Carlyle (*Carlyle circle*): la que tiene por diámetro el segmento de $(0,1)$ a $(s,p)$ corta al eje $x$ en las dos raíces. Después se levanta la vertical por $\cos(2\pi/17)$ y se marcan los 17 vértices con el compás.

*Diagrama: **El camino de Gauss.** Tres ecuaciones cuadráticas en cadena (grados 2, 4 y 8) bajan por la cadena de subgrupos de orden $8$, $4$, $2$ y $1$ del cociente $\langle3\rangle/\{\pm1\}$ de $(\mathbb Z/17\mathbb Z)^\times=\langle3\rangle$ (se identifica cada $k$ con $-k$).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-diagrama-9))

> **Laboratorio interactivo: El heptadecágono de Gauss: sigue la construcción del polígono de 17 lados paso a paso**
>
> Recorre los cinco pasos: las tres ecuaciones cuadráticas con su círculo de Carlyle y sus raíces sobre el eje, y luego los 17 vértices. La lectura comprueba en cada paso las sumas y los productos de las raíces.
>
> Una ecuación x² − s·x + p = 0 se resuelve con regla y compás: el círculo que tiene por diámetro el segmento de (0, 1) a (s, p) corta al eje x en las dos raíces. Gauss encadena tres de esas ecuaciones.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#13-lab-2

El teorema decide cada caso: el $17$ sí y el $7$, el $9$, el $11$ y el $13$ no, y tampoco el $14$ ni el $18$. El de $15$ sí ($3\cdot5$), el de $20$ sí, el de $34$ también, y el $65537$ también aunque con ese número de lados Hermes tardó diez años en dar la construcción, en 1894. Los de $3$ a $42$ lados están en la figura.

> **En la práctica.** **Geometría dinámica y papiroflexia.** Programas como GeoGebra tienen exactamente las dos herramientas del juego: *Recta por dos puntos* y *Circunferencia (centro, punto)*, más *Intersección*. Una construcción en pantalla es un programa que no cambia al arrastrar los puntos de partida, y eso ayuda a probar que un procedimiento funciona para todos los casos y no solo para el dibujo. Además, el doblez de papel tiene más fuerza que la regla y el compás. Los axiomas de Huzita–Hatori (siete operaciones de doblez, formuladas en los años ochenta) permiten, con el sexto, plegar dos puntos sobre dos rectas a la vez, algo que equivale a resolver una ecuación cúbica (el doblez de Beloch, 1936). Con ese doblez, el papel sí duplica el cubo y sí triseca el ángulo, justo los dos problemas imposibles con regla y compás, porque una cúbica sin raíces racionales no tiene solución en torres de extensiones cuadráticas, pero sí en una torre con un piso de grado 3.

### Práctica (en el navegador): Construye √2 y √3 en GeoGebra

Entra a GeoGebra Geometría (https://www.geogebra.org/geometry, gratuita y sin registro). Activa la cuadrícula (menú de la vista gráfica, «Cuadrícula») y coloca dos puntos sobre ella con la herramienta de punto: uno en el origen y otro una unidad a su derecha; si prefieres, escribe `A=(0,0)` y `B=(1,0)` en la barra de entrada. GeoGebra nombra los puntos nuevos por su cuenta (C, D, …): para seguir el texto, renombra cada punto que se pide con clic derecho y «Renombrar».

1. Traza la recta por $A$ y $B$, y la circunferencia de centro $B$ que pasa por $A$. Marca su otro corte con la recta, el punto $(2,0)$, y renómbralo $E$.
2. Traza la circunferencia de centro $A$ que pasa por $E$ y la de centro $E$ que pasa por $A$. Marca sus dos cortes (uno arriba del eje y otro abajo) y renombra el de arriba $G$.
3. Traza la recta por los dos cortes, que es la vertical $x=1$, y marca el punto donde corta a la circunferencia de centro $B$ por $A$, arriba del eje: renómbralo $F$, es $(1,1)$.
4. Mide con la herramienta de distancia $AF$, $BG$ y $AB$. Para pasar la longitud $AF$ al eje, traza la circunferencia de centro $A$ por $F$ y córtala con la recta $AB$.

**Qué observar:** con $AB=1$, $AF$ mide $1{,}41$ ($\sqrt2$) y $BG$ mide $1{,}73$ ($\sqrt3$), y las dos salen solo de cortar rectas y circunferencias, como dice el teorema de [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo). Si tu $AB$ no mide $1$, mira las razones $AF/AB$ y $BG/AB$. Mueve $A$ o $B$ y mira que la construcción se reajusta, pero esas razones no cambian.

### Práctica (en la terminal): Los grados de ∛2 y de cos 20°

Vas a calcular con SymPy el polinomio minimal de varios números y a ver cuáles tienen grado potencia de $2$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala (instala `sympy` y `numpy`).

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `grados.py` dentro de `algebra-abstracta`.

```
"""Grado sobre Q de algunos numeros: construibles si el grado es potencia de 2.

Uso: python grados.py
"""
from sympy import cbrt, cos, degree, minimal_polynomial, pi, sqrt, symbols

x = symbols("x")
casos = {
    "raiz(2)":                sqrt(2),
    "raiz(2)+raiz(3)":        sqrt(2) + sqrt(3),
    "cos(2*pi/5)":            cos(2*pi/5),
    "cos(2*pi/17)":           cos(2*pi/17),
    "cbrt(2)":                cbrt(2),
    "cos(pi/9)  (20 grados)": cos(pi/9),
    "cos(2*pi/7)":            cos(2*pi/7),
}
for nombre, valor in casos.items():
    m = minimal_polynomial(valor, x)
    g = int(degree(m, x))
    print(f"{nombre:26s} grado {g:2d}   potencia de 2: {g & (g-1) == 0}   minimal: {m}")
```

2. Córrelo (tarda unos segundos):

```
# Windows
python grados.py

# macOS y Linux
python3 grados.py
```

Debe imprimir:

```
raiz(2)                    grado  2   potencia de 2: True   minimal: x**2 - 2
raiz(2)+raiz(3)            grado  4   potencia de 2: True   minimal: x**4 - 10*x**2 + 1
cos(2*pi/5)                grado  2   potencia de 2: True   minimal: 4*x**2 + 2*x - 1
cos(2*pi/17)               grado  8   potencia de 2: True   minimal: 256*x**8 + 128*x**7 - 448*x**6 - 192*x**5 + 240*x**4 + 80*x**3 - 40*x**2 - 8*x + 1
cbrt(2)                    grado  3   potencia de 2: False   minimal: x**3 - 2
cos(pi/9)  (20 grados)     grado  3   potencia de 2: False   minimal: 8*x**3 - 6*x - 1
cos(2*pi/7)                grado  3   potencia de 2: False   minimal: 8*x**3 + 4*x**2 - 4*x - 1
```

**Qué observar:** $\sqrt[3]2$ y $\cos20^\circ$ tienen grado $3$, que no es potencia de $2$: no se puede duplicar el cubo ni trisecar $60^\circ$. En cambio, $\sqrt2+\sqrt3$ (grado 4), el pentágono (grado 2) y el polígono de 17 lados (grado $8$) sí cumplen la condición, y el heptágono, con $\cos(2\pi/7)$ de grado $3$, no. Los minimales de $\sqrt[3]2$ y de $\cos20^\circ$ son exactamente los polinomios de las pruebas de las secciones 4 y 5.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Di cuáles de estos números son construibles y calcula el grado de los que lo sean: $\frac37$, $1+\sqrt2+\sqrt3$, $\sqrt[3]5$ y $\sqrt{2+\sqrt3}$.

**Pista.** Los que se obtienen de $1$ con las cuatro operaciones y raíces cuadradas son construibles. Para $\sqrt[3]5$ usa Eisenstein con $p=5$. Para $\sqrt{2+\sqrt3}$ eleva al cuadrado $(\sqrt6+\sqrt2)/2$.

**Solución.** $\frac37$ es racional: grado $1$. $1+\sqrt2+\sqrt3$ es construible por [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo), de grado $4$ (su minimal es $x^4-4x^3-4x^2+16x-8$). $\sqrt[3]5$ es raíz de $x^3-5$, irreducible por Eisenstein con $p=5$: grado $3$, no es construible. $\sqrt{2+\sqrt3}$ es construible, y como $\left(\frac{\sqrt6+\sqrt2}2\right)^2=\frac{8+2\sqrt{12}}4=2+\sqrt3$, es $\frac{\sqrt6+\sqrt2}2$, de grado $4$ en $\mathbb Q(\sqrt2,\sqrt3)$.

**Ejercicio 13.2** ★☆☆. Resuelve $4x^2+2x-1=0$ y comprueba que su raíz positiva es $\cos72^\circ$. Concluye que el pentágono regular es construible.

**Pista.** Usa la fórmula cuadrática. El valor aproximado de $\cos72^\circ$ es $0{,}309$.

**Solución.** $x=\frac{-2\pm\sqrt{4+16}}{8}=\frac{-1\pm\sqrt5}4$. La raíz positiva es $\frac{-1+\sqrt5}{4}\approx0{,}309=\cos72^\circ$. Es un número construible por [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo) ($5$ es un primo de Fermat, $2\pi/5=72^\circ$).

**Ejercicio 13.3** ★★☆. Prueba que $\sqrt[3]3$ y $\sqrt[3]4$ no son construibles. ¿Se puede construir un cubo de volumen $3$? ¿Y uno de volumen $4$?

**Pista.** Para $\sqrt[3]3$ usa Eisenstein con $p=3$. Para $\sqrt[3]4$ nota que $\sqrt[3]4=(\sqrt[3]2)^2$ y despeja $\sqrt[3]2$.

**Solución.** $x^3-3$ es irreducible por Eisenstein con $p=3$: $\sqrt[3]3$ tiene grado $3$ y no es construible. Si $\sqrt[3]4$ lo fuera, $\sqrt[3]2=(\sqrt[3]4)^2/2$ también, contra [Teorema 13.5](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-duplicacion). Un cubo de volumen $3$ tiene arista $\sqrt[3]3$ y uno de volumen $4$ tiene arista $\sqrt[3]4$: ninguno se puede construir con regla y compás a partir de la arista $1$.

**Ejercicio 13.4** ★★☆. Usa el criterio de trisección para decidir si $120^\circ$ se puede trisecar. ¿Qué dice esto del polígono regular de $9$ lados?

**Pista.** Con $c=\cos120^\circ=-\frac12$, el cúbico es $4x^3-3x+\frac12$. Multiplica por $2$ y cambia $y=2x$.

**Solución.** Queda $y^3-3y+1=0$. Las raíces racionales posibles son $\pm1$: $1-3+1=-1$ y $-1+3+1=3$. Ninguna sirve, así que el cúbico es irreducible y $120^\circ$ no se triseca por [Proposición 13.7](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-criterio). Entonces $40^\circ$ no es construible, y como $40^\circ=360^\circ/9$, el polígono regular de $9$ lados no se puede construir (en acuerdo con [Teorema 13.9](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-poligonos): $9=3^2$ repite un primo de Fermat).

**Ejercicio 13.5** ★★☆. Calcula el grado de $\cos(2\pi/p)$ para $p=7$, $11$ y $13$, y decide cuáles de esos polígonos se construyen.

**Pista.** El grado de $\cos(2\pi/p)$ es $(p-1)/2$ ([Teorema 13.9](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-poligonos)).

**Solución.** Los grados son $3$, $5$ y $6$. Ninguno es potencia de $2$, así que ninguno de los tres polígonos se construye. Para $p=7$ se puede ver a mano: $y=2\cos(2\pi/7)$ cumple $y^3+y^2-2y-1=0$, sin raíces racionales ($\pm1$ no sirven), y por eso es irreducible.

**Ejercicio 13.6** ★★★. Prueba que si el $m$-ágono y el $n$-ágono regulares son construibles y $\gcd(m,n)=1$, también lo es el $mn$-ágono. Aplícalo al polígono de $15$ lados con ángulos de $72^\circ$ y $120^\circ$.

**Pista.** Usa Bézout: $um+vn=1$. Los ángulos construibles se pueden sumar, restar y multiplicar por enteros.

**Solución.** De $um+vn=1$ sale $\frac{2\pi}{mn}=u\cdot\frac{2\pi}n+v\cdot\frac{2\pi}m$, y las sumas de ángulos construibles son construibles. Con $m=3$ y $n=5$: $2\cdot3-1\cdot5=1$, así que $\frac{2\pi}{15}=2\cdot\frac{2\pi}5-\frac{2\pi}3$, es decir, $24^\circ=2\cdot72^\circ-120^\circ$.

**Ejercicio 13.7** ★★★. Prueba que $\sqrt{1+\sqrt2}$ tiene grado $4$ sobre $\mathbb Q$; está en una torre de dos pisos cuadráticos.

**Pista.** Si $\alpha^2=1+\sqrt2$ y $\alpha$ estuviera en $\mathbb Q(\sqrt2)$, entonces $1+\sqrt2$ sería un cuadrado $(a+b\sqrt2)^2$ con $a,b$ racionales. Compara la norma $a^2-2b^2$ de los dos lados.

**Solución.** La norma de $a+b\sqrt2$ es $a^2-2b^2$, y es multiplicativa. Si $1+\sqrt2=(a+b\sqrt2)^2$, entonces $-1=(a^2-2b^2)^2\ge0$, absurdo. Luego $\alpha\notin\mathbb Q(\sqrt2)$, $[\mathbb Q(\sqrt2)(\alpha):\mathbb Q(\sqrt2)]=2$ y por [Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre) el grado es $4$. Su minimal es $x^4-2x^2-1$. Es construible, con grado $2^2$.

**Ejercicio 13.8** ★★☆. ¿Se puede construir un ángulo de $1^\circ$? ¿Y uno de $3^\circ$?

**Pista.** Si se construye $1^\circ$, se construye $20^\circ$ sumándolo veinte veces. Para $3^\circ$, mira el polígono de $120$ lados.

**Solución.** No: si $1^\circ$ fuera construible, $20^\circ=20\cdot1^\circ$ lo sería, contra [Teorema 13.6](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-triseccion). En cambio, $3^\circ=360^\circ/120$ y $120=2^3\cdot3\cdot5$ es un producto de potencia de $2$ y primos de Fermat distintos, así que el polígono de $120$ lados, y con él un ángulo de $3^\circ$, se construye (por ejemplo, $3^\circ=18^\circ-15^\circ$).

## Con la IA

### Prompt para la IA: La torre de un número

```
Dame cinco números construidos con sumas, productos y raíces cuadradas (por ejemplo $\sqrt{3+\sqrt5}$) y pídeme que dibuje la torre de cuerpos de cada uno y calcule su grado sobre $\mathbb Q$. Corrige mis grados con la ley de la torre y dime en cuáles el grado es menor que $2^{\text{número de raíces}}$ y por qué.
```

### Prompt para la IA: Buscar el error en una «trisección»

```
Dame una construcción con regla y compás que afirme trisecar un ángulo cualquiera y que tenga un error escondido, sin decirme dónde. Pídeme que lo encuentre usando el hecho de que $\cos20^\circ$ tiene grado $3$, y luego explícame qué se le permite hacer al compás o a la regla (por ejemplo, una regla con marcas) para que esa misma construcción sí funcione.
```

## La idea clave

Con regla y compás solo se alcanzan números de grado potencia de 2; $\sqrt[3]2$ y $\cos20^\circ$ tienen grado 3.

## Pruébate

### Pruébate

- **¿Cuáles son las tres operaciones del juego?**
  Respuesta: Trazar la recta por dos puntos, la circunferencia con centro en un punto por otro, y marcar las intersecciones.
- **¿Qué tienen de especial los números construibles?**
  Respuesta: Forman un cuerpo, y es cerrado bajo raíces cuadradas de positivos.
- **¿Qué se prueba sobre el grado de un número construible?**
  Respuesta: Que $[\mathbb Q(a):\mathbb Q]$ es una potencia de $2$, porque cada paso agrega a lo más una raíz cuadrada.
- **¿Por qué no se puede duplicar el cubo?**
  Respuesta: Porque $\sqrt[3]2$ tiene polinomio minimal $x^3-2$, de grado $3$, que no es potencia de $2$.
- **¿Por qué no se puede trisecar $60^\circ$?**
  Respuesta: Porque $\cos20^\circ$ es raíz de $8x^3-6x-1$, irreducible, de grado $3$.
- **¿Por qué no se puede cuadrar el círculo?**
  Respuesta: Porque $\pi$ es trascendente (Lindemann, 1882): no es algebraico, y los construibles son algebraicos.
- **¿Qué polígonos regulares se pueden construir?**
  Respuesta: Los de $n=2^k\,p_1\cdots p_r$ lados, con $p_i$ primos de Fermat distintos ($3$, $5$, $17$, $257$, $65537$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la *neusis* y cómo Arquímedes triseca un ángulo con una regla marcada?
   Pista: busca «neusis construction angle trisection Archimedes».
2. ¿Qué polígonos regulares se pueden doblar con papel, y qué son los primos de Pierpont?
   Pista: busca «origami regular polygons Pierpont primes».
3. ¿Cómo se ve que $641$ divide a $2^{32}+1$ (con $641=5\cdot2^7+1=2^4+5^4$), y qué se sabe de los números de Fermat compuestos $F_5,F_6,\dots$?
   Pista: busca «Fermat numbers factorization 641 Euler».
4. ¿Cómo prueba Hermite que $e$ es trascendente, y qué agrega Lindemann para $\pi$?
   Pista: busca «Lindemann–Weierstrass theorem transcendence of pi».
5. ¿Qué es la cuadratriz de Hipias y cómo permite trisecar un ángulo y cuadrar el círculo con una curva que no es ni recta ni circunferencia?
   Pista: busca «quadratrix of Hippias trisection squaring».

## Para saber más

### Para saber más

- [Straightedge and compass construction](https://en.wikipedia.org/wiki/Straightedge_and_compass_construction) · las reglas, las construcciones básicas y los problemas clásicos, en inglés
- [Constructible number](https://en.wikipedia.org/wiki/Constructible_number) · los números construibles como cuerpo y la condición de grado, en inglés
- [Constructible polygon](https://en.wikipedia.org/wiki/Constructible_polygon) · el teorema de Gauss y Wantzel y la lista de polígonos, en inglés
- [Doubling the cube](https://en.wikipedia.org/wiki/Doubling_the_cube) · el problema de Delos y la prueba de imposibilidad, en inglés
- [Angle trisection](https://en.wikipedia.org/wiki/Angle_trisection) · por qué no se puede y qué sí permite trisecar, en inglés
- [Huzita–Hatori axioms](https://en.wikipedia.org/wiki/Huzita%E2%80%93Hatori_axioms) · los axiomas del doblez de papel y las cúbicas, en inglés
- [GeoGebra Geometría](https://www.geogebra.org/geometry) · la aplicación del navegador para las construcciones de la práctica
- [minimal_polynomial en SymPy](https://docs.sympy.org/latest/modules/polys/reference.html) · el polinomio minimal de un número algebraico, en inglés
