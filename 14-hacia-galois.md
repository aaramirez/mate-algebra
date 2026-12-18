---
titulo: "Una mirada a Galois: por qué no hay fórmula para la quíntica"
curso: "Álgebra abstracta"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/mate-algebra/14-hacia-galois.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Una mirada a Galois: por qué no hay fórmula para la quíntica

*La ecuación de segundo grado se resuelve desde la antigüedad; las de tercero y cuarto, desde 1545. Para la de quinto grado nadie halló una fórmula en casi tres siglos, hasta que Abel y Galois explicaron por qué no existe: las raíces de un polinomio tienen simetrías, esas simetrías forman un grupo, y que haya fórmula depende de un rasgo de ese grupo, ser resoluble. El capítulo recorre la idea con un ejemplo, $x^4-2$, cuyas ocho simetrías son las del cuadrado del capítulo 1.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/14-hacia-galois.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Fórmulas para grados 2, 3 y 4

«Resolver» una ecuación polinomial suele querer decir esto: dar las raíces con una expresión hecha de los coeficientes mediante sumas, restas, productos, cocientes y raíces. Para $x^2-2$ la expresión es $\pm\sqrt2$. Para $x^2+bx+c$ es la fórmula de siempre. La pregunta del capítulo es si existe una para el grado $5$.

**Definición 14.1** (fórmula por radicales). Sea $K$ un cuerpo de característica $0$ y $f\in K[x]$. Una raíz $\alpha$ de $f$ se expresa **por radicales** (*by radicals*) sobre $K$ si existe una torre $K=K_0\subseteq K_1\subseteq\cdots\subseteq K_m$ con $K_i=K_{i-1}(\beta_i)$ y $\beta_i^{n_i}\in K_{i-1}$ para algún entero $n_i\ge1$, de modo que $\alpha\in K_m$. El polinomio $f$ se **resuelve por radicales** (*is solvable by radicals*) si todas sus raíces se expresan así.

Cada escalón de la torre agrega una raíz $n_i$-ésima de algo que ya está. Ejemplo: $\sqrt[3]2+\sqrt{3}$ se expresa por radicales sobre $\mathbb Q$ con la torre $\mathbb Q\subset\mathbb Q(\sqrt3)\subset\mathbb Q(\sqrt3,\sqrt[3]2)$. Un contraejemplo serían las raíces de $x^5-4x+2$: la última sección dice que ninguna torre las contiene.

La **cuadrática** $x^2+bx+c$ se resuelve completando el cuadrado: $\bigl(x+\tfrac b2\bigr)^2=\tfrac{b^2-4c}4$, de modo que $x=\tfrac{-b\pm\sqrt{b^2-4c}}2$. Una torre de un escalón.

La **cúbica** la resolvieron en el siglo XVI Scipione del Ferro y Niccolò Tartaglia, y la publicó Gerolamo Cardano en 1545 en su *Ars Magna*, junto con la **cuártica** de su alumno Lodovico Ferrari.

*Diagrama: **Tres siglos en una línea.** De la fórmula de la cúbica (1545) a la teoría de Galois publicada en 1846.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-1))

Con el cambio $x=y-\tfrac a3$ la cúbica $x^3+ax^2+bx+c$ pierde el término cuadrático y queda $y^3+py+q=0$.

**Proposición 14.2** (la fórmula de Cardano). Sea $y^3+py+q=0$ y sean $u,v$ números complejos con $u^3$ y $v^3$ las raíces de $t^2+qt-\tfrac{p^3}{27}=0$ y $uv=-\tfrac p3$. Entonces $y=u+v$ es una raíz, y las otras dos son $\omega u+\omega^2v$ y $\omega^2u+\omega v$, con $\omega=e^{2\pi i/3}$. Explícitamente,

$$
y=\sqrt[3]{-\tfrac q2+\sqrt{\tfrac{q^2}4+\tfrac{p^3}{27}}}+\sqrt[3]{-\tfrac q2-\sqrt{\tfrac{q^2}4+\tfrac{p^3}{27}}}.\tag{14.1}
$$

**Demostración · [Proposición 14.2](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-cardano).** Con $y=u+v$: $y^3=u^3+v^3+3uv(u+v)=u^3+v^3-py$, porque $3uv=-p$. Por tanto $y^3+py+(-u^3-v^3)=0$, y basta $u^3+v^3=-q$. Las dos condiciones $u^3+v^3=-q$ y $u^3v^3=-\tfrac{p^3}{27}$ dicen que $u^3$ y $v^3$ son las raíces de $t^2+qt-\tfrac{p^3}{27}$, con discriminante $q^2+\tfrac{4p^3}{27}$. Cambiar $(u,v)$ por $(\omega u,\omega^2v)$ conserva $u^3$, $v^3$ y $uv$, y da las otras dos raíces. $\blacksquare$

∎

**Ejemplo 14.3** (un ejemplo clásico). Para $y^3+6y-20=0$: $p=6$, $q=-20$ y la resolvente es $t^2-20t-8=0$, con $t=10\pm\sqrt{108}$. Como $(1+\sqrt3)^3=10+6\sqrt3=10+\sqrt{108}$ y $(1-\sqrt3)^3=10-6\sqrt3=10-\sqrt{108}$, y además $uv=(1+\sqrt3)(1-\sqrt3)=-2=-p/3$, se tiene $u=1+\sqrt3$, $v=1-\sqrt3$ y $y=u+v=2$. De verdad, $2^3+12-20=0$. Las otras dos raíces son complejas, $-1\pm3i$.

Hay una rareza: $x^3-15x-4=0$ tiene tres raíces reales (una es $4$), pero la fórmula da $u^3,v^3=2\pm11i$ y obliga a pasar por los complejos. Lo notó Rafael Bombelli hacia 1572 ($u=2+i$, $v=2-i$ y $u+v=4$), y fue una de las razones para tomar en serio los números complejos.

La cuártica $y^4+py^2+qy+r=0$ se reduce a la cúbica: para cualquier $m$, $(y^2+m)^2=(2m-p)y^2-qy+(m^2-r)$, y el lado derecho es un cuadrado perfecto cuando su discriminante se anula, es decir cuando $8m^3-4pm^2-8rm+4pr-q^2=0$. Esa **cúbica resolvente** (*resolvent cubic*, la cúbica auxiliar que baja el grado) se resuelve con Cardano; con una de sus raíces, la cuártica se parte en dos cuadráticas, $y^2+m=\pm\bigl(sy-\tfrac q{2s}\bigr)$ con $s=\sqrt{2m-p}$.

*Diagrama: **Bajar de grado.** Cada fórmula reduce el problema a uno de grado menor: la cuadrática, a una raíz cuadrada; la cúbica, a una cuadrática y raíces cúbicas; la cuártica, a una cúbica y raíces cuadradas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-2))

> **Laboratorio interactivo: Fórmulas por grado: escribe un polinomio de grado 2, 3 o 4 y mira su fórmula por radicales aplicada paso a paso**
>
> Elige el grado y los coeficientes. El laboratorio quita el término de grado siguiente, calcula las cantidades intermedias de la fórmula (discriminante, resolvente, raíces cúbicas y cuadradas), da las raíces en el plano complejo y comprueba cada una evaluando el polinomio.
>
> El polinomio es mónico (su coeficiente de mayor grado es 1). Para el grado 3 se quita el término cuadrático; para el 4, el cúbico. Las fórmulas se aplican paso a paso con aritmética compleja y al final se evalúa el polinomio en cada raíz como comprobación.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-lab-2

¿Por qué funciona hasta el grado $4$ y se detiene? Lagrange (1770) lo estudió observando qué pasa cuando se permutan las raíces; esa es la pista que siguieron Ruffini, Abel y Galois, y la que sigue el resto del capítulo.

## Simetrías de las raíces: el grupo de Galois

Las raíces de $x^2-2$ son $\sqrt2$ y $-\sqrt2$, y desde el punto de vista del álgebra no se distinguen: cualquier ecuación con coeficientes racionales que cumple una la cumple la otra. Esa indistinguibilidad es una simetría: un **automorfismo** (*automorphism*: una biyección del cuerpo en sí mismo que respeta la suma y el producto) de $\mathbb Q(\sqrt2)$ que cambia $\sqrt2$ por $-\sqrt2$.

**Definición 14.4** (grupo de Galois). Sea $L/K$ una extensión de cuerpos ([Definición 11.1](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-extension)). Un automorfismo $\sigma\colon L\to L$ es **sobre $K$** si fija cada elemento de $K$. Los automorfismos forman un grupo con la composición, el **grupo de Galois** (*Galois group*) $\operatorname{Gal}(L/K)$. Si $L$ es el cuerpo de descomposición (*splitting field*) de $f\in K[x]$ ([Definición 11.12](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-descomposicion)), se escribe $\operatorname{Gal}(f)=\operatorname{Gal}(L/K)$.

**Proposición 14.5** (el grupo actúa sobre las raíces). Sea $L$ el cuerpo de descomposición de $f\in K[x]$ con raíces $\alpha_1,\dots,\alpha_n$. Todo $\sigma\in\operatorname{Gal}(f)$ permuta las raíces, y $\sigma\mapsto(\text{esa permutación})$ es un homomorfismo inyectivo $\operatorname{Gal}(f)\to S_n$: el grupo actúa **fielmente** (*faithfully*: solo la identidad deja quietas todas las raíces) sobre las raíces ([Definición 5.1](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-accion)). Si $f$ es irreducible, la acción es **transitiva** (*transitive*: cualquier raíz puede llevarse a cualquier otra).

**Demostración · [Proposición 14.5](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-accion).** Si $f=\sum a_kx^k$ con $a_k\in K$ y $f(\alpha)=0$, entonces $0=\sigma(f(\alpha))=\sum a_k\sigma(\alpha)^k=f(\sigma(\alpha))$: $\sigma(\alpha)$ es otra raíz. $\sigma$ es inyectiva, luego permuta las $n$ raíces. Es un homomorfismo porque $(\sigma\tau)(\alpha)=\sigma(\tau(\alpha))$. Es inyectivo porque $L=K(\alpha_1,\dots,\alpha_n)$ y un automorfismo que fija cada raíz y cada elemento de $K$ es la identidad. Si $f$ es irreducible y $\alpha,\beta$ son raíces, $K(\alpha)\cong K[x]/(f)\cong K(\beta)$ por [Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple), con $\alpha\mapsto\beta$; ese isomorfismo se extiende a un automorfismo de $L$ por la unicidad del cuerpo de descomposición ([Definición 11.12](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-descomposicion)), que lleva $\alpha$ a $\beta$. $\blacksquare$

∎

Cuántos son los automorfismos lo dice el grado.

**Teorema 14.6** (el orden del grupo de Galois). Si $L$ es el cuerpo de descomposición de un polinomio $f\in K[x]$ sin raíces repetidas (en característica $0$, basta que cada factor irreducible aparezca una vez), entonces $|\operatorname{Gal}(L/K)|=[L:K]$.

La idea: se cuenta paso a paso en la torre $K\subseteq K(\alpha_1)\subseteq K(\alpha_1,\alpha_2)\subseteq\cdots$. Un automorfismo de $K(\alpha)$ queda determinado por la raíz del polinomio minimal $m_\alpha$ a la que manda $\alpha$, y hay tantas elecciones como raíces distintas, o sea $\deg m_\alpha=[K(\alpha):K]$. Los grados se multiplican ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)), y las elecciones, también.

**Demostración · [Teorema 14.6](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-orden).** Se prueba algo más fuerte, por inducción sobre $[L:K]$: si $\sigma\colon K\to K'$ es un isomorfismo de cuerpos, $L$ es el cuerpo de descomposición de $f$ sobre $K$ y $L'$ el de $\sigma(f)$ sobre $K'$ (ni $f$ ni $\sigma(f)$ tienen raíces repetidas), entonces $\sigma$ tiene exactamente $[L:K]$ extensiones a isomorfismos $L\to L'$. El teorema es el caso $K'=K$, $L'=L$, $\sigma=\mathrm{id}$, porque las extensiones de $\mathrm{id}$ son los elementos de $\operatorname{Gal}(L/K)$.

Si $[L:K]=1$, entonces $L=K$ y hay una sola extensión. Si $[L:K]>1$, $f$ tiene una raíz $\alpha\in L$ que no está en $K$. Su minimal $m$ divide a $f$, es irreducible de grado $d=[K(\alpha):K]$ ([Teorema 11.9](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-simple)) y tiene $d$ raíces distintas en $L$. Entonces $\sigma(m)$ divide a $\sigma(f)$, que se parte en $L'$ con raíces distintas, así que $\sigma(m)$ tiene exactamente $d$ raíces distintas $\beta_1,\dots,\beta_d$ en $L'$. Una extensión de $\sigma$ a $L$ manda $\alpha$ a una de ellas (el cálculo de [Proposición 14.5](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-accion)), y su restricción a $K(\alpha)$ es el isomorfismo $K(\alpha)\to K'(\beta_j)$ que extiende a $\sigma$ y manda $\alpha\mapsto\beta_j$: existe por [Lema 11.14](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-extension-iso) y es único porque $\alpha$ genera $K(\alpha)$ sobre $K$. Ahora $L$ es el cuerpo de descomposición de $f$ sobre $K(\alpha)$ y $L'$ el de $\sigma(f)$ sobre $K'(\beta_j)$, con $[L:K(\alpha)]<[L:K]$; por la hipótesis de inducción cada uno de esos $d$ isomorfismos se extiende a $L$ de exactamente $[L:K(\alpha)]$ maneras. En total hay $d\,[L:K(\alpha)]=[K(\alpha):K]\,[L:K(\alpha)]=[L:K]$ extensiones, por la ley de la torre ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)). $\blacksquare$

∎

Para $x^2-2$ el grupo tiene $2$ elementos, la identidad y $\sqrt2\mapsto-\sqrt2$: es $S_2$. Para $x^3-2$, de raíces $\sqrt[3]2,\omega\sqrt[3]2,\omega^2\sqrt[3]2$ con $\omega=e^{2\pi i/3}$, el cuerpo de descomposición es $\mathbb Q(\sqrt[3]2,\omega)$, de grado $3\cdot2=6$, así que $\operatorname{Gal}(x^3-2)$ tiene orden $6$ y, al estar dentro de $S_3$, es todo $S_3$. Otra manera de verlo, con el [capítulo 5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html): la acción sobre las tres raíces es transitiva, la órbita de $\sqrt[3]2$ tiene $3$ puntos, su estabilizador solo puede cambiar $\omega$ por $\omega^2$ (tiene $2$ elementos) y $|G|=3\cdot2=6$.

Ahora el ejemplo que recorre el capítulo. Sea $\alpha=\sqrt[4]2$, la raíz real positiva de $x^4-2$. Las cuatro raíces son $\alpha,\ i\alpha,\ -\alpha,\ -i\alpha$, y en el plano complejo son los vértices de un cuadrado, el del [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) girado $45^\circ$. Se numeran en sentido antihorario como $1,2,3,4$: $\alpha=1$, $i\alpha=2$, $-\alpha=3$, $-i\alpha=4$.

*Diagrama: **El cuadrado de las raíces.** Las cuatro raíces de $x^4-2$ son los vértices de un cuadrado; $r$ (multiplicar por $i$) lo gira, y la conjugación compleja es el reflejo por el eje real.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-3))

El cuerpo de descomposición es $L=\mathbb Q(\alpha,i)$. Su grado es $8$: $x^4-2$ es irreducible por Eisenstein con $p=2$ ([Teorema 9.10](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-eisenstein)), así que $[\mathbb Q(\alpha):\mathbb Q]=4$; y $i\notin\mathbb Q(\alpha)$, que está dentro de $\mathbb R$, así que $[L:\mathbb Q(\alpha)]=2$.

*Diagrama: **La torre y los ocho automorfismos.** Cuatro elecciones para la imagen de $\alpha$ por dos para la imagen de $i$ dan los ocho automorfismos, tantos como el grado de $L$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-4))

Por [Teorema 14.6](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-orden), $\operatorname{Gal}(L/\mathbb Q)$ tiene $8$ elementos, y como $\alpha$ puede ir a cualquiera de las cuatro raíces e $i$ a $\pm i$, son exactamente los $\sigma_{k,\varepsilon}$ definidos por $\sigma_{k,\varepsilon}(\alpha)=i^k\alpha$ y $\sigma_{k,\varepsilon}(i)=\varepsilon i$, con $k\in\{0,1,2,3\}$ y $\varepsilon=\pm1$. Dos son especiales: $r=\sigma_{1,1}$ ($\alpha\mapsto i\alpha$, $i\mapsto i$), que multiplica cada raíz por $i$ y es la permutación $(1\ 2\ 3\ 4)$; y $\tau=\sigma_{0,-1}$, la conjugación compleja, que fija $\alpha$ y cambia $i$ por $-i$, o sea la permutación $(2\ 4)$ (fija las raíces reales $1$ y $3$). Se calcula $\tau r\tau^{-1}(\alpha)=\tau(r(\alpha))=\tau(i\alpha)=-i\alpha=r^{-1}(\alpha)$, y lo mismo sobre $i$: $\tau r\tau^{-1}=r^{-1}$. Con $r^4=\tau^2=\mathrm{id}$, es la presentación de $D_4$ del [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html), con $\tau$ en el papel de $rs$.

**Proposición 14.7** (el grupo de x⁴ − 2). $\operatorname{Gal}(x^4-2)\cong D_4$, y la acción sobre las raíces es la de $D_4$ sobre los vértices del cuadrado. Los ocho automorfismos son $e,r,r^2,r^3$ y los cuatro reflejos $\tau,\,r\tau,\,r^2\tau,\,r^3\tau$, que en la notación del capítulo 1 son, en ese orden, $rs=(2\ 4)$, $r^2s=(1\ 2)(3\ 4)$, $r^3s=(1\ 3)$ y $s=(1\ 4)(2\ 3)$.

**Demostración · [Proposición 14.7](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-d4).** Los $8$ automorfismos $\sigma_{k,\varepsilon}$ son distintos. Las potencias $r^k=\sigma_{k,1}$ ($k=0,\dots,3$) dan cuatro, y $\sigma_{k,-1}$ es el producto de $\tau$ con $r^k$ en algún orden: $\sigma_{k,-1}=r^k\tau$ (aplica $\tau$ y luego $r^k$: $\alpha\mapsto\alpha\mapsto i^k\alpha$ e $i\mapsto-i\mapsto-i$). Con $\tau r\tau^{-1}=r^{-1}$ la tabla de multiplicar es la de $D_4$. Calcular las permutaciones de los vértices de cada $r^k\tau$ da las listadas. $\blacksquare$

∎

> **Laboratorio interactivo: Permutar raíces: dibuja las raíces de x⁴ − 2 en el plano complejo y aplica los automorfismos como giros y reflejos del cuadrado que forman**
>
> Elige un automorfismo (o compón $r$ y $\tau$ paso a paso). Se dibuja cómo mueve las cuatro raíces, y se leen su permutación, su nombre en $D_4$, sus imágenes de $\alpha$ e $i$ y su orden.
>
> Cada automorfismo de ℚ(α, i) manda α a una raíz y i a ±i, y queda determinado por eso: son los ocho elementos de D₄. «Después» se aplica al resultado de «primero»: se componen de derecha a izquierda. Prueba con r y τ en los dos órdenes.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-lab-3

## La correspondencia entre subgrupos y subcuerpos, en un ejemplo

La teoría de Galois dice que los cuerpos entre $K$ y $L$ y los subgrupos de $\operatorname{Gal}(L/K)$ son lo mismo visto de dos maneras. Para un subgrupo $H$ se escribe $L^H=\{a\in L:\sigma(a)=a\ \forall\sigma\in H\}$, el **cuerpo fijo** (*fixed field*) de $H$, que es un cuerpo entre $K$ y $L$. Para un cuerpo intermedio $F$ se toma $\operatorname{Gal}(L/F)$, los automorfismos que además fijan $F$. Ambas operaciones invierten las inclusiones: a más grande el subgrupo, más chico el cuerpo.

En $L=\mathbb Q(\alpha,i)$ los diez subgrupos de $D_4$ (los del capítulo 1) tienen estos cuerpos fijos, con los generadores comprobados abajo:

- $\{e\}\leftrightarrow L$, de grado $8$, y $D_4\leftrightarrow\mathbb Q$, de grado $1$.
- $\langle r\rangle\leftrightarrow\mathbb Q(i)$; $\{e,r^2,rs,r^3s\}$ (diagonales) $\leftrightarrow\mathbb Q(\sqrt2)$; $\{e,r^2,s,r^2s\}$ (ejes) $\leftrightarrow\mathbb Q(\sqrt{-2})$: los tres de orden $4$ y grado $2$.
- $\langle r^2\rangle\leftrightarrow\mathbb Q(i,\sqrt2)$, de grado $4$.
- Los cuatro reflejos: $\langle rs\rangle\leftrightarrow\mathbb Q(\alpha)$, $\langle r^3s\rangle\leftrightarrow\mathbb Q(i\alpha)$, $\langle r^2s\rangle\leftrightarrow\mathbb Q((1+i)\alpha)$ y $\langle s\rangle\leftrightarrow\mathbb Q((1-i)\alpha)$, todos de grado $4$.

**Teorema 14.8** (correspondencia de Galois para x⁴ − 2). Sea $L=\mathbb Q(\alpha,i)$, $G=\operatorname{Gal}(L/\mathbb Q)\cong D_4$. Las funciones $H\mapsto L^H$ y $F\mapsto\operatorname{Gal}(L/F)$ son biyecciones inversas entre los diez subgrupos de $G$ y los diez cuerpos intermedios, con $[L^H:\mathbb Q]=[G:H]$. Además $H$ es normal en $G$ si y solo si $L^H$ es una **extensión normal** de $\mathbb Q$ (*normal extension*: el cuerpo de descomposición de algún polinomio sobre $\mathbb Q$), y entonces $\operatorname{Gal}(L^H/\mathbb Q)\cong G/H$.

**Demostración · [Teorema 14.8](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-correspondencia).** Primero un hecho general. Para un cuerpo intermedio $F$, sea $H=\operatorname{Gal}(L/F)$. Como $L$ es el cuerpo de descomposición de $x^4-2$ sobre $F$, [Teorema 14.6](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-orden) da $|H|=[L:F]$. Además $F\subseteq L^H$, y $\operatorname{Gal}(L/L^H)=H$: contiene a $H$ por definición de $L^H$ y está contenido en $\operatorname{Gal}(L/F)=H$ porque $F\subseteq L^H$. Aplicando [Teorema 14.6](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-orden) otra vez, $[L:L^H]=|H|=[L:F]$, luego $L^{\operatorname{Gal}(L/F)}=F$. Así $F\mapsto\operatorname{Gal}(L/F)$ es inyectiva.

Ahora la sobreyectividad, subgrupo por subgrupo. Sea $F_H$ el cuerpo generado por el elemento listado. Cada generador es fijo por $H$: $r^2$ fija $i$ y $\alpha^2=\sqrt2$; $\tau$ fija $\alpha$; $r^3s=\sigma_{2,-1}$ fija $i\alpha$, pues $(-i)(-\alpha)=i\alpha$; $r^2s=\sigma_{1,-1}$ fija $(1+i)\alpha$, pues $(1-i)\,i\alpha=(1+i)\alpha$; $s=\sigma_{3,-1}$ fija $(1-\,i)\alpha$; los tres subgrupos de orden $4$ fijan $i$, $\sqrt2$ e $i\sqrt2$. Los grados salen de los minimales: $x^4-2$ para $\alpha$ e $i\alpha$, $x^4+8$ para $(1\pm i)\alpha$, $x^2+1$, $x^2-2$ y $x^2+2$ para los cuadráticos, y $\mathbb Q(i,\sqrt2)$ tiene grado $4$ por la torre. En cada fila $[F_H:\mathbb Q]=[G:H]$, es decir $[L:F_H]=|H|$. Pero $H\subseteq\operatorname{Gal}(L/F_H)$ y este último tiene $[L:F_H]=|H|$ elementos: $H=\operatorname{Gal}(L/F_H)$. Por el hecho general, $L^H=F_H$. Hay entonces diez cuerpos distintos, uno por subgrupo, y no más (cada cuerpo intermedio corresponde a su $\operatorname{Gal}$, que es uno de los diez subgrupos).

Normalidad. Los seis subgrupos normales ($\{e\}$, $\langle r^2\rangle$, los tres de orden $4$ y $D_4$) tienen por cuerpos fijos $L$, $\mathbb Q(i,\sqrt2)$, $\mathbb Q(i)$, $\mathbb Q(\sqrt2)$, $\mathbb Q(\sqrt{-2})$ y $\mathbb Q$, que son cuerpos de descomposición de $x^4-2$, $(x^2+1)(x^2-2)$, $x^2+1$, $x^2-2$, $x^2+2$ y $x$. Los cuatro cuerpos de los reflejos no lo son: contienen una raíz de $x^4-2$ o de $x^4+8$ sin contener todas (por ejemplo $\mathbb Q(\alpha)\subset\mathbb R$ no contiene a $i\alpha$; y ningún reflejo fija $i$, luego $i\notin\mathbb Q((1\pm i)\alpha)$). Cuando $F=L^H$ es normal, $\sigma\mapsto\sigma|_F$ manda $G$ en $\operatorname{Gal}(F/\mathbb Q)$ con núcleo $H$ y es sobreyectiva, porque ambos lados tienen $[G:H]$ elementos: $\operatorname{Gal}(F/\mathbb Q)\cong G/H$. $\blacksquare$

∎

*Diagrama: **Dos retículos, uno invertido.** Un retículo (*lattice*) es un diagrama que ordena por inclusión, con lo chico abajo y lo grande arriba. A la izquierda los diez subgrupos de $D_4$; a la derecha los diez cuerpos intermedios, en el mismo lugar. Cada subgrupo y su cuerpo fijo están a la misma altura: lo grande se corresponde con lo chico.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-5))

Con esto, el retículo de cuerpos se lee en el del grupo. Dos cosas se ven en el ejemplo. Los cuerpos intermedios están contados: solo $10$, por mucho que $\mathbb Q(\alpha,i)$ parezca un espacio grande. Y lo normal se corresponde con lo normal: el subgrupo no normal $\langle s\rangle$ (el del capítulo 2) tiene por cuerpo fijo $\mathbb Q((1-i)\alpha)$, que no es normal sobre $\mathbb Q$; el cociente $D_4/\langle r^2\rangle\cong V_4$ es el grupo de Galois de $\mathbb Q(i,\sqrt2)$.

> **Laboratorio interactivo: El retículo de Galois: para x⁴ − 2, mira el diagrama de subgrupos y el de subcuerpos uno frente al otro**
>
> Toca un subgrupo o un cuerpo. Se resalta su pareja en el otro retículo y se leen el orden, el índice, el grado, si es normal y qué automorfismo fija qué elemento.
>
> Toca o enfoca un nodo de cualquiera de los dos retículos: se marca su pareja en el otro. Verde: normal; naranja: no normal. V₁ = {e, r², s, r²s} y V₂ = {e, r², rs, r³s}. Se calculan los subgrupos de D₄ por cerradura y se pregunta si cada uno es normal (gHg⁻¹ = H).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-lab-1

## Grupos resolubles

La condición que decide si hay fórmula es una propiedad del grupo: poder desarmarlo en pasos abelianos.

**Definición 14.9** (grupo resoluble). Un grupo $G$ es **resoluble** (*solvable group*) si existe una cadena $\{e\}=G_0\trianglelefteq G_1\trianglelefteq\cdots\trianglelefteq G_k=G$, donde cada $G_{i-1}$ es normal en $G_i$ y cada cociente $G_i/G_{i-1}$ es abeliano.

Todo grupo abeliano es resoluble (cadena de un paso). $S_3$ lo es: $\{e\}\trianglelefteq A_3\trianglelefteq S_3$, con cocientes $\mathbb Z/3\mathbb Z$ y $\mathbb Z/2\mathbb Z$ ([Definición 4.10](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-alternante)). $S_4$ también: $\{e\}\trianglelefteq V_4\trianglelefteq A_4\trianglelefteq S_4$, donde $V_4=\{e,(1\ 2)(3\ 4),(1\ 3)(2\ 4),(1\ 4)(2\ 3)\}$ es normal en $S_4$ (unión de una clase de conjugación) y los cocientes son $V_4$, $\mathbb Z/3\mathbb Z$ y $\mathbb Z/2\mathbb Z$. Y $D_4$: $\{e\}\trianglelefteq\langle r^2\rangle\trianglelefteq\langle r\rangle\trianglelefteq D_4$, con tres cocientes $\mathbb Z/2\mathbb Z$. El ejemplo de la sección anterior, $\operatorname{Gal}(x^4-2)$, es resoluble, y $x^4-2$ se resuelve por radicales: $\alpha=\sqrt[4]2$ e $i$.

*Diagrama: **Cadenas de cocientes abelianos.** $S_3$, $S_4$ y $D_4$ bajan hasta $\{e\}$ por pasos abelianos; $S_5$ baja hasta $A_5$ y ahí se detiene.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-6))

Para decidir si un grupo es resoluble hay una cadena canónica. El **subgrupo de conmutadores** (*commutator subgroup*) $G'$ es el generado por los $aba^{-1}b^{-1}$; es normal (el conjugado de un conmutador es un conmutador), y un cociente $G/N$ es abeliano si y solo si $G'\subseteq N$, porque $aNbN=bNaN$ equivale a $aba^{-1}b^{-1}\in N$. La **serie derivada** (*derived series*) es $G\supseteq G'\supseteq G''\supseteq\cdots$.

**Proposición 14.10** (la serie derivada). $G$ es resoluble si y solo si su serie derivada llega a $\{e\}$. Los subgrupos y los cocientes de un grupo resoluble son resolubles.

**Demostración · [Proposición 14.10](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-derivada).** Si la serie llega a $\{e\}$, ella misma es una cadena como la de la definición (cada cociente $G^{(j)}/G^{(j+1)}$ es abeliano). Recíprocamente, si $\{e\}=G_0\trianglelefteq\cdots\trianglelefteq G_k=G$ con cocientes abelianos, $G/G_{k-1}$ abeliano da $G'\subseteq G_{k-1}$, luego $G''\subseteq G_{k-1}'\subseteq G_{k-2}$, y así $G^{(j)}\subseteq G_{k-j}$: la serie llega a $\{e\}$ en $k$ pasos. Para un subgrupo $H$, la cadena $H\cap G_i$ tiene por cociente $(H\cap G_i)/(H\cap G_{i-1})$, que es isomorfo a un subgrupo de $G_i/G_{i-1}$ (primer teorema de isomorfismo, [Teorema 3.12](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-primer-iso)), y por tanto abeliano. Para un cociente $G/N$, la cadena $G_iN/N$ sirve. $\blacksquare$

∎

Con la serie derivada $S_5\supset A_5\supset A_5\supset\cdots$ se ve el problema: $A_5'=A_5$. Que esto es inevitable lo da un hecho sobre $A_5$, y se demuestra con lo del [capítulo 5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html).

**Lema 14.11** (A₅ es simple). Los únicos subgrupos normales de $A_5$ son $\{e\}$ y $A_5$ (un grupo así se llama **simple**, *simple group*). Como $A_5$ no es abeliano, no es resoluble.

**Demostración · [Lema 14.11](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-a5-simple).** Un subgrupo normal es unión de clases de conjugación y su orden divide a $60$. Las clases de $A_5$ son: la identidad ($1$); los productos de dos transposiciones disjuntas, como $(1\ 2)(3\ 4)$ ($15$ elementos); los $3$-ciclos ($20$); y los $5$-ciclos, que forman dos clases de $12$. Los tamaños salen de órbita-estabilizador: en $S_5$ esos elementos son $15$, $20$ y $24$, con centralizadores de orden $8$, $6$ y $5$; en $A_5$ el centralizador tiene solo los pares, $4$, $3$ y $5$, y la clase tiene $60/4=15$, $60/3=20$ y $60/5=12$ elementos (los $24$ cinco-ciclos se reparten en dos clases). Para que un subgrupo normal contenga $e$ y tenga orden que divide a $60$ hay que escoger de entre $\{15,20,12,12\}$ unos cuantos y sumar $1$: las sumas posibles $1,\ 13,\ 16,\ 21,\ 25,\ 28,\ 33,\ 36,\ 40,\ 45,\ 48,\ 60$ solo dividen a $60$ en $1$ y en $60$. Por tanto el subgrupo normal es $\{e\}$ o $A_5$. $\blacksquare$

∎

*Diagrama: **Por qué $A_5$ es simple.** La barra de $60$ elementos partida en sus cinco clases de conjugación, y las sumas $1+\ldots$ que podrían ser el orden de un subgrupo normal: solo $1$ y $60$ dividen a $60$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-7))

**Teorema 14.12** (S₅ no es resoluble). $S_5$ no es resoluble, y tampoco $S_n$ para $n\ge5$.

**Demostración · [Teorema 14.12](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-s5).** $A_5\le S_5$ y $A_5$ no es resoluble: si lo fuera, tendría una cadena $\{e\}=H_0\trianglelefteq\cdots\trianglelefteq H_k=A_5$ con cocientes abelianos y sin repeticiones ($k\ge1$). El penúltimo término $H_{k-1}$ es normal y propio en $A_5$, así que por [Lema 14.11](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-a5-simple) es $\{e\}$, y entonces $A_5=H_k/H_0$ sería abeliano, lo que no es. Como los subgrupos de un grupo resoluble son resolubles ([Proposición 14.10](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-derivada)), $S_5$ tampoco lo es. Para $n>5$, $S_5\le S_n$ (fijando los demás puntos). $\blacksquare$

∎

> **Laboratorio interactivo: ¿Resoluble? Elige S₃, S₄ o S₅ y mira su cadena de subgrupos con cocientes abelianos, o dónde se detiene**
>
> Elige un grupo. El laboratorio calcula su serie derivada con los conmutadores de todos los pares de elementos, muestra los órdenes y los cocientes de cada paso y dice si baja hasta $\{e\}$ o se queda atascada.
>
> Cada paso toma el subgrupo generado por todos los conmutadores aba⁻¹b⁻¹ del grupo anterior (la serie derivada). Si llega a {e}, el grupo es resoluble; si se repite un grupo no trivial, nunca llegará: está atascado.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-lab-4

## El teorema de Abel-Ruffini: idea de la demostración

Paolo Ruffini publicó en 1799 un argumento de que la quíntica general no se resuelve por radicales, con un hueco; Niels Henrik Abel dio una demostración completa en 1824. Évariste Galois dio el criterio exacto en una memoria escrita en 1830–1831. Murió en 1832, a los veinte años, tras un duelo; la noche anterior resumió sus ideas en una carta a su amigo Auguste Chevalier. Joseph Liouville publicó sus escritos en 1846.

**Teorema 14.13** (Abel–Ruffini y Galois). Sea $K$ un cuerpo de característica $0$ y $f\in K[x]$. (a) Si $f$ se resuelve por radicales, $\operatorname{Gal}(f)$ es resoluble. (b) Recíprocamente, si $\operatorname{Gal}(f)$ es resoluble, $f$ se resuelve por radicales. En consecuencia, si $\operatorname{Gal}(f)$ no es resoluble (por ejemplo, si es $S_5$), ninguna fórmula por radicales da las raíces de $f$.

La demostración completa necesita el teorema fundamental de la teoría de Galois, que queda fuera de este capítulo, pero la idea cabe en tres pasos.

*Diagrama: **Idea de (a).** Una torre de radicales sobre $K$ se vuelve, por el teorema fundamental, una cadena de subgrupos de $\operatorname{Gal}$; cada escalón de la torre es una extensión con grupo abeliano, y cada cociente de la cadena es ese grupo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-8))

Primero, se puede suponer que la torre empieza por agregar una **raíz de la unidad** $\zeta$ (*root of unity*: una solución de $x^n=1$; es **primitiva**, *primitive*, si sus potencias dan todas las demás; basta tomar el producto de todos los $n_i$) y que todo es normal sobre $K$ (se agregan los conjugados de lo que ya está). Segundo, los dos tipos de escalón dan grupos abelianos:

**Lema 14.14** (escalones radicales). (a) Si $\zeta$ es una raíz primitiva $n$-ésima de la unidad, $\operatorname{Gal}(K(\zeta)/K)$ es abeliano. (b) Si $K$ contiene una raíz primitiva $n$-ésima de la unidad y $\beta^n\in K$, $\operatorname{Gal}(K(\beta)/K)$ es isomorfo a un subgrupo de $\mathbb Z/n\mathbb Z$, y es abeliano.

**Demostración · [Lema 14.14](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-kummer).** (a) Cada $\sigma$ lleva $\zeta$ a otra raíz primitiva, $\sigma(\zeta)=\zeta^{a_\sigma}$ con $a_\sigma$ un entero módulo $n$ que tiene inverso. Entonces $\sigma\tau(\zeta)=\sigma(\zeta^{a_\tau})=\zeta^{a_\sigma a_\tau}=\tau\sigma(\zeta)$ y $\sigma\tau=\tau\sigma$ porque $\zeta$ genera $K(\zeta)$. (b) $\sigma(\beta)$ es raíz de $x^n-\beta^n$, cuyas raíces son $\zeta^j\beta$, luego $\sigma(\beta)=\zeta^{j_\sigma}\beta$. Como $\zeta\in K$ queda fijo, $\sigma\tau(\beta)=\sigma(\zeta^{j_\tau}\beta)=\zeta^{j_\tau}\zeta^{j_\sigma}\beta$, así que $\sigma\mapsto j_\sigma$ es un homomorfismo a $\mathbb Z/n\mathbb Z$, inyectivo porque $\sigma$ queda determinado por $\sigma(\beta)$. $\blacksquare$

∎

Tercero, por el teorema fundamental, la torre $K=K_0\subseteq K_1\subseteq\cdots\subseteq K_m=L'$ se corresponde con la cadena $\operatorname{Gal}(L'/K)=H_0\supseteq H_1\supseteq\cdots\supseteq H_m=\{e\}$ de grupos de Galois sobre cada $K_i$, y como cada $K_i/K_{i-1}$ es normal, $H_i\trianglelefteq H_{i-1}$ con $H_{i-1}/H_i\cong\operatorname{Gal}(K_i/K_{i-1})$ abeliano. Es la cadena de [Definición 14.9](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-resoluble): $\operatorname{Gal}(L'/K)$ es resoluble, y $\operatorname{Gal}(f)$ es un cociente suyo, luego también ([Proposición 14.10](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-derivada)). Para (b) se recorre la cadena al revés.

Una conexión con el capítulo 13. Allí se probó que si un número es construible, su grado sobre $\mathbb Q$ es una potencia de $2$ ([Teorema 13.4](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-grado)), y que el recíproco es falso. La teoría de Galois da la condición exacta.

**Teorema 14.15** (criterio de Galois para regla y compás). Un número real $a$ es construible con regla y compás si y solo si el cuerpo de descomposición del polinomio minimal de $a$ sobre $\mathbb Q$ tiene grado potencia de $2$; por [Teorema 14.6](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-orden), si y solo si $|\operatorname{Gal}(m_a)|$ es una potencia de $2$.

La demostración completa usa el teorema fundamental, que queda fuera de este capítulo; la idea es esta. Si $a$ es construible, está en una torre de extensiones de grado $2$ ([Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo)); si a cada escalón se le agregan también sus conjugados, se obtiene una torre de escalones de grado $\le2$ que termina en un cuerpo $M$ de grado $2^k$ con todas las raíces de $m_a$, así que el cuerpo de descomposición de $m_a$ está entre $\mathbb Q$ y $M$ y su grado divide a $2^k$ ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)). Al revés, un grupo de orden $2^k$ (un $2$-grupo, o en general un *$p$-group*: un grupo cuyo orden es potencia del primo $p$) tiene una cadena de subgrupos $G=H_0\supset H_1\supset\cdots\supset H_k=\{e\}$, cada uno de índice $2$ en el anterior; sus cuerpos fijos forman una torre de escalones de grado $2$, cada uno agrega una raíz cuadrada, y por [Teorema 13.3](https://aaramirez.github.io/mate-algebra/13-regla-y-compas.html#c13-cuerpo) todos sus números son construibles.

Para $x^3-2$ el grupo tiene orden $6$ (visto arriba): no es potencia de $2$, y por eso $\sqrt[3]2$ no es construible y el cubo no se duplica. El criterio es más fino que «el grado es potencia de $2$». El polinomio $x^4-x-1$ es irreducible, de grado $4$ y con raíces reales, pero su grupo es $S_4$, de orden $24$: su cúbica resolvente $x^3+4x-1$ es irreducible y su discriminante, $-283$, no es un cuadrado (`galois_group` lo confirma). Sus raíces, aunque tienen grado $4$, no se construyen. Y un grupo de orden potencia de $2$ siempre es resoluble (ejercicio 6), de modo que los números construibles se escriben con raíces cuadradas anidadas.

La demostración de que no hay fórmula **general** de grado $5$ queda así reducida a encontrar un ejemplo concreto cuyo grupo sea $S_5$. Con coeficientes que son letras $a_4,\dots,a_0$ el grupo de la quíntica general es $S_5$, pero basta con uno de coeficientes enteros.

## Un polinomio de grado 5 con grupo S₅

Se necesita un polinomio de grado primo $5$ irreducible con exactamente tres raíces reales. Hay una receta simple que lo asegura.

**Lema 14.16** (un 5-ciclo y una transposición). Un subgrupo de $S_5$ que contiene un $5$-ciclo y una transposición es $S_5$.

**Demostración · [Lema 14.16](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-generadores).** Sean $\rho$ el $5$-ciclo y $(a\ b)$ la transposición. Los puntos $a,b$ están en el único ciclo de $\rho$; para algún $k$ ($1\le k\le4$), $\rho^k(a)=b$, y $\rho^k$ es de nuevo un $5$-ciclo (su orden es $5$, que es primo). Renombrando los puntos queda $\rho^k=(1\ 2\ 3\ 4\ 5)$ y $(a\ b)=(1\ 2)$. Conjugar $(1\ 2)$ por potencias de $\rho^k$ da $(2\ 3),(3\ 4),(4\ 5)$. Con las transposiciones $(i\ i+1)$ se obtiene toda $(i\ j)$ con $i<j$, porque $(i\ j+1)=(j\ j+1)(i\ j)(j\ j+1)$, y toda permutación es producto de transposiciones ([Teorema 4.6](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-transposiciones)). $\blacksquare$

∎

**Teorema 14.17** (x⁵ − 4x + 2). El polinomio $f=x^5-4x+2$ es irreducible sobre $\mathbb Q$, tiene exactamente tres raíces reales y dos complejas no reales, y $\operatorname{Gal}(f)\cong S_5$. En consecuencia, no se resuelve por radicales.

**Demostración · [Teorema 14.17](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-quintica).** Irreducible: Eisenstein con $p=2$, porque $2$ divide a $-4$ y a $2$ y $4$ no divide a $2$ ([Teorema 9.10](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-eisenstein)). Raíces reales: $f'=5x^4-4$ se anula en $\pm a$ con $a=(4/5)^{1/4}\approx0{,}946$; $f(-a)\approx5{,}03>0$ y $f(a)\approx-1{,}03<0$, $f\to-\infty$ en $-\infty$ y $f\to+\infty$ en $+\infty$. Entonces hay una raíz real en cada uno de $(-\infty,-a)$, $(-a,a)$ y $(a,\infty)$, y no más (crece, decrece y crece); las otras dos son complejas conjugadas. Grupo: sea $G=\operatorname{Gal}(f)\le S_5$. Por [Proposición 14.5](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-accion) la acción sobre las $5$ raíces es transitiva; su órbita es de tamaño $5$ y divide a $|G|$ ([Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador)), así que $5\mid|G|$. Por [Teorema 5.13](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-cauchy) hay un elemento de orden $5$ que, en $S_5$, es un $5$-ciclo. La conjugación compleja, restringida al cuerpo de descomposición $L\subset\mathbb C$, es un automorfismo que fija las tres raíces reales y cambia las dos complejas: una transposición. Por [Lema 14.16](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-generadores), $G=S_5$. Por [Teorema 14.12](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-s5) no es resoluble y por [Teorema 14.13](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-abel-ruffini) no se resuelve por radicales. $\blacksquare$

∎

*Diagrama: **La quíntica sin fórmula.** A la izquierda la gráfica de $x^5-4x+2$ con sus tres raíces reales; a la derecha, la cadena de razones: irreducible, un $5$-ciclo, una transposición, $S_5$, no resoluble.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-diagrama-9))

No es que las raíces no existan: existen, son números concretos, y se calculan con tanta precisión como se quiera. Lo que no hay es una expresión con radicales para ellas. Tampoco todas las quínticas son iguales: $x^5-2$ tiene un grupo de orden $20$, resoluble, y sí se resuelve por radicales.

> **Laboratorio interactivo: Grado 5 con S₅: dibuja x⁵ − 4x + 2, cuenta sus raíces reales y mira cómo tres reales y dos complejas obligan al grupo a ser S₅**
>
> Cambia el término independiente $c$ de $x^5-4x+c$. Se dibuja la gráfica y las cinco raíces en el plano complejo; se leen el número de raíces reales, si aplica Eisenstein y qué concluye el argumento de la transposición.
>
> Los extremos de f están en ±(4/5)^¼ ≈ ±0,946 y valen c ± 3,026: con |c| ≤ 3 la gráfica cruza el eje tres veces; con |c| ≥ 4, una sola. El criterio de Eisenstein con p = 2 pide que 2 divida a c y 4 no.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#14-lab-5

### Práctica (en la terminal): Las raíces de x⁵ − 4x + 2 y su grupo de Galois

Vas a calcular las raíces de $x^5-4x+2$ de dos maneras (la segunda con la *matriz compañera*, *companion matrix*: una matriz cuyos autovalores son las raíces del polinomio), a contar las reales y a pedirle a SymPy su grupo de Galois (`galois_group`, desde SymPy 1.12; el polinomio debe ser irreducible). Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `quintica.py` dentro de `algebra-abstracta`.

```
"""Las raíces de x^5 - 4x + 2 y su grupo de Galois.

Uso: python quintica.py
"""
import numpy as np
from sympy import Poly, nroots, symbols
from sympy.polys.numberfields.galoisgroups import galois_group

x = symbols("x")
f = Poly(x**5 - 4 * x + 2, x)
print("irreducible sobre Q:", f.is_irreducible)
print("raíces reales:", f.count_roots(), "de", f.degree())
print("raíces numéricas (SymPy):", nroots(f, n=6))

# numpy.roots calcula los autovalores de la matriz compañera de f
A = np.zeros((5, 5))
A[1:, :-1] = np.eye(4)
A[:, -1] = [-2, 4, 0, 0, 0]
print("autovalores de la matriz compañera:", np.round(np.sort_complex(np.linalg.eigvals(A)), 5))

# El grupo de Galois de tres polinomios de grado 4 y 5
for g in (x**4 - 2, x**5 - 2, x**5 - 4 * x + 2):
    G, _ = galois_group(Poly(g, x))
    nombre = galois_group(Poly(g, x), by_name=True)[0].name
    print(f"{g}: orden {G.order()}, grupo {nombre}")
```

2. Córrelo:

```
# Windows
python quintica.py

# macOS y Linux
python3 quintica.py
```

En esta máquina, la salida fue:

```
irreducible sobre Q: True
raíces reales: 3 de 5
raíces numéricas (SymPy): [-1.51851, 0.508500, 1.24360, -0.116792 - 1.43845*I, -0.116792 + 1.43845*I]
autovalores de la matriz compañera: [-1.51851+0.j      -0.11679-1.43845j -0.11679+1.43845j  0.5085 +0.j
  1.2436 +0.j     ]
x**4 - 2: orden 8, grupo D4
x**5 - 2: orden 20, grupo M20
x**5 - 4*x + 2: orden 120, grupo S5
```

**Qué observar:** el polinomio tiene tres raíces reales y dos complejas conjugadas, y las dos maneras de calcularlas coinciden (la de NumPy es la de «autovalores de una matriz», porque no hay fórmula). Su grupo de Galois es $S_5$, de orden $120$, que no es resoluble: no hay expresión con radicales. Compáralo con $x^4-2$, de grupo $D_4$ de orden $8$, el del cuadrado, y con $x^5-2$, otro de grado $5$ pero de orden $20$ y resoluble (en SymPy `M20`, el grupo de Frobenius de orden $20$).

> **En la práctica.** **No hay fórmula, así que se calcula.** Cuando un ingeniero necesita las raíces de un polinomio de grado alto, no busca una fórmula: usa un método numérico. `numpy.roots` arma la matriz compañera del polinomio y devuelve sus autovalores, que son las raíces; el trabajo pesado lo hace el cálculo numérico de autovalores, tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html). Y cuando lo que se quiere es el *grupo* de Galois, no las raíces, hay programas: SymPy (`galois_group`), PARI/GP (`polgalois`) y Sage, que se apoya en PARI y GAP. Los usan quienes estudian cuerpos de números y sus simetrías.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Resuelve $y^3+9y-26=0$ con [Proposición 14.2](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-cardano).

**Pista.** Aquí $p=9$ y $q=-26$. La resolvente es $t^2-26t-27=0$.

**Solución.** $q^2/4+p^3/27=169+27=196=14^2$. Entonces $u^3=13+14=27$ y $v^3=13-14=-1$, es decir $u=3$, $v=-1$ y $y=2$. Verifica: $8+18-26=0$. Las otras dos raíces son $\omega\cdot3+\omega^2(-1)$ y su conjugada, complejas.

**Ejercicio 14.2** ★★☆. Halla el grupo de Galois de $x^4-5x^2+6$ sobre $\mathbb Q$ y di si es resoluble.

**Pista.** Factoriza: $x^4-5x^2+6=(x^2-2)(x^2-3)$. El cuerpo de descomposición es $\mathbb Q(\sqrt2,\sqrt3)$, de grado $4$ ([Teorema 11.3](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html#c11-torre)).

**Solución.** Por [Teorema 14.6](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-orden) el grupo tiene $4$ elementos. Cada automorfismo manda $\sqrt2\mapsto\pm\sqrt2$ y $\sqrt3\mapsto\pm\sqrt3$ con las cuatro combinaciones, y cada uno tiene orden $\le2$: es $V_4=\mathbb Z/2\mathbb Z\times\mathbb Z/2\mathbb Z$, abeliano, luego resoluble.

**Ejercicio 14.3** ★☆☆. Calcula $\tau r$ y $r\tau$ como automorfismos de $L=\mathbb Q(\alpha,i)$ (imágenes de $\alpha$ e $i$) y como permutaciones de las raíces. ¿Son iguales?

**Pista.** $\tau r$ es «primero $r$, después $\tau$». Aplícalos a $\alpha$ y a $i$.

**Solución.** $\tau r(\alpha)=\tau(i\alpha)=-i\alpha$ y $\tau r(i)=\tau(i)=-i$: es $\sigma_{3,-1}=s=(1\ 4)(2\ 3)$. $r\tau(\alpha)=r(\alpha)=i\alpha$ y $r\tau(i)=r(-i)=-i$: es $\sigma_{1,-1}=r^2s=(1\ 2)(3\ 4)$. No son iguales, porque $D_4$ no es abeliano ($\tau r=r^{-1}\tau$).

**Ejercicio 14.4** ★★☆. Demuestra que $\mathbb Q(i,\sqrt2)$ es el cuerpo fijo de $\langle r^2\rangle$ y que su grupo de Galois sobre $\mathbb Q$ es $V_4$.

**Pista.** $r^2$ lleva $\alpha\mapsto-\alpha$ y fija $i$. El grupo de Galois de $\mathbb Q(i,\sqrt2)$ es $G/\langle r^2\rangle$.

**Solución.** $r^2(i)=i$ y $r^2(\sqrt2)=r^2(\alpha^2)=(-\alpha)^2=\sqrt2$, así que $\mathbb Q(i,\sqrt2)\subseteq L^{\langle r^2\rangle}$; el primero tiene grado $4$ y el segundo, $8/2=4$ por [Teorema 14.8](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-correspondencia). Son iguales. $\langle r^2\rangle$ es normal (es el centro), y $\operatorname{Gal}(\mathbb Q(i,\sqrt2)/\mathbb Q)\cong D_4/\langle r^2\rangle\cong V_4$.

**Ejercicio 14.5** ★☆☆. Comprueba que $A_4$ es resoluble pero no abeliano, y escribe su serie derivada.

**Pista.** $V_4\trianglelefteq A_4$ y $A_4/V_4$ tiene orden $3$.

**Solución.** $A_4$ no es abeliano ($(1\ 2\ 3)$ y $(1\ 2)(3\ 4)$ no conmutan). Su cadena $\{e\}\trianglelefteq V_4\trianglelefteq A_4$ tiene cocientes $V_4$ y $A_4/V_4\cong\mathbb Z/3\mathbb Z$, abelianos. La serie derivada es $A_4'=V_4$ y $V_4'=\{e\}$.

**Ejercicio 14.6** ★★★. Demuestra que todo $p$-grupo finito es resoluble.

**Pista.** Por inducción sobre $|G|$: el centro $Z(G)$ no es trivial ([Teorema 5.11](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-p-grupo)). Si $N\trianglelefteq G$ y tanto $N$ como $G/N$ son resolubles, $G$ lo es.

**Solución.** Si $|G|=1$ es trivial. Si no, $Z(G)\ne\{e\}$ es abeliano (y normal), y $G/Z(G)$ tiene orden menor y es un $p$-grupo: resoluble por inducción, con cadena $\{e\}=\bar H_0\trianglelefteq\cdots\trianglelefteq\bar H_k=G/Z(G)$ de cocientes abelianos. Sean $H_i$ sus imágenes inversas en $G$: $Z(G)=H_0\trianglelefteq H_1\trianglelefteq\cdots\trianglelefteq H_k=G$ con $H_i/H_{i-1}\cong\bar H_i/\bar H_{i-1}$ (tercer teorema de isomorfismo, [Teorema 3.14](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-segundo-tercero)) abeliano. Anteponiendo $\{e\}\trianglelefteq Z(G)$ se tiene la cadena buscada.

**Ejercicio 14.7** ★★★. Demuestra que $x^5-6x+3$ tiene grupo de Galois $S_5$ sobre $\mathbb Q$.

**Pista.** Eisenstein con $p=3$. La derivada es $5x^4-6$, con ceros $\pm(6/5)^{1/4}\approx\pm1{,}047$. Evalúa $f$ en ellos.

**Solución.** Es irreducible por Eisenstein con $p=3$ ($3\mid-6$, $3\mid3$, $9\nmid3$). Con $a=(6/5)^{1/4}\approx1{,}047$: $f(-a)=-a^5+6a+3\approx8{,}02>0$ y $f(a)=a^5-6a+3\approx-2{,}02<0$. Como en [Teorema 14.17](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-quintica), hay tres raíces reales y dos complejas, y la misma demostración da $\operatorname{Gal}(f)=S_5$.

**Ejercicio 14.8** ★★★. El polinomio $x^5-2$ tiene grupo de Galois de orden $20$ (el cuerpo de descomposición es $\mathbb Q(\beta,\zeta)$ con $\beta=\sqrt[5]2$ y $\zeta=e^{2\pi i/5}$, de grado $5\cdot4=20$). Usa [Lema 14.14](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html#c14-kummer) para ver que es resoluble.

**Pista.** Considera la torre $\mathbb Q\subset\mathbb Q(\zeta)\subset\mathbb Q(\zeta,\beta)$.

**Solución.** $\operatorname{Gal}(\mathbb Q(\zeta)/\mathbb Q)$ es abeliano, de orden $4$, por la parte (a) del lema; $\operatorname{Gal}(\mathbb Q(\zeta,\beta)/\mathbb Q(\zeta))$ es abeliano, subgrupo de $\mathbb Z/5\mathbb Z$ (parte (b), pues $\zeta$ está en la base). Los dos son cocientes sucesivos de $\operatorname{Gal}(x^5-2)$: $\{e\}\trianglelefteq\operatorname{Gal}(L/\mathbb Q(\zeta))\trianglelefteq\operatorname{Gal}(L/\mathbb Q)$. Es resoluble, y $x^5-2$ se resuelve por radicales: sus raíces son $\zeta^j\sqrt[5]2$.

## Con la IA

### Prompt para la IA: Mi propio retículo de Galois

```
Elige un polinomio de grado 4 con grupo de Galois $D_4$ distinto de $x^4-2$ (por ejemplo $x^4-3$) y guíame, sin darme la respuesta, a calcular su cuerpo de descomposición, su grado y su grupo, y a emparejar cada subgrupo con su cuerpo fijo. Al final pídeme que verifique los grados con SymPy (`minimal_polynomial`) y revisa mi tabla.
```

### Prompt para la IA: Una quíntica a mi medida

```
Dame tres polinomios de grado 5 con coeficientes enteros: uno con grupo $S_5$, uno resoluble y uno reducible. No me digas cuál es cuál: pídeme que decida con el criterio de Eisenstein, el número de raíces reales y `galois_group`, y después revisa mi razonamiento. Pregúntame también por qué $x^5-4x+2$ y no $x^5-4x+4$.
```

## La idea clave

Un polinomio se resuelve por radicales si y solo si su grupo de Galois es resoluble.

## Pruébate

### Pruébate

- **¿Qué es resolver por radicales?**
  Respuesta: Dar las raíces con sumas, restas, productos, cocientes y raíces $n$-ésimas de los coeficientes; formalmente, una torre de extensiones $K(\beta)$ con $\beta^n$ ya en el cuerpo anterior.
- **¿Qué es el grupo de Galois de un polinomio?**
  Respuesta: El grupo de automorfismos de su cuerpo de descomposición que fijan $K$; actúa fielmente sobre las raíces, así que es un subgrupo de $S_n$.
- **¿Cuántos elementos tiene?**
  Respuesta: El grado del cuerpo de descomposición, $[L:K]$ (si no hay raíces repetidas).
- **¿Cuál es el grupo de $x^4-2$?**
  Respuesta: $D_4$, de orden $8$: las simetrías del cuadrado formado por sus raíces.
- **¿Qué dice la correspondencia de Galois?**
  Respuesta: Los subgrupos y los cuerpos intermedios se emparejan invirtiendo las inclusiones; los subgrupos normales, con las extensiones normales.
- **¿Qué es un grupo resoluble?**
  Respuesta: Uno con una cadena $\{e\}\trianglelefteq G_1\trianglelefteq\cdots\trianglelefteq G$ de cocientes abelianos; equivalente: su serie derivada llega a $\{e\}$.
- **¿Por qué $S_5$ no es resoluble?**
  Respuesta: Contiene a $A_5$, que es simple y no abeliano.
- **¿Por qué $x^5-4x+2$ no se resuelve por radicales?**
  Respuesta: Es irreducible con tres raíces reales; su grupo contiene un $5$-ciclo y una transposición, así que es $S_5$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las funciones elípticas y cómo resolvieron Hermite y Kronecker la quíntica con ellas, ya que los radicales no alcanzan?
   Pista: busca «Hermite Kronecker quintic elliptic modular functions».
2. ¿Qué es la forma normal de Bring–Jerrard y por qué toda quíntica se reduce a $x^5+ax+b=0$?
   Pista: busca «Bring–Jerrard quintic Tschirnhaus transformation».
3. ¿Qué significa que una extensión sea *separable* y por qué en característica $p$ los polinomios pueden tener raíces repetidas aunque sean irreducibles?
   Pista: busca «separable extension perfect field inseparable polynomial».
4. ¿Qué es el problema inverso de Galois y por qué no se sabe si todo grupo finito es el grupo de Galois de una extensión de $\mathbb Q$?
   Pista: busca «inverse Galois problem».
5. ¿Cómo se calcula en la práctica el grupo de Galois de un polinomio de grado $\ge6$, con resolventes o reducciones módulo primos?
   Pista: busca «Chebotarev Frobenius cycle type Galois group computation».
6. ¿Qué es el discriminante de un polinomio y qué dice sobre si el grupo de Galois está dentro de $A_n$?
   Pista: busca «discriminant polynomial Galois group alternating group».

## Para saber más

### Para saber más

- [Abel–Ruffini theorem](https://en.wikipedia.org/wiki/Abel%E2%80%93Ruffini_theorem) · enunciado, historia y la demostración con grupos resolubles, en inglés
- [Galois theory](https://en.wikipedia.org/wiki/Galois_theory) · correspondencia fundamental, ejemplos y la solubilidad por radicales, en inglés
- [Solvable group](https://en.wikipedia.org/wiki/Solvable_group) · definiciones equivalentes, serie derivada y ejemplos, en inglés
- [Cubic equation](https://en.wikipedia.org/wiki/Cubic_equation) · la fórmula de Cardano, el caso irreducible y la historia, en inglés
- [Quartic function](https://en.wikipedia.org/wiki/Quartic_function) · la solución de Ferrari por la cúbica resolvente, en inglés
- [Biografía de Évariste Galois](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) · MacTutor, la vida y las cartas de la última noche, en inglés
- [Cálculo de grupos de Galois en SymPy](https://docs.sympy.org/latest/modules/polys/numberfields.html) · galois_group y los grupos de Galois transitivos, en inglés
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · raíces como autovalores de la matriz compañera, en inglés
