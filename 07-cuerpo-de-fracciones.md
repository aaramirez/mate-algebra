---
titulo: "El cuerpo de fracciones y la localización"
curso: "Álgebra abstracta"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El cuerpo de fracciones y la localización

*En los enteros no se puede dividir, y la escuela lo resolvió inventando las fracciones. Este capítulo muestra que esa invención no usa nada especial de los enteros: funciona en cualquier anillo donde un producto cero obligue a un factor cero. Con la misma receta, los polinomios producen las funciones racionales, y cada anillo de ese tipo vive dentro de un cuerpo mínimo, el único que lo contiene sin sobrar nada. Y si no se quiere dividir entre todo, sino solo entre una parte, la receta da la localización: dividir entre los impares y no entre los pares.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Generalizar la construcción de los racionales (en Sistemas numéricos)

En los enteros, la ecuación $4x=3$ no tiene solución. En los polinomios $\mathbb Q[x]$, la ecuación $x\cdot y=1$ tampoco: ningún polinomio multiplicado por $x$ da $1$. En los dos casos falta una división. El [capítulo 6](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html) dejó claro que solo en los cuerpos se divide siempre; la pregunta es si cada anillo se puede **meter** dentro de un cuerpo.

La respuesta para $\mathbb Z$ ya se dio en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/04-racionales.html): los racionales se construyen como clases de pares. No hay que repetirla, pero sí recordar su esqueleto, porque este capítulo la va a copiar palabra por palabra con otro anillo.

1. Se toman los **pares** $(a,b)$ de enteros con $b\ne0$.
2. Se declara $(a,b)\sim(c,d)$ cuando $ad=bc$, que es «$a/b=c/d$» sin usar la división.
3. Se definen la suma $\frac ab+\frac cd=\frac{ad+bc}{bd}$ y el producto $\frac ab\cdot\frac cd=\frac{ac}{bd}$.
4. Se demuestra que $\sim$ es una equivalencia, que las operaciones no dependen del representante y que el resultado es un cuerpo, en el que $a$ se identifica con $\frac a1$.

> **Imagínalo así.** Una fracción es una fotografía que se puede ampliar o reducir: $\frac34$, $\frac68$ y $\frac{9}{12}$ son la misma foto a distintos tamaños. Dos fotos son «la misma» si, al cruzar los lados, salen iguales: $3\cdot8=4\cdot6$. Para que esa regla de cruzar tenga sentido hace falta que ningún lado se **anule** al ampliar. En ese cuidado está todo el capítulo.

¿Qué usó la construcción de $\mathbb Z$? Mirando los cuatro pasos, solo estas propiedades: que el producto es conmutativo, que existe el $1$ y, en un único lugar, que **un producto cero obliga a un factor cero**. Ese lugar es la transitividad de $\sim$: de $ad=bc$ y $cf=de$ se obtiene $d(af-be)=0$, y para concluir $af=be$ hay que poder cancelar $d\ne0$. También lo usa el denominador $bd$ de la suma, que tiene que seguir siendo distinto de cero.

**Observación 7.1** (sin dominio, la construcción se rompe). En $\mathbb Z/6\mathbb Z$ se tiene $(2,1)\sim(0,3)$, porque $2\cdot3=0=1\cdot0$, y $(0,3)\sim(4,1)$, porque $0\cdot1=0=3\cdot4$ (en $\mathbb Z/6\mathbb Z$, $12=0$). Pero $(2,1)\not\sim(4,1)$, porque $2\cdot1=2\ne4=1\cdot4$. La relación no es transitiva: el divisor de cero $3$ en el denominador lo arruina todo.

Por eso el anillo de partida debe ser un dominio de integridad ([Definición 6.3](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-clases)). Y ahora el recorrido tiene cuatro pasos que se escriben igual en cualquier dominio.

*Diagrama: **La misma construcción en dos columnas.** A la izquierda, $\mathbb Z\to\mathbb Q$; a la derecha, un dominio $D\to\operatorname{Frac}(D)$. Cuatro filas con las mismas cuatro frases: los pares $(a,b)$ con $b\ne0$ en el dominio de partida; la relación $ad=bc$; la suma y el producto con las fórmulas de siempre; y el resultado, un cuerpo que contiene a $\mathbb Z$, o a $D$, como las fracciones $\frac a1$. En la columna de la derecha, un cuadro dice dónde se usa la hipótesis de dominio: en la transitividad y en $bd\ne0$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-1))

*Diagrama: **Dónde falla sin dominio.** Los tres pares $(2,1)$, $(0,3)$ y $(4,1)$ de $\mathbb Z/6\mathbb Z$ en fila. Una flecha doble marcada «$\sim$» une el primero con el segundo y otra une el segundo con el tercero. Una flecha tachada, marcada «$\not\sim$», une el primero con el tercero por debajo. Un recuadro explica que el culpable es el divisor de cero $3\cdot2=0$ en el denominador.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-2))

## El cuerpo de fracciones de un dominio de integridad

**Definición 7.2** (cuerpo de fracciones). Sea $D$ un dominio de integridad. Sobre los pares $D\times(D\setminus\{0\})$ se define $(a,b)\sim(c,d)\iff ad=bc$. El **cuerpo de fracciones** (*field of fractions*) de $D$ es el conjunto de las clases, que se escriben $\frac ab$ o $a/b$,

$$
\operatorname{Frac}(D)=\big(D\times(D\setminus\{0\})\big)/{\sim},
$$

con la suma $\frac ab+\frac cd=\frac{ad+bc}{bd}$ y el producto $\frac ab\cdot\frac cd=\frac{ac}{bd}$.

Ejemplos. $\operatorname{Frac}(\mathbb Z)=\mathbb Q$. $\operatorname{Frac}(K[x])=K(x)$, el cuerpo de las funciones racionales de la cuarta sección. $\operatorname{Frac}(\mathbb Z[i])=\mathbb Q(i)$, los $a+bi$ con $a,b$ racionales (ejercicio 6): por ejemplo $\frac{1+i}{2-i}=\frac{(1+i)(2+i)}{5}=\frac{1+3i}{5}$. $\operatorname{Frac}(\mathbb Z[x])=\mathbb Q(x)$. Si $D$ ya es un cuerpo, $\operatorname{Frac}(D)=D$: no se agrega nada, porque ya se puede dividir. Contraejemplo: $\mathbb Z/6\mathbb Z$ no es dominio, y no tiene cuerpo de fracciones: se acaba de ver por qué.

**Teorema 7.3** (la construcción está bien definida). La relación $\sim$ es una equivalencia, y la suma y el producto de [Definición 7.2](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-fracciones) no dependen de los representantes. Es decir: si $(a,b)\sim(a',b')$ y $(c,d)\sim(c',d')$, entonces $(ad+bc,\,bd)\sim(a'd'+b'c',\,b'd')$ y $(ac,\,bd)\sim(a'c',\,b'd')$. Los denominadores $bd$ no son cero.

La idea: es exactamente la prueba de [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/04-racionales.html), y donde allí se cancelaba un entero distinto de cero, aquí se cancela un elemento de un dominio.

**Demostración · [Teorema 7.3](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-bien-definido).** Por ser $D$ un dominio, $b,d\ne0$ implica $bd\ne0$. Reflexiva y simétrica son inmediatas ($ab=ba$; $ad=bc\Rightarrow cb=da$). Transitiva: de $ad=bc$ y $cf=de$ sale $adf=bcf=bde$, es decir, $d(af-be)=0$, y como $d\ne0$ y $D$ es dominio, $af=be$ ([Proposición 6.5](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidad-divisor)). Producto: con $ab'=ba'$ y $cd'=dc'$, $(ac)(b'd')=(ab')(cd')=(ba')(dc')=(bd)(a'c')$. Suma, cambiando solo el primer representante: $(ad+bc)b'd=ab'd^2+bb'cd$ y $(a'd+b'c)bd=a'bd^2+bb'cd$ son iguales porque $ab'=a'b$; cambiar el segundo es simétrico, y la transitiva encadena los dos cambios. $\blacksquare$

∎

**Teorema 7.4** (Frac(D) es un cuerpo que contiene a D). $\operatorname{Frac}(D)$ es un cuerpo, con cero $\frac01$, uno $\frac11$, opuesto $-\frac ab=\frac{-a}b$ e inverso $\left(\frac ab\right)^{-1}=\frac ba$ si $a\ne0$. La función $\iota\colon D\to\operatorname{Frac}(D)$, $\iota(a)=\frac a1$, es un homomorfismo inyectivo de anillos.

**Demostración · [Teorema 7.4](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-cuerpo-fracciones).** Por [Teorema 7.3](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-bien-definido) se puede calcular con cualquier representante, y los axiomas de anillo se reducen a identidades en $D$. Por ejemplo, la distributiva: $\frac ab\left(\frac cd+\frac ef\right)=\frac{a(cf+de)}{bdf}$ y $\frac{ac}{bd}+\frac{ae}{bf}=\frac{b\,a(cf+de)}{b\cdot bdf}$, que son la misma clase porque $\frac{bx}{by}=\frac xy$ (de $(bx)y=(by)x$). Neutros: $\frac ab+\frac01=\frac ab$ y $\frac ab\cdot\frac11=\frac ab$. Opuesto: $\frac ab+\frac{-a}b=\frac{0}{b^2}=\frac01$. Inverso: $\frac ab\ne\frac01$ quiere decir $a\cdot1\ne b\cdot0$, es decir, $a\ne0$; entonces $(b,a)$ es un par permitido y $\frac ab\cdot\frac ba=\frac{ab}{ba}=\frac11$. Además $\frac11\ne\frac01$ porque $1\ne0$. Para $\iota$: $\frac a1+\frac b1=\frac{a+b}1$, $\frac a1\cdot\frac b1=\frac{ab}1$ y $\frac11=1$; es inyectiva porque $\frac a1=\frac b1$ significa $a=b$. $\blacksquare$

∎

Desde aquí $D$ se identifica con su imagen: se escribe $a$ en lugar de $\frac a1$, y $D\subseteq\operatorname{Frac}(D)$. Todo elemento de $\operatorname{Frac}(D)$ es un cociente $ab^{-1}$ de dos elementos de $D$, y por eso no sobra nada.

*Diagrama: **Cada dominio, dentro de su cuerpo.** Cuatro filas de cajas anidadas, cada una un dominio dentro de su cuerpo de fracciones y este dentro de un cuerpo mayor. Primera: $\mathbb Z\subset\mathbb Q\subset\mathbb R$. Segunda: $\mathbb Z[i]\subset\mathbb Q(i)\subset\mathbb C$. Tercera: $K[x]\subset K(x)$. Cuarta: $\mathbb Z[x]\subset\mathbb Q(x)$. En cada fila, el cuerpo del medio va resaltado y lleva el rótulo «Frac».* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-3))

> **Laboratorio interactivo: La misma construcción dos veces: arma ℚ desde Z y K(x) desde K[x] en dos columnas paralelas, con las mismas definiciones**
>
> A la izquierda se escriben dos fracciones de enteros y a la derecha dos fracciones de polinomios con coeficientes racionales. Un paso a la vez (igualdad con la prueba cruzada $ad=bc$, suma, producto, inverso), el laboratorio calcula en las dos columnas con las mismas fórmulas y reduce el resultado. Un botón cambia un representante por otro equivalente y muestra que el resultado, aunque se vea distinto, es la misma clase.
>
> Las dos columnas usan exactamente las mismas fórmulas. Cambiar de representante (multiplicar arriba y abajo por k o por h) no cambia el resultado, aunque se vea distinto, porque es la misma clase.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-lab-2

## La propiedad universal

Hasta aquí $\operatorname{Frac}(D)$ es una construcción. Lo que la justifica es una propiedad que la caracteriza, la **propiedad universal** (*universal property*): es el cuerpo **más pequeño** que contiene a $D$, y cualquier homomorfismo inyectivo de $D$ en un cuerpo se extiende a él de una sola manera. Se enuncia con funciones, sin lenguaje de categorías.

**Teorema 7.5** (propiedad universal del cuerpo de fracciones). Sea $D$ un dominio de integridad, $K$ un cuerpo y $f\colon D\to K$ un homomorfismo de anillos **inyectivo**. Entonces existe un único homomorfismo $F\colon\operatorname{Frac}(D)\to K$ con $F(a/1)=f(a)$ para todo $a\in D$. Se cumple $F(a/b)=f(a)f(b)^{-1}$.

La idea: si $F$ existe, $F(a/b)$ debe ser $f(a)f(b)^{-1}$, porque $\frac ab\cdot\frac b1=\frac a1$. Eso prueba la unicidad, y basta ver que esa fórmula está bien definida y respeta las operaciones.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-universal).** Unicidad: de $\frac ab\cdot\frac b1=\frac a1$ sale $F(\frac ab)f(b)=f(a)$, y $f(b)\ne0$ porque $f$ es inyectiva y $b\ne0$; luego $F(\frac ab)=f(a)f(b)^{-1}$. Existencia: se toma esa fórmula. Bien definida: si $\frac ab=\frac cd$, entonces $ad=bc$, $f(a)f(d)=f(b)f(c)$, y dividiendo entre $f(b)f(d)\ne0$ queda $f(a)f(b)^{-1}=f(c)f(d)^{-1}$. Suma: $F(\frac{ad+bc}{bd})=\big(f(a)f(d)+f(b)f(c)\big)f(b)^{-1}f(d)^{-1}=f(a)f(b)^{-1}+f(c)f(d)^{-1}$. Producto y $F(1)=1$ son directos. $\blacksquare$

∎

**Corolario 7.6** (el menor cuerpo que contiene a D). Si $D$ es un subanillo de un cuerpo $L$, entonces $\{ab^{-1}:a,b\in D,\ b\ne0\}$ es un **subcuerpo** (*subfield*) de $L$ isomorfo a $\operatorname{Frac}(D)$, y está contenido en todo subcuerpo de $L$ que contenga a $D$. En particular, si $L$ es un cuerpo que contiene a $D$ y todo elemento de $L$ es un cociente de elementos de $D$, entonces $L\cong\operatorname{Frac}(D)$.

**Demostración · [Corolario 7.6](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-minimo).** Se aplica [Teorema 7.5](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-universal) a la inclusión $D\subseteq L$: la imagen de $F$ es el conjunto $\{ab^{-1}\}$, y $F$ es inyectiva porque su dominio es un cuerpo ([Proposición 6.17](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cuerpo-inyectivo)). Todo subcuerpo que contenga a $D$ contiene a cada $ab^{-1}$. $\blacksquare$

∎

Ejemplos. $\mathbb Z\subset\mathbb C$ da $\mathbb Q\subset\mathbb C$, y en general $\mathbb Q$ vive dentro de todo cuerpo en el que $n\cdot1\ne0$ para todo $n\ne0$. La inclusión $\mathbb Z[i]\subset\mathbb C$ da $\mathbb Q(i)=\{a+bi:a,b\in\mathbb Q\}\subset\mathbb C$, el menor subcuerpo de $\mathbb C$ que contiene a $i$. Y $\mathbb Z[\sqrt{-5}]\subset\mathbb C$ da $\mathbb Q(\sqrt{-5})$. Esto es lo que vuelve a aparecer en el [capítulo 11](https://aaramirez.github.io/mate-algebra/11-extensiones-de-cuerpos.html) con las extensiones de cuerpos. La misma propiedad dice, en el lenguaje de la [Teoría de categorías](https://aaramirez.github.io/mate-teoria-de-categorias/temario.html), que $\operatorname{Frac}$ resuelve un problema universal.

¿Qué pasa si $f$ no es inyectiva? Tómese la reducción $\mathbb Z\to\mathbb F_7$. Allí $7\mapsto0$, y la fracción $\frac17$ no tendría imagen, porque $f(7)^{-1}=0^{-1}$ no existe. La hipótesis de inyectividad es justo lo que impide eso: un homomorfismo $\mathbb Z\to K$ es inyectivo exactamente cuando $K$ tiene **característica** (*characteristic*) $0$, es decir, cuando $n\cdot1\ne0$ para todo $n\ne0$.

*Diagrama: **El triángulo de la propiedad universal.** Un triángulo de tres objetos. Arriba a la izquierda, $D$; arriba a la derecha, $\operatorname{Frac}(D)$; abajo, $K$. Una flecha $\iota$ va de $D$ a $\operatorname{Frac}(D)$ y se marca «$a\mapsto a/1$»; una flecha $f$ (inyectiva) va de $D$ a $K$; una flecha punteada $F$ va de $\operatorname{Frac}(D)$ a $K$ y se marca «única, $a/b\mapsto f(a)f(b)^{-1}$». A la derecha, el caso $D=\mathbb Z$, $K=\mathbb R$: $F(\frac34)=3\cdot4^{-1}=0{,}75$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-4))

*Diagrama: **Con $f$ inyectiva se extiende, sin ella no.** Dos paneles. A la izquierda, $\mathbb Z\to\mathbb R$ (inyectivo): la fracción $\frac{3}{5}$ se manda al punto $0{,}6$ de la recta real, y la fracción $\frac17$ al punto $0{,}142857\ldots$; todas las fracciones tienen imagen. A la derecha, $\mathbb Z\to\mathbb F_7$, un reloj de siete marcas $0$ a $6$: $\frac35\mapsto3\cdot5^{-1}=3\cdot3=2$, con una flecha al 2; en cambio, $\frac17$ lleva una flecha tachada, porque $7\mapsto0$ y no se puede dividir entre $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-5))

> **Laboratorio interactivo: La propiedad universal: elige el cuerpo de llegada y mira cuándo ℤ→K se extiende, de una sola forma, a ℚ**
>
> Elige el cuerpo de llegada: $\mathbb R$ (el homomorfismo $\mathbb Z\to\mathbb R$ es inyectivo) o un cuerpo finito $\mathbb F_p$ (no lo es). Escribe una fracción $\frac ab$, y también otro representante de la misma. El laboratorio calcula $F(\frac ab)=f(a)f(b)^{-1}$ con los dos representantes y muestra que coinciden, comprueba $F(x+y)=F(x)+F(y)$ y $F(xy)=F(x)F(y)$ con una segunda fracción, y dibuja las imágenes en la recta (o en el reloj de $\mathbb F_p$). Con $\mathbb F_p$ y $p\mid b$, el laboratorio muestra que la extensión no existe.
>
> F(a/b) = f(a)·f(b)⁻¹, la única forma posible. En ℝ siempre está bien definida; en 𝔽ₚ falla cuando p divide a un denominador.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-lab-3

## Funciones racionales como fracciones de polinomios

Sea $K$ un cuerpo (por ejemplo $\mathbb Q$ o $\mathbb F_p$). $K[x]$ es un dominio, porque el grado de un producto es la suma de los grados y no hay divisores de cero ([Teorema 9.1](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-euclideo)). Su cuerpo de fracciones tiene nombre propio.

**Definición 7.7** (funciones racionales). El cuerpo de **funciones racionales** (*rational function field*) sobre $K$ es $K(x)=\operatorname{Frac}(K[x])$: sus elementos son fracciones $\frac{p}{q}$ con $p,q\in K[x]$ y $q\ne0$, con $\frac pq=\frac{p'}{q'}$ si $pq'=qp'$.

Ejemplo: $\frac{x^2-1}{x^2+x}=\frac{x-1}{x}$, porque $(x^2-1)\cdot x=(x^2+x)(x-1)$. Contraejemplo: $\frac1x\ne\frac{1}{x+1}$.

Como con los racionales, cada fracción tiene un representante preferido, el «simplificado». Hace falta el máximo común divisor de polinomios y la identidad de Bézout, que el [capítulo 9](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html) construye con la división con resto ([Definición 9.4](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html#c09-mcd)).

**Proposición 7.8** (forma irreducible en K(x)). Todo elemento de $K(x)$ tiene un único representante $\frac pq$ con $\operatorname{mcd}(p,q)=1$ y $q$ **mónico** (coeficiente principal 1).

**Demostración · [Proposición 7.8](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-forma-irreducible).** Existencia: se divide numerador y denominador entre su $\operatorname{mcd}$, y después entre el coeficiente principal del denominador. Unicidad: si $\frac pq=\frac{p'}{q'}$ con ambos así, $pq'=qp'$, y como $\operatorname{mcd}(p,q)=1$ existen $u,v$ con $up+vq=1$. Multiplicando por $q'$, $q'=upq'+vqq'=uqp'+vqq'=q(up'+vq')$: $q\mid q'$. Por simetría $q'\mid q$, y como ambos son mónicos, $q=q'$. Cancelando $q$ en $pq'=qp'$ queda $p=p'$. $\blacksquare$

∎

Para la suma, el denominador común más corto no es $qq'$ sino el mínimo común múltiplo, $\operatorname{mcm}(q,q')=qq'/\operatorname{mcd}(q,q')$.

**Proposición 7.9** (suma con el mínimo denominador común). Si $g=\operatorname{mcd}(q,q')$, entonces $\dfrac pq+\dfrac{p'}{q'}=\dfrac{p\,(q'/g)+p'\,(q/g)}{qq'/g}$.

**Demostración · [Proposición 7.9](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-suma-mcd).** Con $q=gq_1$ y $q'=gq_1'$, se tiene $\dfrac p{gq_1}=\dfrac{pq_1'}{g\,q_1q_1'}$ y $\dfrac{p'}{gq_1'}=\dfrac{p'q_1}{g\,q_1q_1'}$, porque multiplicar numerador y denominador por el mismo elemento no cambia la clase. Sumando fracciones con el mismo denominador, $\dfrac{pq_1'+p'q_1}{g\,q_1q_1'}$, y $g\,q_1q_1'=qq'/g$, $q_1'=q'/g$, $q_1=q/g$. $\blacksquare$

∎

Ejemplo: $\operatorname{mcd}(x^2-1,\ x^2+x)=x+1$, el $\operatorname{mcm}$ es $x(x-1)(x+1)=x^3-x$ y

$$
\frac1{x^2-1}+\frac1{x^2+x}=\frac{x+(x-1)}{x^3-x}=\frac{2x-1}{x^3-x}.\tag{7.1}
$$

*Diagrama: **Sumar fracciones de polinomios.** Un flujo de cinco pasos con el ejemplo de [(7.1)](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#eq:c07-suma). Uno: factorizar o calcular el $\operatorname{mcd}$ de los denominadores, $x^2-1=(x-1)(x+1)$ y $x^2+x=x(x+1)$, así que $g=x+1$. Dos: el mínimo común múltiplo, $x(x-1)(x+1)=x^3-x$. Tres: reescribir cada fracción con ese denominador, $\frac{x}{x^3-x}$ y $\frac{x-1}{x^3-x}$. Cuatro: sumar los numeradores, $2x-1$. Cinco: comprobar que $\operatorname{mcd}(2x-1,x^3-x)=1$; si no, simplificar. A la derecha, el camino largo con denominador $qq'=(x^2-1)(x^2+x)$, de grado 4 en lugar de 3, que obliga a simplificar al final.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-6))

> **Laboratorio interactivo: Sumar fracciones de polinomios: suma dos fracciones y mira el denominador común calculado con el máximo común divisor**
>
> Escribe dos fracciones de polinomios con coeficientes enteros, cada una con su numerador y su denominador en cajas separadas (por ejemplo, numerador `1` y denominador `x^2-1` para la primera, y numerador `1` y denominador `x^2+x` para la segunda). El laboratorio calcula el $\operatorname{mcd}$ de los denominadores con Euclides, el mínimo común múltiplo, la suma y su forma irreducible. La figura dibuja las dos fracciones y la suma como funciones; un deslizador elige un punto $x_0$ y comprueba, con números, que el valor de la suma es la suma de los valores.
>
> Mueve x₀: el punto verde está siempre a la altura de la suma de las alturas de los otros dos (donde estén definidos).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-lab-4

Una advertencia que parece sutil y no lo es. Los elementos de $K(x)$ **no son funciones** en el sentido de Funciones: son clases de fracciones. $\frac{x^2-x}{x}$ y $x-1$ son el mismo elemento de $K(x)$, aunque como funciones difieren en $x=0$, donde la primera no está definida. Y sobre un cuerpo finito el efecto es más fuerte: en $\mathbb F_2$, el polinomio $x^2+x$ vale $0$ en $x=0$ y en $x=1$, pero **no es el polinomio cero**, y por eso $\frac{x^2+x}{1}\ne\frac01$ en $\mathbb F_2(x)$. Un polinomio no es la función que define. Además, $K(x)$ es siempre infinito, aun si $K$ es finito: $1,x,x^2,\dots$ son distintos.

*Diagrama: **Igual como elemento, distinta como función.** Una gráfica con la recta $y=x+1$ y un círculo vacío en $(1,2)$: es la función $\frac{x^2-1}{x-1}$ en los reales, que no está definida en $x=1$. A la derecha, la recta $y=x+1$ completa. Debajo de las dos, la igualdad $\frac{x^2-1}{x-1}=x+1$ en $\mathbb Q(x)$, justificada con $(x^2-1)\cdot1=(x-1)(x+1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-7))

> **Laboratorio interactivo: Fracciones de polinomios: simplifica p/q eliminando factores comunes y mira cómo se identifican las clases**
>
> Escribe un numerador $p$ y un denominador $q$ (con productos y potencias, como `(x-1)(x+1)`). El laboratorio los multiplica por un factor de tu elección para mostrar representantes equivalentes, calcula el $\operatorname{mcd}$ con Euclides, da la forma irreducible con denominador mónico y dibuja la función: los huecos en las raíces del $\operatorname{mcd}$ y las asíntotas de la forma irreducible.
>
> Escribe polinomios con enteros, x, ^, +, − y paréntesis: (x-1)(x+1), x^2+x, 2x-2. El producto por h da otro representante de la misma clase.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-lab-1

### Práctica (en la terminal): Fracciones exactas de enteros y de polinomios

Vas a comparar `Fraction` con las funciones racionales de SymPy, y a ver la diferencia entre `together` y `cancel`. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `fracciones.py` dentro de `algebra-abstracta`.

```
"""Fracciones exactas: Fraction de Python y funciones racionales en SymPy. Uso: python fracciones.py"""
from fractions import Fraction
from sympy import symbols, cancel, together, factor, gcd, lcm

x = symbols("x")

print("Fraction(84, -126) =", Fraction(84, -126))
print("1/2 + 1/3 =", Fraction(1, 2) + Fraction(1, 3))

f = (x**2 - 1) / (x**2 + x)
print("cancel((x^2-1)/(x^2+x)) =", cancel(f))

g = 1 / (x**2 - 1) + 1 / (x**2 + x)
print("together(g) =", together(g))
print("cancel(g)   =", cancel(g))
print("factor(cancel(g)) =", factor(cancel(g)))
print("mcd =", gcd(x**2 - 1, x**2 + x), "  mcm =", lcm(x**2 - 1, x**2 + x))

# El mismo cálculo con coeficientes módulo 2
print("módulo 2: (x^2+1)/(x+1) =", cancel((x**2 + 1) / (x + 1), modulus=2))
print("x^2 + x en 0 y 1, módulo 2:", [(t**2 + t) % 2 for t in (0, 1)])
```

2. Córrelo:

```
# Windows
python fracciones.py

# macOS y Linux
python3 fracciones.py
```

**Qué observar:** `Fraction(84, -126)` da `-2/3`, la forma irreducible del [capítulo de los racionales](https://aaramirez.github.io/mate-numeros/04-racionales.html). `cancel` lleva $\frac{x^2-1}{x^2+x}$ a $\frac{x-1}{x}$, la forma irreducible. Con la suma, `together` deja una fracción que **no** está simplificada (mismo elemento de $\mathbb Q(x)$, otro representante), y `cancel` da $\frac{2x-1}{x^3-x}$, la de [(7.1)](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#eq:c07-suma); `mcd` y `mcm` son $x+1$ y $x^3-x$. Con coeficientes módulo 2, $\frac{x^2+1}{x+1}=x+1$ porque $x^2+1=(x+1)^2$, y el polinomio $x^2+x$ vale 0 en los dos puntos de $\mathbb F_2$ sin ser el polinomio cero.

## Localización: invertir solo una parte

El cuerpo de fracciones invierte **todo** lo que no es cero. A veces conviene invertir menos: dividir solo entre los impares, o solo entre las potencias de 10, o entre los polinomios que no se anulan en un punto. Se necesita un conjunto de denominadores permitidos.

> **Imagínalo así.** Una calculadora cuya tecla de dividir solo funciona con ciertos divisores: aquí, solo con los impares. Puedes dividir entre 3, entre 5, entre 15; la tecla ÷2 está bloqueada. Con esa calculadora, $\frac35$ y $\frac{7}{9}$ son resultados válidos, y $\frac12$ no. Lo que se puede calcular es un anillo, y está entre $\mathbb Z$ y $\mathbb Q$.

**Definición 7.10** (localización). Sea $D$ un dominio de integridad. Un conjunto $S\subseteq D$ es **multiplicativo** (*multiplicative set*) si $1\in S$, $0\notin S$ y $st\in S$ siempre que $s,t\in S$. La **localización** (*localization*) de $D$ en $S$ es

$$
S^{-1}D=\Big\{\tfrac as:\ a\in D,\ s\in S\Big\}\subseteq\operatorname{Frac}(D).
$$

**Proposición 7.11** (S⁻¹D es un anillo entre D y Frac(D)). $S^{-1}D$ es un subanillo de $\operatorname{Frac}(D)$ que contiene a $D$, y todo elemento de $S$ es una unidad de $S^{-1}D$. Es el menor subanillo de $\operatorname{Frac}(D)$ con esas dos propiedades.

**Demostración · [Proposición 7.11](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-localizacion-anillo).** $\frac as+\frac bt=\frac{at+bs}{st}$ y $\frac as\cdot\frac bt=\frac{ab}{st}$ están en $S^{-1}D$ porque $st\in S$; $\frac a1\in S^{-1}D$ porque $1\in S$. Si $s\in S$, $\frac s1$ tiene inverso $\frac1s\in S^{-1}D$. Y todo subanillo que contenga a $D$ y a los $\frac1s$ contiene los productos $a\cdot\frac1s$. $\blacksquare$

∎

Ejemplos.

- $S=D\setminus\{0\}$ da $S^{-1}D=\operatorname{Frac}(D)$: el caso límite de invertir todo.
- $S=\{\text{los enteros impares}\}$ en $\mathbb Z$ da $S^{-1}\mathbb Z=\mathbb Z_{(2)}$, las fracciones con **denominador impar**: $\frac35,\ \frac{-7}9,\ \frac46=\frac23\in\mathbb Z_{(2)}$ y $\frac12,\ \frac58\notin\mathbb Z_{(2)}$.
- $S=\{1,10,100,\dots\}$ da $\mathbb Z[\frac1{10}]$, los números con desarrollo decimal finito.
- $S=\{1,x,x^2,\dots\}$ en $K[x]$ da $K[x,\frac1x]$, los polinomios con potencias negativas de $x$.
- $S=\{f\in K[x]: f(a)\ne0\}$ da las funciones racionales que **están definidas en $a$**, se pueden evaluar allí.

Un detalle: la definición usa que $D$ es un dominio, para que $S^{-1}D$ viva dentro de $\operatorname{Frac}(D)$. Para anillos con divisores de cero existe una versión con una condición extra ($t(au-bs)=0$ para algún $t\in S$), que queda fuera de este curso.

**Teorema 7.12** (Z₍₂₎ es un anillo local). En $\mathbb Z_{(2)}$, las unidades son las fracciones $\frac ab$ con $a$ y $b$ impares; los demás elementos, los $\frac ab$ con $a$ par y $b$ impar, forman el ideal $2\mathbb Z_{(2)}$, que es el **único ideal maximal**; un anillo con un único ideal maximal se llama **anillo local** (*local ring*). Además $\mathbb Z_{(2)}/2\mathbb Z_{(2)}\cong\mathbb Z/2\mathbb Z$.

La idea: dar vuelta una fracción con numerador impar mantiene el denominador impar, y eso es una unidad; si el numerador es par no se puede dar vuelta sin un par abajo.

**Demostración · [Teorema 7.12](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-local).** La paridad del numerador no depende del representante con denominador impar: si $\frac ab=\frac cd$ con $b,d$ impares, $ad=bc$ y $a,c$ tienen la misma paridad. Si $a,b$ son impares, $\frac ba\in\mathbb Z_{(2)}$ es el inverso de $\frac ab$. Si $a$ es par y $\frac ab\cdot\frac cd=1$, entonces $ac=bd$ con $bd$ impar y $ac$ par: imposible. Así, los no unidades son exactamente $2\mathbb Z_{(2)}$, que es un ideal, y todo ideal propio, por [Proposición 6.10](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal-unidad), solo contiene no unidades, de modo que está dentro de $2\mathbb Z_{(2)}$: este es el único maximal. La función $\frac ab\mapsto a\bmod2$ es un homomorfismo sobreyectivo (cada $a$ con $b=1$) con núcleo $2\mathbb Z_{(2)}$, y [Teorema 6.16](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-iso-anillos) da el cociente. $\blacksquare$

∎

Esto conecta con el capítulo anterior: $\mathbb Z_{(2)}$ solo conserva **un** ideal primo no nulo, $(2)$, de los infinitos primos de $\mathbb Z$. Invertir los demás primos los borra del anillo, y de allí viene el nombre: se mira el anillo «localmente en 2».

*Diagrama: **Invertir más, tener menos ideales primos.** Tres filas de ideales primos de arriba a abajo. $\mathbb Z$: $(0),(2),(3),(5),(7),\dots$ todos de pie. $\mathbb Z_{(2)}$ (se invierten los impares): quedan $(0)$ y $(2)$; los demás, tachados. $\mathbb Q$ (se invierte todo): solo queda $(0)$. A la izquierda de cada fila, la cadena de anillos $\mathbb Z\subset\mathbb Z_{(2)}\subset\mathbb Q$ con una fracción de ejemplo: $\frac12$ está en $\mathbb Q$ y no en $\mathbb Z_{(2)}$; $\frac35$ está en $\mathbb Z_{(2)}$ y no en $\mathbb Z$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-8))

La propiedad universal también tiene su versión para $S$: es la misma demostración, y no necesita que $f$ sea inyectiva, sino que mande $S$ a unidades.

**Proposición 7.13** (propiedad universal de la localización). Si $f\colon D\to E$ es un homomorfismo a un anillo conmutativo $E$ y $f(s)$ es una unidad de $E$ para todo $s\in S$, existe un único homomorfismo $F\colon S^{-1}D\to E$ con $F(a/1)=f(a)$, y $F(\frac as)=f(a)f(s)^{-1}$.

Ejemplo: $\mathbb Z\to\mathbb Z/2\mathbb Z$ manda los impares a $1$, que es unidad, así que se extiende a $\mathbb Z_{(2)}\to\mathbb Z/2\mathbb Z$, $\frac ab\mapsto a\cdot b^{-1}\bmod2$, el homomorfismo del teorema anterior. En cambio $\mathbb Z\to\mathbb Z/2\mathbb Z$ no se extiende a todo $\mathbb Q$, porque $2\mapsto0$ no es unidad. Y [Teorema 7.5](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-universal) es el caso $S=D\setminus\{0\}$.

> **Laboratorio interactivo: Localizar: invierte solo los impares de Z y mira qué fracciones aparecen y cuáles quedan fuera**
>
> Elige qué se invierte: los impares ($\mathbb Z_{(2)}$), los no múltiplos de 3 ($\mathbb Z_{(3)}$), las potencias de 10 o todo ($\mathbb Q$). La cuadrícula muestra las fracciones $\frac pq$ con $q\le12$ y las pinta según estén o no en el anillo. Escribe una fracción para ver su forma irreducible, si pertenece al anillo y si es una unidad; suma dos y mira que el resultado no se sale.
>
> Cada punto es una fracción p/q (q en el eje horizontal, p en el vertical); un punto pertenece al anillo si su forma irreducible tiene el denominador permitido. Los puntos de una misma recta por el origen son la misma fracción.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-lab-5

> **En la práctica.** **Aritmética racional exacta.** Las fracciones de enteros son el ejemplo diario de este capítulo. El módulo `fractions` de Python guarda cada número como numerador y denominador, siempre en forma irreducible, y GMP (la biblioteca de aritmética de precisión arbitraria) ofrece el tipo `mpq` para lo mismo; en ambos se calcula con $\frac13$ sin redondear. Con fracciones de polinomios, SymPy usa `cancel` para pasar al representante simplificado, el de [Proposición 7.8](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-forma-irreducible), y `together` para combinar sumas en una sola fracción, sin simplificar. Los sistemas de álgebra computacional trabajan siempre con un representante de cada clase, y el costo de calcular $\operatorname{mcd}$ de polinomios es lo que hace lento simplificar fracciones enormes.

*Diagrama: **Cuatro momentos de las fracciones.** Una línea de tiempo con cuatro hitos: en 1871, Dedekind introduce la palabra «cuerpo» (*Körper*); en 1910, Steinitz sistematiza la teoría abstracta de cuerpos; en 1931, Øystein Ore estudia las fracciones en anillos no conmutativos; hacia 1960, con los esquemas de Grothendieck, la localización en ideales primos se vuelve una herramienta central de la geometría algebraica.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#07-diagrama-9))

## Ejercicios

**Ejercicio 7.1** ★☆☆. Escribe en forma irreducible, con denominador mónico, $\dfrac{x^3-x}{x^2+x}$ y $\dfrac{4x^2-4}{6x-6}$ en $\mathbb Q(x)$.

**Pista.** Factoriza numerador y denominador y cancela los factores comunes.

**Solución.** $\dfrac{x^3-x}{x^2+x}=\dfrac{x(x-1)(x+1)}{x(x+1)}=x-1$. Y $\dfrac{4x^2-4}{6x-6}=\dfrac{4(x-1)(x+1)}{6(x-1)}=\dfrac{2(x+1)}{3}=\dfrac{\tfrac23x+\tfrac23}{1}$, con denominador $1$ (mónico).

**Ejercicio 7.2** ★☆☆. ¿Son iguales $\frac{x^2-1}{x-1}$ y $x+1$ en $\mathbb Q(x)$? ¿Y como funciones de $\mathbb R$ en $\mathbb R$?

**Solución.** En $\mathbb Q(x)$ sí: $(x^2-1)\cdot1=(x-1)(x+1)$. Como funciones no son iguales: la primera no está definida en $x=1$ y la segunda sí. Los elementos de $K(x)$ no son funciones.

**Ejercicio 7.3** ★★☆. Comprueba en $\mathbb Z/6\mathbb Z$ que $(2,1)\sim(0,3)$ y $(0,3)\sim(4,1)$ pero $(2,1)\not\sim(4,1)$, y explica qué hipótesis del teorema [Teorema 7.3](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-bien-definido) falla.

**Solución.** $(2,1)\sim(0,3)$: $2\cdot3=6=0$ y $1\cdot0=0$. $(0,3)\sim(4,1)$: $0\cdot1=0$ y $3\cdot4=12=0$. $(2,1)\sim(4,1)$ pediría $2\cdot1=1\cdot4$, es decir, $2=4$, falso. Falla que $\mathbb Z/6\mathbb Z$ no es un dominio: en la prueba de transitividad se cancela $d=3$ de $d(af-be)=0$, y $3$ es un divisor de cero.

**Ejercicio 7.4** ★★☆. Calcula en $\mathbb Q(x)$ la suma $\dfrac1x+\dfrac1{x+1}-\dfrac2{x^2+x}$ con el mínimo denominador común.

**Pista.** $x^2+x=x(x+1)$ ya es un múltiplo común de $x$ y $x+1$.

**Solución.** Con denominador $x^2+x$: $\dfrac{(x+1)+x-2}{x^2+x}=\dfrac{2x-1}{x(x+1)}$. Como $2x-1$ no comparte factores con $x(x+1)$ (sus raíces son $\tfrac12$ y $0,-1$), ya es irreducible.

**Ejercicio 7.5** ★★☆. Decide cuáles de estos números están en $\mathbb Z_{(2)}$ y cuáles son unidades: $\frac35$, $\frac46$, $\frac58$, $0$, $\frac{-7}{9}$, $\frac{10}{12}$.

**Pista.** Primero lleva cada fracción a su forma irreducible: el denominador de **esa** forma es el que cuenta.

**Solución.** $\frac35$: sí; unidad (numerador impar). $\frac46=\frac23$: sí; no es unidad (numerador par). $\frac58$: no. $0$: sí; no es unidad. $\frac{-7}9$: sí; unidad. $\frac{10}{12}=\frac56$: no, el denominador $6$ es par. Es una trampa: $\frac46$ parece tener denominador par y no lo tiene.

**Ejercicio 7.6** ★★☆. Demuestra que $\operatorname{Frac}(\mathbb Z[i])=\{a+bi:a,b\in\mathbb Q\}$.

**Pista.** Para $\subseteq$, multiplica numerador y denominador por el conjugado del denominador. Para $\supseteq$, lleva $a+bi$ a un denominador común.

**Solución.** $\subseteq$: $\dfrac{a+bi}{c+di}=\dfrac{(a+bi)(c-di)}{c^2+d^2}$ con $c^2+d^2$ entero distinto de 0, así que parte real e imaginaria son racionales. $\supseteq$: $\frac mn+\frac pq\,i=\dfrac{mq+np\,i}{nq}$, un cociente de enteros de Gauss. Con el [Corolario 7.6](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-minimo): es el menor subcuerpo de $\mathbb C$ que contiene a $\mathbb Z[i]$.

**Ejercicio 7.7** ★★☆. Demuestra que existe a lo más un homomorfismo de anillos de $\mathbb Q$ a un cuerpo $K$, y que existe exactamente uno si y solo si $K$ tiene característica $0$ (es decir, $n\cdot1\ne0$ para todo $n\ne0$).

**Pista.** Un homomorfismo debe mandar $n\mapsto n\cdot1_K$ y luego usa [Teorema 7.5](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-universal).

**Solución.** Un homomorfismo $g\colon\mathbb Q\to K$ cumple $g(n)=n\cdot1_K$ (suma repetida de $g(1)=1$) y, por ser un homomorfismo de un cuerpo, es inyectivo ([Proposición 6.17](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cuerpo-inyectivo)), así que $n\cdot1_K\ne0$ para $n\ne0$. Por la unicidad de [Teorema 7.5](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-universal), $g(\frac ab)=(a\cdot1)(b\cdot1)^{-1}$: hay a lo más uno. Si la característica es $0$, $\mathbb Z\to K$ es inyectivo y el teorema da la extensión.

**Ejercicio 7.8** ★★★. Sea $\mathbb Z_{(3)}=\{\frac ab:3\nmid b\}$. Demuestra que sus unidades son las fracciones con numerador y denominador no múltiplos de $3$, que $3\mathbb Z_{(3)}$ es su único ideal maximal y que $\mathbb Z_{(3)}/3\mathbb Z_{(3)}\cong\mathbb Z/3\mathbb Z$.

**Pista.** Imita la demostración de [Teorema 7.12](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-local): ¿qué cambia al pasar de «impar» a «no múltiplo de 3»? Para el cociente usa $\frac ab\mapsto ab^{-1}\bmod3$.

**Solución.** Si $3\nmid a$ y $3\nmid b$, $\frac ba\in\mathbb Z_{(3)}$ es el inverso. Si $3\mid a$ y $\frac ab\cdot\frac cd=1$, $ac=bd$ con $3\mid ac$ y $3\nmid bd$: imposible. Los no unidades son $3\mathbb Z_{(3)}$, un ideal, y todo ideal propio queda dentro de él, así que es el único maximal. El homomorfismo $\frac ab\mapsto ab^{-1}\bmod3$ (que existe por [Proposición 7.13](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html#c07-universal-localizacion) porque $\mathbb Z\to\mathbb F_3$ manda $S$ a unidades) es sobreyectivo con núcleo $3\mathbb Z_{(3)}$, y [Teorema 6.16](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-iso-anillos) da el cociente.

## Con la IA

### Prompt para la IA: Cocientes por construir

```
Dame tres dominios de integridad (que no sean $\mathbb Z$ ni $K[x]$) y pídeme que describa su cuerpo de fracciones, justificándolo con la propiedad universal. Después dame un anillo con un divisor de cero y pídeme que explique, con una tripleta concreta de pares, por qué la construcción no funciona. Revisa mis respuestas con contraejemplos, no con la solución.
```

### Prompt para la IA: Localizar a mano

```
Elige un dominio y un conjunto multiplicativo $S$ y pídeme que decida cuáles de seis fracciones están en $S^{-1}D$, cuáles son unidades y cuál es el ideal de los elementos que no son unidades. Cuando me equivoque, no me des la respuesta: pídeme una fracción concreta que contradiga lo que dije.
```

## La idea clave

Se puede dividir en un dominio de integridad si se pasa a su cuerpo de fracciones, y es el menor cuerpo que lo contiene.

## Pruébate

### Pruébate

- **¿Qué propiedad de $\mathbb Z$ usa la construcción de $\mathbb Q$ y que debe tener cualquier $D$?**
  Respuesta: Que un producto cero obligue a un factor cero: ser dominio de integridad.
- **¿Cuándo son iguales dos fracciones $\frac ab$ y $\frac cd$ de $\operatorname{Frac}(D)$?**
  Respuesta: Cuando $ad=bc$.
- **¿Qué dice la propiedad universal de $\operatorname{Frac}(D)$?**
  Respuesta: Todo homomorfismo inyectivo $D\to K$ con $K$ cuerpo se extiende, de una sola forma, a $\operatorname{Frac}(D)\to K$.
- **¿Por qué se pide que $f$ sea inyectivo?**
  Respuesta: Para que $f(b)\ne0$ si $b\ne0$ y se pueda dividir; sin eso, $\mathbb Z\to\mathbb F_7$ no se extiende a $\frac17$.
- **¿Qué es $K(x)$ y cómo se simplifica una fracción en él?**
  Respuesta: $\operatorname{Frac}(K[x])$; se divide numerador y denominador entre su $\operatorname{mcd}$.
- **¿Qué fracciones están en $\mathbb Z_{(2)}$?**
  Respuesta: Las que tienen una forma irreducible con denominador impar.
- **¿Cuál es el ideal maximal de $\mathbb Z_{(2)}$?**
  Respuesta: $2\mathbb Z_{(2)}$, el de las fracciones con numerador par; es el único.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los números $p$-ádicos y cómo se relacionan con $\mathbb Z_{(p)}$?
   Pista: busca «p-adic numbers localization Z_(p)».
2. ¿Qué es la localización $R_P$ de un anillo en un ideal primo $P$ cualquiera, y por qué el resultado es siempre un anillo local?
   Pista: busca «localization at a prime ideal local ring».
3. ¿Cómo se fabrican fracciones en un anillo no conmutativo, y qué es la condición de Ore?
   Pista: busca «Ore condition noncommutative localization».
4. ¿Qué es el cuerpo de series de Laurent $K((x))$ y en qué se parece y se distingue de $K(x)$?
   Pista: busca «Laurent series field Frac K[[x]]».

## Para saber más

### Para saber más

- [Field of fractions](https://en.wikipedia.org/wiki/Field_of_fractions) · construcción, propiedad universal y ejemplos, en inglés
- [Localization (commutative algebra)](https://en.wikipedia.org/wiki/Localization_(commutative_algebra)) · localización en un conjunto multiplicativo y en un primo, en inglés
- [Módulo fractions de Python](https://docs.python.org/es/3/library/fractions.html) · documentación de Fraction, en español
- [SymPy: cancel y together](https://docs.sympy.org/latest/modules/polys/reference.html) · funciones racionales en SymPy, en inglés
- [Rational Number Functions de GMP](https://gmplib.org/manual/Rational-Number-Functions.html) · el tipo mpq, en inglés
- [Integral domain](https://en.wikipedia.org/wiki/Integral_domain) · dominios de integridad y su cuerpo de fracciones, en inglés
