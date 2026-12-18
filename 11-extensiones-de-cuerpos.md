---
titulo: "Extensiones de cuerpos"
curso: "Álgebra abstracta"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Extensiones de cuerpos

*Los números complejos son los reales con una dirección más: todo $a+bi$ se arma con dos reales y un símbolo $i$ que cumple $i^2=-1$. Lo mismo se puede hacer con cualquier cuerpo y cualquier número que sea raíz de un polinomio: agregarlo y ver qué cuerpo nuevo sale. Este capítulo mide ese crecimiento con una dimensión, el grado, que se multiplica en las torres de cuerpos, y construye el polinomio minimal, que resume a cada número algebraico, y el cuerpo más chico donde un polinomio se parte en factores lineales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Extensiones de cuerpos como espacios vectoriales

Para llegar de $\mathbb R$ a $\mathbb C$ se agrega un símbolo $i$ con $i^2=-1$, y todo lo demás sale por sumas y productos: $a+bi$ con $a,b\in\mathbb R$. Un complejo son **dos** números reales, así que $\mathbb C$ se comporta como un plano sobre $\mathbb R$. Eso es una afirmación de álgebra lineal, y es la idea de todo el capítulo: si un cuerpo vive dentro de otro, el grande es un espacio vectorial sobre el chico, y su dimensión mide cuánto más grande es.

**Definición 11.1** (extensión de cuerpos y grado). Una **extensión de cuerpos** (*field extension*) es un par de cuerpos $K\subseteq L$ en el que $K$ es un subcuerpo de $L$; se dice que $L$ es una extensión de $K$. Los elementos de $L$ se pueden sumar entre sí y multiplicar por elementos de $K$, así que $L$ es un espacio vectorial sobre $K$ ([capítulo 5 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html)). El **grado** (*degree*) de la extensión es su dimensión, $[L:K]=\dim_KL$. La extensión es **finita** si $[L:K]<\infty$.

Para un elemento $\alpha\in L$ se escribe $K(\alpha)$ para el subcuerpo más chico de $L$ que contiene a $K$ y a $\alpha$; para dos, $K(\alpha,\beta)=K(\alpha)(\beta)$. Se dice que se **agrega** $\alpha$ a $K$.

Los ejemplos fijos del capítulo son pocos, y se retoman a lo largo de las secciones.

**Ejemplo 11.2** (tres grados). $[\mathbb C:\mathbb R]=2$, con base $1,i$. $[\mathbb Q(i):\mathbb Q]=2$, con $\mathbb Q(i)=\{a+bi:a,b\in\mathbb Q\}$ y base $1,i$. $[K:K]=1$ (la base es $\{1\}$). En cambio $[\mathbb R:\mathbb Q]=\infty$: un espacio vectorial de dimensión finita $n$ sobre $\mathbb Q$ es $\mathbb Q^n$, que es numerable (*countable*), y $\mathbb R$ no lo es.

*Diagrama: **Una extensión es un espacio vectorial.** A la izquierda, $\mathbb C$ sobre $\mathbb R$: cada número $a+bi$ es un punto del plano de base $1,i$. En el centro, $\mathbb Q(\sqrt2)$ sobre $\mathbb Q$: cada $a+b\sqrt2$ es un punto de una red de base $1,\sqrt2$, y dos puntos distintos de la red son números distintos. A la derecha, $\mathbb R$ sobre $\mathbb Q$ no tiene base finita.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-1))

Una extensión finita sobre $K$ es, en el fondo, una **tabla de coordenadas**: un elemento de $L$ es una lista de $n=[L:K]$ elementos de $K$, y la pregunta es qué hace el producto de $L$ con esas listas. Para $\mathbb C$ la respuesta es la fórmula de $(a+bi)(c+di)$; para el resto de las extensiones, la tabla de multiplicación sale del polinomio que anula al número que se agregó.

## El grado y la ley de la torre, con demostración

Una extensión se puede dar en pasos: de $\mathbb Q$ a $\mathbb Q(\sqrt2)$ y de ahí a $\mathbb Q(\sqrt2,\sqrt3)$. Una cadena $K\subseteq L\subseteq M$ es una **torre** (*tower*). Cada piso tiene su propio grado, y se multiplican como las dimensiones de un espacio y de un subespacio: es la **ley de la torre** (*tower law*).

**Teorema 11.3** (ley de la torre). Sean $K\subseteq L\subseteq M$ cuerpos. Si $[M:L]$ y $[L:K]$ son finitos, $[M:K]$ es finito y

$$
[M:K]=[M:L]\,[L:K].
$$

Más precisamente, si $u_1,\dots,u_m$ es una base de $L$ sobre $K$ y $v_1,\dots,v_n$ una de $M$ sobre $L$, los $mn$ productos $u_iv_j$ forman una base de $M$ sobre $K$.

*La idea.* Un elemento $z$ de $M$ se escribe con coordenadas $c_j\in L$ respecto de los $v_j$, y cada $c_j$ se escribe con coordenadas en $K$ respecto de los $u_i$. Las coordenadas de $z$ respecto de los productos son el conjunto de todas esas, ordenado en una tabla de $m$ filas y $n$ columnas.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre).** *Generan.* Dado $z\in M$, existen $c_j\in L$ con $z=\sum_jc_jv_j$, y para cada $j$ existen $a_{ij}\in K$ con $c_j=\sum_ia_{ij}u_i$. Entonces $z=\sum_{i,j}a_{ij}\,u_iv_j$. *Son independientes.* Si $\sum_{i,j}a_{ij}u_iv_j=0$ con $a_{ij}\in K$, se agrupa por $j$: $\sum_j\big(\sum_ia_{ij}u_i\big)v_j=0$, y los coeficientes $c_j=\sum_ia_{ij}u_i$ están en $L$; como los $v_j$ son independientes sobre $L$, cada $c_j=0$; y como los $u_i$ son independientes sobre $K$, cada $a_{ij}=0$. Luego los $mn$ productos son una base. Y si $[M:L]$ o $[L:K]$ fuera infinito, también lo sería $[M:K]$: una base finita de $M$ sobre $K$ generaría $M$ sobre $L$, y $L$, como subespacio de $M$ sobre $K$, tendría dimensión finita. $\blacksquare$

∎

*Diagrama: **La torre $\mathbb Q\subset\mathbb Q(\sqrt2)\subset\mathbb Q(\sqrt2,\sqrt3)$.** Cada piso tiene grado 2 y la base del conjunto es la tabla de $2\times2$ productos: $1,\sqrt2,\sqrt3,\sqrt6$. A la derecha, los tres cuerpos intermedios de grado 2: $\mathbb Q(\sqrt2)$, $\mathbb Q(\sqrt3)$ y $\mathbb Q(\sqrt6)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-2))

*Diagrama: **La demostración en una tabla.** Las coordenadas de $z\in M$ forman una matriz de $m\times n$ de elementos de $K$: la columna $j$ guarda las coordenadas del coeficiente $c_j$, que vive en $L$, respecto de los $u_i$. El número de casillas es el grado total.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-3))

Dos consecuencias se usan todo el tiempo. Si $[M:K]$ es finito, el grado de cualquier piso intermedio **divide** al total: $[L:K]\mid[M:K]$ (y también $[M:L]$). Y si el grado total es primo, no puede haber piso intermedio: $[\mathbb Q(\sqrt[3]2):\mathbb Q]=3$ es primo, así que entre $\mathbb Q$ y $\mathbb Q(\sqrt[3]2)$ no hay ningún cuerpo, y en particular $\sqrt2\notin\mathbb Q(\sqrt[3]2)$ (si estuviera, $\mathbb Q(\sqrt2)$ de grado 2 dividiría a 3).

**Ejemplo 11.4** (el grado de Q(√2, √3)). Primero $[\mathbb Q(\sqrt2):\mathbb Q]=2$, con base $1,\sqrt2$. Ahora $\sqrt3\notin\mathbb Q(\sqrt2)$: si $\sqrt3=a+b\sqrt2$ con $a,b$ racionales, al elevar al cuadrado $3=a^2+2b^2+2ab\sqrt2$, y como $\sqrt2$ es irracional, $ab=0$; $b=0$ daría $\sqrt3\in\mathbb Q$ (falso) y $a=0$ daría $3=2b^2$, imposible: con $b=p/q$ queda $3q^2=2p^2$, y el exponente de 2 es par en un lado e impar en el otro. Entonces $x^2-3$ no tiene raíz en $\mathbb Q(\sqrt2)$ y, siendo de grado 2, es irreducible ahí: $[\mathbb Q(\sqrt2,\sqrt3):\mathbb Q(\sqrt2)]=2$, con base $1,\sqrt3$. Por la ley de la torre, $[\mathbb Q(\sqrt2,\sqrt3):\mathbb Q]=4$, con base $1,\sqrt2,\sqrt3,\sqrt6$ (los cuatro productos).

> **Laboratorio interactivo: La torre: elige Q ⊂ Q(√2) ⊂ Q(√2, √3) y mira las bases y cómo se multiplican los grados**
>
> Elige una torre de dos pisos y los coeficientes de un elemento del cuerpo de arriba respecto de la base de productos. El laboratorio dibuja la tabla de coordenadas (filas: base del piso de abajo; columnas: base del piso de arriba), da el valor numérico y dice si el elemento ya está en el piso del medio.
>
> Cada casilla es un elemento de la base del cuerpo de arriba sobre el de abajo: el producto de una base de cada piso. Cambia los coeficientes y mira el elemento; si toda la segunda columna vale 0, el elemento ya estaba en el piso del medio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-lab-1

## Elementos algebraicos y trascendentes

Los números $\sqrt2$, $i$, $\sqrt[3]2$ o $\frac{1+\sqrt5}2$ se parecen en algo: cada uno es raíz de un polinomio con coeficientes racionales. Otros, como $\pi$ y $e$, no son raíz de ninguno.

**Definición 11.5** (algebraico y trascendente). Sea $K\subseteq L$ y $\alpha\in L$. Se dice que $\alpha$ es **algebraico** sobre $K$ (*algebraic*) si existe un polinomio no nulo $f\in K[x]$ con $f(\alpha)=0$. Si no existe, $\alpha$ es **trascendente** sobre $K$ (*transcendental*). Una extensión es **algebraica** si todos sus elementos lo son.

El mismo número puede ser algebraico sobre un cuerpo y trascendente sobre otro: $\pi$ es trascendente sobre $\mathbb Q$ y algebraico sobre $\mathbb R$ (raíz de $x-\pi$). Y $x\in K(x)$ es trascendente sobre $K$ por definición: ningún polinomio no nulo en $x$ vale $0$ como función racional.

**Proposición 11.6** (finita implica algebraica). Si $[L:K]=n<\infty$, todo $\alpha\in L$ es algebraico sobre $K$, de grado a lo sumo $n$: existe un polinomio no nulo de grado $\le n$ que lo anula.

**Demostración · [Proposición 11.6](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-finita-algebraica).** Los $n+1$ elementos $1,\alpha,\alpha^2,\dots,\alpha^n$ viven en un espacio de dimensión $n$ sobre $K$ ([capítulo 7 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)), así que son linealmente dependientes: existen $c_0,\dots,c_n\in K$ no todos nulos con $c_0+c_1\alpha+\cdots+c_n\alpha^n=0$. El polinomio $c_0+c_1x+\cdots+c_nx^n$ es no nulo y anula a $\alpha$. $\blacksquare$

∎

Con esto $\mathbb C$ sobre $\mathbb R$ es algebraica ($i$ anula $x^2+1$), pero $\mathbb R$ sobre $\mathbb Q$ no, porque contiene a $\pi$. La historia de los trascendentes es corta y es una de las buenas de la matemática del siglo XIX: Liouville dio en 1844 los primeros ejemplos de números que no son algebraicos (con fracciones continuas) y en 1851 la constante $\sum_{k\ge1}10^{-k!}$; Hermite demostró en 1873 que $e$ es trascendente, y Lindemann en 1882 que $\pi$ lo es, lo que cerró la cuadratura del círculo (capítulo 13). Cantor probó en 1874 que los algebraicos son numerables y los reales no, de modo que casi todos los reales son trascendentes aunque casi ninguno se haya demostrado serlo.

*Diagrama: **Qué clase de número es.** Los complejos se separan en algebraicos sobre $\mathbb Q$ (numerables, forman un cuerpo, con grado $1,2,3,\dots$) y trascendentes (casi todos). A la derecha, cuatro fechas del siglo XIX.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-4))

> **Laboratorio interactivo: ¿Algebraico? Elige un número y busca un polinomio con coeficientes racionales que lo anule, subiendo el grado**
>
> Elige un número y hasta qué grado y qué tamaño de coeficientes enteros buscar. El laboratorio prueba todos los polinomios del tamaño elegido y dice cuál anula al número, o cuál lo deja más cerca de cero. Con $\sqrt2$, $\sqrt[3]2$ o $\sqrt2+\sqrt3$ aparece un polinomio exacto en el grado justo; con $\pi$ y $e$ nunca.
>
> Cada barra es el menor |p(α)| entre todos los polinomios de ese grado cuyos coeficientes enteros están entre −H y H. Una barra que toca el piso (10⁻¹⁵) es un polinomio que anula al número, a la precisión de la máquina. Empieza con grado 1 y súbelo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-lab-2

## El polinomio minimal de un elemento algebraico

Un número algebraico $\alpha$ tiene muchos polinomios que lo anulan, como $x^2-2$, $x^3-2x$ o $(x^2-2)(x+7)$ para $\sqrt2$. Entre todos hay uno que manda: el de menor grado.

**Teorema 11.7** (polinomio minimal). Sea $\alpha$ algebraico sobre $K$. Existe un único polinomio **mónico** $m_\alpha\in K[x]$ de grado mínimo con $m_\alpha(\alpha)=0$, llamado el **polinomio minimal** (*minimal polynomial*) de $\alpha$ sobre $K$ (si hace falta, $m_{\alpha,K}$). Además: (i) $m_\alpha$ es irreducible en $K[x]$; (ii) para todo $f\in K[x]$, $f(\alpha)=0$ si y solo si $m_\alpha\mid f$.

**Demostración · [Teorema 11.7](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-minimal).** El conjunto $I=\{f\in K[x]:f(\alpha)=0\}$ es un ideal de $K[x]$ (núcleo de evaluar en $\alpha$, que es un homomorfismo de anillos: [Definición 6.14](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-homomorfismo)) y no es cero por hipótesis. Como $K[x]$ es euclídeo ([Teorema 9.1](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclideo)), $I=(m)$ con $m$ de grado mínimo en $I$; dividiendo entre su coeficiente principal, se toma $m$ mónico, y es único porque dos mónicos de ese grado que generan el mismo ideal son asociados y mónicos, es decir, iguales. Eso es (ii). Para (i): si $m=gh$ con $g,h$ de grado menor, $0=m(\alpha)=g(\alpha)h(\alpha)$ en el cuerpo $L$, así que $g(\alpha)=0$ o $h(\alpha)=0$, lo que contradice la minimalidad del grado de $m$. $\blacksquare$

∎

**Ejemplo 11.8** (el minimal de √2 + √3). Sea $\alpha=\sqrt2+\sqrt3$. Se eliminan las raíces elevando al cuadrado: $\alpha^2=5+2\sqrt6$, luego $(\alpha^2-5)^2=24$, es decir $\alpha^4-10\alpha^2+1=0$. Ese polinomio es irreducible sobre $\mathbb Q$: no tiene raíces racionales (las posibles son $\pm1$ y $1-10+1\ne0$), y una factorización $(x^2+ax+b)(x^2+cx+d)$ con enteros (por el lema de Gauss, [Teorema 9.8](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-gauss)) exige $bd=1$, $a+c=0$ y $a(d-b)=0$; con $a=0$ sale $b+d=-10$, imposible con $b=d=\pm1$, y con $d=b$ sale $2b-a^2=-10$, es decir $a^2=12$ o $a^2=8$, tampoco. Entonces

$$
m_{\sqrt2+\sqrt3}=x^4-10x^2+1.
$$

Es el grado de $\mathbb Q(\sqrt2,\sqrt3)$, y no es casualidad: como $\sqrt2=\frac{\alpha^3-9\alpha}2$ y $\sqrt3=\frac{11\alpha-\alpha^3}2$, se tiene $\mathbb Q(\alpha)=\mathbb Q(\sqrt2,\sqrt3)$, y la sección siguiente prueba que el grado de $\mathbb Q(\alpha)$ es el del minimal. Sobre $\mathbb Q(\sqrt2)$ el mismo número tiene un minimal de grado 2, $x^2-2\sqrt2\,x-1$, porque $x^4-10x^2+1=(x^2-2\sqrt2\,x-1)(x^2+2\sqrt2\,x-1)$ allí.

El minimal **depende del cuerpo base**, y el grado también. Algunos minimales sobre $\mathbb Q$: $\sqrt2$, $x^2-2$; $\sqrt[3]2$, $x^3-2$ (irreducible por Eisenstein con $p=2$, [Teorema 9.10](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-eisenstein)); $i$, $x^2+1$; $\frac{1+\sqrt5}2$, $x^2-x-1$; $1+\sqrt[3]2$, $x^3-3x^2+3x-3$ (Eisenstein con $p=3$, y sale de $(\alpha-1)^3=2$).

*Diagrama: **Cómo se encuentra el minimal.** Se calculan las potencias $1,\alpha,\alpha^2,\dots$ como vectores en una base del cuerpo; en cuanto una potencia es combinación de las anteriores, esa relación es el polinomio minimal. Con $\alpha=\sqrt2+\sqrt3$ y base $1,\sqrt2,\sqrt3,\sqrt6$ se detiene en $\alpha^4=10\alpha^2-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-5))

> **Laboratorio interactivo: El polinomio minimal: elige α (√2 + √3, ∛2) y mira sus potencias volverse dependientes sobre Q justo en el grado del minimal**
>
> Elige un número y sube la cantidad de potencias. El laboratorio escribe $1,\alpha,\alpha^2,\dots$ como vectores en la base del cuerpo y calcula, con fracciones exactas, el rango de las potencias hasta ahí: sube de uno en uno y se detiene al llegar al grado del minimal, y la relación que aparece es el minimal.
>
> Cada fila es αʲ escrita en la base del cuerpo, con fracciones exactas. En verde, filas que aportan una dirección nueva; en naranja, la primera que ya es combinación de las anteriores: esa dependencia es el polinomio minimal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-lab-3

### Práctica (en la terminal): El polinomio minimal con SymPy

Vas a calcular con `sympy.minimal_polynomial` los minimales de varios números algebraicos sobre $\mathbb Q$ y sobre $\mathbb Q(\sqrt2)$, y a comparar el cálculo exacto con la coma flotante. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `minimal.py` dentro de `algebra-abstracta`.

```
"""Polinomios minimales con SymPy: el grado de la extensión sale del minimal.

Uso: python minimal.py
"""
from sympy import symbols, sqrt, root, minimal_polynomial, degree, factor, QQ

x = symbols("x")
numeros = [
    ("sqrt(2)", sqrt(2)),
    ("cbrt(2)", root(2, 3)),
    ("sqrt(2) + sqrt(3)", sqrt(2) + sqrt(3)),
    ("1 + cbrt(2)", 1 + root(2, 3)),
    ("cbrt(2) + cbrt(4)", root(2, 3) + root(4, 3)),
    ("sqrt(2) + cbrt(2)", sqrt(2) + root(2, 3)),
]
for nombre, a in numeros:
    m = minimal_polynomial(a, x)
    print(f"{nombre:20s} minimal: {m}   grado {degree(m, x)}")

# La torre: sobre Q(sqrt(2)) el minimal de sqrt(2) + sqrt(3) baja a grado 2
K1 = QQ.algebraic_field(sqrt(2))
a = sqrt(2) + sqrt(3)
print("sobre Q(sqrt(2)):", minimal_polynomial(a, x, domain=K1))
print("factor sobre Q(sqrt(2)):", factor(x**4 - 10*x**2 + 1, extension=sqrt(2)))

# Exacto contra coma flotante
f = lambda t: t**4 - 10*t**2 + 1
print("en coma flotante:", f(float(a)))
print("exacto:", (f(a)).expand())
```

2. Córrelo:

```
# Windows
python minimal.py

# macOS y Linux
python3 minimal.py
```

En esta máquina, la salida fue:

```
sqrt(2)              minimal: x**2 - 2   grado 2
cbrt(2)              minimal: x**3 - 2   grado 3
sqrt(2) + sqrt(3)    minimal: x**4 - 10*x**2 + 1   grado 4
1 + cbrt(2)          minimal: x**3 - 3*x**2 + 3*x - 3   grado 3
cbrt(2) + cbrt(4)    minimal: x**3 - 6*x - 6   grado 3
sqrt(2) + cbrt(2)    minimal: x**6 - 6*x**4 - 4*x**3 + 12*x**2 - 24*x - 4   grado 6
sobre Q(sqrt(2)): x**2 - 2*sqrt(2)*x - 1
factor sobre Q(sqrt(2)): (x**2 - 2*sqrt(2)*x - 1)*(x**2 + 2*sqrt(2)*x - 1)
en coma flotante: 1.4210854715202004e-14
exacto: 0
```

**Qué observar:** el minimal de $\sqrt2+\sqrt3$ tiene grado 4, igual al grado de $\mathbb Q(\sqrt2,\sqrt3)$ (la base $1,\sqrt2,\sqrt3,\sqrt6$ tiene cuatro elementos). Sobre $\mathbb Q(\sqrt2)$ el mismo número baja a grado 2, porque ese cuerpo ya tiene a $\sqrt2$ y falta solo $\sqrt3$. $\sqrt2+\sqrt[3]2$ tiene grado 6, el producto de $2$ y $3$, y $\sqrt[3]2+\sqrt[3]4$ queda en grado 3 porque no sale de $\mathbb Q(\sqrt[3]2)$. Y al evaluar el polinomio en la aproximación decimal de $\sqrt2+\sqrt3$ da $1{,}4\times10^{-14}$, no $0$; exacto da $0$. Ese contraste entre lo exacto y lo aproximado es lo que se gana al representar $\mathbb Q(\alpha)$ con su minimal.

## Extensiones simples: Q(√2), Q(∛2), Q(i)

Agregar un solo número algebraico a $K$ da una **extensión simple** (*simple extension*) $K(\alpha)$. Su aspecto es totalmente determinado por el minimal.

**Teorema 11.9** (K(α) ≅ K[x]/(m)). Sea $\alpha$ algebraico sobre $K$ con minimal $m_\alpha$ de grado $n$. Entonces

$$
K(\alpha)=K[\alpha]=\{c_0+c_1\alpha+\cdots+c_{n-1}\alpha^{n-1}:c_i\in K\},
$$

la evaluación $x\mapsto\alpha$ induce un isomorfismo $K[x]/(m_\alpha)\cong K(\alpha)$, y $1,\alpha,\dots,\alpha^{n-1}$ es una base de $K(\alpha)$ sobre $K$: $[K(\alpha):K]=\deg m_\alpha$.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple).** Sea $\operatorname{ev}\colon K[x]\to L$, $f\mapsto f(\alpha)$. Su imagen es $K[\alpha]$ y su núcleo es $(m_\alpha)$ por [Teorema 11.7](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-minimal); por el teorema de isomorfismo ([Definición 6.14](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-homomorfismo)), $K[x]/(m_\alpha)\cong K[\alpha]$. Como $m_\alpha$ es irreducible, $K[x]/(m_\alpha)$ es un cuerpo ([Teorema 9.15](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-cociente-cuerpo)), de modo que $K[\alpha]$ es un cuerpo que contiene a $K$ y a $\alpha$; contiene entonces a $K(\alpha)$, y la otra inclusión es obvia: $K[\alpha]\subseteq K(\alpha)$. Finalmente, por la división con resto, cada clase de $K[x]/(m_\alpha)$ tiene un único representante de grado menor que $n$, que son las combinaciones de $1,x,\dots,x^{n-1}$; es decir, $1,\alpha,\dots,\alpha^{n-1}$ generan $K[\alpha]$ y son independientes. $\blacksquare$

∎

*Diagrama: **Dos maneras de ver el mismo cuerpo.** La evaluación $f\mapsto f(\alpha)$ lleva $K[x]$ sobre $K[\alpha]$ y tiene núcleo $(m_\alpha)$: el cociente por ese ideal, que es un cuerpo porque $m_\alpha$ es irreducible, es $K(\alpha)$. Desde el cociente se llega a $K(\alpha)$ con un isomorfismo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-6))

**Corolario 11.10** (algebraico equivale a finito). $\alpha$ es algebraico sobre $K$ si y solo si $[K(\alpha):K]<\infty$, y entonces $[K(\alpha):K]=\deg m_\alpha$. Si $\alpha$ es trascendente, $K(\alpha)\cong K(x)$ y el grado es infinito.

**Corolario 11.11** (los algebraicos forman un cuerpo). Si $\alpha,\beta\in L$ son algebraicos sobre $K$, también lo son $\alpha\pm\beta$, $\alpha\beta$ y, si $\beta\ne0$, $\alpha/\beta$. En particular los números algebraicos (sobre $\mathbb Q$) forman un subcuerpo de $\mathbb C$.

**Demostración · [Corolario 11.11](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-algebraicos-cuerpo).** $\beta$ es algebraico sobre $K$ y por tanto sobre $K(\alpha)$ (el minimal de $\beta$ sobre $K$ sigue anulándolo). Por [Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple) y la ley de la torre ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)), $[K(\alpha,\beta):K]=[K(\alpha)(\beta):K(\alpha)]\,[K(\alpha):K]$ es finito. Entonces $K(\alpha,\beta)$ es una extensión finita de $K$ y por [Proposición 11.6](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-finita-algebraica) todos sus elementos, incluidos $\alpha\pm\beta$, $\alpha\beta$ y $\alpha/\beta$, son algebraicos. $\blacksquare$

∎

Tres cuerpos muy concretos:

- $\mathbb Q(\sqrt2)=\{a+b\sqrt2\}$, de base $1,\sqrt2$. Para dividir se racionaliza: $(a+b\sqrt2)^{-1}=\dfrac{a-b\sqrt2}{a^2-2b^2}$, y el denominador es $\ne0$ porque $\sqrt2$ es irracional.
- $\mathbb Q(i)=\{a+bi\}\cong\mathbb Q[x]/(x^2+1)$, de base $1,i$: es la misma construcción que $\mathbb C\cong\mathbb R[x]/(x^2+1)$ de [Teorema 9.17](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-complejos), con $\mathbb Q$ en lugar de $\mathbb R$.
- $\mathbb Q(\sqrt[3]2)$, de base $1,t,t^2$ con $t=\sqrt[3]2$, es decir, $\{a+bt+ct^2\}$. Se multiplica con la regla $t^3=2$: $(1+t)(1-t+t^2)=1+t^3=3$, y entonces $(1+t)^{-1}=\tfrac13(1-t+t^2)$. Es un cuerpo de grado 3 que **no** contiene a $\sqrt2$ ni a las otras raíces de $x^3-2$.

Las tres raíces de $x^3-2$ en $\mathbb C$ ($\sqrt[3]2$, $\omega\sqrt[3]2$ y $\omega^2\sqrt[3]2$, con $\omega=\tfrac{-1+i\sqrt3}2$, raíz de $x^2+x+1$, el mismo polinomio que da $\mathrm{GF}(4)$ en el [capítulo 12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html)) tienen el **mismo** minimal, así que los tres cuerpos que generan son isomorfos a $\mathbb Q[x]/(x^3-2)$ aunque son tres subcuerpos distintos de $\mathbb C$: solo uno es real. Un isomorfismo entre ellos no es la identidad; eso será la clave del capítulo 14.

> **Laboratorio interactivo: Q(∛2) por dentro: multiplica elementos a + b∛2 + c∛4 y mira cómo el resultado vuelve siempre a esa forma**
>
> Escribe dos elementos $a+bt+ct^2$ con $t=\sqrt[3]2$. El laboratorio dibuja la tabla de los nueve productos $t^i\cdot t^j$, marca los que pasan de $t^3$ y se reducen con $t^3=2$, y da el resultado en la misma forma; comprueba con valores decimales y calcula el inverso.
>
> t = ∛2, con t³ = 2. Cada casilla es (coeficiente de u)·(coeficiente de v)·tⁱ⁺ʲ. Si i + j ≥ 3, el producto se pliega con t³ = 2 (casillas punteadas) y vuelve a caer en 1, t o t²: por eso el resultado siempre tiene la forma a + b·t + c·t².
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-lab-4

> **En la práctica.** **Números algebraicos en el software.** SymPy y PARI/GP representan un número algebraico $\alpha$ con su polinomio minimal, y calculan en $\mathbb Q(\alpha)$ con los vectores de coordenadas respecto de $1,\alpha,\dots,\alpha^{n-1}$: la misma tabla de la ley de la torre. `minimal_polynomial` y `QQ.algebraic_field` en SymPy, y `nfinit` y `polredabs` en PARI/GP, trabajan así. La ventaja es la exactitud: el cálculo da $0$ donde la coma flotante da $10^{-14}$. Es la base de los sistemas de álgebra computacional y de la aritmética que usan la geometría algebraica y la teoría de números algorítmica.

## El cuerpo de descomposición de un polinomio: existencia y unicidad

Un polinomio puede no tener raíces en $K$ (como $x^2+1$ sobre $\mathbb R$). La pregunta natural es: ¿cuál es el cuerpo más chico en el que sí se parte por completo?

**Definición 11.12** (cuerpo de descomposición). Sea $f\in K[x]$ no constante. Una extensión $L$ de $K$ es un **cuerpo de descomposición** (*splitting field*) de $f$ sobre $K$ si (i) $f$ se factoriza en factores lineales en $L[x]$, $f=c(x-\alpha_1)\cdots(x-\alpha_n)$, y (ii) $L=K(\alpha_1,\dots,\alpha_n)$: $L$ se genera con las raíces, y no tiene nada de más.

Ejemplos: el de $x^2+1$ sobre $\mathbb R$ es $\mathbb C=\mathbb R(i)$; el de $x^2-2$ sobre $\mathbb Q$ es $\mathbb Q(\sqrt2)$, porque la otra raíz es $-\sqrt2$; el de $x^4+1$ sobre $\mathbb Q$ es $\mathbb Q(\zeta_8)=\mathbb Q(i,\sqrt2)$, con $\zeta_8=\frac{1+i}{\sqrt2}$, de grado 4. El interesante es $x^3-2$: sus raíces son $\sqrt[3]2$, $\omega\sqrt[3]2$ y $\omega^2\sqrt[3]2$, y el cuerpo de descomposición es $\mathbb Q(\sqrt[3]2,\omega)$. El grado es $[\mathbb Q(\sqrt[3]2):\mathbb Q]=3$ por [Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple), y $\omega\notin\mathbb Q(\sqrt[3]2)\subset\mathbb R$ con $\omega$ raíz de $x^2+x+1$ de grado 2, así que $[\mathbb Q(\sqrt[3]2,\omega):\mathbb Q(\sqrt[3]2)]=2$. Por la torre, el grado total es $3\cdot2=6$.

*Diagrama: **El cuerpo de descomposición de $x^3-2$.** A la izquierda, las tres raíces en el plano complejo, vértices de un triángulo equilátero de radio $\sqrt[3]2$. A la derecha, la torre $\mathbb Q\subset\mathbb Q(\sqrt[3]2)\subset\mathbb Q(\sqrt[3]2,\omega)$ de grados 3 y 2, con grado total 6.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-7))

**Teorema 11.13** (existencia). Todo polinomio no constante $f\in K[x]$ tiene un cuerpo de descomposición sobre $K$, de grado a lo sumo $(\deg f)!$ sobre $K$.

**Demostración · [Teorema 11.13](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-existe-descomposicion).** Por inducción sobre $n=\deg f$. Si $n=1$, $K$ mismo lo es. Si $n\ge2$, se toma un factor irreducible $p$ de $f$ en $K[x]$ (existe, [Corolario 9.3](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-dip-dfu)) y se forma $K_1=K[x]/(p)$, que es un cuerpo por [Teorema 9.15](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-cociente-cuerpo) y contiene a $K$; la clase $\bar x=\alpha_1$ cumple $p(\alpha_1)=0$, así que $f$ tiene la raíz $\alpha_1$ en $K_1$ y $f=(x-\alpha_1)g$ con $g\in K_1[x]$ de grado $n-1$. Por hipótesis de inducción, $g$ tiene un cuerpo de descomposición $L$ sobre $K_1$, generado sobre $K_1$ por las raíces de $g$; entonces $f$ se parte en $L$ y $L=K_1(\alpha_2,\dots,\alpha_n)=K(\alpha_1,\dots,\alpha_n)$. El grado: $[K_1:K]=\deg p\le n$ y $[L:K_1]\le(n-1)!$, y se aplica la ley de la torre. $\blacksquare$

∎

La unicidad usa un lema que dice que cada raíz de un irreducible es «igual» a las demás desde el punto de vista del álgebra.

**Lema 11.14** (extender un isomorfismo a una raíz). Sea $\sigma\colon K\to K'$ un isomorfismo de cuerpos, $p\in K[x]$ irreducible y $\sigma(p)\in K'[x]$ el polinomio con los coeficientes transformados. Si $\alpha$ es una raíz de $p$ (en alguna extensión de $K$) y $\beta$ es una raíz de $\sigma(p)$ (en alguna extensión de $K'$), existe un isomorfismo $\tilde\sigma\colon K(\alpha)\to K'(\beta)$ con $\tilde\sigma|_K=\sigma$ y $\tilde\sigma(\alpha)=\beta$.

**Demostración · [Lema 11.14](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-extension-iso).** $\sigma$ induce un isomorfismo de anillos $K[x]\to K'[x]$ que lleva $p$ a $\sigma(p)$ y por tanto el ideal $(p)$ en $(\sigma(p))$, y da $K[x]/(p)\cong K'[x]/(\sigma(p))$. Como $p$ es irreducible, es el minimal de $\alpha$ salvo un escalar, y lo mismo $\sigma(p)$ con $\beta$; por [Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple), $K(\alpha)\cong K[x]/(p)$ y $K'(\beta)\cong K'[x]/(\sigma(p))$. Componiendo los tres isomorfismos, que mandan $\alpha\mapsto\bar x\mapsto\bar x\mapsto\beta$, se obtiene $\tilde\sigma$. $\blacksquare$

∎

**Teorema 11.15** (unicidad del cuerpo de descomposición). Sean $\sigma\colon K\to K'$ un isomorfismo, $f\in K[x]$ no constante, $L$ un cuerpo de descomposición de $f$ sobre $K$ y $L'$ uno de $\sigma(f)$ sobre $K'$. Entonces $\sigma$ se extiende a un isomorfismo $L\to L'$. En particular, dos cuerpos de descomposición de $f$ sobre $K$ son isomorfos mediante un isomorfismo que fija $K$.

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-unicidad).** Por inducción sobre $[L:K]$ (finito por la existencia). Si $[L:K]=1$, $f$ ya se parte en $K$, $L=K$, y $\sigma(f)$ se parte en $K'$, que es $L'$. Si $[L:K]>1$, alguna raíz de $f$ no está en $K$; sea $p$ un factor irreducible de $f$ en $K[x]$ con una raíz $\alpha\in L$, $\alpha\notin K$ (así $\deg p>1$). Como $\sigma(p)$ divide a $\sigma(f)$, que se parte en $L'$, existe una raíz $\beta\in L'$ de $\sigma(p)$. Por [Lema 11.14](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-extension-iso) hay un isomorfismo $\tilde\sigma\colon K(\alpha)\to K'(\beta)$ que extiende a $\sigma$. Ahora $L$ es un cuerpo de descomposición de $f$ sobre $K(\alpha)$ y $L'$ lo es de $\sigma(f)$ sobre $K'(\beta)$, y $[L:K(\alpha)]<[L:K]$ porque $\alpha\notin K$; la hipótesis de inducción extiende $\tilde\sigma$ a $L\to L'$. $\blacksquare$

∎

*Diagrama: **La unicidad por pasos.** Se parte de $\sigma\colon K\to K'$. Cada vez se agrega una raíz $\alpha$ a un lado y la raíz correspondiente $\beta$ al otro, y el isomorfismo se extiende a $K(\alpha)\to K'(\beta)$, y así hasta los cuerpos de descomposición $L\to L'$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-8))

Una advertencia: el isomorfismo $L\to L'$ **no es único**. Para $x^3-2$ sobre $\mathbb Q$ hay seis isomorfismos del cuerpo de descomposición en sí mismo, tantos como el grado: tres elecciones para la imagen de $\sqrt[3]2$ y dos para la de $\omega$. Contarlos y ordenarlos es el grupo de Galois del capítulo 14.

## Característica de un cuerpo

Un cuerpo se puede tocar desde el 1: se suma $1+1+1+\cdots$ y se ve qué pasa. En $\mathbb Q$ nunca se vuelve a $0$. Pero en $\mathbb Z/5\mathbb Z$, tras cinco unos, sí.

**Definición 11.16** (característica). La **característica** (*characteristic*) $\operatorname{car}(K)$ de un cuerpo $K$ es el menor entero $n\ge1$ con $\underbrace{1+\cdots+1}_{n}=n\cdot1=0$, y es $0$ si ningún $n\ge1$ lo cumple.

**Teorema 11.17** (la característica es 0 o prima). La característica de un cuerpo es $0$ o un número primo $p$. En el primer caso $K$ contiene una copia de $\mathbb Q$; en el segundo, una de $\mathbb F_p=\mathbb Z/p\mathbb Z$, y en ese caso $p\cdot a=0$ para todo $a\in K$.

**Demostración · [Teorema 11.17](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-car-primo).** Si $n=ab$ con $1<a,b<n$ y $n\cdot1=0$, entonces $(a\cdot1)(b\cdot1)=n\cdot1=0$ y, como $K$ no tiene divisores de cero ([Definición 6.4](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-divisor-cero)), $a\cdot1=0$ o $b\cdot1=0$, contra la minimalidad de $n$. Luego $n$ es primo (o $0$). El homomorfismo $\mathbb Z\to K$, $m\mapsto m\cdot1$, tiene núcleo $(n)$, y su imagen es $\cong\mathbb Z/n\mathbb Z$: es $\mathbb F_p$ si $n=p$. Si $n=0$ la imagen es una copia de $\mathbb Z$ dentro del cuerpo, y como $K$ contiene los inversos de sus elementos no nulos, por la propiedad universal ([Teorema 7.5](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-universal)) también contiene una copia de $\mathbb Q=\operatorname{Frac}(\mathbb Z)$. Por último, $p\cdot a=(p\cdot1)a=0$. $\blacksquare$

∎

Con esto cada cuerpo tiene un **subcuerpo primo** (*prime subfield*), el más chico: $\mathbb Q$ si $\operatorname{car}=0$ y $\mathbb F_p$ si $\operatorname{car}=p$. $\mathbb Q$, $\mathbb R$ y $\mathbb C$ tienen característica $0$, igual que $\mathbb Q(\sqrt2)$; $\mathbb Z/p\mathbb Z$ tiene característica $p$. Pero «característica $p$» no quiere decir «finito»: $\mathbb F_p(x)$, las funciones racionales sobre $\mathbb F_p$ ([Definición 7.7](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-racionales)), es infinito y de característica $p$. Y el cuerpo de $4$ elementos del capítulo 12, $\mathrm{GF}(4)$, tiene característica $2$ aunque tenga cuatro elementos: hay $1+1=0$, no $1+1+1+1=0$ como primer cero. Un anillo no es cuerpo si su «característica» es distinta de $0$ y compuesta: en $\mathbb Z/12\mathbb Z$ el primer cero es $12\cdot1$, y $2\cdot6=0$ con $2,6\ne0$ muestra los divisores de cero.

*Diagrama: **Cuatro cuerpos de un vistazo.** $\mathbb Q$, $\mathbb F_p$, $\mathbb F_p(x)$ y $\mathrm{GF}(4)$: cuántos elementos tienen, su característica y su subcuerpo primo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-diagrama-9))

> **Laboratorio interactivo: La característica: suma 1 + 1 + … en Z/pZ, en Q y en GF(4) y mira si alguna vez da 0**
>
> Elige un cuerpo (o un anillo que no lo es, como $\mathbb Z/12\mathbb Z$) y suma $1$ repetidas veces. Los valores que va tomando $n\cdot1$ se dibujan en un anillo; el primer $n$ que da $0$ es la característica. En $\mathbb Q$ nunca ocurre, y en $\mathbb Z/12\mathbb Z$ ocurre en un número que no es primo, y la lectura enseña los divisores de cero.
>
> Se suma el elemento n veces: 1 + 1 + … + 1. Con la rueda se ve cómo se vuelve a 0 después de p sumandos en ℤ/pℤ; en ℚ la suma se aleja y nunca vuelve. El primer n ≥ 1 con n·1 = 0 es la característica.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#11-lab-5

## Ejercicios

**Ejercicio 11.1** ★☆☆. Da una base de $\mathbb Q(\sqrt5)$ sobre $\mathbb Q$ y calcula $(2+\sqrt5)^{-1}$ en la forma $a+b\sqrt5$.

**Pista.** Multiplica numerador y denominador por el conjugado, $2-\sqrt5$.

**Solución.** Base $1,\sqrt5$ (grado 2). $(2+\sqrt5)(2-\sqrt5)=4-5=-1$, así que $(2+\sqrt5)^{-1}=\dfrac{2-\sqrt5}{-1}=-2+\sqrt5$. Se comprueba: $(2+\sqrt5)(-2+\sqrt5)=-4+5=1$.

**Ejercicio 11.2** ★☆☆. Halla el polinomio minimal de $1+\sqrt2$ sobre $\mathbb Q$ y el grado de $\mathbb Q(1+\sqrt2)$. ¿Qué cuerpo es?

**Pista.** Despeja $\sqrt2=\alpha-1$ y eleva al cuadrado.

**Solución.** $(\alpha-1)^2=2$ da $\alpha^2-2\alpha-1=0$. No tiene raíces racionales (sería $\sqrt2\in\mathbb Q$), así que es irreducible y $m_\alpha=x^2-2x-1$, de grado 2. Como $\sqrt2=\alpha-1\in\mathbb Q(\alpha)$ y $\alpha=1+\sqrt2\in\mathbb Q(\sqrt2)$, $\mathbb Q(1+\sqrt2)=\mathbb Q(\sqrt2)$.

**Ejercicio 11.3** ★★☆. Demuestra que $\sqrt2\notin\mathbb Q(\sqrt[3]2)$ y que $\sqrt[3]2\notin\mathbb Q(\sqrt2)$ usando la ley de la torre.

**Pista.** Si $\sqrt2\in\mathbb Q(\sqrt[3]2)$, entonces $\mathbb Q\subseteq\mathbb Q(\sqrt2)\subseteq\mathbb Q(\sqrt[3]2)$. Mira los grados.

**Solución.** $[\mathbb Q(\sqrt[3]2):\mathbb Q]=3$ por [Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple) ($x^3-2$ es irreducible, Eisenstein con $p=2$). Si $\sqrt2\in\mathbb Q(\sqrt[3]2)$, entonces $[\mathbb Q(\sqrt2):\mathbb Q]=2$ dividiría a $3$ ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)): imposible. Igualmente, si $\sqrt[3]2\in\mathbb Q(\sqrt2)$, $3$ dividiría a $[\mathbb Q(\sqrt2):\mathbb Q]=2$. Falso.

**Ejercicio 11.4** ★★☆. Sea $s=\sqrt[4]2$ (la raíz real positiva). Demuestra que $[\mathbb Q(s):\mathbb Q]=4$ y que $\mathbb Q\subset\mathbb Q(\sqrt2)\subset\mathbb Q(s)$ es una torre con grados $2$ y $2$.

**Pista.** $x^4-2$ es de Eisenstein. Y $\sqrt2=s^2$.

**Solución.** $x^4-2$ es irreducible por Eisenstein con $p=2$, así que $m_s=x^4-2$ y $[\mathbb Q(s):\mathbb Q]=4$. Como $s^2=\sqrt2$, $\mathbb Q(\sqrt2)\subseteq\mathbb Q(s)$, y $[\mathbb Q(\sqrt2):\mathbb Q]=2$. Por la torre, $[\mathbb Q(s):\mathbb Q(\sqrt2)]=4/2=2$ (es el polinomio $x^2-\sqrt2$). Una base de $\mathbb Q(s)$ sobre $\mathbb Q$ es $1,s,s^2,s^3$.

**Ejercicio 11.5** ★★☆. Sea $\alpha=1+\sqrt[3]2$. Halla su minimal sobre $\mathbb Q$ y calcula $\alpha^{-1}$ como combinación de $1,t,t^2$ con $t=\sqrt[3]2$.

**Pista.** $(\alpha-1)^3=2$. Para el inverso, $1+t$ y $1-t+t^2$.

**Solución.** $(\alpha-1)^3=2$ se expande a $\alpha^3-3\alpha^2+3\alpha-3=0$, irreducible por Eisenstein con $p=3$: $m_\alpha=x^3-3x^2+3x-3$. Como $(1+t)(1-t+t^2)=1+t^3=3$, el inverso es $\alpha^{-1}=\tfrac13-\tfrac13t+\tfrac13t^2$.

**Ejercicio 11.6** ★★☆. Halla el cuerpo de descomposición de $x^4-4$ sobre $\mathbb Q$ y su grado.

**Pista.** $x^4-4=(x^2-2)(x^2+2)$. Las raíces son $\pm\sqrt2$ y $\pm i\sqrt2$.

**Solución.** Las raíces son $\pm\sqrt2,\ \pm i\sqrt2$. El cuerpo generado es $\mathbb Q(\sqrt2,i\sqrt2)=\mathbb Q(\sqrt2,i)$ (de $i\sqrt2$ y $\sqrt2$ sale $i$). $[\mathbb Q(\sqrt2):\mathbb Q]=2$ y $i\notin\mathbb Q(\sqrt2)\subset\mathbb R$, con $i$ raíz de $x^2+1$: $[\mathbb Q(\sqrt2,i):\mathbb Q(\sqrt2)]=2$. Grado total $4$, con base $1,\sqrt2,i,i\sqrt2$.

**Ejercicio 11.7** ★★★. Demuestra que si $[L:K]$ es primo, entonces $L=K(\alpha)$ para todo $\alpha\in L\setminus K$.

**Pista.** $K\subseteq K(\alpha)\subseteq L$. ¿Qué grados puede tener $K(\alpha)$ sobre $K$?

**Solución.** Por la ley de la torre ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)), $[K(\alpha):K]$ divide a $[L:K]=p$, primo, así que es $1$ o $p$. No puede ser $1$ porque $\alpha\notin K$. Luego $[K(\alpha):K]=p=[L:K]$ y $[L:K(\alpha)]=1$, o sea $L=K(\alpha)$.

**Ejercicio 11.8** ★★★. Sea $\alpha$ algebraico sobre $K$ de **grado impar**. Demuestra que $K(\alpha^2)=K(\alpha)$.

**Pista.** $\alpha$ es raíz de $x^2-\alpha^2\in K(\alpha^2)[x]$. ¿Qué grados puede tener $K(\alpha)$ sobre $K(\alpha^2)$, y cómo se relaciona con $[K(\alpha):K]$?

**Solución.** $K\subseteq K(\alpha^2)\subseteq K(\alpha)$ y $[K(\alpha):K]=n$ es impar. Como $\alpha$ anula $x^2-\alpha^2\in K(\alpha^2)[x]$, su grado sobre $K(\alpha^2)$ es $\le2$, y por [Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple) $[K(\alpha):K(\alpha^2)]\in\{1,2\}$. Por la ley de la torre, $n=[K(\alpha):K(\alpha^2)]\cdot[K(\alpha^2):K]$; como $n$ es impar, el primer factor no puede ser $2$. Entonces es $1$ y $K(\alpha)=K(\alpha^2)$.

## Con la IA

### Prompt para la IA: Revisa mi cálculo de un grado

```
Te pego el cálculo de $[\mathbb Q(\sqrt2,\sqrt[3]2):\mathbb Q]$ que hice con la ley de la torre. No me des la respuesta: dime en qué paso uso que un polinomio es irreducible sobre el cuerpo intermedio y no solo sobre $\mathbb Q$, y si ahí justifico bien por qué no baja el grado.
```

### Prompt para la IA: Ejercicios de minimales

```
Dame cinco números algebraicos expresados con raíces (como $\sqrt3+\sqrt5$ o $\sqrt[3]{2}+1$). Yo te propongo su polinomio minimal y su grado, tú me dices si es correcto y, si no, me preguntas cómo comprobé que mi polinomio es irreducible, sin darme el correcto de entrada.
```

## La idea clave

Los grados de las extensiones se multiplican en una torre, porque son dimensiones.

Un número algebraico $\alpha$ da un cuerpo $K(\alpha)\cong K[x]/(m_\alpha)$ cuyo grado es el grado del polinomio minimal, y un polinomio siempre tiene un cuerpo, único salvo isomorfismo, donde se parte en factores lineales.

## Pruébate

### Pruébate

- **¿Qué es el grado $[L:K]$ de una extensión?**
  Respuesta: La dimensión de $L$ como espacio vectorial sobre $K$.
- **¿Qué dice la ley de la torre y cuándo se aplica?**
  Respuesta: $[M:K]=[M:L][L:K]$ para $K\subseteq L\subseteq M$, y las bases se multiplican; sirve para calcular grados y para descartar cuerpos intermedios, porque el grado intermedio divide al total.
- **¿Cuál es el polinomio minimal de $\sqrt2+\sqrt3$ sobre $\mathbb Q$ y qué grado tiene $\mathbb Q(\sqrt2,\sqrt3)$?**
  Respuesta: $x^4-10x^2+1$, de grado 4; es $[\mathbb Q(\sqrt2,\sqrt3):\mathbb Q]=4$ con base $1,\sqrt2,\sqrt3,\sqrt6$.
- **¿Qué significa que $\alpha$ sea trascendente sobre $K$?**
  Respuesta: Que no es raíz de ningún polinomio no nulo de $K[x]$; entonces $K(\alpha)\cong K(x)$ y la extensión es infinita. Por ejemplo $\pi$ y $e$ sobre $\mathbb Q$.
- **¿Cuántos elementos tiene una base de $\mathbb Q(\sqrt[3]2)$ y cuál es?**
  Respuesta: Tres: $1,\sqrt[3]2,\sqrt[3]4$, porque el minimal $x^3-2$ tiene grado 3.
- **¿Cuál es el cuerpo de descomposición de $x^3-2$ sobre $\mathbb Q$ y de qué grado?**
  Respuesta: $\mathbb Q(\sqrt[3]2,\omega)$, de grado $3\cdot2=6$.
- **¿Por qué la característica de un cuerpo es $0$ o prima?**
  Respuesta: Si $n=ab$ fuera el primer $n$ con $n\cdot1=0$, $(a\cdot1)(b\cdot1)=0$ daría un divisor de cero, y un cuerpo no los tiene.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra que $e$ es trascendente?
   Pista: busca «Hermite proof e transcendental» y «Hurwitz proof of the transcendence of e».
2. ¿Qué dice el teorema del elemento primitivo y por qué toda extensión finita separable es simple?
   Pista: busca «primitive element theorem separable extension».
3. ¿Qué es una clausura algebraica y por qué $\mathbb C$ lo es de $\mathbb R$?
   Pista: busca «algebraic closure existence Zorn» y «fundamental theorem of algebra».
4. ¿Por qué los cuerpos de característica $p$ tienen el homomorfismo de Frobenius $a\mapsto a^p$?
   Pista: busca «Frobenius endomorphism characteristic p binomial coefficients divisible by p».
5. ¿Qué es un número algebraico entero y cómo se relaciona con el minimal?
   Pista: busca «algebraic integer minimal polynomial monic integer coefficients».

## Para saber más

### Para saber más

- [Field extension](https://en.wikipedia.org/wiki/Field_extension) · definiciones, grado y ley de la torre, en inglés
- [Minimal polynomial (field theory)](https://en.wikipedia.org/wiki/Minimal_polynomial_(field_theory)) · el minimal y sus propiedades, en inglés
- [Splitting field](https://en.wikipedia.org/wiki/Splitting_field) · existencia y unicidad, en inglés
- [Transcendental number](https://en.wikipedia.org/wiki/Transcendental_number) · Liouville, Hermite, Lindemann y Cantor, en inglés
- [minimal_polynomial de SymPy](https://docs.sympy.org/latest/modules/polys/reference.html#sympy.polys.numberfields.minpoly.minimal_polynomial) · la función de la práctica, en inglés
- [PARI/GP](https://pari.math.u-bordeaux.fr/) · sistema de teoría de números con cuerpos numéricos, en inglés
