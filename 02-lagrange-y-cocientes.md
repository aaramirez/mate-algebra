---
titulo: "Clases laterales, el teorema de Lagrange y grupos cociente"
curso: "Álgebra abstracta"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Clases laterales, el teorema de Lagrange y grupos cociente

*Un reloj de doce horas se parte en tres turnos de cuatro horas, sin que ninguna hora se repita ni falte. Lo mismo hace cualquier subgrupo con el grupo que lo contiene: lo reparte en piezas iguales, y de ahí sale que el tamaño de un subgrupo divide al del grupo. Este capítulo prueba ese teorema de Lagrange, saca de él los teoremas de Fermat y de Euler sin repetir el cálculo con restos, y pregunta cuándo las piezas se pueden multiplicar entre sí: si el subgrupo es normal, forman un grupo nuevo, el cociente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Clases laterales a izquierda y a derecha

En un reloj de 12 horas, cuenta de 3 en 3 desde las 0: $0,3,6,9$. Ese es el subgrupo $H=\langle3\rangle$ de $\mathbb Z/12\mathbb Z$. Si empiezas en las 1 obtienes $1,4,7,10$, y desde las 2, $2,5,8,11$. Los tres turnos reparten las doce horas en grupos de cuatro, sin que se pisen: cada hora está en exactamente uno. Es la idea de este capítulo, y vale para cualquier subgrupo de cualquier grupo: se desplaza $H$ multiplicando por un elemento.

**Definición 2.1** (clase lateral). Sea $H\le G$ y $g\in G$. La **clase lateral a la izquierda** (*left coset*) de $g$ es $gH=\{gh:h\in H\}$, y la **clase lateral a la derecha** (*right coset*), $Hg=\{hg:h\in H\}$. En un grupo aditivo se escriben $g+H$ y $H+g$.

En $\mathbb Z/12\mathbb Z$ con $H=\{0,3,6,9\}$, las clases son $0+H$, $1+H$ y $2+H$, y $3+H=H$. En un grupo abeliano $gH=Hg$ siempre. En $D_4$ las dos clases pueden ser distintas. Con $H=\langle s\rangle=\{e,s\}$ y la regla $sr^k=r^{-k}s$:

- a la izquierda: $H=\{e,s\}$, $rH=\{r,rs\}$, $r^2H=\{r^2,r^2s\}$, $r^3H=\{r^3,r^3s\}$;
- a la derecha: $H=\{e,s\}$, $Hr=\{r,sr\}=\{r,r^3s\}$, $Hr^2=\{r^2,r^2s\}$, $Hr^3=\{r^3,sr^3\}=\{r^3,rs\}$.

Fíjate en $rH=\{r,rs\}$ y $Hr=\{r,r^3s\}$: no coinciden. Por un lado y por el otro, cada una parte $D_4$ en cuatro piezas de dos elementos, pero son piezas distintas.

*Diagrama: **Las clases de $H=\langle s\rangle$ en $D_4$.** Arriba, a la izquierda: cada clase tiene un solo color. Abajo, a la derecha: las clases $Hr$ y $Hr^3$ mezclan colores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-1))

> **Laboratorio interactivo: Clases laterales: elige un subgrupo de las simetrías del cuadrado y mira el grupo partido en bloques del mismo tamaño**
>
> Elige un subgrupo $H$ de $D_4$ (o de otro grupo) y mira sus clases a la izquierda y a la derecha como bloques de color, todos del mismo tamaño.
>
> Cada bloque es una clase lateral. El color de un elemento es el de su clase a la izquierda gH; si en la fila de las clases a la derecha un bloque mezcla colores, esas dos particiones son distintas. Todos los bloques tienen tantos elementos como H.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-lab-1

Lo que se ve en el laboratorio es verdad siempre.

**Proposición 2.2** (las clases parten el grupo). Sea $H\le G$ y $a,b\in G$.

1. $aH=bH$ si y solo si $a^{-1}b\in H$, y esto equivale a $b\in aH$.
2. Dos clases a la izquierda son iguales o no tienen elementos en común, y cada $g$ está en la clase $gH$. Así, las clases a la izquierda **parten** (*partition*) a $G$.
3. Cada clase tiene tantos elementos como $H$: $|gH|=|H|$.

Lo mismo vale para las clases a la derecha, con $ab^{-1}\in H$ en lugar de $a^{-1}b\in H$.

La idea: $b\in aH$ quiere decir que $b$ es «$a$ más un elemento de $H$», y esa relación es simétrica y transitiva porque $H$ es un subgrupo.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-particion).** (1) Si $aH=bH$, entonces $b=be\in bH=aH$, así que $b=ah$ y $a^{-1}b=h\in H$. Recíprocamente, si $a^{-1}b=h\in H$ entonces $b=ah$; para $x\in H$, $bx=a(hx)\in aH$, así que $bH\subseteq aH$, y como $a=bh^{-1}$, también $aH\subseteq bH$. Las tres afirmaciones $aH=bH$, $a^{-1}b\in H$ y $b\in aH$ son equivalentes porque $b\in aH$ significa $b=ah$ con $h\in H$. (2) Cada $g=ge\in gH$. Si $x\in aH\cap bH$, por (1) $aH=xH=bH$. (3) La función $H\to gH$, $h\mapsto gh$ es sobreyectiva por la definición de $gH$ e inyectiva por cancelación ([Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias)). Para las clases a la derecha se razona igual por el otro lado. $\blacksquare$

∎

Nótese que (1) es justo la condición que se usa para decidir cuándo dos números tienen el mismo resto: $a+H=b+H$ si y solo si $b-a\in H$. Los números que difieren en un múltiplo de $n$ están en la misma clase de $n\mathbb Z$.

**Definición 2.3** (índice). El **índice** (*index*) de $H$ en $G$, $[G:H]$, es el número de clases a la izquierda de $H$ en $G$.

El número de clases a la derecha es el mismo, aunque las clases sean otras: $aH\mapsto Ha^{-1}$ es una biyección entre unas y otras, bien definida e inyectiva porque $aH=bH\iff a^{-1}b\in H\iff Ha^{-1}=Hb^{-1}$. El índice puede ser finito ($[\mathbb Z:n\mathbb Z]=n$) o infinito ($[\mathbb Z:\{0\}]$, $[\mathbb R:\mathbb Z]$).

## El teorema de Lagrange, con demostración

Si $G$ es finito, las clases de $H$ son $[G:H]$ piezas disjuntas del mismo tamaño $|H|$ que cubren a $G$. Contar da el teorema.

**Teorema 2.4** (Lagrange). Sea $G$ un grupo finito y $H\le G$. Entonces

$$
|G|=[G:H]\cdot|H|,\tag{2.1}
$$

y en particular $|H|$ divide a $|G|$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-lagrange).** Por [Proposición 2.2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-particion), $G$ es la unión disjunta de sus $[G:H]$ clases a la izquierda, y cada una tiene exactamente $|H|$ elementos. Al contar los elementos de $G$ pieza por pieza se obtiene $|G|=[G:H]\,|H|$. $\blacksquare$

∎

*Diagrama: **Por qué funciona.** Con $H=\langle r\rangle$ en $D_4$, multiplicar por $s$ lleva cada elemento de $H$ a uno distinto de $sH$: las dos clases tienen cuatro elementos y $8=2\times4$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-2))

Joseph-Louis Lagrange no probó esto en la forma de hoy. En 1771 observó que, al permutar de todas las maneras posibles las $n$ variables de una expresión, el número de valores distintos que se obtienen divide a $n!$, y eso es este teorema para el grupo $S_n$ (el [capítulo 4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html) estudia ese grupo). El enunciado para grupos abstractos llegó después.

En $D_4$, de orden 8, los subgrupos solo pueden tener orden 1, 2, 4 u 8: nunca 3, 5, 6 o 7. Y en efecto, los diez subgrupos del [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) tienen esos tamaños. Dos consecuencias inmediatas:

**Corolario 2.5** (el orden de un elemento divide al del grupo). Si $G$ es finito y $g\in G$, entonces $\operatorname{ord}(g)$ divide a $|G|$, y $g^{|G|}=e$.

**Demostración · [Corolario 2.5](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-divide).** Por [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop), $\langle g\rangle$ tiene exactamente $\operatorname{ord}(g)$ elementos y es un subgrupo de $G$, así que Lagrange da $\operatorname{ord}(g)\mid|G|$. Si $|G|=k\operatorname{ord}(g)$, entonces $g^{|G|}=(g^{\operatorname{ord}(g)})^k=e$. $\blacksquare$

∎

**Corolario 2.6** (orden primo implica cíclico). Si $|G|=p$ es primo, $G$ es cíclico y todo elemento $g\ne e$ es un generador. En particular, los grupos de orden primo son, en esencia, $\mathbb Z/p\mathbb Z$.

**Demostración · [Corolario 2.6](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-primo).** Sea $g\ne e$. Su orden divide a $p$ y es mayor que 1, así que vale $p$. Entonces $\langle g\rangle$ tiene $p$ elementos: es todo $G$. $\blacksquare$

∎

Con eso se agota lo que Lagrange dice: *el orden de un subgrupo divide al del grupo*. No dice lo recíproco. El grupo $A_4$, de orden 12, no tiene ningún subgrupo de orden 6, aunque 6 divide a 12. Por ahora basta saber que $A_4$ es el grupo de las 12 permutaciones pares de cuatro símbolos: la identidad, tres de la forma $(a\ b)(c\ d)$ y ocho 3-ciclos $(a\ b\ c)$ ([capítulo 4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html)).

**Proposición 2.7** (A₄ no tiene subgrupo de orden 6). El grupo $A_4$ no tiene ningún subgrupo de orden 6.

**Demostración · [Proposición 2.7](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-a4).** Supón que $H\le A_4$ tiene orden 6, de modo que $[A_4:H]=2$ y las clases a la izquierda son $H$ y $A_4\setminus H$. Se afirma que $g^2\in H$ para todo $g$. Si $g\in H$ es claro. Si $g\notin H$, entonces $gH=A_4\setminus H$; y $g^2=g\cdot g\in gH$ solo si $g\in H$, que no es el caso, así que $g^2\notin gH$ y por tanto $g^2\in H$. Ahora, cada 3-ciclo $c$ cumple $c^3=e$, de donde $c=c^4=(c^2)^2\in H$. Pero hay ocho 3-ciclos y $H$ solo tiene seis elementos: contradicción. $\blacksquare$

∎

> **Laboratorio interactivo: Lagrange no se invierte: en A₄, de orden 12, busca un subgrupo de orden 6 y mira por qué ninguna elección funciona**
>
> Arma conjuntos de elementos de $A_4$ y mira si son subgrupos, cuántos elementos tiene el subgrupo que generan y cuántos subgrupos hay de cada orden.
>
> Prueba a armar un conjunto de seis elementos que sea cerrado. El laboratorio señala el producto que se sale y dice cuántos elementos tendría el subgrupo generado. Abajo está el recuento completo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-lab-3

## Corolarios: el pequeño teorema de Fermat y el teorema de Euler

*Diagrama: **Qué implica qué.** De Lagrange salen tres cosas: el orden de un elemento divide al del grupo, los grupos de orden primo son cíclicos, y los teoremas de Fermat y de Euler. El recíproco de Lagrange, en cambio, es falso.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-3))

El grupo de las unidades $(\mathbb Z/n\mathbb Z)^\times$ del [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) tiene $\varphi(n)$ elementos, con $\varphi$ la función de Euler (*Euler's totient function*: los enteros entre 1 y $n$ primos con $n$). Aplicando el corolario anterior a ese grupo, sin hacer ninguna cuenta, salen dos teoremas clásicos de teoría de números.

**Teorema 2.8** (Fermat y Euler). 1. **Euler:** si $n\ge2$ y $\operatorname{mcd}(a,n)=1$, entonces $a^{\varphi(n)}\equiv1\pmod n$.
2. **Pequeño teorema de Fermat:** si $p$ es primo y $p\nmid a$, entonces $a^{p-1}\equiv1\pmod p$. En consecuencia, $a^p\equiv a\pmod p$ para todo entero $a$.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-fermat-euler).** (1) La clase de $a$ es un elemento del grupo $G=(\mathbb Z/n\mathbb Z)^\times$, de orden $\varphi(n)$. Por [Corolario 2.5](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-divide), $a^{\varphi(n)}=e=1$ en $G$, que es $a^{\varphi(n)}\equiv1\pmod n$. (2) Si $p$ es primo, $\varphi(p)=p-1$ y se aplica (1). Si $p\mid a$, ambos lados de $a^p\equiv a$ son $0$ módulo $p$; si no, se multiplica $a^{p-1}\equiv1$ por $a$. $\blacksquare$

∎

Por ejemplo, $3^{100}\bmod7$: como $3^6\equiv1$ y $100=6\cdot16+4$, queda $3^4=81\equiv4$. O $7^{222}\bmod10$: $\varphi(10)=4$ y $222=4\cdot55+2$, así que $7^2=49\equiv9$.

Con $p=7$ se ve más de lo que dice el teorema. Las potencias de 3 son $3,2,6,4,5,1$: el orden de 3 es 6 y recorre todas las unidades. Las de 2 son $2,4,1$: el orden de 2 es 3, que divide a 6, y las otras tres unidades, $3,6,5$, forman la clase $3\langle2\rangle$. Tres más tres: $6=3\times2$.

*Diagrama: **Fermat con $p=7$.** A la izquierda, $a=3$ da un solo ciclo de 6; a la derecha, $a=2$ da un ciclo de 3 y una clase lateral de 3.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-4))

> **Laboratorio interactivo: Fermat con potencias: elige un primo p y un a, y mira a, a², a³… módulo p volver a 1 en un divisor de p − 1**
>
> Elige un módulo y un $a$ y mira sus potencias volver a 1, las clases laterales del subgrupo que generan y que su orden divide al número de unidades.
>
> Elige un módulo n y un a. Las unidades de ℤ/nℤ se agrupan en clases laterales del subgrupo generado por a: todas del mismo tamaño, así que ese tamaño (el orden de a) divide al número de unidades. Con n primo, ese número es n − 1; con n compuesto, φ(n).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-lab-4

La demostración de Fermat y Euler por permutación de restos, que multiplica todos los restos y cancela, está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html). La de aquí no multiplica nada: el hecho de fondo es que $\langle a\rangle$ es un subgrupo y los subgrupos dividen el orden. Los exponentes se reducen igual: $a^k$ solo depende de $k$ módulo $\operatorname{ord}(a)$, que es un divisor de $\varphi(n)$.

*Diagrama: **Seis fechas.** De la carta de Fermat al grupo cociente.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-5))

> **En la práctica.** **Lagrange en Diffie-Hellman.** En el intercambio de claves de Diffie-Hellman con módulo primo $p$ se trabaja con un $g$ cuyo orden divide a $p-1$ (Lagrange); un atacante que consiga que alguien use un elemento de orden pequeño reduce el secreto a pocas posibilidades, el *ataque de subgrupo pequeño* (*small subgroup confinement attack*). Por eso se eligen $p=2q+1$ con $q$ primo (**primos seguros**, *safe primes*) y un subgrupo de orden $q$ o $2q$: los únicos órdenes posibles de un elemento son $1$, $2$, $q$ y $2q$. Los grupos MODP (*modular exponential*, exponenciación modular) de la [RFC 3526](https://www.rfc-editor.org/rfc/rfc3526) y los grupos FFDHE (*finite field Diffie-Hellman ephemeral*) de la [RFC 7919](https://www.rfc-editor.org/rfc/rfc7919) se construyen así (una RFC, *Request for Comments*, es un documento de norma de internet), y la segunda dice expresamente que son primos seguros y cómo evitar el ataque. El protocolo está en [Criptografía](https://aaramirez.github.io/criptografia/06-diffie-hellman.html).

## Subgrupos normales

En $D_4$ las clases de $\langle r^2\rangle=\{e,r^2\}$ son $\{e,r^2\}$, $\{r,r^3\}$, $\{s,r^2s\}$ y $\{rs,r^3s\}$, y a la derecha son las mismas. Con $\langle s\rangle$ no. Cuando coinciden, algo bueno pasa (la próxima sección). Se le da nombre:

**Definición 2.9** (subgrupo normal). Un subgrupo $N$ de $G$ es **normal** (*normal subgroup*), y se escribe $N\trianglelefteq G$, si $gN=Ng$ para todo $g\in G$.

**Proposición 2.10** (formas equivalentes). Para $N\le G$ son equivalentes:

1. $N\trianglelefteq G$, es decir, $gN=Ng$ para todo $g\in G$.
2. $gNg^{-1}=N$ para todo $g\in G$.
3. $gng^{-1}\in N$ para todo $g\in G$ y todo $n\in N$.

**Demostración · [Proposición 2.10](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-normal-equiv).** (1)$\Rightarrow$(2): $gNg^{-1}=(gN)g^{-1}=(Ng)g^{-1}=N$. (2)$\Rightarrow$(3) es inmediato. (3)$\Rightarrow$(1): si $gn\in gN$, entonces $gn=(gng^{-1})g\in Ng$, así que $gN\subseteq Ng$. Aplicando (3) a $g^{-1}$, $g^{-1}ng\in N$ y $ng=g(g^{-1}ng)\in gN$, así que $Ng\subseteq gN$. $\blacksquare$

∎

La condición (3) es la más útil para comprobar: **conjugar** (*to conjugate*: reemplazar $n$ por $gng^{-1}$) un elemento de $N$ nunca lo saca de $N$. No dice que $gng^{-1}=n$ (eso sería que $g$ y $n$ conmutan): solo que el resultado sigue en $N$.

Casos que siempre son normales:

- **Todo subgrupo de un grupo abeliano**, porque $gN=Ng$ trivialmente.
- **El centro** $Z(G)$ del [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html): sus elementos conmutan con todos.
- **Los de índice 2.** Si $[G:H]=2$, las clases a la izquierda son $H$ y $G\setminus H$, y las de la derecha también ($H$ y su complemento). Por tanto $gH=Hg$: para $g\in H$ ambas son $H$, y para $g\notin H$ ambas son el complemento. Así, $\langle r\rangle$ y los otros dos subgrupos de orden 4 de $D_4$ son normales.
- **$SL_n(\mathbb R)$ en $GL_n(\mathbb R)$:** $\det(BAB^{-1})=\det A=1$ si $A\in SL_n$, para cualquier $B$ invertible.

En cambio $\langle s\rangle$ no es normal en $D_4$: $rsr^{-1}=r^2s\notin\langle s\rangle$. Como la normalidad no pasa de un escalón al siguiente, $\{e,s\}\trianglelefteq\{e,r^2,s,r^2s\}\trianglelefteq D_4$ (ambos de índice 2, el primero dentro de un grupo abeliano), pero $\{e,s\}$ no es normal en $D_4$.

*Diagrama: **Los diez subgrupos de $D_4$**, separados en normales (seis) y no normales (cuatro, los de un solo reflejo).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-6))

*Diagrama: **Normal, de cinco maneras.** Cuatro condiciones equivalentes y la quinta, que se verá en el capítulo 3.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-7))

> **Laboratorio interactivo: ¿Normal o no? Prueba con distintos subgrupos y mira cuándo las clases a izquierda y a derecha coinciden**
>
> Elige un grupo y un subgrupo y mira, para cada $g$, si $gH$ y $Hg$ coinciden; si no, el laboratorio muestra el conjugado que se sale de $H$.
>
> Cada fila compara las dos clases de un elemento g. H es normal exactamente cuando todas las filas son verdes. En la lista de subgrupos, el rótulo «no normal» marca los que fallan.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-lab-2

### Práctica (en la terminal): Clases laterales en S₄ con SymPy: índice, Lagrange y normalidad

Vas a calcular las clases a la izquierda y a la derecha de tres subgrupos de $S_4$ (de órdenes 6, 4 y 12), a verificar que orden por índice da 24 y a comparar con `is_normal`. Necesitas Python 3.10 o más reciente. Si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `clases.py` dentro de `algebra-abstracta`.

```
"""Clases laterales de subgrupos de S4 con SymPy: índice, Lagrange y normalidad.

Uso: python clases.py
"""
from sympy.combinatorics import Permutation, PermutationGroup
from sympy.combinatorics.named_groups import AlternatingGroup, SymmetricGroup

G = SymmetricGroup(4)

def ciclos(p):
    return "".join("(" + " ".join(map(str, c)) + ")" for c in p.cyclic_form) or "id"

# Con la composición de derecha a izquierda del texto, g h es «primero h, después g».
# SymPy aplica primero el factor de la izquierda, así que g h del texto se escribe h*g.
def izquierda(g, H):
    """La clase lateral g H = {g h : h en H}."""
    return frozenset(h * g for h in H.elements)

def derecha(g, H):
    """La clase lateral H g = {h g : h en H}."""
    return frozenset(g * h for h in H.elements)

subgrupos = {
    "S3 (fija el último punto)": PermutationGroup([Permutation([1, 0, 2, 3]), Permutation([1, 2, 0, 3])]),
    "V4 (los (a b)(c d))": PermutationGroup([Permutation(0, 1)(2, 3), Permutation(0, 2)(1, 3)]),
    "A4 (permutaciones pares)": AlternatingGroup(4),
}
for nombre, H in subgrupos.items():
    izq = {izquierda(g, H) for g in G.elements}
    der = {derecha(g, H) for g in G.elements}
    print(nombre)
    print("  orden", H.order(), " clases a la izquierda:", len(izq), " a la derecha:", len(der),
          " orden x índice =", H.order() * len(izq))
    print("  ¿las clases a izquierda y a derecha coinciden?", izq == der, "  H.is_normal(G):", H.is_normal(G))
    if izq != der:
        g = next(g for g in G.elements if izquierda(g, H) != derecha(g, H))
        print("  ejemplo: g =", ciclos(g), "  gH tiene", sorted(ciclos(x) for x in izquierda(g, H)))
        print("                         Hg tiene", sorted(ciclos(x) for x in derecha(g, H)))
```

2. Córrelo:

```
# Windows
python clases.py

# macOS y Linux
python3 clases.py
```

En esta máquina, la salida fue:

```
S3 (fija el último punto)
  orden 6  clases a la izquierda: 4  a la derecha: 4  orden x índice = 24
  ¿las clases a izquierda y a derecha coinciden? False  H.is_normal(G): False
  ejemplo: g = (0 1 2 3)   gH tiene ['(0 1 2 3)', '(0 1 3)', '(0 2 1 3)', '(0 2 3)', '(0 3)', '(0 3)(1 2)']
                         Hg tiene ['(0 1 2 3)', '(0 1)(2 3)', '(0 2 3 1)', '(0 2 3)', '(1 2 3)', '(2 3)']
V4 (los (a b)(c d))
  orden 4  clases a la izquierda: 6  a la derecha: 6  orden x índice = 24
  ¿las clases a izquierda y a derecha coinciden? True  H.is_normal(G): True
A4 (permutaciones pares)
  orden 12  clases a la izquierda: 2  a la derecha: 2  orden x índice = 24
  ¿las clases a izquierda y a derecha coinciden? True  H.is_normal(G): True
```

**Qué observar:** en los tres casos orden por índice da 24, como pide Lagrange. Con $S_3$ (el subgrupo que fija el último punto: el 3 de SymPy, el 4 del texto) hay cuatro clases por cada lado, pero no son las mismas: $gH$ y $Hg$ difieren y `is_normal` dice `False`. Con $V_4$ y con $A_4$ las clases coinciden y el subgrupo es normal. SymPy numera desde 0 y `p*q` aplica primero `p`, así que la $gh$ del texto se escribe `h*g` en el código.

## El grupo cociente

Si las clases de $N$ se pueden multiplicar entre sí, se puede hacer aritmética con las piezas. Eso es lo que hace el reloj: las horas $0,\dots,11$ son las clases de $12\mathbb Z$ en $\mathbb Z$, y se suman clases, no números. La regla natural es $(aN)(bN)=(ab)N$. Pero, ¿no depende de los representantes elegidos? Depende, salvo que $N$ sea normal.

**Teorema 2.11** (grupo cociente). Sea $N\trianglelefteq G$. En el conjunto $G/N$ de las clases, el producto $(aN)(bN)=(ab)N$ está bien definido y hace de $G/N$ un grupo, de orden $[G:N]$: el **grupo cociente** (*quotient group*), cuyo neutro es $N$ y donde $(aN)^{-1}=a^{-1}N$. Recíprocamente, si ese producto está bien definido, $N$ es normal.

La idea: si se cambia $a$ por $a'=an_1$ y $b$ por $b'=bn_2$, el producto cambia a $a'b'=a\,n_1b\,n_2$, y la normalidad deja pasar $n_1$ al otro lado de $b$.

**Demostración · [Teorema 2.11](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-cociente).** **Bien definido.** Sean $aN=a'N$ y $bN=b'N$, de modo que $a'=an_1$ y $b'=bn_2$ con $n_1,n_2\in N$. Entonces $a'b'=an_1bn_2=ab\,(b^{-1}n_1b)\,n_2$. Como $N$ es normal, $b^{-1}n_1b\in N$, y así $a'b'\in abN$: la clase $(ab)N$ no cambia. **Grupo.** La asociatividad viene de la de $G$: $((aN)(bN))(cN)=(abc)N=(aN)((bN)(cN))$. El neutro es $N=eN$ porque $(eN)(aN)=aN=(aN)(eN)$, y el inverso de $aN$ es $a^{-1}N$ porque $(aN)(a^{-1}N)=eN$. Los elementos de $G/N$ son las clases, y hay $[G:N]$. **Recíproco.** Si el producto está bien definido, sean $g\in G$ y $n\in N$. Como $nN=eN$, el producto de clases $(gN)(nN)(g^{-1}N)$ se puede calcular con el representante $n$ o con el representante $e$: con $n$ da $(gng^{-1})N$ y con $e$ da $(gg^{-1})N=N$. Entonces $(gng^{-1})N=N$, es decir, $gng^{-1}\in N$. Por [Proposición 2.10](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-normal-equiv), $N$ es normal. $\blacksquare$

∎

El ejemplo más viejo es el reloj: $\mathbb Z/n\mathbb Z$ **es** el grupo cociente de $\mathbb Z$ por $n\mathbb Z$, y por eso lleva ese nombre (el subgrupo $n\mathbb Z$ es normal porque $\mathbb Z$ es abeliano). Sumar horas es sumar clases: $8+7=15=3$ sin importar con qué representante de cada clase se calcule.

**Ejemplo 2.12** (D₄/⟨r²⟩ es el grupo de Klein). El subgrupo $N=\langle r^2\rangle=\{e,r^2\}$ es normal en $D_4$ (es el centro). Las cuatro clases son $N$, $rN=\{r,r^3\}$, $sN=\{s,r^2s\}$ y $rsN=\{rs,r^3s\}$. Se multiplican por representantes: $(rN)(rN)=r^2N=N$, $(sN)(sN)=s^2N=N$ y $(rsN)(rsN)=(rs)^2N=N$, así que todo elemento distinto del neutro tiene orden 2; y $(rN)(sN)=rsN$. El grupo cociente de orden 4 es $V_4$ (el de Klein), no $\mathbb Z/4\mathbb Z$: $D_4/\langle r^2\rangle\cong V_4$. Con $N=\langle r\rangle$ (índice 2) el cociente tiene dos elementos, es $\mathbb Z/2\mathbb Z$.

*Diagrama: **De $D_4$ a $V_4$.** Los ocho elementos se agrupan en cuatro clases, y las clases se multiplican como un grupo de Klein.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-8))

> **Laboratorio interactivo: La tabla del cociente: agrupa filas y columnas de la tabla de Cayley por clases y mira que, si el subgrupo es normal, los bloques forman una tabla más chica**
>
> Elige un grupo y un subgrupo, agrupa las filas y las columnas por clases y mira si cada bloque de la tabla tiene un solo color; de ser así, aparece la tabla del cociente.
>
> Cuando el subgrupo es normal, cada bloque de la tabla grande tiene un solo color, y entonces se puede «achicar» la tabla: una fila y una columna por clase. Con un subgrupo no normal, algún bloque mezcla colores (borde rojo) y la tabla pequeña no existe. Hay hasta 8 colores: si el subgrupo tiene más de 8 clases (A₄ con H = {e}), se repiten, y el nombre de cada celda desambigua.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-lab-5

Dos advertencias. El cociente $G/N$ no es un subgrupo de $G$: sus elementos son piezas de $G$, no elementos. Y es un grupo *más sencillo*, porque «olvida» lo que ocurre dentro de $N$: $D_4/\langle r^2\rangle$ tiene cuatro elementos, todos de orden 2, aunque $D_4$ tiene dos de orden 4. En el [capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) se verá que la función $g\mapsto gN$ respeta el producto y que $N$ es su núcleo: todo subgrupo normal es el núcleo de un homomorfismo, y todo núcleo es normal.

## Congruencia módulo un subgrupo (las congruencias de enteros están en Matemáticas discretas)

La condición $a^{-1}b\in H$ de [Proposición 2.2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-particion) es una versión de la relación «$a$ y $b$ tienen el mismo resto». Se le da nombre:

**Definición 2.13** (congruencia módulo un subgrupo). Sea $H\le G$. Se dice que $a$ es **congruente** (*congruent*) a $b$ módulo $H$, y se escribe $a\equiv b\pmod H$, si $a^{-1}b\in H$. En $(\mathbb Z,+)$ con $H=n\mathbb Z$ la condición es $b-a\in n\mathbb Z$: la congruencia de enteros de siempre ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)).

**Proposición 2.14** (clases y compatibilidad). 1. La congruencia módulo $H$ es una relación de equivalencia ([relaciones de equivalencia](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)) y sus clases de equivalencia son las clases laterales $aH$.
2. Multiplicar por la izquierda la respeta: si $a\equiv b$ entonces $ca\equiv cb$.
3. Es **compatible con el producto**, es decir, $a\equiv a'$ y $b\equiv b'$ implican $ab\equiv a'b'$, si y solo si $H$ es normal.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-congruencia-prop).** (1) Por [Proposición 2.2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-particion), $a\equiv b$ significa $aH=bH$, y la igualdad de clases es reflexiva, simétrica y transitiva; la clase de $a$ es $aH$. (2) $(ca)^{-1}(cb)=a^{-1}c^{-1}cb=a^{-1}b$. (3) Si $H$ es normal y $a'=ah_1$, $b'=bh_2$, entonces $a'b'=ab(b^{-1}h_1b)h_2\in abH$, como en [Teorema 2.11](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-cociente). Recíprocamente, si es compatible, para $g\in G$ y $h\in H$ se tiene $h\equiv e$; multiplicando por $g$ a la izquierda y por $g^{-1}$ a la derecha se llega a $ghg^{-1}\equiv gg^{-1}=e$, es decir, $ghg^{-1}\in H$. $\blacksquare$

∎

Así, el producto de clases de la sección anterior no es otra cosa que la compatibilidad de esta congruencia. Con $H=\langle s\rangle$ en $D_4$ falla: $r\equiv rs\pmod H$ porque $r^{-1}(rs)=s\in H$, pero al multiplicar por $r$ a la derecha, $r\cdot r=r^2$ y $(rs)\cdot r=s$ no son congruentes, porque $(r^2)^{-1}s=r^2s\notin H$.

*Diagrama: **Congruencia módulo $H$.** Arriba, en $\mathbb Z$ con $H=3\mathbb Z$: tres clases, las del reloj de 3 horas. Abajo, en $D_4$ con $H=\langle s\rangle$: la relación existe, pero multiplicar por la derecha la rompe.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#02-diagrama-9))

Las clases a la izquierda $aH$ son las órbitas del producto por la derecha de $H$ sobre $G$; el [capítulo 5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html) retoma esta idea con las acciones de grupos.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Escribe las clases laterales de $H=\{0,4,8\}$ en $\mathbb Z/12\mathbb Z$ y su índice.

**Pista.** Suma $0,1,2,3,\dots$ a $H$ hasta que las clases se repitan.

**Solución.** $0+H=\{0,4,8\}$, $1+H=\{1,5,9\}$, $2+H=\{2,6,10\}$, $3+H=\{3,7,11\}$ y $4+H=H$. El índice es $4$ y $12=4\times3$.

**Ejercicio 2.2** ★☆☆. ¿Puede un grupo de orden 15 tener un subgrupo de orden 6? ¿Y uno de orden 5?

**Pista.** Aplica Lagrange, y recuerda que no se invierte.

**Solución.** De orden 6, no: $6\nmid15$. De orden 5 Lagrange lo permite ($5\mid15$), pero no lo garantiza (el recíproco de Lagrange es falso en general).

**Ejercicio 2.3** ★★☆. Calcula $3^{100}\bmod7$ y $7^{222}\bmod10$ con el teorema de Euler.

**Pista.** Reduce el exponente módulo $\varphi(n)$: $\varphi(7)=6$ y $\varphi(10)=4$.

**Solución.** $100\equiv4\pmod6$, así que $3^{100}\equiv3^4=81\equiv4\pmod7$. $222\equiv2\pmod4$, así que $7^{222}\equiv7^2=49\equiv9\pmod{10}$.

**Ejercicio 2.4** ★★☆. ¿Qué órdenes puede tener un elemento de un grupo de orden 6? ¿Y de uno de orden 9? Demuestra que si el grupo de orden 6 es no abeliano, ningún elemento tiene orden 6, y da un grupo concreto de orden 6 donde aparezcan los órdenes 1, 2 y 3.

**Pista.** Los órdenes posibles dividen al del grupo. Un elemento de orden igual al del grupo lo genera: ¿qué tipo de grupo es entonces?

**Solución.** Por [Corolario 2.5](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-divide), el orden de un elemento divide al del grupo: en orden 6 son $1,2,3,6$ y en orden 9 son $1,3,9$. Un elemento de orden 6 en un grupo de orden 6 genera todo el grupo, que entonces es cíclico y por tanto abeliano; así, un grupo no abeliano de orden 6 solo tiene elementos de orden $1,2,3$. $S_3$ lo muestra: tiene un elemento de orden 1, tres de orden 2 (las transposiciones) y dos de orden 3 (los 3-ciclos).

**Ejercicio 2.5** ★★☆. Demuestra que un subgrupo $H$ de índice 2 de un grupo $G$ es normal.

**Pista.** Cuenta las clases a la izquierda y a la derecha: hay dos de cada tipo, y una de ellas es $H$.

**Solución.** Si $g\in H$, $gH=H=Hg$. Si $g\notin H$, la clase $gH$ no es $H$ y como solo hay dos, $gH=G\setminus H$; igual, $Hg=G\setminus H$. En los dos casos $gH=Hg$.

**Ejercicio 2.6** ★★☆. Si $M$ y $N$ son subgrupos normales de $G$, demuestra que $M\cap N$ es normal.

**Pista.** Usa la condición $gxg^{-1}\in N$ para $x$ en el subgrupo.

**Solución.** $M\cap N$ es subgrupo (si $a,b$ están en los dos, $ab^{-1}$ también). Si $x\in M\cap N$ y $g\in G$, entonces $gxg^{-1}\in M$ porque $M$ es normal, y $gxg^{-1}\in N$ porque $N$ lo es: $gxg^{-1}\in M\cap N$.

**Ejercicio 2.7** ★★★. Demuestra que si $G/Z(G)$ es cíclico, $G$ es abeliano.

**Pista.** Si $gZ$ genera $G/Z$, todo elemento de $G$ es $g^iz$ con $z\in Z=Z(G)$.

**Solución.** Sea $G/Z=\langle gZ\rangle$. Todo $x\in G$ está en alguna clase $g^iZ$, es decir, $x=g^iz$ con $z\in Z$. Para $x=g^iz$ e $y=g^jz'$: $xy=g^izg^jz'=g^{i+j}zz'$ y $yx=g^jz'g^iz=g^{i+j}z'z$, porque $z,z'$ conmutan con todo. Como $zz'=z'z$ (están en $Z$), $xy=yx$.

**Ejercicio 2.8** ★★★. Sea $N\trianglelefteq G$ y $a\in G$. Demuestra que el orden de $aN$ en $G/N$ es el menor $k\ge1$ con $a^k\in N$ y que divide a $\operatorname{ord}(a)$. Calcula el de $rN$ en $D_4/\langle r^2\rangle$.

**Pista.** Usa $(aN)^k=a^kN$ y que $a^kN=N$ si y solo si $a^k\in N$.

**Solución.** Por el producto de clases, $(aN)^k=a^kN$, que es el neutro $N$ si y solo si $a^k\in N$: ese menor $k$ es el orden de $aN$. Si $\operatorname{ord}(a)=m$, $a^m=e\in N$, y por [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop) el orden de $aN$ divide a $m$. Para $rN$ en $D_4/\langle r^2\rangle$: $r\notin N$ pero $r^2\in N$, así que el orden es $2$ (aunque $\operatorname{ord}(r)=4$).

## Con la IA

### Prompt para la IA: Clases laterales con mi propio ejemplo

```
Elige un grupo pequeño y un subgrupo (sin decírmelos) y pídeme que anticipe, antes de calcular, cuántas clases a la izquierda tiene y de qué tamaño. Luego pídeme que escriba esas clases y las de la derecha, y que diga si el subgrupo es normal. Corrige mi trabajo y dime qué teorema usé o qué error cometí.
```

### Prompt para la IA: Normal o no normal

```
Dame cinco subgrupos de $S_3$ y de $D_4$ y pídeme que decida si cada uno es normal. Quiero que justifique cada respuesta con un elemento $g$ y un $h$ concretos, no con una frase general; si me equivoco, no me des la respuesta: dame una pista con el cálculo de $ghg^{-1}$.
```

## La idea clave

El orden de un subgrupo divide al orden del grupo.

## Pruébate

### Pruébate

- **¿Qué es la clase lateral $gH$?**
  Respuesta: El conjunto $\{gh:h\in H\}$: el subgrupo $H$ trasladado por $g$.
- **¿Cuándo $aH=bH$?**
  Respuesta: Cuando $a^{-1}b\in H$.
- **¿Qué dice el teorema de Lagrange?**
  Respuesta: Si $G$ es finito y $H\le G$, entonces $|G|=[G:H]\,|H|$, así que $|H|$ divide a $|G|$.
- **¿Por qué $\operatorname{ord}(g)$ divide a $|G|$?**
  Respuesta: Porque $\operatorname{ord}(g)=|\langle g\rangle|$ y $\langle g\rangle$ es un subgrupo.
- **¿Cómo salen Fermat y Euler de Lagrange?**
  Respuesta: En el grupo de unidades, de orden $\varphi(n)$, $a^{\varphi(n)}=1$ porque el orden de $a$ divide a $\varphi(n)$.
- **¿Cuándo es normal un subgrupo?**
  Respuesta: Cuando $gN=Ng$ para todo $g$, o $gng^{-1}\in N$ para todo $g$ y $n\in N$.
- **¿Para qué sirve que $N$ sea normal?**
  Respuesta: Para que el producto de clases $(aN)(bN)=(ab)N$ esté bien definido y $G/N$ sea un grupo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Cauchy (si un primo $p$ divide a $|G|$, hay un elemento de orden $p$) y por qué es una inversa parcial de Lagrange?
   Pista: busca «Cauchy's theorem group theory».
2. ¿Qué es un grupo simple y por qué $A_5$ no tiene subgrupos normales distintos de los triviales?
   Pista: busca «simple group A5 normal subgroups».
3. ¿Cómo se valida la clave pública del otro extremo en Diffie-Hellman para descartar elementos de orden pequeño?
   Pista: busca «Diffie-Hellman public key validation subgroup check».
4. ¿Qué son los números de Carmichael y por qué engañan a la prueba de primalidad de Fermat?
   Pista: busca «Carmichael numbers Fermat primality test».
5. ¿Qué es una serie de composición y qué dice el teorema de Jordan-Hölder sobre los cocientes sucesivos?
   Pista: busca «composition series Jordan-Hölder theorem».

## Para saber más

### Para saber más

- [Lagrange's theorem (group theory)](https://en.wikipedia.org/wiki/Lagrange%27s_theorem_(group_theory)) · enunciado, demostración e historia, en inglés
- [Normal subgroup](https://en.wikipedia.org/wiki/Normal_subgroup) · definiciones equivalentes y ejemplos, en inglés
- [Quotient group](https://en.wikipedia.org/wiki/Quotient_group) · el cociente y sus propiedades, en inglés
- [RFC 7919](https://www.rfc-editor.org/rfc/rfc7919) · grupos de Diffie-Hellman de campo finito para TLS (Transport Layer Security, el cifrado de la web), con primos seguros, en inglés
- [Grupos de permutaciones en SymPy](https://docs.sympy.org/latest/modules/combinatorics/perm_groups.html) · coset_table, is_normal y los demás, en inglés
- [Coset](https://en.wikipedia.org/wiki/Coset) · clases laterales a izquierda y a derecha, con ejemplos, en inglés
