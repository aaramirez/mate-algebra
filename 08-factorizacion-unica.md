---
titulo: "Dominios euclídeos, de ideales principales y de factorización única"
curso: "Álgebra abstracta"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Dominios euclídeos, de ideales principales y de factorización única

*En los enteros, todo número se rompe en primos de una sola manera: 12 es 2·2·3 y nada más. Parece una ley de la naturaleza, y no lo es. Basta cambiar los números por a + b√−5 para que 6 se rompa de dos maneras distintas, sin que ninguna sea un error. Este capítulo busca qué tiene Z que lo protege: la división con resto, que da ideales con un solo generador, que a su vez da factorización única. Y muestra el anillo donde la cadena se corta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Elementos irreducibles y primos

En $\mathbb Z$ se usa la palabra «primo» para dos ideas que parecen la misma. Un número que **no se puede romper** (7 no es producto de dos números más chicos) y un número que, **si divide a un producto, divide a uno de los factores** (si 7 divide a $a\cdot b$, divide a $a$ o a $b$). En $\mathbb Z$ coinciden, y por eso nadie las distingue. En otros anillos se separan, y todo el capítulo gira en torno a esa separación. Trabajamos en un dominio de integridad $D$ ([Definición 6.3](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-clases)), con sus unidades $D^\times$ ([Definición 6.4](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-divisor-cero)).

**Definición 8.1** (asociados, irreducible y primo). Dos elementos $a,b\in D$ son **asociados** (*associates*), $a\sim b$, si $a=ub$ con $u$ una unidad. Un elemento $p\ne0$ que no es unidad es:

- **irreducible** (*irreducible element*) si $p=ab$ obliga a que $a$ o $b$ sea una unidad;
- **primo** (*prime element*) si $p\mid ab$ obliga a que $p\mid a$ o $p\mid b$.

En $\mathbb Z$ las unidades son $\pm1$ y los asociados de $n$ son $n$ y $-n$: por eso $-3$ también es primo. Un número como 6 no es irreducible ($6=2\cdot3$ con ningún factor unidad) y tampoco primo ($6\mid 2\cdot 3$ pero $6\nmid2$ y $6\nmid3$). Dos observaciones útiles: $a\sim b$ equivale a $(a)=(b)$, es decir, asociados son elementos que generan el mismo ideal, y los asociados de un irreducible son irreducibles.

La mitad del puente se cruza en cualquier dominio.

**Teorema 8.2** (primo implica irreducible). En un dominio de integridad, todo elemento primo es irreducible.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-primo-irreducible).** Sea $p$ primo y $p=ab$. Entonces $p\mid ab$, así que $p\mid a$ o $p\mid b$; digamos $p\mid a$, con $a=pc$. Sustituyendo, $p=pcb$, y como $p\ne0$ y $D$ es dominio se puede cancelar: $1=cb$. Luego $b$ es unidad. Si $p\mid b$, el mismo argumento hace de $a$ una unidad.

∎

El recíproco, «irreducible implica primo», es falso en general: lo veremos en el último apartado con $6=2\cdot3=(1+\sqrt{-5})(1-\sqrt{-5})$. Que sea verdadero en $\mathbb Z$ es el lema de Euclides, que [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html) demuestra con Bézout. La pregunta del capítulo es **qué propiedad del anillo hace que valga**.

*Diagrama: **Irreducible y primo.** Primo implica irreducible en cualquier dominio (flecha continua). El recíproco (punteada) depende del anillo: vale en $\mathbb Z$ y en los dominios de ideales principales, y falla en $\mathbb Z[\sqrt{-5}]$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-1))

## Dominios euclídeos: división con resto

El algoritmo de la división de $\mathbb Z$ es lo que hace funcionar a Euclides: dividir, quedarse con el resto, repetir, y el resto **se achica** hasta llegar a cero. Lo único que necesita es una manera de medir «achicarse». Se la damos al anillo como parte de la definición.

**Definición 8.3** (dominio euclídeo). Un **dominio euclídeo** (DE, *Euclidean domain*) es un dominio de integridad $D$ con una función $N\colon D\setminus\{0\}\to\{0,1,2,\dots\}$ (la **norma**, *norm*, o tamaño) tal que, para cualesquiera $a,b\in D$ con $b\ne0$, existen $q,r\in D$ con

$$
a=bq+r,\qquad r=0\ \text{ o }\ N(r)<N(b).
$$

Los tres ejemplos que recorren el capítulo son $\mathbb Z$ con $N(n)=\lvert n\rvert$, el anillo $K[x]$ de polinomios sobre un cuerpo con $N(f)=\deg f$ (el [capítulo 9](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html) lo demuestra, [Teorema 9.1](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclideo)) y los enteros de Gauss de la sección siguiente. Un cuerpo es un DE trivial: se divide sin resto. Fíjate en lo que **no** se pide: ni unicidad del cociente ni del resto. En $\mathbb Z$, $7=2\cdot3+1=2\cdot4-1$ es legal con $N=\lvert\cdot\rvert$.

Como $N(r)$ es un entero no negativo que baja en cada paso, el algoritmo de Euclides (dividir $a$ entre $b$, luego $b$ entre el resto, y así) **termina** en cualquier DE, y el último resto no nulo es un máximo común divisor. Eso es lo que hace útil la definición, y es lo que no se puede dar por hecho en un anillo cualquiera.

## Los enteros de Gauss

Gauss los introdujo en 1832 para enunciar bien la ley de reciprocidad bicuadrática (*biquadratic reciprocity*, la de las cuartas potencias), y desde entonces son el primer ejemplo, después de $\mathbb Z$, de una aritmética completa.

**Definición 8.4** (enteros de Gauss y su norma). Los **enteros de Gauss** (*Gaussian integers*) son $\mathbb Z[i]=\{a+bi: a,b\in\mathbb Z\}$, los puntos de coordenadas enteras del plano complejo. Su **norma** es $N(a+bi)=a^2+b^2=\lvert a+bi\rvert^2$.

Es un subanillo de $\mathbb C$, así que es dominio. La norma es multiplicativa, $N(\alpha\beta)=N(\alpha)N(\beta)$, porque el módulo lo es. De ahí salen las unidades: $\alpha$ es unidad si y solo si $N(\alpha)=1$ (si $\alpha\beta=1$ entonces $N(\alpha)N(\beta)=1$ con enteros positivos; y si $N(\alpha)=1$, el inverso es $\bar\alpha=a-bi\in\mathbb Z[i]$). Las soluciones de $a^2+b^2=1$ son $\pm1,\pm i$: **cuatro unidades**, los giros de 90° del plano.

**Teorema 8.5** ($\mathbb Z[i]$ es euclídeo). $\mathbb Z[i]$ es un dominio euclídeo con la norma $N(a+bi)=a^2+b^2$.

La idea es geométrica: los múltiplos de $\beta$ forman una cuadrícula de cuadrados (girada y escalada), y cualquier $\alpha$ cae dentro de uno de ellos; el múltiplo más cercano sobra por menos de la mitad de la diagonal.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-gauss-de).** Sean $\alpha,\beta\in\mathbb Z[i]$, $\beta\ne0$. En $\mathbb C$, $\alpha/\beta=x+yi$ con $x,y\in\mathbb Q$ (basta multiplicar por $\bar\beta/N(\beta)$). Se eligen enteros $m,n$ con $\lvert x-m\rvert\le\tfrac12$ y $\lvert y-n\rvert\le\tfrac12$, y se pone $q=m+ni\in\mathbb Z[i]$ y $r=\alpha-\beta q\in\mathbb Z[i]$. Entonces

$$
N(r)=N(\beta)\,\Bigl\lvert\tfrac\alpha\beta-q\Bigr\rvert^2=N(\beta)\bigl((x-m)^2+(y-n)^2\bigr)\le N(\beta)\Bigl(\tfrac14+\tfrac14\Bigr)=\tfrac12N(\beta)<N(\beta).\qquad\blacksquare
$$

∎

**Ejemplo 8.6** (dividir 10 + 7i entre 2 + 3i). $\dfrac{10+7i}{2+3i}=\dfrac{(10+7i)(2-3i)}{13}=\dfrac{41-16i}{13}\approx3{,}15-1{,}23i$, que se redondea a $q=3-i$. Entonces $\beta q=(2+3i)(3-i)=9+7i$ y $r=1$, con $N(r)=1<13=N(\beta)$.

El resto **no es único**: dividir $3+3i$ entre $2$ da $\alpha/\beta=1{,}5+1{,}5i$, que está a igual distancia de cuatro puntos de la cuadrícula, y los cuatro restos ($\pm1\pm i$ en total) tienen norma $2=N(\beta)/2$. En el laboratorio se ve la cuadrícula y los cuatro vecinos.

> **Laboratorio interactivo: Enteros de Gauss: divide en el plano complejo y mira la cuadrícula y el resto más corto**
>
> Elige $\alpha$ y $\beta$ (con las casillas o arrastrando $\alpha$ sobre los puntos enteros). Se dibuja la cuadrícula de los múltiplos de $\beta$, el cociente exacto $\alpha/\beta$, los cuatro múltiplos vecinos con la norma del resto de cada uno y el resto más corto.
>
> Arrastra el punto naranja (α) sobre los puntos enteros (la vista se centra en α al soltar), o cambia las casillas. Los puntos azules son los múltiplos de β; el cuadrado azul une los cuatro más cercanos al cociente exacto α/β.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-lab-1

*Diagrama: **La división en $\mathbb Z[i]$.** Para $\alpha=10+7i$ y $\beta=2+3i$ los múltiplos $\beta q$ forman una cuadrícula girada. El punto $\alpha$ queda cerca de $\beta(3-i)=9+7i$, y el resto $r=1$ es el segmento que los separa.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-2))

¿Cómo se factorizan los números de siempre aquí? El tamaño de la norma lo decide casi todo.

**Proposición 8.7** (números primos dentro de $\mathbb Z[i]$). Sea $p$ un primo de $\mathbb Z$.

1. Si $N(\alpha)$ es un número primo, $\alpha$ es irreducible en $\mathbb Z[i]$.
2. Si $p\equiv3\pmod4$, $p$ sigue siendo irreducible en $\mathbb Z[i]$.
3. $2=-i(1+i)^2$.
4. Si $p\equiv1\pmod4$, $p=(a+bi)(a-bi)$ con $a^2+b^2=p$, y los dos factores son irreducibles y no asociados. (Es el teorema de Fermat de las dos sumas de cuadrados; su demostración es de teoría de números y aquí se enuncia.)

**Demostración · [Proposición 8.7](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-primos-gauss).** (1) Si $\alpha=\beta\gamma$, entonces $N(\beta)N(\gamma)$ es primo y uno de los dos factores vale 1: ese es unidad. (2) Si $p=\beta\gamma$ con ambos no unidades, $N(\beta)N(\gamma)=p^2$ obliga a $N(\beta)=p$, es decir $a^2+b^2=p\equiv3\pmod 4$. Pero un cuadrado vale 0 o 1 módulo 4, así que $a^2+b^2$ vale 0, 1 o 2: contradicción. (3) $(1+i)^2=2i$, y $-i\cdot2i=2$. (4) Los factores tienen norma $p$, primo, y se aplica (1). No son asociados porque $\frac{a+bi}{a-bi}$ no es una unidad (para $p=5$, $\frac{2+i}{2-i}=\frac{3+4i}5$).

∎

Así $5=(2+i)(2-i)$, $13=(3+2i)(3-2i)$ y $2=-i(1+i)^2$ se rompen, mientras $3$ y $7$ quedan enteros: justo el patrón de la figura, que se ve mejor con un primo a la vez. Y de rebote: un número es suma de dos cuadrados cuando su norma encaja, por eso $5=1^2+2^2$ y $13=2^2+3^2$ pero $3$ y $7$ no son suma de dos cuadrados.

*Diagrama: **Qué le pasa a un primo de $\mathbb Z$ dentro de $\mathbb Z[i]$.** El 2 se parte en un factor repetido, los primos que dan resto 1 al dividir entre 4 se parten en dos factores conjugados, y los que dan resto 3 se quedan enteros.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-3))

### Práctica (en la terminal): Factorizar en los enteros de Gauss con SymPy

Vas a factorizar números de $\mathbb Z$ y a ver qué les pasa dentro de $\mathbb Z[i]$ con `sympy.factorint`, `sympy.ntheory` y `ZZ_I`. Nota: `factor(5, gaussian=True)` devuelve `5`, porque SymPy aplica `gaussian=True` a polinomios y no factoriza enteros de Gauss sueltos; por eso hacemos la factorización con el máximo común divisor de $\mathbb Z[i]$, que es el algoritmo de Euclides de este capítulo. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `gauss.py` dentro de `algebra-abstracta`.

```
"""Factorización de enteros ordinarios en enteros de Gauss con SymPy.

Uso: python gauss.py
"""
from sympy import I, expand, factorint, factor, symbols
from sympy.ntheory import sqrt_mod
from sympy.polys.domains import ZZ_I

x = symbols("x")

def a_sympy(g):
    return g.x + g.y * I

def primos_de_gauss(p):
    """Los primos de Gauss (salvo unidades) que dividen al primo p de Z."""
    if p == 2:
        return [ZZ_I(1, 1)]
    if p % 4 == 3:
        return [ZZ_I(p, 0)]
    t = sqrt_mod(-1, p)  # t^2 = -1 (mod p), así que p divide a (t + i)(t - i)
    g = ZZ_I.gcd(ZZ_I(p, 0), ZZ_I(t, 1))
    return [g, ZZ_I(g.x, -g.y)]

def factoriza(n):
    factores = []
    for p, e in factorint(n).items():
        for g in primos_de_gauss(p):
            mult = 2 * e if p == 2 else e
            factores.append((a_sympy(g), mult))
    prod = 1
    for g, e in factores:
        prod = expand(prod * g**e)
    unidad = expand(n / prod)
    return unidad, factores

print("En Z:", factorint(60))
for n in (5, 13, 3, 60):
    u, f = factoriza(n)
    print(n, "=", u, "*", " * ".join(f"({g})^{e}" for g, e in f))

print("x**2 + 25 =", factor(x**2 + 25, gaussian=True))
print("mcd(5, 2+i) en Z[i]:", ZZ_I.gcd(ZZ_I(5, 0), ZZ_I(2, 1)))
```

2. Córrelo:

```
# Windows
python gauss.py

# macOS y Linux
python3 gauss.py
```

En esta máquina, la salida fue:

```
En Z: {2: 2, 3: 1, 5: 1}
5 = 1 * (2 + I)^1 * (2 - I)^1
13 = 1 * (2 + 3*I)^1 * (2 - 3*I)^1
3 = 1 * (3)^1
60 = -1 * (1 + I)^4 * (3)^1 * (2 + I)^1 * (2 - I)^1
x**2 + 25 = (x - 5*I)*(x + 5*I)
mcd(5, 2+i) en Z[i]: 2 + I
```

**Qué observar:** $5=(2+i)(2-i)$ deja de ser primo, y $13=(2+3i)(2-3i)$ también ($2+3i$ y $3+2i$ son asociados: $3+2i=i(2-3i)$), mientras $3$ sigue entero. En el 60, el factor $2^2$ se vuelve $(1+i)^4$ y sobra la unidad $-1$ (porque $(1+i)^4=-4$). El máximo común divisor de $5$ y $2+i$ es $2+i$: lo divide, porque $5$ es múltiplo suyo. Y la última línea de `factor` descompone un **polinomio** con coeficientes en $\mathbb Z[i]$, no un número: $x^2+25=(x-5i)(x+5i)$.

## Dominios de ideales principales

Hay otra manera de ver que $\mathbb Z$ es especial. En el [capítulo 6](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html) vimos que cada ideal de $\mathbb Z$ se genera con un solo número, $(12,18)=(6)$, y que eso era Bézout con otro disfraz. Esa propiedad tiene nombre.

**Definición 8.8** (dominio de ideales principales). Un **dominio de ideales principales** (DIP, *principal ideal domain*, PID) es un dominio de integridad en el que todo ideal es **principal**, esto es, de la forma $(a)=aD$ ([Definición 6.9](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal)).

Los cuerpos lo son (sus únicos ideales son $(0)$ y $(1)$). El contraejemplo canónico está en el anillo de polinomios con coeficientes enteros.

**Proposición 8.9** ($(2,x)$ no es principal en $\mathbb Z[x]$). En $\mathbb Z[x]$, el ideal $I=(2,x)$, formado por los polinomios de término constante par, no es principal. Luego $\mathbb Z[x]$ no es DIP.

**Demostración · [Proposición 8.9](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-no-dip).** Supongamos $I=(g)$. Como $2\in I$, $g\mid2$: $2=gh$ y, comparando grados, $g$ y $h$ son constantes, así que $g\in\{\pm1,\pm2\}$. Si $g=\pm1$, $I=\mathbb Z[x]$, pero $1\notin I$ (su término constante es impar). Si $g=\pm2$, entonces $x\in I$ obligaría a $x=\pm2h$ con $h\in\mathbb Z[x]$, y $x/2\notin\mathbb Z[x]$. Contradicción en ambos casos.

∎

Es un ideal que **necesita dos generadores**: con uno solo, o sobra o falta. En el laboratorio se prueba con cualquier generador que se te ocurra.

> **Laboratorio interactivo: Un ideal que no es principal: en Z[x], propón un generador para (2, x) y mira qué elemento del ideal no alcanza**
>
> Escribe un polinomio $g=c_0+c_1x+c_2x^2$. Se dibujan los polinomios $a+bx$ del ideal $(2,x)$ (los de $a$ par), los que son múltiplos de $g$ y los que **no** lo son: cada intento deja al descubierto un elemento del ideal que $g$ no genera.
>
> Cada punto es el polinomio a + bx (a en el eje horizontal, b en el vertical). El ideal (2, x) son los de a par (columnas marcadas). Prueba generadores: siempre queda un punto naranja (del ideal pero no múltiplo de g), o g no pertenece al ideal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-lab-4

Los DIP son los anillos donde «máximo común divisor» siempre existe y siempre sale de Bézout: si $(a,b)=(d)$, entonces $d=ua+vb$ divide a ambos y todo divisor común de $a$ y $b$ divide a $d$. Y aquí aparece lo que buscábamos.

**Teorema 8.10** (en un DIP, irreducible equivale a primo). Sea $D$ un DIP y $p\in D$ no nulo ni unidad. Entonces $p$ es irreducible si y solo si es primo.

**Demostración · [Teorema 8.10](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-dip-primo).** Primo implica irreducible por [Teorema 8.2](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-primo-irreducible). Recíprocamente, sea $p$ irreducible y $p\mid ab$ con $p\nmid a$. El ideal $(p,a)=(d)$ es principal, y $d\mid p$: $p=de$. Como $p$ es irreducible, $d$ o $e$ es unidad. Si $e$ lo fuera, $d\sim p$ y $p\mid a$ (porque $a\in(d)$), contra la hipótesis. Entonces $d$ es unidad, $(p,a)=D$ y $1=px+ay$. Multiplicando por $b$, $b=pbx+aby$, y $p$ divide a los dos sumandos ($p\mid ab$): $p\mid b$.

∎

## Dominios de factorización única

Falta la propiedad que da nombre al capítulo.

**Definición 8.11** (dominio de factorización única). Un **dominio de factorización única** (DFU, *unique factorization domain*, UFD) es un dominio de integridad donde todo elemento no nulo y no unidad se escribe como producto de irreducibles, y esa escritura es única salvo el orden y los asociados: si $p_1\cdots p_r=q_1\cdots q_s$ con todos irreducibles, entonces $r=s$ y, tras reordenar, $p_i\sim q_i$.

Son DFU $\mathbb Z$ (el teorema fundamental de la aritmética, de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)), $\mathbb Z[i]$ y $K[x]$ (por lo que demostraremos enseguida), y también $\mathbb Z[x]$, $K[x,y]$ y en general $D[x]$ cuando $D$ lo es: es el teorema de Gauss, cuyo corazón es el lema de Gauss del [capítulo 9](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html) ([Teorema 9.8](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-gauss)) y cuya consecuencia, $K[x,y]$ DFU pero no DIP, es el tema del [capítulo 10](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html) ([Teorema 10.7](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-no-dip)). Así, $\mathbb Z[x]$ es DFU (por el capítulo 9) y no DIP ([Proposición 8.9](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-no-dip)): la cadena **no se puede invertir**.

**Proposición 8.12** (en un DFU, irreducible implica primo). En un DFU todo irreducible es primo.

**Demostración · [Proposición 8.12](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-dfu-primo).** Sea $p$ irreducible con $p\mid ab$, $ab=pc$. Se factorizan $a$, $b$ y $c$ en irreducibles (si alguno es unidad o cero el caso es inmediato). Entonces $pc$ y $ab$ son dos factorizaciones del mismo elemento. Por la unicidad, $p$ es asociado a un irreducible de la de $a$ o de la de $b$, y por eso $p\mid a$ o $p\mid b$.

∎

De modo que en un DFU las dos nociones coinciden: lo que falló en $\mathbb Z[\sqrt{-5}]$ es exactamente la unicidad. El mapa completo: la factorización en irreducibles **existe** en un DIP y es **única** cuando irreducible implica primo.

## Euclídeo ⇒ ideales principales ⇒ factorización única, con demostraciones

**Teorema 8.13** (euclídeo implica ideales principales). Todo dominio euclídeo es un DIP.

La idea: el elemento más «chico» del ideal lo genera, porque si algo no fuera múltiplo suyo, el resto de dividirlo sería todavía más chico.

**Demostración · [Teorema 8.13](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-de-dip).** Sea $I$ un ideal de un DE $D$. Si $I=(0)$ ya es principal. Si no, se elige $b\in I$, $b\ne0$, con $N(b)$ mínima. Para $a\in I$, se divide: $a=bq+r$ con $r=0$ o $N(r)<N(b)$. Pero $r=a-bq\in I$, así que $N(r)<N(b)$ contradiría la minimalidad. Entonces $r=0$, $a=bq\in(b)$ y $I=(b)$.

∎

*Diagrama: **Por qué euclídeo implica ideales principales.** Se toma el elemento no nulo de menor norma del ideal y se muestra que todos los demás son sus múltiplos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-4))

Antes del segundo teorema, un lema que dice que las cadenas de ideales no pueden crecer para siempre. Es la propiedad que Emmy Noether puso en el centro del álgebra, y volverá en el [capítulo 10](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html) ([Definición 10.8](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html#c10-noetheriano)).

**Lema 8.14** (las cadenas ascendentes se detienen). En un DIP no existe una cadena infinita estrictamente creciente de ideales $(a_1)\subsetneq(a_2)\subsetneq(a_3)\subsetneq\cdots$.

**Demostración · [Lema 8.14](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-cadenas).** La unión $I=\bigcup_k(a_k)$ es un ideal: dados dos elementos, ambos están en un mismo $(a_n)$ de la cadena, y su suma también. Como $D$ es DIP, $I=(c)$, y $c\in(a_n)$ para algún $n$. Entonces $(c)\subseteq(a_n)\subseteq(a_{n+1})\subseteq I=(c)$, de modo que $(a_n)=(a_{n+1})$, contra la hipótesis de que la inclusión es estricta.

∎

**Teorema 8.15** (ideales principales implica factorización única). Todo DIP es un DFU.

La demostración tiene dos mitades. Para la **existencia**, si un elemento no se pudiera descomponer, lo rompemos una y otra vez y fabricamos una cadena infinita de ideales. Para la **unicidad**, usamos que los irreducibles son primos.

**Demostración · [Teorema 8.15](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-dip-dfu).** *Existencia.* Supongamos que $a$ (no nulo ni unidad) no es producto de irreducibles. Entonces $a$ no es irreducible, así que $a=bc$ con $b,c$ no unidades; alguno de los dos, digamos $b$, tampoco es producto de irreducibles (si ambos lo fueran, $a$ lo sería). Además $(a)\subsetneq(b)$: como $a=bc$, $(a)\subseteq(b)$, y si fueran iguales, $b=ad$ para algún $d$, de donde $a=adc$, $dc=1$ y $c$ sería unidad. Repitiendo con $b$ se obtiene una cadena $(a)\subsetneq(b)\subsetneq(b')\subsetneq\cdots$ infinita, que el lema [Lema 8.14](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-cadenas) prohíbe.

*Unicidad.* Sea $p_1\cdots p_r=q_1\cdots q_s$ con todos los factores irreducibles; se procede por inducción sobre $r$. Si $r=0$, el producto vale 1 y como los irreducibles no son unidades, $s=0$. Si $r\ge1$: primero, $s\ge1$, porque con $s=0$ el producto $p_1\cdots p_r$ valdría 1 y $p_1$ sería unidad. Por [Teorema 8.10](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-dip-primo) $p_1$ es primo y divide a $q_1\cdots q_s$, así que divide a algún $q_j$; reordenamos para que sea $q_1=up_1$, con $u$ unidad (porque $q_1$ es irreducible y $p_1$ no es unidad). Cancelando $p_1$ queda $p_2\cdots p_r=u\,q_2\cdots q_s$. Si $s=1$, el lado derecho es la unidad $u$, y entonces $r=1$: de lo contrario $p_2$ dividiría a una unidad y sería unidad. Si $s\ge2$, se escribe el lado derecho como $(uq_2)q_3\cdots q_s$, donde $uq_2$ sigue siendo irreducible y asociado a $q_2$, y por inducción $r-1=s-1$ y los restantes son asociados dos a dos.

∎

*Diagrama: **Las dos mitades de «ideales principales implica factorización única».** Sin factorización se fabrica una cadena infinita de ideales (existencia); con factorización, los irreducibles son primos y se cancelan uno a uno (unicidad).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-5))

De los dos teoremas sale la cadena de implicaciones que da título al capítulo, y los ejemplos que la separan.

**Corolario 8.16** (la cadena). Para un dominio de integridad: cuerpo ⇒ DE ⇒ DIP ⇒ DFU. Ninguna flecha se puede invertir: $\mathbb Z[x]$ y $K[x,y]$ son DFU y no DIP, $\mathbb Z\bigl[\tfrac{1+\sqrt{-19}}2\bigr]$ es DIP y no DE (Motzkin, 1949; solo se cita) y $\mathbb Z[\sqrt{-5}]$ no es DFU.

En particular $\mathbb Z[i]$ y $K[x]$ son DFU **sin trabajo extra**: la división con resto ya lo pagó todo. Así los factores $2+i$ y $2-i$ de $5$ son únicos salvo unidades y orden, y los primos de $\mathbb Z[i]$ son, salvo unidades, $1+i$, los $a+bi$ con $a^2+b^2=p\equiv1\pmod 4$ (con sus conjugados) y los $p\equiv3\pmod4$.

*Diagrama: **La cadena de clases de dominios.** Cuerpos, dominios euclídeos, de ideales principales y de factorización única, anidados, con un ejemplo de cada región y el anillo que se cae de la cadena.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-6))

> **Laboratorio interactivo: La cadena de implicaciones: elige Z, Z[i], K[x], Z[x] o Z[√−5] y mira en qué casillas cae: euclídeo, de ideales principales, de factorización única**
>
> Elige un anillo. Se marcan las tres casillas con una razón por cada una (un elemento de norma mínima, un ideal con dos generadores, una factorización doble) y el anillo se ubica en la figura de clases anidadas.
>
> Cambia de anillo con la lista. Las cuatro regiones están anidadas: lo que cae en una casilla cae en todas las de afuera (DE ⇒ DIP ⇒ DFU). Los dos últimos anillos de la lista son datos citados, no demostrados en el capítulo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-lab-5

## Un contraejemplo: 6 = 2·3 = (1 + √−5)(1 − √−5)

Ahora el anillo donde la cadena se corta. $\mathbb Z[\sqrt{-5}]=\{a+b\sqrt{-5}: a,b\in\mathbb Z\}$ es un subanillo de $\mathbb C$, con **norma** $N(a+b\sqrt{-5})=a^2+5b^2=\lvert a+b\sqrt{-5}\rvert^2$, multiplicativa como la de Gauss. Sus unidades son los de norma 1: $a^2+5b^2=1$ solo si $b=0$, $a=\pm1$.

**Teorema 8.17** ($\mathbb Z[\sqrt{-5}]$ no es DFU). En $\mathbb Z[\sqrt{-5}]$, el número $6$ tiene dos factorizaciones en irreducibles que no se corresponden:

$$
6=2\cdot3=(1+\sqrt{-5})(1-\sqrt{-5}).
$$

Los cuatro factores son irreducibles, y $2$ no es primo.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-contraejemplo).** Las normas son $N(2)=4$, $N(3)=9$ y $N(1\pm\sqrt{-5})=1+5=6$. *Ningún elemento tiene norma 2 ni 3*: $a^2+5b^2=2$ o $3$ exige $b=0$ (si $b\ne0$ ya vale $\ge5$), y entonces $a^2=2$ o $3$, imposible. Si $2=\alpha\beta$ con ambos no unidades, $N(\alpha)N(\beta)=4$ con $N(\alpha),N(\beta)>1$ forzaría $N(\alpha)=2$: no existe. Igual con $3$ (se necesitaría norma 3) y con $1\pm\sqrt{-5}$ (norma 6 se partiría en $2\cdot3$). Los cuatro son irreducibles. No son asociados, porque las únicas unidades son $\pm1$ y $2\ne\pm(1\pm\sqrt{-5})$: son factorizaciones distintas. Por último, $2\mid6=(1+\sqrt{-5})(1-\sqrt{-5})$, pero $2$ no divide a $1+\sqrt{-5}$: el cociente $\tfrac{1}{2}+\tfrac12\sqrt{-5}$ no tiene coordenadas enteras, e igual con $1-\sqrt{-5}$. Entonces $2$ es irreducible sin ser primo.

∎

*Diagrama: **Dos maneras de romper el 6.** En $\mathbb Z$ solo hay una, $2\cdot3$. En $\mathbb Z[\sqrt{-5}]$ hay dos, y los cuatro factores son irreducibles porque sus normas $4,9,6,6$ no se pueden repartir en normas $2$ o $3$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-7))

*Diagrama: **Por qué faltan las normas 2 y 3.** Los valores de $a^2+5b^2$ para $b=0,1,2$: el 2 y el 3 nunca aparecen, y de ahí sale la irreducibilidad de $2$, $3$ y $1\pm\sqrt{-5}$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-8))

¿Qué se rompió? Como $\mathbb Z[\sqrt{-5}]$ no es DFU, por [Teorema 8.15](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-dip-dfu) tampoco es DIP, y de hecho el ideal $P=(2,1+\sqrt{-5})$ no es principal: un generador $g$ dividiría a $2$ y a $1+\sqrt{-5}$, así que $N(g)$ dividiría a $4$ y a $6$, o sea $N(g)\in\{1,2\}$; la norma 2 no existe, y la norma 1 daría $P=\mathbb Z[\sqrt{-5}]$, falso porque los elementos de $P$ son los $a+b\sqrt{-5}$ con $a+b$ par. Kummer ya había mostrado que en los **enteros ciclotómicos** (*cyclotomic integers*) la factorización única puede fallar, lo que dejó sin base la «demostración» del **último teorema de Fermat** (*Fermat's Last Theorem*) que Lamé presentó en 1847, y propuso repararla con «números ideales». Dedekind los convirtió en 1871 en lo que hoy se llaman **ideales**: en $\mathbb Z[\sqrt{-5}]$ el ideal $(6)$ **sí** se factoriza de una sola manera en ideales primos, $(6)=P^2\,Q\,Q'$ con $Q=(3,1+\sqrt{-5})$ y $Q'=(3,1-\sqrt{-5})$ (se enuncia sin demostrar), y cada elemento irreducible de arriba se reparte entre ellos: $(2)=P^2$, $(1+\sqrt{-5})=PQ$, $(1-\sqrt{-5})=PQ'$. La factorización única no desapareció: se mudó de los elementos a los ideales.

*Diagrama: **Una línea de tiempo de la factorización.** Del algoritmo de Euclides a los enteros de Gauss, la crisis de los «números ideales» de 1847, los ideales de Dedekind y las cadenas de ideales de Noether.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-diagrama-9))

> **Laboratorio interactivo: Dos factorizaciones: en Z[√−5] busca factorizaciones de un número y compara las normas**
>
> Elige un entero $n$. El laboratorio busca **todas** las factorizaciones de $n$ en irreducibles de $\mathbb Z[\sqrt{-5}]$ (salvo signo y orden), las pinta en el plano y muestra las normas de cada factor. Con $n=6$ aparecen las dos del teorema.
>
> Cada punto es un elemento a + b√−5, dibujado en (a, b·√5). Elige una factorización: sus factores se pintan y se escribe su norma. El producto de las normas es siempre N(n) = n².
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-lab-2

> **Laboratorio interactivo: Primo frente a irreducible: en Z[√−5], toca un elemento y mira si es irreducible y si es primo, con el producto que lo delata**
>
> Elige $\alpha=a+b\sqrt{-5}$ (con las casillas o tocando el plano). Se decide, con cálculo exacto, si es irreducible y si es primo, y cuando es irreducible pero no primo aparece el producto $\beta\gamma$ que $\alpha$ divide sin dividir a ninguno de los factores.
>
> Toca un punto del plano (o usa las casillas o los botones) para elegir α. El eje horizontal es a y el vertical es b·√5, la parte imaginaria (no b). Los puntos azules son los múltiplos de α, es decir, el ideal (α). Si α es irreducible y no primo, verás β y γ fuera del ideal y su producto βγ dentro.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#08-lab-3

> **En la práctica.** **Factorizar enteros grandes.** En febrero de 2020 se factorizó el número RSA-250, de 250 cifras decimales (829 bits), con el programa CADO-NFS: es un récord público del reto RSA. Esos programas usan la **criba del cuerpo de números** (*number field sieve*), que trabaja dentro de anillos como $\mathbb Z[\alpha]$, con $\alpha$ raíz de un polinomio escogido a propósito. Allí la factorización única puede fallar, justo como en $\mathbb Z[\sqrt{-5}]$, y el algoritmo no se detiene: en vez de elementos usa **ideales primos** (los de grado 1), que sí se factorizan de manera única. El problema de este capítulo es, literalmente, parte del algoritmo con el que se mide qué tan seguro es RSA (la versión de uso del cifrado está en [Criptografía](https://aaramirez.github.io/criptografia/07-rsa.html)).

## Ejercicios

**Ejercicio 8.1** ★☆☆. Divide $10+7i$ entre $2+3i$ y comprueba $N(r)<N(\beta)$; después divide $4+7i$ entre $1+3i$ y calcula $\operatorname{mcd}(1+3i,4+7i)$ con el algoritmo de Euclides en $\mathbb Z[i]$.

**Pista.** Multiplica numerador y denominador por el conjugado del denominador y redondea cada coordenada.

**Solución.** Primero: $q=3-i$, $r=1$, $N(r)=1<13$. Segundo: $\frac{4+7i}{1+3i}=\frac{25-5i}{10}=2{,}5-0{,}5i$; con $q=2$ el resto es $4+7i-2(1+3i)=2+i$. Luego $\frac{1+3i}{2+i}=\frac{5+5i}{5}=1+i$ exacto, resto $0$. El mcd es $2+i$ (salvo unidades).

**Ejercicio 8.2** ★☆☆. Factoriza en $\mathbb Z[i]$ los números $10$ y $65$. ¿Por qué $65$ es suma de dos cuadrados de dos maneras?

**Pista.** Primero factoriza en $\mathbb Z$ y después parte cada primo $p\equiv1\pmod4$.

**Solución.** $10=2\cdot5=-i(1+i)^2(2+i)(2-i)$ y $65=5\cdot13=(2+i)(2-i)(3+2i)(3-2i)$. Agrupando los factores de dos maneras, $(2+i)(3+2i)=4+7i$ y $(2+i)(3-2i)=8-i$, y las normas dan $65=4^2+7^2=8^2+1^2$.

**Ejercicio 8.3** ★☆☆. Demuestra que $\alpha\in\mathbb Z[i]$ es unidad si y solo si $N(\alpha)=1$, y que $1+i$ es irreducible.

**Pista.** Usa que $N$ es multiplicativa; para el segundo caso calcula $N(1+i)$.

**Solución.** Si $\alpha\beta=1$, $N(\alpha)N(\beta)=1$ y los dos son enteros positivos, luego $N(\alpha)=1$. Si $N(\alpha)=1$, $\alpha\bar\alpha=1$ con $\bar\alpha\in\mathbb Z[i]$. Como $N(1+i)=2$ es primo, por [Proposición 8.7](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-primos-gauss)(1) es irreducible.

**Ejercicio 8.4** ★★☆. En $\mathbb Z[\sqrt{-5}]$ demuestra que $9=3\cdot3=(2+\sqrt{-5})(2-\sqrt{-5})$ son dos factorizaciones distintas en irreducibles.

**Pista.** Calcula $N(3)$ y $N(2\pm\sqrt{-5})$ y recuerda que no hay normas 2 ni 3.

**Solución.** $N(3)=9$ y $N(2\pm\sqrt{-5})=4+5=9$. Un factor propio tendría norma 3, que no existe: los cuatro son irreducibles. Los asociados de $3$ son $\pm3$, distintos de $2\pm\sqrt{-5}$. Son factorizaciones esencialmente distintas, así que el $9$ tampoco se factoriza de manera única.

**Ejercicio 8.5** ★★☆. Demuestra que $\mathbb Z[\sqrt{-3}]$ no es DFU: $4=2\cdot2=(1+\sqrt{-3})(1-\sqrt{-3})$. ¿Qué falla si se agrega $\tfrac{1+\sqrt{-3}}2$?

**Pista.** Es la misma idea que con $6$: la norma es $a^2+3b^2$. Mira si existen elementos de norma $2$.

**Solución.** $N(2)=4$ y $N(1\pm\sqrt{-3})=4$. No hay norma 2 ($a^2+3b^2=2$ no tiene solución), así que los cuatro son irreducibles; las unidades son $\pm1$ y los factores no son asociados. Agregando $\omega=\frac{1+\sqrt{-3}}2$ (que cumple $\omega^2=\omega-1$), $1+\sqrt{-3}=2\omega$ y las dos factorizaciones coinciden: $\mathbb Z[\omega]$ (los **enteros de Eisenstein**, *Eisenstein integers*) es euclídeo.

**Ejercicio 8.6** ★★☆. Sea $D$ un DIP y $p$ irreducible. Demuestra que $D/(p)$ es un cuerpo.

**Pista.** Usa que $(p)$ es maximal entre los ideales principales y que en un DIP todos son principales; apóyate en [Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal).

**Solución.** Si $(p)\subseteq(a)$, $p=ab$ y como $p$ es irreducible, $a$ o $b$ es unidad: $(a)=D$ o $(a)=(p)$. Como todo ideal es principal, $(p)$ es maximal y $D/(p)$ es un cuerpo por [Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal).

**Ejercicio 8.7** ★★★. Demuestra que $P=(2,1+\sqrt{-5})$ no es principal en $\mathbb Z[\sqrt{-5}]$ y que $2\in P$ es irreducible pero no primo.

**Pista.** Si $P=(g)$, $g$ divide a $2$ y a $1+\sqrt{-5}$; mira las normas. Para $2\in P$ usa el teorema de este capítulo.

**Solución.** $N(g)\mid4$ y $N(g)\mid6$, luego $N(g)\in\{1,2\}$. La norma $2$ no existe y con norma $1$, $g$ sería unidad y $P$ el anillo entero, pero $1\notin P$ (los elementos de $P$ tienen $a+b$ par). Contradicción. Que $2$ sea irreducible y no primo es [Teorema 8.17](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html#c08-contraejemplo).

**Ejercicio 8.8** ★★★. Sea $D$ un dominio euclídeo cuya norma cumple $N(a)\le N(ab)$ para todo $a,b\ne0$. Demuestra que $u\ne0$ es unidad si y solo si $N(u)=N(1)$. Úsalo en $\mathbb Z[i]$.

**Pista.** Para la vuelta, divide $1$ entre $u$ y usa $N(1)\le N(1\cdot r)$ para el resto $r$.

**Solución.** Si $u$ es unidad, $N(u)\le N(uu^{-1})=N(1)$ y $N(1)\le N(1\cdot u)=N(u)$. Recíprocamente, sea $N(u)=N(1)$ y $1=uq+r$. Si $r\ne0$, $N(r)<N(u)=N(1)$, pero $N(1)\le N(1\cdot r)=N(r)$: contradicción. Así $r=0$ y $uq=1$. En $\mathbb Z[i]$ las unidades son los $a+bi$ con $a^2+b^2=N(1)=1$: $\pm1,\pm i$.

## Con la IA

### Prompt para la IA: Factoriza en los enteros de Gauss

```
Dame cinco enteros ordinarios entre 30 y 200, uno por vez. Yo los factorizo en $\mathbb Z[i]$ explicando cuáles primos se parten y cuáles no, y tú revisas mi razonamiento sin darme la respuesta. Al final comprueba cada resultado con SymPy (`ZZ_I.gcd`) y señala en qué paso me equivoqué si hay un error.
```

### Prompt para la IA: Otro anillo sin factorización única

```
Voy a darte un anillo de la forma $\mathbb Z[\sqrt{-d}]$ con $d=3,6,7$ o $10$. Ayúdame a decidir con normas si el número que te indico tiene dos factorizaciones en irreducibles, sin darme el ejemplo directamente: pídeme primero que escriba la norma, que busque elementos de norma pequeña y que justifique cada irreducibilidad.
```

## La idea clave

La división con resto da ideales principales, y los ideales principales dan factorización única.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un elemento irreducible y uno primo?**
  Respuesta: Irreducible: no se rompe en dos factores no unidades. Primo: si divide a un producto, divide a un factor. Primo implica irreducible; el recíproco falla en $\mathbb Z[\sqrt{-5}]$.
- **¿Qué pide la definición de dominio euclídeo?**
  Respuesta: Una norma $N$ y una división con resto $a=bq+r$ con $r=0$ o $N(r)<N(b)$, para todo $b\ne0$.
- **¿Cuáles son las unidades de $\mathbb Z[i]$?**
  Respuesta: $\pm1$ y $\pm i$: los de norma $1$.
- **¿Qué primos de $\mathbb Z$ se parten en $\mathbb Z[i]$?**
  Respuesta: El $2$ y los $p\equiv1\pmod4$; los $p\equiv3\pmod4$ siguen primos.
- **¿Por qué $(2,x)$ no es principal en $\mathbb Z[x]$?**
  Respuesta: Un generador dividiría a $2$ y a $x$: serían $\pm1$ o $\pm2$, y ninguno genera el ideal.
- **¿Cómo se demuestra que un dominio euclídeo es un DIP?**
  Respuesta: El elemento no nulo de menor norma del ideal lo genera, porque el resto de dividir cualquier otro entre él sería menor y estaría en el ideal.
- **¿Por qué falla la factorización única en $\mathbb Z[\sqrt{-5}]$?**
  Respuesta: $6=2\cdot3=(1+\sqrt{-5})(1-\sqrt{-5})$ con cuatro irreducibles (las normas $4,9,6,6$ no se parten en $2$ o $3$), y $2$ no es primo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el número de clases (*class number*) de un cuerpo de números y por qué mide cuánto falla la factorización única?
   Pista: busca «class number ideal class group».
2. ¿Cuáles son los nueve enteros $d>0$ para los que $\mathbb Q(\sqrt{-d})$ tiene factorización única?
   Pista: busca «Heegner numbers Stark Baker».
3. ¿Cómo se define la norma de un ideal, $N(I)=\lvert R/I\rvert$, y por qué es multiplicativa como la norma de un elemento?
   Pista: busca «ideal norm index ring of integers multiplicative».
4. ¿Qué es un dominio de Dedekind (*Dedekind domain*) y por qué ahí los ideales sí se factorizan de manera única?
   Pista: busca «Dedekind domain unique factorization of ideals».
5. ¿Cuántas unidades tiene $\mathbb Z[\sqrt2]$ y qué relación tiene con la ecuación de Pell?
   Pista: busca «unit group Z[sqrt 2] Pell equation fundamental unit».

## Para saber más

### Para saber más

- [Unique factorization domain](https://en.wikipedia.org/wiki/Unique_factorization_domain) · definiciones, ejemplos y la cadena de clases de dominios, en inglés
- [Euclidean domain](https://en.wikipedia.org/wiki/Euclidean_domain) · normas, ejemplos y el caso de los enteros de Gauss, en inglés
- [Gaussian integer](https://en.wikipedia.org/wiki/Gaussian_integer) · primos, unidades y la división con resto, en inglés
- [Ideal class group](https://en.wikipedia.org/wiki/Ideal_class_group) · cómo se mide cuánto falla la factorización única, en inglés
- [RSA numbers](https://en.wikipedia.org/wiki/RSA_numbers) · los retos de factorización, incluido RSA-250, en inglés
- [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/) · el programa libre de criba del cuerpo de números, en inglés
- [Principal ideal domain, en Wikipedia](https://en.wikipedia.org/wiki/Principal_ideal_domain) · los dominios de ideales principales y sus relaciones con los euclídeos y los de factorización única, en inglés
