---
titulo: "Homomorfismos e isomorfismos"
curso: "Álgebra abstracta"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/mate-algebra/03-homomorfismos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Homomorfismos e isomorfismos

*¿Cuándo dos grupos son «el mismo» aunque sus elementos tengan otros nombres? Las funciones que respetan la operación lo deciden: el logaritmo vuelve productos en sumas, un reloj de doce horas se pliega sobre uno de cuatro, el determinante convierte matrices en números. Este capítulo estudia esas funciones, demuestra que su núcleo siempre es normal y que el cociente por el núcleo reproduce la imagen (el primer teorema de isomorfismo), y termina de clasificar los grupos más sencillos: los cíclicos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/03-homomorfismos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Homomorfismos: funciones que respetan la operación

Dos fotografías antes de la definición. Con logaritmos, multiplicar y luego mirar el logaritmo da lo mismo que mirar los logaritmos y sumarlos: $\log(ab)=\log a+\log b$. Con relojes, sumar horas en un reloj de $12$ y luego leer solo el reloj de $4$ (el resto al dividir entre $4$) da lo mismo que leer los dos sumandos en el reloj de $4$ y sumar allí. En ambos casos una función **respeta la operación**: da igual operar antes o después de traducir.

*Diagrama: **Operar antes o después de traducir.** Un homomorfismo $f$ hace que los dos caminos del cuadrado lleguen al mismo lugar: multiplicar en $G$ y traducir, o traducir y multiplicar en $H$. Abajo, el ejemplo del logaritmo; a la derecha, el de los relojes.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-1))

**Definición 3.1** (homomorfismo). Sean $G$ y $H$ grupos. Un **homomorfismo** (*homomorphism*) es una función $f\colon G\to H$ tal que $f(ab)=f(a)f(b)$ para todos $a,b\in G$. En notación aditiva: $f(a+b)=f(a)+f(b)$.

**Ejemplo 3.2** (homomorfismos y no homomorfismos). Son homomorfismos: $\mathbb Z/12\mathbb Z\to\mathbb Z/4\mathbb Z$, $x\mapsto x\bmod4$ (está bien definida porque $4\mid12$: dos representantes de una clase mod $12$ difieren en un múltiplo de $12$, también de $4$); $\mathbb Z\to\mathbb Z/n\mathbb Z$, $k\mapsto k\bmod n$; $\exp\colon(\mathbb R,+)\to(\mathbb R_{>0},\cdot)$; $\det\colon GL_2(\mathbb R)\to\mathbb R^\times$, porque $\det(AB)=\det A\det B$; y la función constante $e$.

No lo son: $x\mapsto x+1$ en $\mathbb Z$ (manda $0$ a $1$); $x\mapsto x^2$ de $(\mathbb Z,+)$ en sí mismo, pues $(1+1)^2=4\ne1+1$; y $x\mapsto x\bmod5$ desde $\mathbb Z/12\mathbb Z$, que ni siquiera está bien definida: $0$ y $12$ son la misma clase y sus restos mod $5$ son $0$ y $2$.

**Proposición 3.3** (lo que hereda un homomorfismo). Sea $f\colon G\to H$ un homomorfismo. Entonces $f(e)=e$, $f(a^{-1})=f(a)^{-1}$ y $f(a^k)=f(a)^k$. La composición de homomorfismos es un homomorfismo; la imagen de un subgrupo es un subgrupo; y $\operatorname{ord}(f(a))$ divide a $\operatorname{ord}(a)$.

**Demostración · [Proposición 3.3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-propiedades).** De $f(e)=f(ee)=f(e)f(e)$ se cancela $f(e)$ ([Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias)) y queda $f(e)=e$. Luego $f(a)f(a^{-1})=f(aa^{-1})=e$, así que $f(a^{-1})=f(a)^{-1}$; las potencias salen por inducción. Si $a^m=e$ entonces $f(a)^m=f(a^m)=e$, y el orden de $f(a)$ divide a $m$. La composición y la imagen de un subgrupo $K$ se comprueban con el criterio $xy^{-1}\in K$ ([Teorema 1.10](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-criterio)): $f(a)f(b)^{-1}=f(ab^{-1})$.

∎

Un hecho que conviene tener a mano: un homomorfismo desde un grupo cíclico queda determinado por la imagen del generador, y esa imagen no puede ser cualquiera.

**Proposición 3.4** (homomorfismos desde Z/n). Sea $H$ un grupo y $n\ge1$. Para cada $h\in H$ con $h^n=e$ existe un único homomorfismo $f\colon\mathbb Z/n\mathbb Z\to H$ con $f(1)=h$, a saber $f(x)=h^x$; y todo homomorfismo es de esa forma.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-desde-ciclico).** Si $f(1)=h$, entonces $f(x)=f(1+\dots+1)=h^x$ y además $h^n=f(n)=f(0)=e$: eso fuerza la forma y la condición. Recíprocamente, si $h^n=e$, $x\mapsto h^x$ no depende del representante de $x$ módulo $n$ (cambiar $x$ por $x+n$ multiplica por $h^n=e$) y cumple $h^{x+y}=h^xh^y$.

∎

Con esto, a $\mathbb Z/4\mathbb Z$ hay cuatro homomorfismos desde $\mathbb Z/12\mathbb Z$ (en aditivo, $12k=0$ vale para todo $k$) y a $\mathbb Z/5\mathbb Z$ solo el trivial ($12k\equiv0\bmod5$ obliga $k=0$).

*Diagrama: **Plegar el reloj de 12 sobre el de 4.** Cada hora $x$ va al resto de $x$ entre 4. Los colores muestran las cuatro fibras (*fibers*: los elementos que van al mismo punto): $\{0,4,8\}$, $\{1,5,9\}$, $\{2,6,10\}$ y $\{3,7,11\}$. Sumar $5+9=14\equiv2$ en el reloj grande y leer: $2$; leer primero ($1$ y $1$) y sumar: $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-2))

> **Laboratorio interactivo: ¿Respeta la operación? Define una función de $\mathbb Z/12\mathbb Z$ en $\mathbb Z/4\mathbb Z$ y prueba pares**
>
> Elige una regla (o llena la tabla a mano) y un par $a,b$. El laboratorio compara $f(a+b)$ con $f(a)+f(b)$, marca en la cuadrícula de las $144$ parejas las que fallan y señala la primera.
>
> Cambia la regla o las casillas de la tabla y elige un par con los deslizadores o tocando la cuadrícula. f es un homomorfismo solo si todas las parejas son verdes.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-lab-2

## Núcleo e imagen; el núcleo es normal

Si $f$ mete en un solo punto a muchos elementos, ¿cuáles? Los que se pierden en el neutro son el rasgo principal de $f$.

**Definición 3.5** (núcleo e imagen). Para un homomorfismo $f\colon G\to H$, el **núcleo** (*kernel*) es $\ker f=\{a\in G: f(a)=e\}$ y la **imagen** (*image*) es $\operatorname{Im}f=\{f(a):a\in G\}$.

**Teorema 3.6** (el núcleo es normal). Sea $f\colon G\to H$ un homomorfismo. Entonces:

(a) $\ker f$ es un subgrupo **normal** de $G$ e $\operatorname{Im}f$ es un subgrupo de $H$.

(b) $f(a)=f(b)$ si y solo si $b\in a\ker f$: las fibras $f^{-1}(h)$ son las clases laterales del núcleo.

(c) $f$ es inyectivo si y solo si $\ker f=\{e\}$.

La idea: si $x$ se pierde en $e$, conjugarlo por $g$ (la **conjugación** (*conjugation*), $x\mapsto gxg^{-1}$) lo deja perdido en $e$; y $f(a)=f(b)$ se reescribe como «$a^{-1}b$ se pierde».

**Demostración · [Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo).** (a) $f(e)=e$, y si $f(x)=f(y)=e$ entonces $f(xy^{-1})=e$: es subgrupo ([Teorema 1.10](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-criterio)). Para $g\in G$ y $x\in\ker f$: $f(gxg^{-1})=f(g)\,e\,f(g)^{-1}=e$, así que $g(\ker f)g^{-1}\subseteq\ker f$ y el núcleo es normal ([Proposición 2.10](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-normal-equiv), condición 3). La imagen es subgrupo por [Proposición 3.3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-propiedades).

(b) $f(a)=f(b)\iff f(a^{-1}b)=e\iff a^{-1}b\in\ker f\iff b\in a\ker f$.

(c) Si $f$ es inyectivo, solo $e$ va a $e$. Recíprocamente, si $\ker f=\{e\}$ y $f(a)=f(b)$, por (b) $b\in a\{e\}$, o sea $b=a$.

∎

Con $\mathbb Z/12\mathbb Z\to\mathbb Z/4\mathbb Z$ el núcleo es $\{0,4,8\}$ y las cuatro fibras son sus traslaciones (la figura del reloj plegado). El determinante tiene núcleo $SL_2(\mathbb R)$, las matrices de determinante $1$; el signo de una permutación, que define el [capítulo 4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html), tiene núcleo $A_n$. En el caso finito, las fibras reparten el grupo en bloques del mismo tamaño y, con Lagrange ([Teorema 2.4](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-lagrange)), $|G|=|\ker f|\cdot|\operatorname{Im}f|$.

*Diagrama: **Núcleo y fibras.** El homomorfismo $f$ aplasta cada clase lateral del núcleo en un solo punto de la imagen. La fibra sobre $e$ es el núcleo mismo; las demás son sus traslaciones, todas del mismo tamaño. Sobre un elemento de $H$ que no está en la imagen no cae nada.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-3))

> **Laboratorio interactivo: Las fibras del núcleo: mira las preimágenes de $\mathbb Z\to\mathbb Z/n\mathbb Z$**
>
> Elige $n$ y un resto $t$. La recta de enteros se colorea por resto; el núcleo $n\mathbb Z$ queda marcado y la fibra de $t$ se ve como el núcleo trasladado $t$ lugares. Dos enteros $x,y$ caen en la misma fibra justo cuando su diferencia está en el núcleo.
>
> Mueve n y t: la fibra de t siempre tiene la forma del núcleo, corrida t lugares. Mueve x e y: caen en la misma fibra justo cuando su diferencia es un múltiplo de n.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-lab-3

Falta la otra mitad de la historia: ¿todo subgrupo normal es núcleo de algo? Sí, y de la función más natural.

**Proposición 3.7** (los normales son exactamente los núcleos). Un subgrupo $N\le G$ es normal si y solo si es el núcleo de algún homomorfismo. En ese caso, $\pi\colon G\to G/N$, $\pi(g)=gN$, es un homomorfismo sobreyectivo con $\ker\pi=N$.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-normal-nucleo).** Un núcleo es normal por [Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo). Si $N$ es normal, el producto del cociente es $(aN)(bN)=abN$ ([Teorema 2.11](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-cociente)), de modo que $\pi(ab)=\pi(a)\pi(b)$; $\pi$ es sobreyectiva y $\pi(g)=N$ (el neutro de $G/N$) exactamente cuando $g\in N$.

∎

Por eso $\langle s\rangle=\{e,s\}\le D_4$, que no es normal, no es núcleo de ningún homomorfismo.

### Práctica (en la terminal): Comprobar homomorfismos por fuerza bruta y un cifrado que respeta el producto

Vas a comprobar con Python cuáles reglas $x\mapsto kx$ son homomorfismos $\mathbb Z/12\mathbb Z\to\mathbb Z/4\mathbb Z$ y $\mathbb Z/12\mathbb Z\to\mathbb Z/5\mathbb Z$ y a ver el producto de dos cifrados de RSA (el cifrado de clave pública de Rivest, Shamir y Adleman, que se explica en [Criptografía](https://aaramirez.github.io/criptografia/07-rsa.html)). Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `homs.py` dentro de `algebra-abstracta`.

```
"""Homomorfismos por fuerza bruta y RSA de libro.

Uso: python homs.py
"""
def es_hom(n, m, k):
    """¿x -> k*x (mod m) respeta la suma de Z/n? Se prueban todas las parejas."""
    f = lambda x: (k * x) % m
    return all(f((a + b) % n) == (f(a) + f(b)) % m for a in range(n) for b in range(n))

print("Z/12 -> Z/4: valores k que dan homomorfismo:", [k for k in range(4) if es_hom(12, 4, k)])
print("Z/12 -> Z/5: valores k que dan homomorfismo:", [k for k in range(5) if es_hom(12, 5, k)])
print("Z/6  -> Z/9: valores k que dan homomorfismo:", [k for k in range(9) if es_hom(6, 9, k)])

# El núcleo y las fibras de x -> x mod 4 desde Z/12
for t in range(4):
    print("fibra de", t, ":", [x for x in range(12) if x % 4 == t])

# RSA de libro con el ejemplo clásico n = 3233 = 61 * 53, e = 17, d = 2753
n, e, d = 3233, 17, 2753
m1, m2 = 7, 12
c1, c2 = pow(m1, e, n), pow(m2, e, n)
print("c1, c2 =", c1, c2, "  c1*c2 mod n =", c1 * c2 % n)
print("descifrado del producto:", pow(c1 * c2 % n, d, n), "  m1*m2 =", m1 * m2)
```

2. Córrelo:

```
# Windows
python homs.py

# macOS y Linux
python3 homs.py
```

En esta máquina, la salida fue:

```
Z/12 -> Z/4: valores k que dan homomorfismo: [0, 1, 2, 3]
Z/12 -> Z/5: valores k que dan homomorfismo: [0]
Z/6  -> Z/9: valores k que dan homomorfismo: [0, 3, 6]
fibra de 0 : [0, 4, 8]
fibra de 1 : [1, 5, 9]
fibra de 2 : [2, 6, 10]
fibra de 3 : [3, 7, 11]
c1, c2 = 2369 1730   c1*c2 mod n = 2159
descifrado del producto: 84   m1*m2 = 84
```

**Qué observar:** de $\mathbb Z/12\mathbb Z$ a $\mathbb Z/4\mathbb Z$ hay cuatro homomorfismos (uno por cada $f(1)=k$) y a $\mathbb Z/5\mathbb Z$ solo el trivial, porque $12k\equiv0\bmod5$ obliga a $k=0$; de $\mathbb Z/6\mathbb Z$ a $\mathbb Z/9\mathbb Z$ hay tres ($k$ debe cumplir $6k\equiv0\bmod9$, o sea $k\in\{0,3,6\}$). Las fibras son las traslaciones del núcleo $\{0,4,8\}$. Y multiplicar los cifrados $2369$ y $1730$ y descifrar da $84=7\cdot12$: cifrar respeta el producto.

## Isomorfismos: cuándo dos grupos son el mismo

**Definición 3.8** (isomorfismo). Un **isomorfismo** (*isomorphism*) es un homomorfismo biyectivo. Dos grupos $G$ y $H$ son **isomorfos**, $G\cong H$, si hay un isomorfismo $G\to H$.

Es la idea precisa de «el mismo grupo con otros nombres»: la biyección renombra los elementos y las tablas de Cayley ([Definición 1.7](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-cayley)) coinciden. El inverso de un isomorfismo también lo es: si $x=f(a)$ y $y=f(b)$, entonces $f^{-1}(xy)=f^{-1}(f(ab))=ab=f^{-1}(x)f^{-1}(y)$. Con esto y [Proposición 3.3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-propiedades), $\cong$ es reflexiva, simétrica y transitiva: «ser isomorfos» agrupa a los grupos en tipos.

**Ejemplo 3.9** (dos tipos de orden 4 y otros isomorfismos). $\exp\colon(\mathbb R,+)\to(\mathbb R_{>0},\cdot)$ es un isomorfismo, con inverso $\ln$. También lo es $\mathbb Z/6\mathbb Z\to\mathbb Z/2\mathbb Z\times\mathbb Z/3\mathbb Z$, $x\mapsto(x\bmod2,\,x\bmod3)$: es homomorfismo; si $x$ va a $(0,0)$ entonces $2\mid x$ y $3\mid x$, luego $6\mid x$, así que es inyectivo, y ambos grupos tienen $6$ elementos. En cambio $\mathbb Z/4\mathbb Z\not\cong V_4$: en $\mathbb Z/4\mathbb Z$ hay dos elementos de orden $4$ (el $1$ y el $3$) y en $V_4$ todo elemento cumple $x^2=e$.

El último argumento es el método general: un isomorfismo conserva todo lo que se dice con la operación, y una propiedad así es un **invariante** (*invariant*) de isomorfismo.

**Proposición 3.10** (invariantes de isomorfismo). Si $G\cong H$ entonces $|G|=|H|$; $G$ es abeliano si y solo si $H$ lo es; $G$ es cíclico si y solo si $H$ lo es; y, para cada $m$, $G$ y $H$ tienen la misma cantidad de elementos de orden $m$.

**Demostración · [Proposición 3.10](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-invariantes).** Sea $f$ el isomorfismo. Es biyectiva, así que $|G|=|H|$. Si $ab=ba$ en $G$, entonces $f(a)f(b)=f(b)f(a)$, y como $f$ es sobre, $H$ es abeliano; con $f^{-1}$, al revés. Por [Proposición 3.3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-propiedades), $\operatorname{ord}(f(a))\mid\operatorname{ord}(a)$, y con $f^{-1}$ se tiene la divisibilidad contraria: $f$ conserva el orden de cada elemento, y como es biyectiva cuenta igual los de cada orden. Un generador va a un generador.

∎

Los invariantes sirven para **negar** isomorfismos. Para **afirmarlos** hay que dar la biyección. Con orden $4$ no hay nada más que decidir:

**Proposición 3.11** (grupos de orden 4). Todo grupo de orden $4$ es isomorfo a $\mathbb Z/4\mathbb Z$ o a $V_4$, y estos dos no son isomorfos.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-orden-4).** Por Lagrange ([Corolario 2.5](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-divide)) los órdenes posibles son $1$, $2$ y $4$. Si algún elemento tiene orden $4$, el grupo es cíclico generado por él y es isomorfo a $\mathbb Z/4\mathbb Z$ (el teorema de la última sección lo precisa). Si no, todo $x\ne e$ tiene orden $2$, o sea $x=x^{-1}$. Sean $a\ne b$ no neutros: $ab\ne e$ (si no, $b=a^{-1}=a$), $ab\ne a$, $ab\ne b$, así que $c=ab$ es el cuarto elemento y $ba=(ab)^{-1}=c$: el grupo es $\{e,a,b,c\}$ con $ab=ba=c$, etc.: la tabla de $V_4$. Que no son isomorfos lo muestran los elementos de orden $4$.

∎

*Diagrama: **Una biyección que rompe un producto.** A la izquierda, la biyección $f$ que renombra $0,1,2,3$ como $e,a,b,c$. A la derecha, el producto $1+1$ por los dos caminos: operar y luego traducir da $b$; traducir y luego operar da $e$. Como $b\ne e$, esta $f$ no es un homomorfismo, y ninguna biyección puede serlo: $\mathbb Z/4\mathbb Z$ tiene elementos de orden $4$ y $V_4$ no.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-4))

*Diagrama: **¿Son isomorfos?** Se prueban los invariantes de más barato a más caro. Un solo fallo prueba que no lo son; si todos pasan, hay que *construir* la biyección (y comprobar $f(ab)=f(a)f(b)$) o encontrar un invariante nuevo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-5))

> **Laboratorio interactivo: ¿Isomorfos? Compara las tablas de Cayley de dos grupos de orden 4 y busca una biyección que las haga coincidir**
>
> Elige dos grupos y una biyección (a mano o con «Probar las 24»). Las tablas se pintan por el elemento al que va cada resultado; si coinciden en color, la biyección es un isomorfismo. Si no, el laboratorio muestra el primer producto que se rompe.
>
> Elige a qué elemento de H manda f cada elemento de G (si repites uno, se intercambian para que f siga siendo biyección). Si f es un isomorfismo, las dos tablas quedan con los mismos colores celda por celda. Un borde rojo marca un producto que f no respeta.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-lab-1

## El primer teorema de isomorfismo, con demostración, y los otros dos

Un homomorfismo hace dos cosas: junta los elementos que no distingue (las fibras) y luego pone esas fibras en $H$. El primer teorema dice que lo segundo es un isomorfismo.

**Teorema 3.12** (primer teorema de isomorfismo). Sea $f\colon G\to H$ un homomorfismo y $N=\ker f$. Entonces $\bar f\colon G/N\to\operatorname{Im}f$, $\bar f(aN)=f(a)$, está bien definida y es un isomorfismo: $G/\ker f\cong\operatorname{Im}f$.

La idea: la fibra de $f(a)$ es la clase lateral $aN$ ([Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo)); mandar la clase a ese valor común es la única forma de factorizar.

**Demostración · [Teorema 3.12](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-primer-iso).** *Bien definida:* si $aN=bN$ entonces $a^{-1}b\in N$, o sea $f(a)=f(b)$. *Homomorfismo:* $\bar f(aN\cdot bN)=\bar f(abN)=f(ab)=f(a)f(b)=\bar f(aN)\bar f(bN)$. *Inyectiva:* si $\bar f(aN)=e$ entonces $a\in N$, y $aN=N$ es el neutro de $G/N$ ([Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo), (c)). *Sobreyectiva sobre la imagen:* $f(a)=\bar f(aN)$. En suma, $f=\iota\circ\bar f\circ\pi$, con $\pi$ la proyección y $\iota$ la inclusión de $\operatorname{Im}f$ en $H$.

∎

*Diagrama: **El primer teorema como un triángulo.** Cualquier $f$ se factoriza en tres pasos: proyectar al cociente ($\pi$, sobre), identificar las fibras con la imagen ($\bar f$, isomorfismo) y meter la imagen en $H$ ($\iota$, inclusión). Abajo, el caso $D_4\to V_4$ del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-6))

**Ejemplo 3.13** (tres cocientes ya conocidos). (1) $\det\colon GL_2(\mathbb R)\to\mathbb R^\times$ es sobre ($\operatorname{diag}(t,1)$ tiene determinante $t$) y su núcleo es $SL_2(\mathbb R)$: $GL_2(\mathbb R)/SL_2(\mathbb R)\cong\mathbb R^\times$. (2) $z\mapsto|z|$ de $\mathbb C^\times$ en $\mathbb R_{>0}$ tiene por núcleo la circunferencia unitaria. (3) Todo elemento de $D_4$ se escribe de forma única $r^is^j$ con $0\le i<4$, $j\in\{0,1\}$, y como $sr^k=r^{-k}s$, el producto es $r^is^j\cdot r^ks^l=r^{\,i+(-1)^jk}s^{\,j+l}$. Por eso $h(r^is^j)=(i\bmod2,\ j\bmod2)\in\mathbb Z/2\mathbb Z\times\mathbb Z/2\mathbb Z$ es un homomorfismo (el signo de $k$ no importa mod $2$), sobre, con núcleo $\{e,r^2\}$. Resultado: $D_4/\langle r^2\rangle\cong\mathbb Z/2\mathbb Z\times\mathbb Z/2\mathbb Z\cong V_4$.

Una consecuencia directa: $|\operatorname{Im}f|$ divide a $|G|$ (es $|G|/|\ker f|$) y a $|H|$ (Lagrange en $H$). Así, un homomorfismo $\mathbb Z/12\mathbb Z\to\mathbb Z/5\mathbb Z$ tiene imagen de orden que divide a $\operatorname{mcd}(12,5)=1$: es trivial.

Los otros dos teoremas son el mismo argumento aplicado a dos funciones elegidas con astucia.

**Teorema 3.14** (segundo y tercer teoremas de isomorfismo). (a) Si $H\le G$ y $N\trianglelefteq G$, entonces $HN=\{hn\}$ es un subgrupo de $G$, $H\cap N\trianglelefteq H$ y $HN/N\cong H/(H\cap N)$.

(b) Si $M\subseteq N$ son subgrupos normales de $G$, entonces $N/M\trianglelefteq G/M$ y $(G/M)/(N/M)\cong G/N$.

**Demostración · [Teorema 3.14](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-segundo-tercero).** (a) $HN$ es cerrado: $(h_1n_1)(h_2n_2)=h_1h_2\,(h_2^{-1}n_1h_2)\,n_2\in HN$ por la normalidad de $N$; y $(hn)^{-1}=h^{-1}(hn^{-1}h^{-1})\in HN$. Además $N\trianglelefteq HN$. La función $H\to HN/N$, $x\mapsto xN$, es la restricción de la proyección: es homomorfismo, es sobre porque $(hn)N=hN$, y su núcleo es $H\cap N$. El primer teorema da todo.

(b) $\psi\colon G/M\to G/N$, $gM\mapsto gN$, está bien definida porque $M\subseteq N$; es homomorfismo y sobre. Su núcleo es $\{gM:g\in N\}=N/M$. El primer teorema da las dos afirmaciones.

∎

**Ejemplo 3.15** (los teoremas en Z). Con $G=\mathbb Z$, $H=4\mathbb Z$, $N=6\mathbb Z$: $HN=2\mathbb Z$ y $H\cap N=12\mathbb Z$, y el segundo teorema dice $2\mathbb Z/6\mathbb Z\cong4\mathbb Z/12\mathbb Z$: dos grupos de orden $3$. Con $M=12\mathbb Z\subseteq N=4\mathbb Z$, el tercero da $(\mathbb Z/12\mathbb Z)/(4\mathbb Z/12\mathbb Z)\cong\mathbb Z/4\mathbb Z$: es el reloj plegado del principio, con núcleo $\{0,4,8\}=4\mathbb Z/12\mathbb Z$.

*Diagrama: **Los otros dos teoremas.** A la izquierda, el «diamante» del segundo: el cociente por $N$ visto desde $HN$ es lo mismo que $H$ visto módulo la parte que comparte con $N$. A la derecha, el tercero: dividir en dos tiempos ($M$ y luego $N/M$) es dividir una vez por $N$. Números del ejemplo en $\mathbb Z$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-7))

> **Laboratorio interactivo: El determinante como homomorfismo: agrupa las matrices invertibles $2\times2$ por su determinante**
>
> Elige dos matrices $A$ y $B$. Se dibuja el paralelogramo que cada una hace con el cuadrado unidad, y el producto $AB$ en la recta de $\mathbb R^\times$. El botón «Otra de la misma fibra» multiplica $A$ por una matriz de $SL_2$: cambia la matriz, no el determinante.
>
> Cambia las entradas (enteros). Las matrices de la tercera figura son A·S con S en SL₂: ninguna es igual a A, pero todas tienen su determinante. El botón «Otra de la misma fibra» se desactiva si det A = 0. El cociente GL₂/SL₂ pone cada fibra en correspondencia con un número real no nulo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-lab-4

## Conjugación y automorfismos internos

Hay isomorfismos de un grupo en sí mismo. Con ellos el grupo «se mira en el espejo» sin cambiar.

**Definición 3.16** (automorfismos y conjugación). Un **automorfismo** (*automorphism*) de $G$ es un isomorfismo $G\to G$; forman un grupo $\operatorname{Aut}(G)$ con la composición. Para $g\in G$, la **conjugación** por $g$ es $c_g(x)=gxg^{-1}$, y $\operatorname{Inn}(G)=\{c_g:g\in G\}$ es el conjunto de los **automorfismos internos** (*inner automorphisms*).

**Proposición 3.17** (la conjugación es un automorfismo). (a) $c_g\in\operatorname{Aut}(G)$, y $g\mapsto c_g$ es un homomorfismo $G\to\operatorname{Aut}(G)$ con núcleo el centro $Z(G)$.

(b) Por tanto $\operatorname{Inn}(G)\cong G/Z(G)$, y $\operatorname{Inn}(G)\trianglelefteq\operatorname{Aut}(G)$.

(c) $N\le G$ es normal si y solo si $c_g(N)=N$ para todo $g$.

**Demostración · [Proposición 3.17](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-conj-aut).** (a) $c_g(xy)=gxyg^{-1}=(gxg^{-1})(gyg^{-1})$; $c_g\circ c_h=c_{gh}$ y $c_e=\mathrm{id}$, así que $c_g$ es biyectiva con inverso $c_{g^{-1}}$ y $g\mapsto c_g$ es homomorfismo. Su núcleo: $c_g=\mathrm{id}\iff gxg^{-1}=x$ para todo $x\iff g\in Z(G)$.

(b) El primer teorema da $G/Z(G)\cong\operatorname{Inn}(G)$. Si $\alpha\in\operatorname{Aut}(G)$, $\alpha c_g\alpha^{-1}(x)=\alpha(g\,\alpha^{-1}(x)\,g^{-1})=\alpha(g)\,x\,\alpha(g)^{-1}$, o sea $\alpha c_g\alpha^{-1}=c_{\alpha(g)}\in\operatorname{Inn}(G)$.

(c) $c_g(N)=N$ para todo $g$ es exactamente $gNg^{-1}=N$, la definición de normal ([Definición 2.9](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-normal)) y su variante con $\subseteq$.

∎

**Ejemplo 3.18** (conjugar en D₄). En $D_4$ (con $sr=r^{-1}s$), $c_r(s)=rsr^{-1}=r\,(sr^{-1})=r\,(rs)=r^2s$, y $c_r(rs)=r^3s$; $c_r$ fija $e,r,r^2,r^3$. Con $c_s(r)=srs^{-1}=r^{-1}$: $c_s$ intercambia $r$ y $r^3$. Las órbitas de las conjugaciones, sus **clases de conjugación** (*conjugacy classes*), son $\{e\},\ \{r^2\},\ \{r,r^3\},\ \{s,r^2s\},\ \{rs,r^3s\}$, con $8=1+1+2+2+2$ (la ecuación de clases del [capítulo 5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html)). Los elementos que $c_g$ fija son los que conmutan con $g$ y forman el **centralizador** (*centralizer*) $C_G(g)$ (por ejemplo, $C_{D_4}(r)=\langle r\rangle$). Los que **todas** las conjugaciones fijan son el centro $Z(D_4)=\{e,r^2\}$, y $\operatorname{Inn}(D_4)\cong D_4/\{e,r^2\}\cong V_4$ por [Ejemplo 3.13](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-ej-primer). También $\operatorname{Aut}(V_4)$ tiene seis elementos: cualquier permutación de $a,b,c$ (que fija $e$) respeta la tabla, y $\operatorname{Aut}(V_4)\cong S_3$.

*Diagrama: **Conjugar en $D_4$.** Los ocho elementos, agrupados por clase de conjugación; las flechas de arriba son $c_r$ (intercambia $s\leftrightarrow r^2s$ y $rs\leftrightarrow r^3s$); las punteadas de abajo, $c_s$ (intercambia $r\leftrightarrow r^3$ y $rs\leftrightarrow r^3s$). Los elementos del centro quedan fijos por todas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-8))

> **Laboratorio interactivo: Conjugar: elige $g$ y mira cómo $x\mapsto gxg^{-1}$ permuta los elementos de las simetrías del cuadrado**
>
> Los ocho elementos de $D_4$ en un círculo; las flechas muestran adónde manda $x$ la conjugación por $g$. Los elementos fijos son el centralizador de $g$; los del centro quedan fijos para cualquier $g$.
>
> Elige g en la lista o toca un elemento del círculo. Un elemento sin flecha (rodeado en verde) queda fijo: conmuta con g. Los del centro quedan fijos para cualquier g.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-lab-5

## Clasificar los grupos cíclicos: todos son Z o Z/nZ

Con el primer teorema se cierra lo que dejamos pendiente en el [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html): hay solo un grupo cíclico de cada tamaño.

**Teorema 3.19** (clasificación de los grupos cíclicos). Sea $G=\langle g\rangle$ cíclico. Si $g$ tiene orden infinito, $G\cong\mathbb Z$. Si $g$ tiene orden $n$, $G\cong\mathbb Z/n\mathbb Z$.

**Demostración · [Teorema 3.19](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-ciclicos).** La función $f\colon\mathbb Z\to G$, $f(k)=g^k$, es un homomorfismo ($g^{k+l}=g^kg^l$) y sobre, pues $G=\langle g\rangle$. Su núcleo es un subgrupo de $\mathbb Z$, de la forma $m\mathbb Z$ con $m\ge0$ ([Teorema 1.16](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-subgrupos-ciclico)). Si $m=0$, $f$ es inyectiva y $G\cong\mathbb Z$. Si $m>0$, el primer teorema da $G\cong\mathbb Z/m\mathbb Z$, y $m$ es el menor $k>0$ con $g^k=e$, es decir, $m=\operatorname{ord}(g)=n$.

∎

Dos cíclicos del mismo orden son isomorfos; en particular todo grupo de orden primo $p$ ([Corolario 2.6](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-primo)) es $\mathbb Z/p\mathbb Z$. Y los cíclicos se pueden *multiplicar* igual que los números:

**Proposición 3.20** (automorfismos de Z/n y producto de cíclicos). (a) $\operatorname{Aut}(\mathbb Z/n\mathbb Z)\cong(\mathbb Z/n\mathbb Z)^\times$, con $\varphi(n)$ elementos.

(b) Si $\operatorname{mcd}(m,n)=1$, entonces $\mathbb Z/mn\mathbb Z\cong\mathbb Z/m\mathbb Z\times\mathbb Z/n\mathbb Z$.

**Demostración · [Proposición 3.20](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-aut-ciclico).** (a) Un homomorfismo $f$ de $\mathbb Z/n\mathbb Z$ en sí mismo es $f(x)=ux$ con $u=f(1)$. Es biyectivo si y solo si $u$ genera $\mathbb Z/n\mathbb Z$, es decir, $\operatorname{mcd}(u,n)=1$ (el orden de $u$ es $n/\operatorname{mcd}(u,n)$), o sea $u\in(\mathbb Z/n\mathbb Z)^\times$. Además $f_u\circ f_v=f_{uv}$, y $u\mapsto f_u$ es un isomorfismo.

(b) $x\mapsto(x\bmod m,\ x\bmod n)$ es homomorfismo; si $x$ va a $(0,0)$, $m\mid x$ y $n\mid x$, y como $\operatorname{mcd}=1$, $mn\mid x$: es inyectivo, y ambos lados tienen $mn$ elementos.

∎

La parte (b) es el teorema chino del resto de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html) dicho como isomorfismo, y explica que $\mathbb Z/4\mathbb Z\not\cong\mathbb Z/2\mathbb Z\times\mathbb Z/2\mathbb Z$: $\operatorname{mcd}(2,2)=2$. Con (a): $\operatorname{Aut}(\mathbb Z/12\mathbb Z)\cong\{1,5,7,11\}$ con el producto mod $12$, un grupo en el que cada elemento cumple $u^2=1$: es $V_4$.

*Diagrama: **Todo cíclico es un cociente de $\mathbb Z$.** El homomorfismo $k\mapsto g^k$ lleva $\mathbb Z$ sobre $\langle g\rangle$. Su núcleo $m\mathbb Z$ decide el tipo: $m=0$ da $\mathbb Z$; $m=n>0$ da $\mathbb Z/n\mathbb Z$. A la derecha, los automorfismos de $\mathbb Z/12\mathbb Z$ (multiplicar por $1,5,7,11$) como permutaciones de los generadores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#03-diagrama-9))

> **En la práctica.** **Cifrado homomórfico** (*homomorphic encryption*)**: calcular sin abrir.** El RSA «de libro» respeta productos: con $c=m^e\bmod N$, $c_1c_2\equiv(m_1m_2)^e$, así que multiplicar dos cifrados cifra el producto (por eso mismo es maleable, *malleable*: se puede alterar un cifrado sin conocer la clave, y no se usa tal cual). El esquema de Paillier (1999) respeta sumas: el producto de dos cifrados descifra a la suma de los mensajes. Desde el esquema de Craig Gentry (2009) hay cifrado *totalmente* homomórfico (*fully homomorphic encryption*), que admite sumas y productos; bibliotecas abiertas como OpenFHE y Microsoft SEAL (*Simple Encrypted Arithmetic Library*) lo implementan, y se estudia para votar o para analizar datos médicos sin descifrarlos. Todo parte de la misma idea de este capítulo: una función que respeta la operación. Los detalles de RSA están en [Criptografía](https://aaramirez.github.io/criptografia/07-rsa.html).

## Ejercicios

**Ejercicio 3.1** ★☆☆. Sea $f\colon\mathbb Z\to\mathbb Z$, $f(x)=3x$. Comprueba que es un homomorfismo, halla $\ker f$ e $\operatorname{Im}f$, y di si $\mathbb Z\cong3\mathbb Z$.

**Pista.** Para el último, ¿es $f$ sobre $3\mathbb Z$?

**Solución.** $f(x+y)=3x+3y$. El núcleo es $\{0\}$ y la imagen es $3\mathbb Z$. Entonces $f\colon\mathbb Z\to3\mathbb Z$ es biyectivo y un homomorfismo: $\mathbb Z\cong3\mathbb Z$, aunque $3\mathbb Z\subsetneq\mathbb Z$.

**Ejercicio 3.2** ★☆☆. ¿Cuántos homomorfismos hay de $\mathbb Z/6\mathbb Z$ en $\mathbb Z/9\mathbb Z$? Da el núcleo de cada uno.

**Pista.** $f$ queda determinado por $f(1)=k$, que debe cumplir $6k=0$ en $\mathbb Z/9\mathbb Z$.

**Solución.** $6k\equiv0\pmod9$ equivale a $3\mid2k$, o sea $3\mid k$: $k\in\{0,3,6\}$, tres homomorfismos. Con $k=0$ el núcleo es todo; con $k=3$ o $6$ (de orden $3$ en $\mathbb Z/9\mathbb Z$) el núcleo es $\{0,3\}$.

**Ejercicio 3.3** ★★☆. Demuestra que $\mathbb Z/8\mathbb Z$, $\mathbb Z/2\mathbb Z\times\mathbb Z/4\mathbb Z$ y $(\mathbb Z/2\mathbb Z)^3$ son tres grupos de orden $8$ no isomorfos entre sí.

**Pista.** Cuenta cuántos elementos de cada orden hay, o mira el mayor orden que aparece.

**Solución.** En $\mathbb Z/8\mathbb Z$ hay elementos de orden $8$ (el $1$). En $\mathbb Z/2\mathbb Z\times\mathbb Z/4\mathbb Z$ el orden de $(a,b)$ es $\operatorname{mcm}$ de los órdenes, a lo más $4$, y llega a $4$. En $(\mathbb Z/2\mathbb Z)^3$ todo elemento cumple $2x=0$. Los mayores órdenes ($8$, $4$, $2$) son distintos: por [Proposición 3.10](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-invariantes) no son isomorfos.

**Ejercicio 3.4** ★★☆. Demuestra que $z\mapsto|z|$ es un homomorfismo $\mathbb C^\times\to\mathbb R_{>0}$ y usa el primer teorema para identificar $\mathbb C^\times/S^1$, con $S^1$ la circunferencia unitaria.

**Pista.** $|zw|=|z||w|$. ¿Es sobre? ¿Cuál es el núcleo?

**Solución.** Es homomorfismo por $|zw|=|z||w|$; es sobre ($|r|=r$ para $r>0$) y su núcleo es $\{z:|z|=1\}=S^1$. Por [Teorema 3.12](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-primer-iso), $\mathbb C^\times/S^1\cong\mathbb R_{>0}$.

**Ejercicio 3.5** ★★☆. Demuestra que todo homomorfismo $f\colon G\to H$ con $|G|=15$ y $|H|=8$ es trivial. ¿Y si $|H|=5$? Da un ejemplo no trivial.

**Pista.** $|\operatorname{Im}f|$ divide a $|G|$ y a $|H|$.

**Solución.** Con $|H|=8$, $|\operatorname{Im}f|$ divide a $\operatorname{mcd}(15,8)=1$, y $f$ es trivial. Con $|H|=5$, $\operatorname{mcd}=5$: $\mathbb Z/15\mathbb Z\to\mathbb Z/5\mathbb Z$, $x\mapsto x\bmod5$ es sobre y no trivial.

**Ejercicio 3.6** ★★☆. Calcula $\operatorname{Aut}(\mathbb Z/7\mathbb Z)$ y demuestra que es cíclico, con la tabla de potencias de $3$ módulo $7$ de Matemáticas discretas ($3,2,6,4,5,1$).

**Pista.** Usa [Proposición 3.20](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-aut-ciclico) y busca un elemento de orden $6$ en $(\mathbb Z/7\mathbb Z)^\times$.

**Solución.** $\operatorname{Aut}(\mathbb Z/7\mathbb Z)\cong(\mathbb Z/7\mathbb Z)^\times=\{1,\dots,6\}$ con el producto, de orden $6$. Las potencias de $3$ recorren $3,2,6,4,5,1$: $3$ tiene orden $6$ y genera, así que el grupo es cíclico y $\cong\mathbb Z/6\mathbb Z$.

**Ejercicio 3.7** ★★★. Deduce de [Ejercicio 2.7](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-ejr-7) que si $\operatorname{Inn}(G)$ es cíclico, entonces $G$ es abeliano. Demuestra también que $\operatorname{Inn}(S_3)\cong S_3$.

**Pista.** Recuerda que $\operatorname{Inn}(G)\cong G/Z(G)$. Para $S_3$, ¿qué elemento conmuta con $(1\ 2)$ y con $(1\ 2\ 3)$?

**Solución.** Como $\operatorname{Inn}(G)\cong G/Z(G)$ ([Proposición 3.17](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-conj-aut)), si es cíclico entonces $G/Z(G)$ es cíclico y [Ejercicio 2.7](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-ejr-7) da que $G$ es abeliano. Para $S_3$: una transposición no conmuta con la otra ($(1\ 2)(2\ 3)\ne(2\ 3)(1\ 2)$) ni con un 3-ciclo, así que $Z(S_3)=\{\mathrm{id}\}$ y $\operatorname{Inn}(S_3)\cong S_3/\{\mathrm{id}\}\cong S_3$.

**Ejercicio 3.8** ★★★. Demuestra que $\operatorname{Aut}(\mathbb Z/15\mathbb Z)$ tiene $8$ elementos y es isomorfo a $\mathbb Z/2\mathbb Z\times\mathbb Z/4\mathbb Z$.

**Pista.** Aplica el inciso (b) de [Proposición 3.20](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-aut-ciclico) a $(\mathbb Z/3\mathbb Z)\times(\mathbb Z/5\mathbb Z)$ y estudia sus grupos de unidades.

**Solución.** $\varphi(15)=8$. Por (b), $x\mapsto(x\bmod3,\ x\bmod5)$ es un isomorfismo aditivo $\mathbb Z/15\mathbb Z\to\mathbb Z/3\mathbb Z\times\mathbb Z/5\mathbb Z$. También respeta el producto, porque $xy\bmod3=(x\bmod3)(y\bmod3)$ y lo mismo mod $5$ (es un isomorfismo de anillos), así que $x$ es unidad mod $15$ si y solo si lo es mod $3$ y mod $5$, y $(\mathbb Z/15\mathbb Z)^\times\cong(\mathbb Z/3\mathbb Z)^\times\times(\mathbb Z/5\mathbb Z)^\times$. El primero es $\{1,2\}\cong\mathbb Z/2\mathbb Z$ y el segundo es cíclico de orden $4$ (genera el $2$: $2,4,3,1$). Por (a), $\operatorname{Aut}(\mathbb Z/15\mathbb Z)\cong\mathbb Z/2\mathbb Z\times\mathbb Z/4\mathbb Z$.

## Con la IA

### Prompt para la IA: Mi demostración del primer teorema

```
Voy a escribirte mi demostración del primer teorema de isomorfismo sin mirar el capítulo. Revisa solo si cada paso está justificado: ¿probé que la función $\bar f$ está bien definida? ¿Que respeta la operación? ¿Que es inyectiva y sobre la imagen? Señálame el primer hueco sin darme la corrección y, si no hay, dime qué detalle es el que más suele olvidarse.
```

### Prompt para la IA: ¿Isomorfos o no?

```
Dame cinco parejas de grupos finitos de orden entre $6$ y $12$ (por ejemplo $\mathbb Z/6\mathbb Z$ y $S_3$, o $\mathbb Z/12\mathbb Z$ y $\mathbb Z/3\mathbb Z\times\mathbb Z/4\mathbb Z$), sin decirme la respuesta. Yo decido si son isomorfos; si digo que no, debo dar un invariante que lo pruebe (orden de elementos, abeliano, cíclico…); si digo que sí, la biyección. Corrígeme con un contraejemplo concreto cuando me equivoque.
```

## La idea clave

Un homomorfismo con núcleo $N$ identifica el grupo cociente $G/N$ con la imagen.

## Pruébate

### Pruébate

- **¿Qué condición define un homomorfismo?**
  Respuesta: $f(ab)=f(a)f(b)$ para todos $a,b$; de ahí salen $f(e)=e$ y $f(a^{-1})=f(a)^{-1}$.
- **¿Qué son las fibras de $f$?**
  Respuesta: Las clases laterales del núcleo: $f(a)=f(b)$ si y solo si $a^{-1}b\in\ker f$.
- **¿Cuándo es $f$ inyectivo?**
  Respuesta: Cuando $\ker f=\{e\}$.
- **¿Por qué el núcleo es normal?**
  Respuesta: Porque $f(gxg^{-1})=f(g)\,e\,f(g)^{-1}=e$ si $f(x)=e$.
- **¿Cómo se prueba que dos grupos no son isomorfos?**
  Respuesta: Con un invariante que difiera: orden, ser abeliano, cantidad de elementos de cada orden.
- **¿Qué dice el primer teorema de isomorfismo?**
  Respuesta: $G/\ker f\cong\operatorname{Im}f$.
- **¿Qué es $\operatorname{Inn}(G)$ y a qué grupo es isomorfo?**
  Respuesta: Las conjugaciones $c_g$; $G/Z(G)$.
- **¿Cuáles son, salvo isomorfismo, los grupos cíclicos?**
  Respuesta: $\mathbb Z$ y $\mathbb Z/n\mathbb Z$ para cada $n\ge1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el grupo de automorfismos externos $\operatorname{Out}(G)=\operatorname{Aut}(G)/\operatorname{Inn}(G)$ y por qué $S_6$ tiene uno no trivial, caso único entre los $S_n$?
   Pista: busca «outer automorphism of S6».
2. ¿Qué es el producto semidirecto y cómo $D_4$ y $\mathbb Z/n\mathbb Z\rtimes\operatorname{Aut}(\mathbb Z/n\mathbb Z)$ lo ilustran?
   Pista: busca «semidirect product dihedral group».
3. ¿Qué significa que una sucesión $1\to N\to G\to Q\to1$ sea «exacta» y qué dice el primer teorema sobre ella?
   Pista: busca «short exact sequence of groups».
4. ¿Cómo se llaman los homomorfismos que respetan la estructura en otras ramas (de anillos, de espacios vectoriales) y qué teorema de isomorfismo cumplen?
   Pista: busca «isomorphism theorems rings modules».
5. ¿Por qué el cifrado totalmente homomórfico es tan costoso, y qué es el «ruido» de un cifrado?
   Pista: busca «fully homomorphic encryption noise bootstrapping».

## Para saber más

### Para saber más

- [Group homomorphism](https://en.wikipedia.org/wiki/Group_homomorphism) · definición, núcleo, imagen y ejemplos, en inglés
- [Isomorphism theorems](https://en.wikipedia.org/wiki/Isomorphism_theorems) · los tres teoremas con sus diagramas y su historia, en inglés
- [Inner automorphism](https://en.wikipedia.org/wiki/Inner_automorphism) · conjugación, \operatorname{Inn}(G) y \operatorname{Out}(G), en inglés
- [Paillier cryptosystem](https://en.wikipedia.org/wiki/Paillier_cryptosystem) · el cifrado que respeta sumas, en inglés
- [OpenFHE](https://www.openfhe.org/) · biblioteca abierta de cifrado totalmente homomórfico, en inglés
- [Microsoft SEAL](https://github.com/microsoft/SEAL) · otra biblioteca de cifrado homomórfico, en inglés
