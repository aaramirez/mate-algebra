# Álgebra abstracta

> Grupos, anillos y cuerpos: subgrupos y el teorema de Lagrange, cocientes y homomorfismos, el grupo simétrico y las acciones, ideales y dominios de factorización única, anillos de polinomios, extensiones de cuerpos, cuerpos finitos y la imposibilidad de duplicar el cubo y trisecar el ángulo con regla y compás.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-algebra/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Grupos

La estructura de la simetría: operar, deshacer y combinar.

### 01. Grupos, subgrupos y grupos cíclicos

La definición de grupo a partir de las simetrías de un cuadrado, subgrupos, el orden de un elemento y los grupos cíclicos.

- Las simetrías del cuadrado: girar y reflejar
- Los axiomas de grupo y primeras consecuencias
- Ejemplos: enteros, enteros módulo n, matrices invertibles, permutaciones
- La tabla de Cayley
- Subgrupos y el criterio para reconocerlos
- Orden de un elemento
- Grupos cíclicos y sus subgrupos, con demostración

**Laboratorios**

- El cuadrado que se mueve: aplica giros y reflexiones, compón dos y mira cuál de las ocho simetrías resulta
- Tablas de Cayley coloreadas: elige un grupo pequeño y mira sus subgrupos como bloques de color
- ¿Es grupo? Elige un conjunto y una operación (la resta en Z, el producto en Z/6Z) y mira al laboratorio encontrar el axioma que falla
- El orden de un elemento: elige un elemento de Z/12Z o de las simetrías del cuadrado y mira sus potencias girar hasta volver a la identidad
- Subgrupos de un cíclico: elige n y mira el diagrama de subgrupos de Z/nZ, uno por cada divisor de n

**Prácticas**

- Con `sympy.combinatorics`, construye el grupo diedral `DihedralGroup(4)`, lista sus elementos y el orden de cada uno. Qué observar: el orden de cada elemento divide al orden del grupo.

**La idea clave:** Un grupo es un conjunto de acciones que se componen, tienen neutro y se pueden deshacer.

### 02. Clases laterales, el teorema de Lagrange y grupos cociente

Las clases laterales parten el grupo en piezas iguales; con subgrupos normales, esas piezas forman un grupo nuevo.

- Clases laterales a izquierda y a derecha
- El teorema de Lagrange, con demostración
- Corolarios: el pequeño teorema de Fermat y el teorema de Euler
- Subgrupos normales
- El grupo cociente
- Congruencia módulo un subgrupo (las congruencias de enteros están en Matemáticas discretas)

**Laboratorios**

- Clases laterales: elige un subgrupo de las simetrías del cuadrado y mira el grupo partido en bloques del mismo tamaño
- ¿Normal o no? Prueba con distintos subgrupos y mira cuándo las clases a izquierda y a derecha coinciden
- Lagrange no se invierte: en A₄, de orden 12, busca un subgrupo de orden 6 y mira por qué ninguna elección funciona
- Fermat con potencias: elige un primo p y un a, y mira a, a², a³… módulo p volver a 1 en un divisor de p − 1
- La tabla del cociente: agrupa filas y columnas de la tabla de Cayley por clases y mira que, si el subgrupo es normal, los bloques forman una tabla más chica

**Prácticas**

- Con SymPy, calcula `coset_table` o las clases de un subgrupo de S₄ y verifica que el índice por el orden da 24. Qué observar: con un subgrupo no normal, las clases a izquierda y a derecha son distintas.

**La idea clave:** El orden de un subgrupo divide al orden del grupo.

### 03. Homomorfismos e isomorfismos

Las funciones que respetan la operación, el núcleo, los teoremas de isomorfismo y los automorfismos internos.

- Homomorfismos: funciones que respetan la operación
- Núcleo e imagen; el núcleo es normal
- Isomorfismos: cuándo dos grupos son el mismo
- El primer teorema de isomorfismo, con demostración, y los otros dos
- Conjugación y automorfismos internos
- Clasificar los grupos cíclicos: todos son Z o Z/nZ

**Laboratorios**

- ¿Isomorfos? Compara las tablas de Cayley de dos grupos de orden 4 y busca una biyección que las haga coincidir
- ¿Respeta la operación? Define una función de Z/12Z en Z/4Z y prueba pares; el laboratorio marca el primero donde f(a + b) ≠ f(a) + f(b)
- Las fibras del núcleo: mira las preimágenes del homomorfismo de Z en Z/nZ, cada una una traslación del núcleo
- El determinante como homomorfismo: agrupa matrices invertibles 2×2 por su determinante y mira el cociente por SL₂ corresponder a los reales no nulos
- Conjugar: elige g y mira cómo x ↦ gxg⁻¹ permuta los elementos de las simetrías del cuadrado y deja fijos los del centro

**La idea clave:** Un homomorfismo con núcleo N identifica el grupo cociente G/N con la imagen.

### 04. El grupo simétrico y las representaciones

Permutaciones, ciclos y signo, el grupo alternante, el teorema de Cayley y los grupos como matrices.

- Permutaciones y notación de ciclos
- Toda permutación es producto de transposiciones
- El signo y el grupo alternante
- El teorema de Cayley: todo grupo finito es un grupo de permutaciones
- Representar grupos finitos con matrices de permutación
- El cubo de Rubik como grupo de permutaciones

**Laboratorios**

- Ciclos en vivo: arrastra flechas entre 6 posiciones y mira la permutación en ciclos, su signo y sus potencias
- El cubo de Rubik: aplica una secuencia de giros y mira su descomposición en ciclos y su orden
- Ordenar con intercambios: ordena una fila de cartas solo con transposiciones y mira que la paridad del número de pasos no depende de tu estrategia
- Cayley en acción: elige un grupo pequeño y mira cada elemento convertirse en la permutación de las filas de su tabla
- Matrices de permutación: elige una permutación y mira su matriz mover las coordenadas de un vector; compón dos y multiplica

**Prácticas**

- Con `sympy.combinatorics.Permutation`, calcula el orden de la secuencia de giros R U del cubo de Rubik. Qué observar: el orden es el mínimo común múltiplo de las longitudes de los ciclos.

**La idea clave:** Toda simetría finita se puede escribir como una permutación, y su orden sale de sus ciclos.

### 05. Acciones de grupos y conteo

Un grupo que mueve un conjunto: órbitas, estabilizadores, el lema de Burnside y la ecuación de clases.

- Acciones de un grupo sobre un conjunto
- Órbitas y estabilizadores
- El teorema órbita-estabilizador
- El lema de Burnside: contar collares y coloraciones
- La ecuación de clases y el centro de un p-grupo
- Los teoremas de Sylow: enunciados y usos

**Laboratorios**

- Collares distintos: colorea las cuentas de un collar y mira qué coloraciones son la misma al girarlo; compara con Burnside
- Una acción en vivo: las rotaciones del plano actúan sobre los puntos; mira las órbitas como círculos y el origen como punto fijo
- Órbita y estabilizador en el cubo: toca un vértice, una arista o una cara y mira su órbita, su estabilizador y que el producto de sus tamaños da 24
- La ecuación de clases: parte un grupo pequeño en clases de conjugación y mira los tamaños sumar el orden del grupo
- Sylow como calculadora: elige el orden de un grupo y mira las opciones posibles para el número de p-subgrupos de Sylow

**Prácticas**

- En Python, cuenta por fuerza bruta los collares de 6 cuentas con 3 colores y compáralo con la fórmula de Burnside. Qué observar: ambos dan 130, y Burnside lo hace sin listar nada.

**La idea clave:** El tamaño de una órbita por el de su estabilizador es el orden del grupo.

## Parte 2 · Anillos

Dos operaciones a la vez: sumar y multiplicar, y qué pasa con la factorización.

### 06. Anillos, ideales y anillos cociente

Clases de anillos, ideales como núcleos, anillos cociente, ideales primos y maximales.

- Anillos: los enteros, los enteros módulo n, las matrices, los polinomios
- Clases especiales: conmutativos, con unidad, dominios de integridad, de división y cuerpos
- Ideales y anillos cociente
- Homomorfismos de anillos y el teorema de isomorfismo
- Ideales primos e ideales maximales
- R/I es dominio si I es primo, y cuerpo si I es maximal

**Laboratorios**

- Z/nZ por dentro: elige n y mira la tabla de multiplicar; los divisores de cero se iluminan cuando n no es primo
- Productos nulos: multiplica dos matrices 2×2 no nulas y busca un producto igual a cero; el anillo de matrices no es dominio
- Ideales de Z: elige números y mira el ideal que generan como los múltiplos de su máximo común divisor
- Un homomorfismo de anillos: manda cada matriz triangular a su diagonal y mira que el núcleo, las estrictamente triangulares, absorbe los productos
- ¿Primo o maximal? Elige un ideal y mira el cociente; el laboratorio dice si es dominio, cuerpo o ninguno

**Prácticas**

- Con Python, recorre Z/nZ para n de 2 a 30 y marca cuándo todo elemento no nulo tiene inverso. Qué observar: pasa exactamente cuando n es primo, es decir, cuando nZ es maximal.

**La idea clave:** Los ideales son a los anillos lo que los subgrupos normales a los grupos: permiten cocientar.

### 07. El cuerpo de fracciones y la localización

Todo dominio de integridad vive dentro de un cuerpo, construido igual que los racionales a partir de los enteros.

- Generalizar la construcción de los racionales (en Sistemas numéricos)
- El cuerpo de fracciones de un dominio de integridad
- La propiedad universal
- Funciones racionales como fracciones de polinomios
- Localización: invertir solo una parte

**Laboratorios**

- Fracciones de polinomios: simplifica p/q eliminando factores comunes y mira cómo se identifican las clases
- La misma construcción dos veces: arma ℚ desde Z y K(x) desde K[x] en dos columnas paralelas, con las mismas definiciones
- La propiedad universal: elige el cuerpo de llegada y mira cuándo Z → K se extiende, de una sola forma, a ℚ
- Sumar fracciones de polinomios: suma dos fracciones y mira el denominador común calculado con el máximo común divisor
- Localizar: invierte solo los impares de Z y mira qué fracciones aparecen y cuáles quedan fuera

**La idea clave:** Se puede dividir en un dominio de integridad si se pasa a su cuerpo de fracciones, y es el menor cuerpo que lo contiene.

### 08. Dominios euclídeos, de ideales principales y de factorización única

Cuándo un anillo tiene división con resto, cuándo todos sus ideales son principales y cuándo la factorización es única.

- Elementos irreducibles y primos
- Dominios euclídeos: división con resto
- Los enteros de Gauss
- Dominios de ideales principales
- Dominios de factorización única
- Euclídeo ⇒ ideales principales ⇒ factorización única, con demostraciones
- Un contraejemplo: 6 = 2·3 = (1 + √−5)(1 − √−5)

**Laboratorios**

- Enteros de Gauss: divide en el plano complejo y mira la cuadrícula y el resto más corto
- Dos factorizaciones: en Z[√−5] busca factorizaciones de un número y compara las normas
- Primo frente a irreducible: en Z[√−5], toca un elemento y mira si es irreducible y si es primo, con el producto que lo delata
- Un ideal que no es principal: en Z[x], propón un generador para (2, x) y mira qué elemento del ideal no alcanza
- La cadena de implicaciones: elige Z, Z[i], K[x], Z[x] o Z[√−5] y mira en qué casillas cae: euclídeo, de ideales principales, de factorización única

**Prácticas**

- Con `sympy.factorint` y `sympy.ntheory` factoriza en Z y, con `factor(x, gaussian=True)`, en los enteros de Gauss. Qué observar: 5 = (2 + i)(2 − i) deja de ser primo.

**La idea clave:** La división con resto da ideales principales, y los ideales principales dan factorización única.

## Parte 3 · Polinomios

El anillo de polinomios sobre un cuerpo funciona como los enteros, y sus cocientes fabrican cuerpos.

### 09. El anillo de polinomios K[x]

División con resto, máximo común divisor, ideales principales, irreducibilidad y los cuerpos K[x]/(p).

- K[x] es un dominio euclídeo
- Máximo común divisor y el algoritmo de Euclides para polinomios
- Raíces y factores (como funciones, en Funciones)
- Irreducibilidad: el lema de Gauss y el criterio de Eisenstein
- Irreducibles sobre Q, R, C y Z/pZ
- K[x]/(p) es un cuerpo si p es irreducible
- Construir los complejos como R[x]/(x² + 1)

**Laboratorios**

- Euclides con polinomios: divide paso a paso y mira bajar el grado hasta el máximo común divisor
- Eisenstein: elige un primo y los coeficientes y mira si el criterio garantiza la irreducibilidad
- El lema de Gauss: factoriza un polinomio con coeficientes racionales y mira cómo se lleva a una factorización con enteros
- Irreducible depende del cuerpo: elige x⁴ + 1 o x² + 1 y mira su factorización sobre Q, R, C y Z/pZ lado a lado
- C como R[x]/(x² + 1): multiplica dos polinomios lineales, reduce módulo x² + 1 y compara con el producto de los complejos

**Prácticas**

- Con `sympy.Poly`, usa `div`, `gcd` y `factor_list` sobre Q y con `modulus=p`. Qué observar: x⁴ + 1 es irreducible sobre Q pero se factoriza módulo todo primo.

**La idea clave:** Cocientar K[x] por un polinomio irreducible fabrica un cuerpo donde ese polinomio tiene raíz.

### 10. Polinomios en varias variables

K[x, y] ya no es de ideales principales: ideales, el teorema de la base de Hilbert y una mirada a las bases de Gröbner.

- Polinomios en varias variables y órdenes de monomios
- K[x, y] es de factorización única pero no de ideales principales
- El teorema de la base de Hilbert: enunciado e idea
- Ideales y conjuntos de ceros: curvas y superficies algebraicas
- Bases de Gröbner para resolver sistemas polinomiales

**Laboratorios**

- Ceros de un ideal: escribe dos polinomios en x e y y mira sus curvas y los puntos donde se cortan
- Órdenes de monomios: ordena los términos de un polinomio en lex, grlex y grevlex y mira cambiar el término principal
- (x, y) no es principal: propón un generador y mira qué elemento del ideal se queda fuera de sus múltiplos
- Cadenas que se detienen: agrega generadores a un ideal y mira cómo, a partir de un momento, los nuevos ya estaban dentro
- Gröbner paso a paso: elimina una variable de un sistema de dos ecuaciones y mira la base triangular que se resuelve por sustitución

**Prácticas**

- Con `sympy.groebner`, resuelve un sistema de dos ecuaciones polinomiales. Qué observar: la base de Gröbner en orden lexicográfico deja un polinomio en una sola variable, como la eliminación de Gauss.

**La idea clave:** Las bases de Gröbner hacen con sistemas polinomiales lo que la eliminación de Gauss hace con los lineales.

## Parte 4 · Cuerpos

Ampliar un cuerpo agregando raíces, y medir la ampliación con la dimensión.

### 11. Extensiones de cuerpos

Grado de una extensión, elementos algebraicos y trascendentes, polinomio minimal y cuerpo de descomposición.

- Extensiones de cuerpos como espacios vectoriales
- El grado y la ley de la torre, con demostración
- Elementos algebraicos y trascendentes
- El polinomio minimal de un elemento algebraico
- Extensiones simples: Q(√2), Q(∛2), Q(i)
- El cuerpo de descomposición de un polinomio: existencia y unicidad
- Característica de un cuerpo

**Laboratorios**

- La torre: elige Q ⊂ Q(√2) ⊂ Q(√2, √3) y mira las bases y cómo se multiplican los grados
- ¿Algebraico? Elige un número y busca un polinomio con coeficientes racionales que lo anule, subiendo el grado
- El polinomio minimal: elige α (√2 + √3, ∛2) y mira sus potencias volverse dependientes sobre Q justo en el grado del minimal
- Q(∛2) por dentro: multiplica elementos a + b∛2 + c∛4 y mira cómo el resultado vuelve siempre a esa forma
- La característica: suma 1 + 1 + … en Z/pZ, en Q y en GF(4) y mira si alguna vez da 0

**Prácticas**

- Con `sympy.minimal_polynomial`, calcula el polinomio minimal de √2 + √3 sobre Q. Qué observar: tiene grado 4, igual al grado de la extensión Q(√2, √3).

**La idea clave:** Los grados de las extensiones se multiplican en una torre, porque son dimensiones.

### 12. Cuerpos finitos

Todo cuerpo finito tiene pⁿ elementos, hay uno solo de cada tamaño y su grupo multiplicativo es cíclico.

- Los cuerpos Z/pZ
- El orden de un cuerpo finito es una potencia de primo
- Construir GF(pⁿ) como Z/pZ[x]/(f)
- El grupo multiplicativo es cíclico: elementos primitivos
- Existencia y unicidad de GF(pⁿ)
- El automorfismo de Frobenius
- Donde se usan: AES y curvas elípticas (en Criptografía) y códigos correctores (en Teoría de la información)

**Laboratorios**

- GF(8) por dentro: elige un polinomio irreducible de grado 3 y mira las tablas de suma y producto
- Elemento primitivo: eleva un elemento a potencias sucesivas y mira si recorre todo el cuerpo
- Un cuerpo de 6 elementos: mira la tabla del producto de Z/6Z y descubre qué axioma se rompe
- ¿Irreducible módulo p? Prueba polinomios de grado 2 y 3 sobre Z/2Z y Z/3Z buscando raíces y mira cuántos quedan
- Frobenius: aplica x ↦ xᵖ a cada elemento de GF(9) y mira la permutación que deja fijo a Z/3Z

**Prácticas**

- Con `sympy.polys.galoistools` o `galois` (Python), construye GF(2⁸) con el polinomio de AES y calcula un inverso multiplicativo. Qué observar: es el mismo cálculo que hace la caja S de AES.

**La idea clave:** Hay un único cuerpo de pⁿ elementos, y en él todo elemento no nulo es potencia de uno solo.

## Parte 5 · Lo imposible

Las estructuras algebraicas demuestran que ciertas construcciones y fórmulas no existen.

### 13. Construcciones con regla y compás

Los números construibles forman torres de extensiones cuadráticas: por eso no se puede duplicar el cubo ni trisecar el ángulo.

- Las reglas del juego griego
- Números construibles: un cuerpo cerrado bajo raíces cuadradas
- Construible implica grado potencia de 2
- La duplicación del cubo es imposible
- La trisección del ángulo es imposible en general
- La cuadratura del círculo y la trascendencia de π (enunciado)
- Polígonos regulares construibles: Gauss y Wantzel

**Laboratorios**

- Construye con regla y compás: traza rectas y círculos y mira qué longitudes alcanzas a partir de 0 y 1
- El heptadecágono de Gauss: sigue la construcción del polígono de 17 lados paso a paso
- Operaciones construibles: dados segmentos de largo a y b, mira la construcción de a·b, a/b y √a con triángulos semejantes
- Duplicar el cubo: construye números a partir de 0 y 1 y mira el grado sobre Q de cada uno, siempre una potencia de 2, mientras ∛2 tiene grado 3
- ¿Se triseca? Elige un ángulo y mira el polinomio cúbico de cos(θ/3): 90° se triseca, 60° no

**Prácticas**

- En GeoGebra, construye √2 y √3 con regla y compás; con SymPy, calcula el grado del minimal de ∛2 y de cos(20°). Qué observar: ambos tienen grado 3, que no es potencia de 2.

**La idea clave:** Con regla y compás solo se alcanzan números de grado potencia de 2; ∛2 y cos 20° tienen grado 3.

### 14. Una mirada a Galois: por qué no hay fórmula para la quíntica

El grupo de simetrías de las raíces de un polinomio decide si se puede resolver por radicales.

- Fórmulas para grados 2, 3 y 4
- Simetrías de las raíces: el grupo de Galois
- La correspondencia entre subgrupos y subcuerpos, en un ejemplo
- Grupos resolubles
- El teorema de Abel-Ruffini: idea de la demostración
- Un polinomio de grado 5 con grupo S₅

**Laboratorios**

- El retículo de Galois: para x⁴ − 2, mira el diagrama de subgrupos y el de subcuerpos uno frente al otro
- Fórmulas por grado: escribe un polinomio de grado 2, 3 o 4 y mira su fórmula por radicales aplicada paso a paso
- Permutar raíces: dibuja las raíces de x⁴ − 2 en el plano complejo y aplica los automorfismos como giros y reflejos del cuadrado que forman
- ¿Resoluble? Elige S₃, S₄ o S₅ y mira su cadena de subgrupos con cocientes abelianos, o dónde se detiene
- Grado 5 con S₅: dibuja x⁵ − 4x + 2, cuenta sus raíces reales y mira cómo tres reales y dos complejas obligan al grupo a ser S₅

**Prácticas**

- Con SymPy, calcula las raíces de x⁵ − 4x + 2 y prueba `galois_group` (SymPy ≥ 1.12). Qué observar: su grupo es S₅, que no es resoluble, y no hay expresión con radicales.

**La idea clave:** Un polinomio se resuelve por radicales si y solo si su grupo de Galois es resoluble.

---

# Grupos, subgrupos y grupos cíclicos

*Gira un cuadrado de cartón 90 grados, o dale la vuelta: cabe en el mismo hueco. Hay ocho maneras de hacerlo, y se pueden encadenar, no hacer nada o deshacer la última. Esas tres propiedades, dichas con cuidado, son la definición de grupo, la estructura que aparece en las simetrías, en el reloj, en las matrices invertibles y en las barajadas de un mazo. Este capítulo parte del cuadrado, extrae los axiomas, prueba lo que se deduce de ellos y estudia los grupos más sencillos: los que se generan con un solo elemento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/01-grupos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Las simetrías del cuadrado: girar y reflejar

Toma un cuadrado de cartón y apóyalo en un hueco que tiene justo su forma. Escribe un 1 en la esquina superior derecha y sigue en sentido antihorario: 2, 3, 4. Dibuja además una F en el centro: es una marca sin simetría, para notar cuándo el cuadrado se ha reflejado y no solo girado. Una **simetría** (*symmetry*) del cuadrado es cualquier manera de levantarlo y volver a ponerlo en el hueco: el cuadrado ocupa el mismo lugar aunque los números hayan cambiado de esquina.

Hay exactamente ocho. El vértice 1 puede ir a cualquiera de las 4 esquinas, y entonces el 2 solo puede quedar en una de las dos contiguas (los vecinos tienen que seguir siendo vecinos): $4\times2=8$. Cuatro son giros: $e$ (no hacer nada), $r$ (un giro de $90^\circ$ antihorario), $r^2$ y $r^3$. Las otras cuatro son reflejos: $s$ (en el eje horizontal), $rs$ (en la diagonal que pasa por los vértices 1 y 3), $r^2s$ (en el eje vertical) y $r^3s$ (en la diagonal que pasa por 2 y 4).

*Diagrama: **Los ocho movimientos.** Cuatro giros (fila de arriba) y cuatro reflejos (fila de abajo, con su eje punteado). Debajo de cada uno, su nombre y su permutación de los vértices.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-1))

Dos símbolos bastan para escribirlas todas: $r$ y $s$. Aquí hay una convención que dura todo el curso: **se compone de derecha a izquierda**, igual que las funciones. Así, $rs$ significa «primero $s$, después $r$».

> **Laboratorio interactivo: El cuadrado que se mueve: aplica giros y reflexiones, compón dos y mira cuál de las ocho simetrías resulta**
>
> Elige la primera y la segunda simetría. El laboratorio dibuja el cuadrado después de cada una, dice cuál de las ocho es el resultado y qué pasa si se invierte el orden.
>
> Elige la primera y la segunda simetría con los botones: el cuadrado del centro muestra lo que hace la primera y el de la derecha lo que hacen las dos. «Intercambiar el orden» prueba la composición al revés: si el resultado cambia, esas dos simetrías no conmutan.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-1

**Ejemplo 1.1** (rs y sr). Se sigue cada vértice. Para $rs$: $s$ manda $1\mapsto4$ y después $r$ manda $4\mapsto1$, así que el 1 queda quieto; $2\mapsto3\mapsto4$; $3\mapsto2\mapsto3$; $4\mapsto1\mapsto2$. El resultado es el reflejo $(2\ 4)$, el de la diagonal que pasa por 1 y 3. Para $sr$, el orden contrario: $1\mapsto2\mapsto3$, $3\mapsto4\mapsto1$, $2\mapsto3\mapsto2$ y $4\mapsto1\mapsto4$, que es $(1\ 3)=r^3s$. Entonces $rs\neq sr$.

*Diagrama: **El orden importa.** Los mismos dos movimientos en orden distinto dan reflejos distintos: $rs=(2\ 4)$ y $sr=(1\ 3)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-2))

Mira lo que ya se cumple sin haber dicho nada más. Dos simetrías compuestas dan otra de las ocho; hay una que no mueve nada, $e$; y cada una se deshace con otra ($r$ con $r^3$, y cada reflejo consigo mismo). En cambio, no se cumple que el orden no importe. Las relaciones $r^4=s^2=e$ y $sr=r^{-1}s=r^3s$ lo resumen todo: cualquier producto de $r$ y $s$ se reduce a una de las ocho formas $r^ks^j$.

Este conjunto de ocho simetrías con la composición se llama aquí $D_4$, el **grupo diedral** (*dihedral group*) del cuadrado. En general $D_n$ es el grupo de simetrías de un polígono regular de $n$ lados y tiene $2n$ elementos. Muchos libros lo llaman $D_{2n}$ y en ese caso el cuadrado sería $D_8$; aquí el subíndice cuenta los lados.

## Los axiomas de grupo y primeras consecuencias

El cuadrado no es especial: en las simetrías de un triángulo, en las horas de un reloj o en las matrices invertibles se cumplen las mismas propiedades. Para hablar de todos a la vez, hay que decir qué se necesita y nada más.

**Definición 1.2** (operación binaria). Una **operación binaria** (*binary operation*) en un conjunto $G$ es una regla que a cada par ordenado $(a,b)$ de elementos de $G$ le asigna un elemento $ab$ de $G$. Que el resultado esté otra vez en $G$ se llama **clausura** (*closure*) o cierre.

**Definición 1.3** (grupo). Un **grupo** (*group*) es un conjunto $G$ con una operación binaria que cumple:

1. **Asociatividad** (*associativity*): $(ab)c=a(bc)$ para todos $a,b,c\in G$.
2. **Neutro** (*identity element*): existe $e\in G$ con $ea=ae=a$ para todo $a\in G$.
3. **Inversos** (*inverse*): para cada $a\in G$ existe $a^{-1}\in G$ con $aa^{-1}=a^{-1}a=e$.

**Definición 1.4** (grupo abeliano). Un grupo es **abeliano** o conmutativo (*abelian group*, por Niels Henrik Abel) si además $ab=ba$ para todos $a,b$.

$D_4$ es un grupo no abeliano: $rs\ne sr$. Cuando la operación es una suma se escribe $a+b$, el neutro es $0$ y el inverso es $-a$; en ese caso $ka$ hace el papel de $a^k$. Los grupos aditivos son casi siempre abelianos.

Los tres axiomas parecen poco, pero alcanzan para que el cálculo con grupos funcione como el de siempre, con una excepción: no se puede cambiar el orden de los factores.

**Teorema 1.5** (primeras consecuencias). En un grupo $G$:

1. El neutro es único.
2. Cada elemento tiene un único inverso.
3. $(a^{-1})^{-1}=a$ y $(ab)^{-1}=b^{-1}a^{-1}$.
4. **Cancelación:** si $ab=ac$ entonces $b=c$; si $ba=ca$ entonces $b=c$.
5. Para $a,b\in G$, la ecuación $ax=b$ tiene una única solución, $x=a^{-1}b$ (y $xa=b$ tiene la suya, $x=ba^{-1}$).

La idea es siempre la misma: si dos objetos cumplen la misma propiedad, se comparan con un tercero. La regla $(ab)^{-1}=b^{-1}a^{-1}$ es la de los calcetines y los zapatos: te pones primero el calcetín y luego el zapato, y para deshacerlo se saca primero el zapato.

**Demostración · [Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias).** (1) Si $e$ y $e'$ son neutros, $e=ee'=e'$. (2) Si $b$ y $c$ son inversos de $a$, entonces $b=be=b(ac)=(ba)c=ec=c$. (3) La igualdad $a^{-1}a=aa^{-1}=e$ dice que $a$ es un inverso de $a^{-1}$, y por (2) es el único. Además $(ab)(b^{-1}a^{-1})=a(bb^{-1})a^{-1}=aa^{-1}=e$, y de la misma manera $(b^{-1}a^{-1})(ab)=e$: por (2), $b^{-1}a^{-1}$ es el inverso de $ab$. (4) Si $ab=ac$, se multiplica por $a^{-1}$ a la izquierda: $b=a^{-1}(ab)=a^{-1}(ac)=c$; el otro caso es simétrico. (5) $a(a^{-1}b)=b$, así que $x=a^{-1}b$ es solución; si $ax=b$ también, $ax=a(a^{-1}b)$ y la cancelación da $x=a^{-1}b$. $\blacksquare$

∎

**Ejemplo 1.6** (resolver una ecuación en D₄). ¿Qué simetría $x$ cumple $rx=s$? Por el punto 5, $x=r^{-1}s=r^3s$, y se comprueba con la figura: primero el reflejo $r^3s=(1\ 3)$ y después el giro $r$ dan $(1\ 4)(2\ 3)=s$. Es la misma idea que despejar en $\mathbb R$, pero hay que multiplicar por $r^{-1}$ *por la izquierda* y el resultado es $r^{-1}s$, no $sr^{-1}$ (que valdría $rs$).

*Diagrama: **Los axiomas con el cuadrado.** Cada axioma con su ejemplo en $D_4$, y lo que no se pide: que $ab=ba$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-3))

Un conjunto con una operación puede fallar de varias maneras. La resta de enteros no es asociativa ($(5-3)-2=0$ pero $5-(3-2)=4$) y no tiene neutro; el producto de $\mathbb Z/6\mathbb Z$ tiene neutro (el 1) pero el 2 no tiene inverso, porque $2b$ nunca vale 1 módulo 6. El laboratorio prueba los axiomas en varios casos y muestra el cálculo que rompe el que falla.

> **Laboratorio interactivo: ¿Es grupo? Elige un conjunto y una operación (la resta en Z, el producto en Z/6Z) y mira al laboratorio encontrar el axioma que falla**
>
> Elige una estructura de la lista. El laboratorio prueba clausura, asociatividad, neutro e inversos y, si uno falla, muestra el cálculo concreto que lo rompe.
>
> Elige una estructura. El laboratorio prueba los cuatro axiomas con todos los elementos del conjunto (o, si es infinito, con los de una ventana) y cuando uno falla muestra el cálculo que lo rompe.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-3

## Ejemplos: enteros, enteros módulo n, matrices invertibles, permutaciones

**Los enteros.** $(\mathbb Z,+)$ es un grupo abeliano infinito: el neutro es $0$ y el inverso de $a$ es $-a$. Los naturales $0,1,2,\dots$ con la suma no lo son: el 1 no tiene inverso.

**Los enteros módulo $n$.** Piensa en un reloj de $n$ horas. Sus elementos son $0,1,\dots,n-1$ y la suma es «sumar y volver al principio si te pasas»: es el resto de dividir la suma entre $n$. Se escribe $\mathbb Z/n\mathbb Z$ (*integers modulo n*); la construcción formal con clases de congruencia está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html). Es un grupo abeliano de orden $n$ con neutro $0$ e inverso $-a=n-a$. En $\mathbb Z/12\mathbb Z$, $8+7=15=3$.

Es el mismo grupo que las rotaciones de un reloj: girar $k$ veces $360^\circ/n$ y volver a empezar. Las rotaciones de un polígono regular de $n$ lados se componen igual que las horas del reloj, y por eso se dirá que son «el mismo grupo» (el capítulo 3 precisa qué significa).

**Las unidades módulo $n$.** El producto no da grupo en todo $\mathbb Z/n\mathbb Z$, porque el $0$ no tiene inverso (ni el 2 en $\mathbb Z/6\mathbb Z$). Pero sí en las **unidades** (*units*) $(\mathbb Z/n\mathbb Z)^\times$: las clases $a$ cuyo máximo común divisor (mcd, *greatest common divisor*) con $n$ es 1, $\operatorname{mcd}(a,n)=1$. Tienen inverso por la identidad de Bézout ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)), y el producto de dos unidades es unidad porque $(ab)^{-1}=b^{-1}a^{-1}$. Por ejemplo $(\mathbb Z/8\mathbb Z)^\times=\{1,3,5,7\}$: $3\cdot3=5\cdot5=7\cdot7=1$ y $3\cdot5=7$. Su orden es $\varphi(n)$, donde $\varphi$ es la función de Euler (*Euler's totient function*), que cuenta los enteros de 1 a $n$ primos con $n$.

**El grupo de Klein** (*Klein four-group*)**.** $V_4=\{e,a,b,c\}$ tiene $a^2=b^2=c^2=e$ y el producto de dos distintos da el tercero. Es el grupo $\mathbb Z/2\mathbb Z\times\mathbb Z/2\mathbb Z$ (pares con suma por coordenadas, el **producto directo**, *direct product*), y tiene la misma estructura que $(\mathbb Z/8\mathbb Z)^\times$.

**Matrices invertibles.** Las matrices $n\times n$ invertibles con coeficientes reales y el producto forman el **grupo lineal** $GL_n(\mathbb R)$ (*general linear group*): el neutro es la identidad, el inverso es la matriz inversa y la clausura sale de $(AB)^{-1}=B^{-1}A^{-1}$. Las de determinante 1 forman $SL_n(\mathbb R)$ ([Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html): el determinante del producto es el producto de determinantes). Para $n\ge2$ no son abelianos:

$$
\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}1&0\\1&1\end{pmatrix}=\begin{pmatrix}2&1\\1&1\end{pmatrix}\neq\begin{pmatrix}1&1\\1&2\end{pmatrix}=\begin{pmatrix}1&0\\1&1\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix}.
$$

**Permutaciones.** Una permutación de $\{1,\dots,n\}$ es una biyección de ese conjunto en sí mismo. Con la composición forman el **grupo simétrico** $S_n$ (*symmetric group*), con $n!$ elementos; el [capítulo 4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html) lo estudia a fondo. En $S_3$, componiendo de derecha a izquierda, $(1\ 2)(2\ 3)=(1\ 2\ 3)$ pero $(2\ 3)(1\ 2)=(1\ 3\ 2)$: es no abeliano, y con seis elementos es el menor grupo no abeliano. El cubo de Rubik es también un grupo de permutaciones: los seis giros de cara generan un grupo con $43\,252\,003\,274\,489\,856\,000$ elementos.

*Diagrama: **Dónde viven los grupos.** Los ejemplos del capítulo según dos preguntas: finito o infinito, abeliano o no.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-4))

> **En la práctica.** **Cómo guarda un grupo una computadora.** Nadie lista los $4{,}3\times10^{19}$ elementos del grupo del cubo: el programa guarda solo los seis generadores. GAP (*Groups, Algorithms, Programming*), el sistema de álgebra computacional para grupos, y el módulo `sympy.combinatorics` describen un grupo de permutaciones con un conjunto pequeño de generadores y usan el algoritmo de Schreier-Sims, que construye una cadena de estabilizadores. Con ella se calcula el orden, se decide si una permutación pertenece al grupo y se listan elementos sin recorrerlo todo. En SymPy, `PermutationGroup(rubik_cube_generators()).order()` da el número de arriba en una fracción de segundo.

## La tabla de Cayley

Para un grupo finito hay una manera de ver toda la operación de un vistazo, igual que la tabla de multiplicar.

**Definición 1.7** (tabla de Cayley). La **tabla de Cayley** (*Cayley table*) de un grupo finito $G=\{g_1,\dots,g_n\}$ es la tabla de $n\times n$ cuya entrada en la fila $g_i$ y la columna $g_j$ es el producto $g_ig_j$.

La tabla de $\mathbb Z/4\mathbb Z$ y la de $V_4$ son los dos grupos de orden 4. Coloreadas, cada resultado con su color, se ve a simple vista que son distintas: en $\mathbb Z/4\mathbb Z$ la diagonal alterna $0,2,0,2$; en $V_4$ la diagonal es toda $e$.

*Diagrama: **Dos grupos de orden 4.** Las tablas de $\mathbb Z/4\mathbb Z$ y de $V_4$ con un color por elemento. Las dos son cuadrados latinos (*Latin squares*: cada elemento aparece una vez por fila y por columna) y simétricas, pero sus diagonales las distinguen.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-5))

**Proposición 1.8** (la tabla es un cuadrado latino). En la tabla de Cayley de un grupo cada elemento aparece exactamente una vez en cada fila y una vez en cada columna. El grupo es abeliano si y solo si la tabla es simétrica respecto de la diagonal.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-latino).** En la fila de $a$ aparece $b$ exactamente cuando $ax=b$ para alguna columna $x$, y por [Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias) esa ecuación tiene una única solución: $b$ aparece una vez. Con las columnas es igual, con $xa=b$. La entrada $(a,b)$ es $ab$ y la $(b,a)$ es $ba$; son iguales para todo par si y solo si la tabla es simétrica. $\blacksquare$

∎

El recíproco no vale: hay cuadrados latinos que no son tablas de grupo. La tabla de la resta en $\mathbb Z/3\mathbb Z$ es un cuadrado latino, pero la resta no es asociativa. La tabla sirve para ver y para pequeños casos; para grupos grandes ni cabe: la del grupo del cubo tendría más de $10^{39}$ entradas. En el laboratorio se ve con $\mathbb Z/6\mathbb Z$, $S_3$, $D_4$, $(\mathbb Z/8\mathbb Z)^\times$ y $A_4$, y la opción «por bloques» anticipa los subgrupos de la sección siguiente.

> **Laboratorio interactivo: Tablas de Cayley coloreadas: elige un grupo pequeño y mira sus subgrupos como bloques de color**
>
> Elige un grupo y colorea cada celda por el elemento que contiene. Con «por bloques», elige un subgrupo H y mira la tabla reordenada: H forma un cuadro cerrado en una esquina.
>
> Cada celda es el producto «fila · columna». Con «por elemento», cada elemento tiene su color (hay hasta 8 colores: en A₄ se repiten, y el nombre escrito en cada celda desambigua): en un grupo, cada elemento aparece una vez por fila y por columna. Con «por bloques», filas y columnas se reordenan con H primero y el cuadro superior izquierdo (H × H, con borde) muestra que H se queda dentro de sí mismo; el color de cada celda es el bloque de H al que pertenece el producto.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-2

## Subgrupos y el criterio para reconocerlos

Dentro de un grupo suele haber grupos más pequeños. Los giros del cuadrado, $\{e,r,r^2,r^3\}$, se componen entre sí sin salir del conjunto, tienen neutro y se deshacen: son un grupo dentro de $D_4$.

**Definición 1.9** (subgrupo). Un subconjunto $H$ de un grupo $G$ es un **subgrupo** (*subgroup*) si, con la operación de $G$, es un grupo. Se escribe $H\le G$. Siempre son subgrupos $\{e\}$ y $G$ (los **triviales**).

Algunos ejemplos: los pares son un subgrupo de $(\mathbb Z,+)$ y, más en general, los múltiplos $n\mathbb Z$; $\{e,s\}$ es un subgrupo de $D_4$; $SL_n(\mathbb R)\le GL_n(\mathbb R)$. No lo son los impares en $\mathbb Z$ (la suma de dos impares es par) ni $\{e,r,s\}$ en $D_4$ (porque $rs\notin\{e,r,s\}$).

Comprobar los tres axiomas cada vez es innecesario: asociatividad se hereda de $G$. Basta una sola condición.

**Teorema 1.10** (criterio del subgrupo). Un subconjunto $H$ de un grupo $G$ es un subgrupo si y solo si $H\ne\varnothing$ y $ab^{-1}\in H$ para todos $a,b\in H$. Si $H$ es finito y no vacío, basta que $ab\in H$ para todos $a,b\in H$.

La idea: con $a=b$ sale el neutro, con $a=e$ salen los inversos y, con inversos, el producto.

**Demostración · [Teorema 1.10](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-criterio).** ($\Rightarrow$) Si $H$ es subgrupo y $a,b\in H$, entonces $b^{-1}\in H$ y $ab^{-1}\in H$ por clausura. ($\Leftarrow$) Como $H\ne\varnothing$, hay un $a\in H$ y $e=aa^{-1}\in H$. Para $b\in H$, $b^{-1}=eb^{-1}\in H$. Para $a,b\in H$, $b^{-1}\in H$ y $ab=a(b^{-1})^{-1}\in H$. La asociatividad la hereda de $G$. Versión finita: si $a\in H$, las potencias $a,a^2,a^3,\dots$ están en $H$, que es finito, así que $a^i=a^j$ con $i<j$ y cancelando $a^{j-i}=e$. Entonces $e\in H$ y $a^{-1}=a^{j-i-1}\in H$ (si $j-i=1$, $a=e$ y $a^{-1}=e$). Con la clausura de $H$, el criterio se cumple. $\blacksquare$

∎

*Diagrama: **El criterio como proceso.** Se elige un par cualquiera y se calcula $ab^{-1}$; un solo par que se salga basta para descartar a $H$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-6))

Si $S$ es un conjunto de elementos de $G$, el menor subgrupo que lo contiene es el **subgrupo generado** por $S$, $\langle S\rangle$ (*generated subgroup*): todos los productos de elementos de $S$ y de sus inversos. Con ello se pueden listar los subgrupos de $D_4$. Hay diez, y la figura los ordena por inclusión.

**Ejemplo 1.11** (el centro de un grupo). El **centro** (*center*) de $G$ es $Z(G)=\{z\in G: zg=gz\text{ para todo }g\in G\}$. Es un subgrupo: $e\in Z(G)$ y, si $a,b\in Z(G)$, también $b^{-1}\in Z(G)$ (de $bg=gb$ se llega a $gb^{-1}=b^{-1}g$), de modo que $ab^{-1}g=a\,gb^{-1}=g\,ab^{-1}$ para todo $g$. Un grupo es abeliano si y solo si $Z(G)=G$. En $D_4$, solo $e$ y $r^2$ conmutan con los ocho elementos: $Z(D_4)=\{e,r^2\}$, el giro de media vuelta. La práctica de la sección siguiente lo confirma.

*Diagrama: **Los diez subgrupos de $D_4$**, de arriba hacia abajo según su tamaño. Una línea une un subgrupo con el que contiene directamente.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-7))

Los tamaños que aparecen son 1, 2, 4 y 8, y ninguno es 3, 5, 6 o 7. No es casualidad y el [capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html) lo demuestra.

## Orden de un elemento

Si se aplica $r$ una y otra vez, el cuadrado vuelve al inicio a la cuarta vez. Si se aplica $s$, vuelve a la segunda. Ese número de pasos es el orden.

**Definición 1.12** (orden de un elemento). Las **potencias** de $g$ se definen por $g^0=e$, $g^{k+1}=g^kg$ y $g^{-k}=(g^{-1})^k$, y cumplen $g^mg^n=g^{m+n}$ y $(g^m)^n=g^{mn}$. El **orden** (*order*) de $g$, $\operatorname{ord}(g)$, es el menor entero $k\ge1$ con $g^k=e$; si no existe, se dice que $g$ tiene orden infinito. El **orden del grupo** $|G|$ es el número de sus elementos.

En $D_4$: $\operatorname{ord}(e)=1$, $\operatorname{ord}(r)=\operatorname{ord}(r^3)=4$ y los otros cinco ($r^2,s,rs,r^2s,r^3s$) tienen orden 2. En $\mathbb Z/12\mathbb Z$, con la suma, el orden de $8$ es 3 ($8,16=4,12=0$). En $(\mathbb Z,+)$ todo elemento distinto de 0 tiene orden infinito.

El orden de un producto no se deduce de los órdenes de los factores. En $D_4$, $s$ y $rs$ tienen orden 2 y su producto $s(rs)=r^3$ tiene orden 4. Si los factores conmutan hay más control, pero en general $\operatorname{ord}(ab)$ puede ser cualquier cosa.

*Diagrama: **Las potencias de $r$ y de $s$.** $r$ recorre cuatro posiciones y vuelve; $s$ recorre dos. Abajo, los ocho elementos clasificados por su orden.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-8))

**Proposición 1.13** (potencias y orden). Sea $g$ un elemento de orden finito $n$. Entonces $g^k=e$ si y solo si $n\mid k$. Por tanto $g^i=g^j$ si y solo si $n\mid i-j$, y $e,g,\dots,g^{n-1}$ son distintos y son todas las potencias de $g$. En un grupo finito todo elemento tiene orden finito.

**Demostración · [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop).** Se divide: $k=qn+t$ con $0\le t<n$. Entonces $g^k=(g^n)^qg^t=g^t$, que es $e$ solo si $t=0$, porque $n$ es el menor exponente positivo con $g^n=e$. Para $g^i=g^j$ se multiplica por $g^{-j}$ y se aplica lo anterior a $k=i-j$. Las potencias $g^0,\dots,g^{n-1}$ son distintas por esto, y cualquier otra, $g^k=g^t$ con $t$ el resto. Si $G$ es finito, las potencias $g,g^2,g^3,\dots$ se repiten: $g^i=g^j$ con $i<j$, así que $g^{j-i}=e$. $\blacksquare$

∎

> **Laboratorio interactivo: El orden de un elemento: elige un elemento de Z/12Z o de las simetrías del cuadrado y mira sus potencias girar hasta volver a la identidad**
>
> Elige el grupo y un elemento $g$. El laboratorio dibuja $g,g^2,g^3,\dots$ hasta volver a la identidad y compara el orden con el del grupo.
>
> Elige un elemento y mueve k (o pulsa «Avanzar»): cada flecha aplica g una vez más. El orden es el primer k ≥ 1 en que se vuelve al punto de partida.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-4

### Práctica (en la terminal): Los elementos de D₄ y su orden con SymPy

Vas a construir $D_4$ con `DihedralGroup(4)`, listar sus ocho elementos con su orden y comprobar que cada orden divide a 8. Necesitas Python 3.10 o más reciente. Los comandos crean la carpeta `algebra-abstracta`, con un entorno virtual, que usan también las prácticas de los demás capítulos.

```
# Windows
mkdir $HOME\algebra-abstracta
cd $HOME\algebra-abstracta
python -m venv .venv
.venv\Scripts\activate
pip install sympy numpy

# macOS y Linux
mkdir ~/algebra-abstracta
cd ~/algebra-abstracta
python3 -m venv .venv
source .venv/bin/activate
pip install sympy numpy
```

1. Guarda este programa como `d4.py` dentro de `algebra-abstracta`.

```
"""Las ocho simetrías del cuadrado con sympy.combinatorics.

Uso: python d4.py
"""
from sympy.combinatorics import Permutation
from sympy.combinatorics.named_groups import DihedralGroup

def ciclos(p):
    """Notación de ciclos sin los puntos fijos; la identidad se escribe id."""
    return "".join("(" + " ".join(map(str, c)) + ")" for c in p.cyclic_form) or "id"

G = DihedralGroup(4)
print("orden de D4:", G.order(), "  abeliano:", G.is_abelian)
print("elementos (permutaciones de los vértices 0, 1, 2, 3) y su orden:")
for g in sorted(G.elements, key=lambda p: (p.order(), p.array_form)):
    print("  ", ciclos(g).ljust(12), "orden", g.order())
print("todos los órdenes dividen a", G.order(), ":", all(G.order() % g.order() == 0 for g in G.elements))

# SymPy numera desde 0 y p*q aplica primero p y después q. El producto «r s» del texto
# (primero s, después r) se escribe entonces s*r.
r = Permutation(0, 1, 2, 3)
s = Permutation(0, 3)(1, 2)
print("r s =", ciclos(s * r), "  s r =", ciclos(r * s))
print("centro:", [ciclos(g) for g in G.center().elements])
```

2. Córrelo:

```
# Windows
python d4.py

# macOS y Linux
python3 d4.py
```

En esta máquina, la salida fue:

```
orden de D4: 8   abeliano: False
elementos (permutaciones de los vértices 0, 1, 2, 3) y su orden:
   id           orden 1
   (1 3)        orden 2
   (0 1)(2 3)   orden 2
   (0 2)        orden 2
   (0 2)(1 3)   orden 2
   (0 3)(1 2)   orden 2
   (0 1 2 3)    orden 4
   (0 3 2 1)    orden 4
todos los órdenes dividen a 8 : True
r s = (1 3)   s r = (0 2)
centro: ['id', '(0 2)(1 3)']
```

**Qué observar:** hay un elemento de orden 1, cinco de orden 2 y dos de orden 4, y los tres números (1, 2, 4) dividen a 8. SymPy numera los vértices desde 0, así que $(0\ 1\ 2\ 3)$ es el $r=(1\ 2\ 3\ 4)$ del texto, y $r s=(2\ 4)$ aparece como $(1\ 3)$. El centro, los elementos que conmutan con todos, es $\{e,r^2\}$. Y como $r s\ne s r$, el grupo no es abeliano.

## Grupos cíclicos y sus subgrupos, con demostración

El grupo más simple es el que se arma con un solo elemento: sus potencias.

**Definición 1.14** (grupo cíclico). Un grupo $G$ es **cíclico** (*cyclic group*) si existe $g\in G$ con $G=\langle g\rangle=\{g^k:k\in\mathbb Z\}$. Ese $g$ es un **generador** (*generator*).

Los giros $\{e,r,r^2,r^3\}=\langle r\rangle$ son cíclicos; $\mathbb Z=\langle1\rangle$ también (y $-1$ es otro generador); $\mathbb Z/n\mathbb Z=\langle1\rangle$. $V_4$ y $D_4$ no son cíclicos: ningún elemento tiene orden 4 en $V_4$ ni orden 8 en $D_4$. Si $\operatorname{ord}(g)=n$, [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop) dice que $\langle g\rangle$ tiene exactamente $n$ elementos. Todo grupo cíclico es abeliano, porque $g^ig^j=g^{i+j}=g^jg^i$.

¿Qué elementos de $\mathbb Z/12\mathbb Z$ generan todo? El 1, claro, pero el 5 también ($5,10,3,8,1,6,11,4,9,2,7,0$), y el 2 no ($2,4,\dots,10,0$ solo alcanza seis).

**Lema 1.15** (el orden de una potencia). Si $\operatorname{ord}(g)=n$ y $d=\operatorname{mcd}(n,k)$, entonces $\operatorname{ord}(g^k)=n/d$. En particular, en $\mathbb Z/n\mathbb Z$ el elemento $k$ tiene orden $n/\operatorname{mcd}(n,k)$ y es generador si y solo si $\operatorname{mcd}(k,n)=1$: hay $\varphi(n)$ generadores.

**Demostración · [Lema 1.15](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-potencia).** Por [Proposición 1.13](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-prop), $(g^k)^m=e$ si y solo si $n\mid km$, es decir, $\tfrac nd\mid\tfrac kd\,m$. Como $\tfrac nd$ y $\tfrac kd$ son primos entre sí, por el lema de Euclides ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)) esto equivale a $\tfrac nd\mid m$. El menor $m\ge1$ es $n/d$. Para $\mathbb Z/n\mathbb Z$ se toma $g=1$, de orden $n$. $\blacksquare$

∎

Un ejemplo que se usará en el capítulo siguiente: $(\mathbb Z/7\mathbb Z)^\times=\{1,\dots,6\}$ es cíclico, porque las potencias de $3$ son $3,2,6,4,5,1$ y recorren las seis unidades. En cambio $(\mathbb Z/8\mathbb Z)^\times$ no lo es: cada elemento al cuadrado da $1$.

Ahora el resultado central del capítulo. Dice que dentro de un grupo cíclico no hay sorpresas: todos los subgrupos son cíclicos y están en correspondencia con los divisores del orden.

**Teorema 1.16** (subgrupos de un grupo cíclico). Sea $G=\langle g\rangle$ cíclico.

1. Todo subgrupo de $G$ es cíclico.
2. Si $|G|=n$, para cada divisor $d$ de $n$ hay exactamente un subgrupo de orden $d$, el $\langle g^{n/d}\rangle$, y no hay otros subgrupos. Por tanto $\mathbb Z/n\mathbb Z$ tiene tantos subgrupos como divisores tiene $n$.
3. Los subgrupos de $(\mathbb Z,+)$ son los $n\mathbb Z=\langle n\rangle$, con $n\ge0$.

La idea: en un subgrupo $H$ se toma la menor potencia positiva de $g$ que cae en $H$, y se ve, dividiendo, que todas las demás son múltiplos suyos.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-subgrupos-ciclico).** (1) Sea $H\le G$. Si $H=\{e\}$, es $\langle e\rangle$. Si no, hay una potencia $g^k\in H$ con $k\ne0$, y como $g^{-k}\in H$ también, hay potencias positivas en $H$: sea $m$ el menor exponente positivo con $g^m\in H$. Claro que $\langle g^m\rangle\subseteq H$. Recíprocamente, si $g^k\in H$, se divide $k=qm+t$ con $0\le t<m$: $g^t=g^k(g^m)^{-q}\in H$, y por minimalidad de $m$ debe ser $t=0$, así que $g^k=(g^m)^q$. Entonces $H=\langle g^m\rangle$. (2) Con $|G|=n$ se tiene $g^n=e\in H$, y el mismo argumento con $k=n$ da $m\mid n$. El subgrupo $\langle g^m\rangle$ tiene orden $n/m$ por [Lema 1.15](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-orden-potencia) (con $\operatorname{mcd}(n,m)=m$). Así, un subgrupo de orden $d$ cumple $n/m=d$, o sea $m=n/d$: es $\langle g^{n/d}\rangle$, y este existe para todo $d\mid n$. (3) Es el mismo argumento con $G=\mathbb Z$: $m$ es el menor entero positivo en $H$ y $H=m\mathbb Z$; el único otro caso es $H=\{0\}=0\mathbb Z$. $\blacksquare$

∎

*Diagrama: **Los seis subgrupos de $\mathbb Z/12\mathbb Z$**, uno por cada divisor de 12, con sus elementos y sus generadores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/01-grupos.html#01-diagrama-9))

> **Laboratorio interactivo: Subgrupos de un cíclico: elige n y mira el diagrama de subgrupos de Z/nZ, uno por cada divisor de n**
>
> Elige $n$ y toca un nodo del diagrama. El laboratorio muestra los elementos del subgrupo, sus generadores y cuáles subgrupos contiene o están dentro de él.
>
> Mueve n y toca un nodo (o usa la lista) para ver sus elementos. Hay un nodo por cada divisor de n y ninguno más: ningún otro subconjunto de ℤ/nℤ es subgrupo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/01-grupos.html#01-lab-5

Un corolario que se verá reaparecer en los cuerpos finitos: contando cada elemento de $\mathbb Z/n\mathbb Z$ según el subgrupo que genera,

$$
\sum_{d\mid n}\varphi(d)=n.\tag{1.1}
$$

En efecto, cada uno de los $n$ elementos genera un único subgrupo cíclico; el subgrupo de orden $d$ tiene $\varphi(d)$ generadores por el lema y no comparte generadores con los otros. Con $n=12$: $\varphi(1)+\varphi(2)+\varphi(3)+\varphi(4)+\varphi(6)+\varphi(12)=1+1+2+2+2+4=12$.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Halla el orden de $6$ en $\mathbb Z/15\mathbb Z$ y el de $4$ en $\mathbb Z/10\mathbb Z$ (con la suma). ¿Cuál es generador?

**Pista.** Usa $\operatorname{ord}(k)=n/\operatorname{mcd}(n,k)$.

**Solución.** $\operatorname{ord}(6)=15/\operatorname{mcd}(15,6)=15/3=5$ y $\operatorname{ord}(4)=10/\operatorname{mcd}(10,4)=10/2=5$. Ninguno es generador (haría falta orden $15$ y $10$).

**Ejercicio 1.2** ★☆☆. En $D_4$ calcula $rsr^{-1}$ y $srs$, con la composición de derecha a izquierda.

**Pista.** Usa $sr=r^{-1}s$ y, en general, $sr^k=r^{-k}s$.

**Solución.** $rsr^{-1}=r(sr^3)=r(rs)=r^2s$, porque $sr^3=r^{-3}s=rs$. Y $srs=(sr)s=r^{-1}s\,s=r^{-1}=r^3$.

**Ejercicio 1.3** ★★☆. Demuestra que si $g^2=e$ para todo $g$ de un grupo $G$, entonces $G$ es abeliano.

**Pista.** Cada elemento es su propio inverso. Mira $(ab)^{-1}$.

**Solución.** Para $a,b\in G$: $ab=(ab)^{-1}=b^{-1}a^{-1}=ba$, porque cada elemento coincide con su inverso.

**Ejercicio 1.4** ★★☆. Demuestra que $(ab)^2=a^2b^2$ si y solo si $ab=ba$.

**Pista.** Escribe $(ab)^2=abab$ y cancela.

**Solución.** $abab=aabb$ equivale, cancelando $a$ a la izquierda y $b$ a la derecha, a $ba=ab$.

**Ejercicio 1.5** ★★☆. En $\mathbb R$ se define $a*b=a+b+1$. Demuestra que $(\mathbb R,*)$ es un grupo. ¿Cuál es el neutro y el inverso de $3$?

**Pista.** Busca $e$ con $a*e=a$ y despeja el inverso de $a*x=e$.

**Solución.** Es asociativa: $(a*b)*c=a+b+c+2=a*(b*c)$. Como $a*e=a+e+1=a$ da $e=-1$ (y conmuta, así que vale por los dos lados), el neutro es $-1$. El inverso de $a$ cumple $a+x+1=-1$, es decir $x=-a-2$; el de $3$ es $-5$, y en efecto $3*(-5)=-1$.

**Ejercicio 1.6** ★★☆. Lista todos los subgrupos de $\mathbb Z/20\mathbb Z$ con su orden y sus generadores.

**Pista.** Hay uno por cada divisor de $20$; el de orden $d$ es $\langle 20/d\rangle$.

**Solución.** Divisores de $20$: $1,2,4,5,10,20$. Los subgrupos son $\langle0\rangle$ (orden 1), $\langle10\rangle$ (orden 2), $\langle5\rangle=\{0,5,10,15\}$ (orden 4), $\langle4\rangle$ (orden 5), $\langle2\rangle$ (orden 10) y $\langle1\rangle$ (orden 20). Sus generadores son, por ejemplo, $5,15$ para el de orden 4, y $1,3,7,9,11,13,17,19$ para el total.

**Ejercicio 1.7** ★★★. Demuestra que la unión de dos subgrupos $H,K$ de $G$ es un subgrupo si y solo si $H\subseteq K$ o $K\subseteq H$.

**Pista.** Si ninguno contiene al otro, toma $h\in H\setminus K$ y $k\in K\setminus H$ y mira $hk$.

**Solución.** Si uno contiene al otro, la unión es el mayor, un subgrupo. Supón $H\cup K$ subgrupo con $h\in H\setminus K$ y $k\in K\setminus H$. Entonces $hk\in H\cup K$. Si $hk\in H$, $k=h^{-1}(hk)\in H$, absurdo; si $hk\in K$, $h=(hk)k^{-1}\in K$, absurdo.

**Ejercicio 1.8** ★★★. Demuestra que un grupo finito de orden par tiene un elemento de orden $2$.

**Pista.** Agrupa cada elemento con su inverso. ¿Cuántos son su propio inverso?

**Solución.** Los elementos con $g\ne g^{-1}$ se reparten en parejas $\{g,g^{-1}\}$, así que su cantidad es par. Como $|G|$ es par, la cantidad de elementos con $g=g^{-1}$, es decir con $g^2=e$, también es par. Uno de ellos es $e$, luego hay otro $g\ne e$ con $g^2=e$: orden $2$.

## Con la IA

### Prompt para la IA: Axiomas y contraejemplos

```
Dame diez pares (conjunto, operación) y y pídeme que decida yo cuáles son grupos. No me digas la respuesta: para cada uno, pídeme que pruebe asociatividad, neutro e inversos y que, si uno falla, dé un cálculo concreto que lo rompa. Después revisa mis respuestas y señálame dónde hice trampa.
```

### Prompt para la IA: Revisar una demostración de subgrupos

```
Voy a escribir mi demostración de que los subgrupos de un grupo cíclico son cíclicos. Léela como un profesor estricto: marca cada paso que no justifiqué (la división con resto, la minimalidad del exponente) y dime qué falta, sin escribirla tú por mí.
```

## La idea clave

Un grupo es un conjunto de acciones que se componen, tienen neutro y se pueden deshacer.

## Pruébate

### Pruébate

- **¿Cuáles son los tres axiomas de un grupo?**
  Respuesta: Asociatividad, un neutro $e$ y un inverso para cada elemento.
- **¿Qué se puede decir de $(ab)^{-1}$?**
  Respuesta: Es $b^{-1}a^{-1}$, con el orden invertido.
- **¿Cómo reconoce una tabla de Cayley que el grupo es abeliano?**
  Respuesta: Es simétrica respecto de la diagonal.
- **¿Qué criterio basta para reconocer un subgrupo?**
  Respuesta: $H\ne\varnothing$ y $ab^{-1}\in H$ para todos $a,b\in H$.
- **¿Cuál es el orden de $r$ en $D_4$? ¿Y de $s$?**
  Respuesta: $\operatorname{ord}(r)=4$ y $\operatorname{ord}(s)=2$.
- **¿Cuántos subgrupos tiene $\mathbb Z/12\mathbb Z$?**
  Respuesta: Seis, uno por cada divisor de 12.
- **¿Por qué $V_4$ no es cíclico?**
  Respuesta: Todos sus elementos distintos de $e$ tienen orden 2: ninguno genera el grupo de orden 4.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una presentación de un grupo, $\langle r,s\mid r^4,s^2,srsr\rangle$, y cómo se obtiene $D_4$ de ella?
   Pista: busca «presentation of a group generators and relations».
2. ¿Qué es un semigrupo o un monoide, y qué pasa con los axiomas si se pierden los inversos?
   Pista: busca «semigroup monoid group difference».
3. ¿Qué es un conjunto generador fuerte y una base de un grupo de permutaciones, y por qué permiten decidir si una permutación está en el grupo?
   Pista: busca «base and strong generating set permutation group».
4. ¿Qué son los 17 grupos de papel tapiz y los 230 grupos espaciales de los cristales?
   Pista: busca «wallpaper group» y «space group crystallography».
5. ¿Qué es la clasificación de los grupos finitos simples y por qué su demostración ocupa miles de páginas?
   Pista: busca «classification of finite simple groups».

## Para saber más

### Para saber más

- [Group (mathematics)](https://en.wikipedia.org/wiki/Group_(mathematics)) · definición, ejemplos y breve historia del concepto, en inglés
- [Cayley table](https://en.wikipedia.org/wiki/Cayley_table) · las tablas de los grupos pequeños y el cuadrado latino, en inglés
- [Dihedral group](https://en.wikipedia.org/wiki/Dihedral_group) · las simetrías de los polígonos regulares, en inglés
- [Group Explorer](https://nathancarter.github.io/group-explorer/) · programa en el navegador que dibuja tablas de Cayley y diagramas de subgrupos, en inglés
- [Grupos con nombre en SymPy](https://docs.sympy.org/latest/modules/combinatorics/named_groups.html) · DihedralGroup, CyclicGroup y los demás, en inglés
- [Abstract algebra](https://en.wikipedia.org/wiki/Abstract_algebra) · panorama de las estructuras del curso, en inglés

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

---

# El grupo simétrico y las representaciones

*Barajar un mazo, girar una cara del cubo de Rubik o renombrar las esquinas de un cuadrado son la misma operación: reordenar. El conjunto de todos los reordenamientos de n objetos es el grupo simétrico, y resulta ser el grupo universal: todo grupo finito vive dentro de uno. Este capítulo aprende a escribir permutaciones con ciclos, demuestra que su signo está bien definido (por eso el rompecabezas del 15 tiene posiciones imposibles), prueba el teorema de Cayley, convierte grupos en matrices y usa todo para entender el orden de una secuencia de giros del cubo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Permutaciones y notación de ciclos

Cinco personas se sientan en cinco sillas numeradas; todos se levantan y se vuelven a sentar de modo que cada silla sigue ocupada por una sola persona. Eso es una permutación. Las simetrías del cuadrado del [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) ya eran permutaciones de sus cuatro vértices; ahora las estudiamos todas.

**Definición 4.1** (permutación y grupo simétrico). Una **permutación** (*permutation*) de $\{1,\dots,n\}$ es una función biyectiva $\sigma\colon\{1,\dots,n\}\to\{1,\dots,n\}$. El conjunto de todas, con la composición, es el **grupo simétrico** (*symmetric group*) $S_n$, de orden $n!$. Se compone de derecha a izquierda: $\sigma\tau$ es «primero $\tau$, después $\sigma$». El neutro es $\mathrm{id}$.

Hay dos maneras de escribir una permutación. La de **dos filas** pone arriba cada número y abajo su imagen. La de **ciclos** (*cycle notation*) sigue la historia de cada número: $\sigma=\begin{pmatrix}1&2&3&4&5&6\\2&3&1&5&4&6\end{pmatrix}$ manda $1\mapsto2\mapsto3\mapsto1$ y $4\mapsto5\mapsto4$, y deja fijo el $6$; se escribe $\sigma=(1\ 2\ 3)(4\ 5)$ y los puntos fijos se omiten. Un **ciclo** (*cycle*) de longitud $k$ es un $(a_1\ a_2\ \dots\ a_k)$ que manda cada $a_i$ al siguiente y el último al primero; uno de longitud $2$ se llama **transposición** (*transposition*).

*Diagrama: **Dos filas y ciclos.** Cada flecha es un número que se mueve a su imagen. Los números que se devuelven al punto de partida forman un ciclo; el que no se mueve (el $6$) es un ciclo de longitud $1$ que no se escribe.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-1))

**Ejemplo 4.2** (S₃ no es abeliano). En $S_3$: $(1\ 2)(1\ 3)$ aplica primero $(1\ 3)$ y después $(1\ 2)$: $1\mapsto3\mapsto3$, $3\mapsto1\mapsto2$, $2\mapsto2\mapsto1$, o sea $(1\ 3\ 2)$. En cambio $(1\ 3)(1\ 2)=(1\ 2\ 3)$. Distintos: $S_3$ es el grupo no abeliano más chico. Sus seis elementos son $\mathrm{id}$, tres transposiciones y dos ciclos de longitud $3$, con órdenes $1,2,2,2,3,3$.

*Diagrama: **Componer de derecha a izquierda.** Se sigue cada número por las dos permutaciones, empezando por la de la derecha. Cambiar el orden de los factores cambia el resultado: $(1\ 2)(1\ 3)\ne(1\ 3)(1\ 2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-2))

**Teorema 4.3** (descomposición en ciclos disjuntos). Toda permutación es producto de ciclos disjuntos (sin elementos en común), y esa descomposición es única salvo el orden de los factores. Los ciclos disjuntos conmutan.

La idea: se sigue un número, $i,\sigma(i),\sigma^2(i),\dots$, hasta que vuelve a $i$; lo recorrido es un ciclo.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos).** Escribe $i\sim j$ si $j=\sigma^k(i)$ para algún entero $k$. Es una relación de equivalencia (con $k=0$, $-k$ y la suma de exponentes). La clase de $i$ es $\{i,\sigma(i),\dots,\sigma^{\ell-1}(i)\}$ con $\ell$ el menor entero positivo con $\sigma^\ell(i)=i$: el conjunto es finito, así que una potencia se repite, y por ser $\sigma$ inyectiva la primera repetida es $i$. En esa clase $\sigma$ actúa como el ciclo $(i\ \sigma(i)\ \dots\ \sigma^{\ell-1}(i))$ y deja fijo lo demás. Las clases reparten $\{1,\dots,n\}$, y $\sigma$ es el producto de los ciclos de sus clases. Unicidad: en cualquier descomposición en ciclos disjuntos, el ciclo que contiene a $i$ debe mandar $i\mapsto\sigma(i)\mapsto\sigma^2(i)\dots$, o sea es el de la clase de $i$. Dos ciclos disjuntos mueven conjuntos distintos de números y no se estorban: en cualquier orden, el resultado es el mismo.

∎

**Proposición 4.4** (el orden es el mínimo común múltiplo de las longitudes). Si los ciclos disjuntos de $\sigma$ tienen longitudes $\ell_1,\dots,\ell_k$, entonces $\operatorname{ord}(\sigma)=\operatorname{mcm}(\ell_1,\dots,\ell_k)$, donde mcm es el mínimo común múltiplo (*least common multiple*).

**Demostración · [Proposición 4.4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-orden-mcm).** Como los ciclos conmutan, $\sigma^m=\gamma_1^m\cdots\gamma_k^m$, y al ser disjuntos, $\sigma^m=\mathrm{id}$ si y solo si cada $\gamma_i^m=\mathrm{id}$. Un ciclo de longitud $\ell$ cumple $\gamma^m(a_1)=a_{1+m\bmod\ell}$, así que $\gamma^m=\mathrm{id}\iff\ell\mid m$. Luego $\sigma^m=\mathrm{id}$ si y solo si $m$ es múltiplo de todas las longitudes, y el menor $m>0$ así es el mcm.

∎

Por ejemplo, $(1\ 2\ 3\ 4)(5\ 6\ 7)$ tiene orden $\operatorname{mcm}(4,3)=12$; en $S_5$ el mayor orden es $6$, el de $(1\ 2\ 3)(4\ 5)$; y de los $120$ elementos de $S_5$ hay $20$ de orden $6$, $30$ de orden $4$, $24$ de orden $5$, $20$ de orden $3$, $25$ de orden $2$ y $1$ de orden $1$.

El orden también sirve para calcular potencias enormes. Si $\sigma=(1\ 2\ 3)(4\ 5\ 6\ 7)$ tiene orden $12$, entonces $\sigma^{100}=\sigma^{100\bmod12}=\sigma^4=(1\ 2\ 3)^4(4\ 5\ 6\ 7)^4=(1\ 2\ 3)$, porque el ciclo de longitud $4$ da una vuelta completa a la cuarta potencia.

*Diagrama: **El orden sale de los ciclos.** Tres permutaciones de $S_7$ con sus ciclos como engranajes: cada uno da una vuelta completa cada $\ell$ pasos y todos vuelven a la posición de partida a la vez cuando el paso es múltiplo común de las longitudes.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-3))

**Proposición 4.5** (conjugar renombra). Para $\tau\in S_n$, $\tau\,(a_1\ \dots\ a_k)\,\tau^{-1}=(\tau(a_1)\ \dots\ \tau(a_k))$. Por tanto, dos permutaciones son conjugadas en $S_n$ si y solo si tienen las mismas longitudes de ciclos.

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos).** El lado izquierdo manda $\tau(a_i)\mapsto\tau\big((a_1\ \dots\ a_k)(a_i)\big)=\tau(a_{i+1})$, y deja fijo todo lo que no es $\tau(a_i)$. Aplicando eso a cada ciclo, conjugar es cambiar los nombres de los números. Si dos permutaciones tienen las mismas longitudes de ciclos, existe un $\tau$ que empareja un ciclo con otro de la misma longitud.

∎

Así, en $S_4$ los ciclos $r=(1\ 2\ 3\ 4)$ y $r^3=(1\ 4\ 3\ 2)$ son conjugados, porque ambos tienen longitud $4$. En un subgrupo como $D_4$ las clases de conjugación son más finas, porque solo se puede conjugar con los elementos del subgrupo: $r^2=(1\ 3)(2\ 4)$ y $s=(1\ 4)(2\ 3)$ tienen el mismo tipo, $(2,2)$, y sin embargo no son conjugados en $D_4$ ($r^2$ es del centro y $s$ no). La clasificación de $D_4$ sigue siendo la del [capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html): $\{e\}$, $\{r^2\}$, $\{r,r^3\}$, $\{s,r^2s\}$ y $\{rs,r^3s\}$.

> **Laboratorio interactivo: Ciclos en vivo: arrastra flechas entre $6$ posiciones y mira la permutación en ciclos, su signo y sus potencias**
>
> Arrastra de un número a otro para decir adónde va; la permutación se corrige sola para seguir siendo biyectiva. El laboratorio muestra los ciclos, el orden, el signo y las potencias $\sigma^k$.
>
> Arrastra de una posición a otra para decir adónde va (si ya llegaba otra flecha ahí, esa se corrige para seguir siendo biyección), o usa las listas. Arrastrar una posición sobre sí misma la deja fija.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-1

## Toda permutación es producto de transposiciones

Reordenar una fila de cartas se puede hacer siempre intercambiando de dos en dos. Es el teorema que justifica los algoritmos de ordenamiento.

**Teorema 4.6** (toda permutación es producto de transposiciones). Todo ciclo se escribe como producto de transposiciones:

$$
(a_1\ a_2\ \dots\ a_k)=(a_1\ a_k)\cdots(a_1\ a_3)(a_1\ a_2).\tag{4.1}
$$

Por tanto, toda permutación de $S_n$, $n\ge2$, es producto de transposiciones ($\mathrm{id}=(1\ 2)(1\ 2)$).

La idea: «se lleva el $a_1$ de paseo»: la primera transposición pone $a_2$ en su lugar, la segunda $a_3$, y así sucesivamente.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-transposiciones).** Evalúa el lado derecho, empezando por la derecha. $a_1$ pasa a $a_2$ en el primer factor, y los demás factores no tocan a $a_2$. $a_j$ ($2\le j<k$) no cambia hasta el factor $(a_1\ a_j)$, que lo manda a $a_1$, y el siguiente $(a_1\ a_{j+1})$ lo manda a $a_{j+1}$. $a_k$ solo cambia en el último factor, que lo manda a $a_1$. Son las imágenes de $(a_1\ \dots\ a_k)$. Para una permutación cualquiera, se usa el teorema [Teorema 4.3](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos) y se reemplaza cada ciclo.

∎

*Diagrama: **Un ciclo de longitud 5 en cuatro transposiciones.** Tras cada transposición, otro elemento queda en su lugar. En general, un ciclo de longitud $k$ cuesta $k-1$ transposiciones.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-4))

La descomposición **no es única**: $(1\ 2\ 3)=(1\ 3)(1\ 2)=(1\ 2)(2\ 3)$. Lo que sí se conserva es la paridad, y eso es lo que se demuestra a continuación. Un resultado práctico: bastan las transposiciones de vecinos.

**Corolario 4.7** (transposiciones de vecinos). $S_n$ está generado por $(1\ 2),(2\ 3),\dots,(n-1\ n)$.

**Demostración · [Corolario 4.7](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-adyacentes).** Basta obtener cada $(i\ j)$ con $i<j$. Si $j=i+1$ ya está. Si no, por [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos), $(i\ i{+}1)(i{+}1\ j)(i\ i{+}1)=(i\ j)$, y se sigue por inducción sobre $j-i$.

∎

Es la mecánica de la **ordenación burbuja** (*bubble sort*): cada intercambio de vecinos es un generador.

## El signo y el grupo alternante

Si una permutación se puede hacer con $3$ intercambios, ¿podría también hacerse con $4$? Pregunta con consecuencias: el rompecabezas del 15 y la mitad de las posiciones del cubo dependen de la respuesta.

Para cada permutación $\sigma$ sea $c(\sigma)$ el número de ciclos **contando los puntos fijos** como ciclos de longitud $1$; por ejemplo $c\big((1\ 2\ 3)(4\ 5)\big)=3$ en $S_6$.

**Lema 4.8** (una transposición cambia el número de ciclos en uno). Si $\tau=(a\ b)$, entonces $c(\sigma\tau)=c(\sigma)+1$ si $a$ y $b$ están en el mismo ciclo de $\sigma$, y $c(\sigma\tau)=c(\sigma)-1$ si están en ciclos distintos.

**Demostración · [Lema 4.8](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos-cambian).** Como $\sigma\tau$ aplica primero $\tau$: $(\sigma\tau)(a)=\sigma(b)$, $(\sigma\tau)(b)=\sigma(a)$, y en los demás números coincide con $\sigma$. Si están en el mismo ciclo, escríbelo $(a\ x_1\dots x_p\ b\ y_1\dots y_q)$. Entonces $\sigma\tau$ manda $a\mapsto\sigma(b)=y_1\mapsto\dots\mapsto y_q\mapsto a$ y $b\mapsto\sigma(a)=x_1\mapsto\dots\mapsto x_p\mapsto b$: el ciclo se parte en $(a\ y_1\dots y_q)(b\ x_1\dots x_p)$. Si están en ciclos distintos, $(a\ x_1\dots x_p)$ y $(b\ y_1\dots y_q)$, entonces $\sigma\tau$ recorre $a\mapsto y_1\mapsto\dots\mapsto y_q\mapsto b\mapsto x_1\mapsto\dots\mapsto x_p\mapsto a$: los dos ciclos se funden en uno.

∎

*Diagrama: **Una transposición parte o funde ciclos.** Arriba, $a$ y $b$ en el mismo ciclo: al multiplicar por $(a\ b)$ el ciclo se corta en dos. Abajo, en ciclos distintos: se unen en uno. De cualquier modo cambia en uno el número de ciclos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-5))

**Teorema 4.9** (el signo está bien definido). Para $n\ge2$, la función $\operatorname{sgn}(\sigma)=(-1)^{\,n-c(\sigma)}$ es un homomorfismo $S_n\to\{1,-1\}$, y si $\sigma=\tau_1\cdots\tau_k$ con transposiciones $\tau_i$, entonces $\operatorname{sgn}\sigma=(-1)^k$. En particular, **ningún producto de transposiciones puede ser a la vez de longitud par e impar** para una misma permutación.

La idea: cada transposición cambia $c$ en uno, o sea cambia el signo; y de la identidad ($c=n$, signo $1$) solo se llega a $\sigma$ con un número de pasos de la paridad correcta.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-signo).** Por [Lema 4.8](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-ciclos-cambian), $\operatorname{sgn}(\sigma\tau)=-\operatorname{sgn}(\sigma)$ para toda transposición $\tau$. Por inducción, $\operatorname{sgn}(\sigma\tau_1\cdots\tau_k)=(-1)^k\operatorname{sgn}\sigma$. Con $\sigma=\mathrm{id}$ (cuyo signo es $(-1)^{n-n}=1$) queda $\operatorname{sgn}(\tau_1\cdots\tau_k)=(-1)^k$: el número $k$ solo puede tener la paridad de $n-c$. Ahora, para $\rho$ y $\pi=\tau_1\cdots\tau_k$ cualesquiera (existe por [Teorema 4.6](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-transposiciones)): $\operatorname{sgn}(\rho\pi)=(-1)^k\operatorname{sgn}\rho=\operatorname{sgn}\pi\,\operatorname{sgn}\rho$.

∎

Una permutación es **par** (*even*) si su signo es $+1$ e **impar** (*odd*) si es $-1$. Un ciclo de longitud $k$ tiene signo $(-1)^{k-1}$ ($k-1$ transposiciones, figura anterior) y el signo es multiplicativo: $(1\ 2\ 3)(4\ 5)$ es impar. Con $n-c(\sigma)$ se obtiene además el **mínimo** de transposiciones que necesita $\sigma$: $n-c(\sigma)$, y cada ciclo de longitud $k$ aporta $k-1$.

*Diagrama: **Los $24$ elementos de $S_4$ por tipo de ciclos.** Cada columna es un tipo, con cuántas permutaciones lo tienen; en verde las pares ($1+3+8=12$), en rosa las impares ($6+6=12$). El grupo alternante $A_4$ es la mitad de $S_4$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-6))

**Definición 4.10** (grupo alternante). El **grupo alternante** (*alternating group*) $A_n$ es el núcleo del signo: las permutaciones pares de $S_n$.

Por [Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo), $A_n\trianglelefteq S_n$. Como $\operatorname{sgn}(1\ 2)=-1$, el signo es sobre $\{\pm1\}$ y el primer teorema de isomorfismo ([Teorema 3.12](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-primer-iso)) da $S_n/A_n\cong\{\pm1\}$ y $|A_n|=n!/2$. Así, $A_3=\{\mathrm{id},(1\ 2\ 3),(1\ 3\ 2)\}\cong\mathbb Z/3\mathbb Z$, y $A_4$ (orden $12$) tiene la identidad, ocho ciclos de longitud $3$ y tres productos $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$, que con la identidad forman $V_4\trianglelefteq A_4$.

**Ejemplo 4.11** (el rompecabezas del 15). Cada movimiento desliza una ficha al hueco, es decir, intercambia el hueco con una ficha: una transposición. Pintado el tablero como un ajedrez, el hueco cambia de color en cada movimiento; para que vuelva a su casilla hacen falta un número par de movimientos, y por tanto la permutación de las quince fichas es par. Intercambiar solo dos fichas (una transposición, impar) es imposible: la mitad de las posiciones no se alcanzan. Lo demostraron W. W. Johnson y W. E. Story en 1879.

> **Laboratorio interactivo: Ordenar con intercambios: ordena una fila de cartas solo con transposiciones y mira que la paridad del número de pasos no depende de tu estrategia**
>
> Toca dos cartas para intercambiarlas. El laboratorio cuenta tus pasos y su paridad, y muestra que el producto «signo de la fila por $(-1)^{\text{pasos}}$» no cambia nunca; dos estrategias automáticas ordenan con cantidades distintas de pasos y la misma paridad.
>
> Toca una carta y luego otra: se intercambian de lugar (una transposición). La fila es la permutación que lleva cada lugar a su carta; ordenada es la identidad. Los dos botones automáticos ordenan desde la fila actual con estrategias distintas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-3

## El teorema de Cayley: todo grupo finito es un grupo de permutaciones

Las simetrías del cuadrado son permutaciones de los vértices. Cayley notó que **cualquier** grupo se puede ver así, con un truco: hacer que el grupo se permute a sí mismo.

**Teorema 4.12** (Cayley). Todo grupo $G$ es isomorfo a un subgrupo del grupo de permutaciones de $G$. En particular, si $|G|=n$, $G$ es isomorfo a un subgrupo de $S_n$.

La idea: cada $g$ actúa sobre $G$ multiplicando por la izquierda, y esa multiplicación es una permutación de los elementos.

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-cayley).** Para $g\in G$ sea $\lambda_g\colon G\to G$, $\lambda_g(x)=gx$. Es biyectiva, con inversa $\lambda_{g^{-1}}$ (cancelación, [Teorema 1.5](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-consecuencias)). Además $\lambda_{gh}(x)=ghx=\lambda_g(\lambda_h(x))$, es decir, $\lambda_{gh}=\lambda_g\circ\lambda_h$: la función $g\mapsto\lambda_g$ es un homomorfismo al grupo de permutaciones de $G$. Es inyectiva: si $\lambda_g=\lambda_h$, entonces $g=\lambda_g(e)=\lambda_h(e)=h$. Por [Proposición 3.3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-propiedades) su imagen es un subgrupo, y $G$ es isomorfo a ella. Al numerar los $n$ elementos de $G$ de $1$ a $n$, el grupo de permutaciones de $G$ es $S_n$.

∎

Mira una tabla de Cayley ([Definición 1.7](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-cayley)): la fila de $g$ contiene los productos $gx$ en el orden de las columnas, que es precisamente la permutación $\lambda_g$. Cada fila es una permutación, y por eso la tabla es un cuadrado latino. En $\mathbb Z/4\mathbb Z$: $\lambda_1=(0\ 1\ 2\ 3)$, $\lambda_2=(0\ 2)(1\ 3)$, $\lambda_3=(0\ 3\ 2\ 1)$. En $V_4=\{e,a,b,c\}$: $\lambda_a=(e\ a)(b\ c)$, $\lambda_b=(e\ b)(a\ c)$, $\lambda_c=(e\ c)(a\ b)$.

*Diagrama: **Cayley para $\mathbb Z/4\mathbb Z$.** Cada fila de la tabla (resaltada la de $1$) se lee como una permutación de los cuatro elementos; a la derecha, los cuatro ciclos. Los cuatro ciclos forman un subgrupo de $S_4$ isomorfo al grupo de partida.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-7))

Cayley lo enunció en 1854, y de ahí sale una manera de pensar: estudiar los subgrupos de los grupos simétricos equivale a estudiar **todos** los grupos finitos. Eso sí, la inmersión no es económica: $S_3$ ya vive en $S_3$, y Cayley lo manda a $S_6$.

> **Laboratorio interactivo: Cayley en acción: elige un grupo pequeño y mira cada elemento convertirse en la permutación de las filas de su tabla**
>
> Elige un grupo y un elemento $g$: se resalta su fila, se dibuja la permutación $\lambda_g$ y se escribe en ciclos. Con un segundo elemento $h$ se comprueba que $\lambda_g\circ\lambda_h=\lambda_{gh}$.
>
> Cada fila de la tabla es una permutación de los elementos (aparece cada color una vez). La flecha va de x a g·x. Todas las filas juntas forman un subgrupo de S_n isomorfo al grupo: eso afirma el teorema de Cayley.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-4

## Representar grupos finitos con matrices de permutación

Una permutación también se puede ver como una matriz que reordena las coordenadas de un vector. Así los grupos entran al álgebra lineal.

**Definición 4.13** (matriz de permutación). La **matriz de permutación** (*permutation matrix*) de $\sigma\in S_n$ es la matriz $P_\sigma$ de $n\times n$ con $P_\sigma\mathbf e_j=\mathbf e_{\sigma(j)}$: tiene un $1$ en la posición $(\sigma(j),j)$ de cada columna $j$ y ceros en los demás sitios. Actúa sobre un vector mandando la coordenada $j$ a la posición $\sigma(j)$.

**Proposición 4.14** (σ ↦ P_σ es un homomorfismo inyectivo). $P_{\sigma\tau}=P_\sigma P_\tau$, $P_{\mathrm{id}}=I$, $P_\sigma^{-1}=P_\sigma^{\mathsf T}=P_{\sigma^{-1}}$ y $\det P_\sigma=\operatorname{sgn}\sigma$. Por tanto $\sigma\mapsto P_\sigma$ es un homomorfismo inyectivo $S_n\to GL_n(\mathbb R)$.

**Demostración · [Proposición 4.14](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-matriz-hom).** $P_\sigma P_\tau\mathbf e_j=P_\sigma\mathbf e_{\tau(j)}=\mathbf e_{\sigma\tau(j)}=P_{\sigma\tau}\mathbf e_j$ para cada $j$. Las columnas de $P_\sigma$ son los $\mathbf e_{\sigma(j)}$, distintos y ortonormales, así que $P_\sigma^{\mathsf T}P_\sigma=I$. Una transposición intercambia dos columnas de $I$, con determinante $-1$ ([determinantes](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)); como $\det$ es multiplicativo, $\det P_{\tau_1\cdots\tau_k}=(-1)^k=\operatorname{sgn}$. Si $P_\sigma=I$ entonces $\sigma(j)=j$ para todo $j$: es inyectivo.

∎

La igualdad $\det P_\sigma=\operatorname{sgn}\sigma$ es una **segunda prueba** de que la paridad está bien definida, pues $\det$ ya está definido y es multiplicativo. Con el teorema de Cayley se obtiene un hecho llamativo: todo grupo finito de orden $n$ es isomorfo a un grupo de matrices $n\times n$. A veces hay representaciones mucho más pequeñas: $D_4$ tiene $8$ elementos pero queda fielmente representado con matrices $2\times2$, $r\mapsto\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ y $s\mapsto\begin{pmatrix}1&0\\0&-1\end{pmatrix}$, que son los giros y reflejos del plano; con matrices de permutación sobre los vértices harían falta $4\times4$.

*Diagrama: **De la permutación a la matriz.** $\sigma=(1\ 2\ 3)$ y su matriz $P_\sigma$: un único $1$ por columna, en la fila de la imagen. Componer permutaciones es multiplicar matrices.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-8))

> **Laboratorio interactivo: Matrices de permutación: elige una permutación y mira su matriz mover las coordenadas de un vector; compón dos y multiplica**
>
> Elige $\sigma$ y $\tau$ en $S_3$ o $S_4$ y un vector. Se muestra $P_\sigma\mathbf v$ y se comprueba que $P_\sigma P_\tau=P_{\sigma\tau}$ y que el determinante es el signo.
>
> Cambia σ y τ con las listas (si repites una imagen, se intercambian para seguir siendo permutación) y el vector con sus casillas. Los unos de cada matriz marcan adónde va cada coordenada.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-5

## El cubo de Rubik como grupo de permutaciones

El cubo es un grupo de permutaciones de verdad. Numeramos las $48$ pegatinas que se mueven (los seis centros no se mueven) del $1$ al $48$ como en el ejemplo de GAP (*Groups, Algorithms, Programming*, el sistema de álgebra computacional para grupos), con el desarrollo de la figura. Con la notación de Singmaster, $U,L,F,R,B,D$ son los giros de un cuarto de vuelta, en sentido horario mirando la cara. Cada uno es una permutación de las $48$ posiciones. Por ejemplo,

$$
U=(1\ 3\ 8\ 6)(2\ 5\ 7\ 4)(9\ 33\ 25\ 17)(10\ 34\ 26\ 18)(11\ 35\ 27\ 19)
$$

tiene **cinco ciclos de longitud $4$**: dos para las ocho pegatinas de la cara y tres para las doce de las caras vecinas. Cada giro es impar.

*Diagrama: **El cubo desplegado y sus 48 posiciones.** Numeración de GAP: arriba (U) $1$–$8$, izquierda (L) $9$–$16$, frente (F) $17$–$24$, derecha (R) $25$–$32$, atrás (B) $33$–$40$ y abajo (D) $41$–$48$. El giro $U$ lleva en ciclos de longitud $4$ las posiciones marcadas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-diagrama-9))

Una secuencia de giros se lee como se mueve la mano: $RU$ es «primero $R$, después $U$». Con la composición de derecha a izquierda, ese movimiento es el producto $U\cdot R$ (primero $R$). Lo que importa es que el movimiento resultante es una permutación, y se le aplican los resultados anteriores.

**Ejemplo 4.15** (R U y su orden 105). La permutación de $R$ seguida de $U$ tiene ciclos de longitudes $15$, $7$, $7$ y $3$ (los demás $16$ pegatinas quedan en su lugar). Por [Proposición 4.4](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-orden-mcm), su orden es $\operatorname{mcm}(15,7,7,3)=105$: repetir $RU$ ciento cinco veces deja el cubo como estaba, y ninguna cantidad menor. Como $15,7,7,3$ son impares, $RU$ es par (cada giro es impar, y dos impares dan par).

El grupo del cubo es el subgrupo $G=\langle U,L,F,R,B,D\rangle$ de $S_{48}$, y tiene

$$
|G|=43\,252\,003\,274\,489\,856\,000=\frac{8!\,12!\,3^8\,2^{12}}{12}=2^{27}3^{14}5^37^211
$$

elementos. El $8!\,12!\,3^8\,2^{12}$ cuenta ordenar y orientar a mano las $8$ esquinas y las $12$ aristas; el $12$ lo ponen tres leyes que el cubo nunca viola: la orientación de las esquinas suma $0$ mod $3$, la de las aristas suma $0$ mod $2$, y las esquinas y las aristas tienen siempre la **misma paridad** de permutación (cada giro mueve cuatro esquinas y cuatro aristas en un ciclo de longitud $4$, ambos impares). Por eso no se puede intercambiar solo dos aristas. Se enuncian sin demostrar.

> **En la práctica.** **Resolver el cubo con computadora.** Nadie lista $4{,}3\times10^{19}$ posiciones: se explota el grupo. El algoritmo de dos fases de Herbert Kociemba (1992) primero lleva el cubo al subgrupo $H=\langle U,D,R^2,L^2,F^2,B^2\rangle$, de $19\,508\,428\,800$ elementos ($2\,217\,093\,120$ veces más chico que $G$), y luego resuelve dentro de $H$ usando solo esos giros; es la base de la mayoría de los resolvedores. En 2010, Tomas Rokicki, Herbert Kociemba, Morley Davidson y John Dethridge demostraron con una búsqueda por computadora que toda posición se resuelve en a lo sumo $20$ giros de cara (contando media vuelta como un giro): el «número de Dios» (*God's number*) es $20$. El método reparte el grupo en clases laterales de $H$, es decir, usa el teorema de Lagrange del [capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html).

> **Laboratorio interactivo: El cubo de Rubik: aplica una secuencia de giros y mira su descomposición en ciclos y su orden**
>
> Escribe una secuencia (por ejemplo $R\ U$) o pulsa los giros; el cubo desplegado muestra cómo quedan las pegatinas. Se calcula la permutación de las $48$ posiciones, sus ciclos y su orden como mcm, y puedes repetir la secuencia para ver el cubo volver al inicio.
>
> Las caras están como en el desplegado del texto: U arriba, L F R B en fila, D abajo. Una pegatina del lugar i va a donde manda la permutación. Con «Colorear por ciclo» cada ciclo de la secuencia tiene su color; los puntos fijos quedan tenues.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#04-lab-2

### Práctica (en la terminal): El orden de R U en SymPy, con cuidado del orden de composición

Vas a calcular con `sympy.combinatorics` el orden de $RU$ y de otras secuencias, y a ver que SymPy compone al revés que este curso. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `rubik.py` dentro de `algebra-abstracta`.

```
"""Permutaciones y el cubo de Rubik con SymPy.

Ojo: en SymPy, p*q aplica primero p y después q, y numera desde 0.
El texto del curso compone de derecha a izquierda y numera desde 1.

Uso: python rubik.py
"""
from math import lcm

from sympy.combinatorics import Permutation, PermutationGroup
from sympy.combinatorics.generators import rubik_cube_generators

def ciclos(p):
    """Los ciclos de p como en el texto (desde 1)."""
    return [[i + 1 for i in c] for c in p.cyclic_form]

# 1. La convención, con dos transposiciones de S_3
a = Permutation(0, 1)  # (1 2) del texto
b = Permutation(0, 2)  # (1 3) del texto
print("SymPy a*b (primero a):", ciclos(a * b), "  b*a:", ciclos(b * a))
print("Texto (1 2)(1 3) = primero (1 3) = SymPy b*a:", ciclos(b * a))

# 2. El cubo: giros U, L, F, R, B, D numerados como en GAP (desde 0 en SymPy)
U, L, F, R, B, D = rubik_cube_generators()
print("U en ciclos:", ciclos(U))
print("U tiene", U.cycle_structure.get(4), "ciclos de longitud 4")

g = R * U  # SymPy: primero R, después U; es lo mismo que mueve la mano
estructura = g.cycle_structure
print("estructura de R U (longitud: cuántos):", estructura)
print("orden de R U:", g.order(), "  mcm de las longitudes:", lcm(*estructura))

for nombre, h in [("R U2 D' B D'", R * U**2 * D**-1 * B * D**-1),
                  ("R U R' U'", R * U * R**-1 * U**-1)]:
    print("orden de", nombre, "=", h.order())

print("orden del grupo del cubo:", PermutationGroup([U, L, F, R, B, D]).order())
```

2. Córrelo:

```
# Windows
python rubik.py

# macOS y Linux
python3 rubik.py
```

En esta máquina, la salida fue:

```
SymPy a*b (primero a): [[1, 2, 3]]   b*a: [[1, 3, 2]]
Texto (1 2)(1 3) = primero (1 3) = SymPy b*a: [[1, 3, 2]]
U en ciclos: [[1, 3, 8, 6], [2, 5, 7, 4], [9, 33, 25, 17], [10, 34, 26, 18], [11, 35, 27, 19]]
U tiene 5 ciclos de longitud 4
estructura de R U (longitud: cuántos): {15: 1, 7: 2, 3: 1, 1: 16}
orden de R U: 105   mcm de las longitudes: 105
orden de R U2 D' B D' = 1260
orden de R U R' U' = 6
orden del grupo del cubo: 43252003274489856000
```

**Qué observar:** el orden de $RU$ es $105$, el mínimo común múltiplo de las longitudes de ciclos $15,7,7,3$ (la longitud $1$ no aporta); $U$ es producto de cinco ciclos de longitud $4$, y $R\,U\,R'\,U'$ tiene orden $6$. La secuencia $R\,U^2\,D'\,B\,D'$ llega a orden $1260$, el mayor orden que alcanza un elemento del grupo del cubo. SymPy calcula el orden del grupo sin recorrer sus elementos (con el algoritmo de Schreier-Sims). Y $(1\ 2)(1\ 3)$ del texto es `b*a` en SymPy.

## Ejercicios

**Ejercicio 4.1** ★☆☆. En $S_4$ sean $\sigma=(1\ 2\ 3)$ y $\tau=(3\ 4)$. Calcula $\sigma\tau$ y $\tau\sigma$ en ciclos, su orden y su signo.

**Pista.** En $\sigma\tau$ aplica primero $\tau$. Sigue cada número del $1$ al $4$.

**Solución.** $\sigma\tau$: $1\mapsto1\mapsto2$, $2\mapsto2\mapsto3$, $3\mapsto4\mapsto4$, $4\mapsto3\mapsto1$: $\sigma\tau=(1\ 2\ 3\ 4)$. $\tau\sigma$: $1\mapsto2$, $2\mapsto3\mapsto4$, $4\mapsto3$, $3\mapsto1$: $(1\ 2\ 4\ 3)$. Ambas tienen orden $4$ y signo $(-1)^{3}=-1$ (par$\cdot$impar $=$ impar).

**Ejercicio 4.2** ★☆☆. ¿Cuántos elementos de orden $6$ tiene $S_5$? ¿Y de orden $5$?

**Pista.** Orden $6$ exige ciclos de longitudes $3$ y $2$ disjuntos. Cuenta las elecciones de los números de cada ciclo.

**Solución.** Orden $6$: tipo $(3,2)$. Se eligen los $3$ números del ciclo largo ($\binom53=10$), que se ordenan en $2$ ciclos distintos, y los $2$ restantes forman la transposición: $10\cdot2=20$. Orden $5$: los $5$-ciclos, $4!=24$.

**Ejercicio 4.3** ★★☆. Calcula las clases de conjugación de $S_4$ (con sus tamaños) usando [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos). Comprueba que los tamaños suman $24$.

**Pista.** Una clase por cada tipo de ciclos. Cuenta cuántas permutaciones hay de cada tipo.

**Solución.** Tipos: $\mathrm{id}$ ($1$); transposiciones ($\binom42=6$); dos transposiciones disjuntas ($3$); ciclos de longitud $3$ ($4\cdot2=8$); ciclos de longitud $4$ ($3!=6$). Cinco clases con $1+6+3+8+6=24$. Es la figura de $S_4$ por tipo.

**Ejercicio 4.4** ★★☆. Escribe $(1\ 2\ 3\ 4\ 5\ 6)$ como producto de transposiciones. ¿Puede escribirse con $4$? ¿Y con $7$?

**Pista.** Mira la paridad y el mínimo $n-c(\sigma)$.

**Solución.** $(1\ 6)(1\ 5)(1\ 4)(1\ 3)(1\ 2)$, cinco transposiciones. El mínimo es $6-1=5$, así que con $4$ no; y por [Teorema 4.9](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-signo) la cantidad siempre es impar. Con $7$ sí: se añade $(1\ 2)(1\ 2)=\mathrm{id}$ y salen $5+2=7$.

**Ejercicio 4.5** ★★☆. ¿Cuántos ciclos de longitud $3$ hay en $S_5$? ¿Cuántos subgrupos de orden $3$ generan, y cuáles ciclos generan el mismo subgrupo?

**Pista.** Un ciclo de longitud $3$ se elige con tres números y un orden cíclico. ¿Qué otro ciclo está en $\langle(a\ b\ c)\rangle$?

**Solución.** Se eligen los tres números ($\binom53=10$) y para cada trío hay dos ciclos, $(a\ b\ c)$ y $(a\ c\ b)$: en total $20$. El subgrupo $\langle(a\ b\ c)\rangle=\{\mathrm{id},(a\ b\ c),(a\ c\ b)\}$ tiene orden $3$ y contiene exactamente dos ciclos de longitud $3$, un ciclo y su inverso. Por eso cada trío de números da un subgrupo y los $20$ ciclos generan $20/2=10$ subgrupos de orden $3$.

**Ejercicio 4.6** ★★☆. Usa el teorema de Cayley para realizar $V_4=\{e,a,b,c\}$ como un subgrupo de $S_4$ y compruébalo contra la tabla.

**Pista.** Numera $e,a,b,c$ como $1,2,3,4$ y lee las filas de la tabla.

**Solución.** $\lambda_a=(1\ 2)(3\ 4)$, $\lambda_b=(1\ 3)(2\ 4)$, $\lambda_c=(1\ 4)(2\ 3)$, con $\mathrm{id}$: es el subgrupo de $S_4$ que ya vimos dentro de $A_4$. Se comprueba, por ejemplo, $\lambda_a\lambda_b=(1\ 4)(2\ 3)=\lambda_c$ y $ab=c$.

**Ejercicio 4.7** ★★☆. Cada giro de cara del cubo es producto de cinco ciclos de longitud $4$. ¿Cuál es el signo de un giro como permutación de las $48$ pegatinas, cuál el de $RU$, y por qué $RU$ no puede ser un intercambio de dos pegatinas?

**Pista.** Un ciclo de longitud $\ell$ tiene signo $(-1)^{\ell-1}$.

**Solución.** Un $4$-ciclo es impar, y cinco impares dan $(-1)^5=-1$: cada giro es impar. $RU$ es producto de dos impares: par. Una transposición es impar, y por eso $RU$ (par) nunca es un intercambio de dos pegatinas; sus ciclos son de longitudes $15,7,7,3$, todos de longitud impar, otra forma de ver que es par.

**Ejercicio 4.8** ★★★. Demuestra que $S_n$ está generado por $(1\ 2)$ y $(1\ 2\ \dots\ n)$.

**Pista.** Conjuga $(1\ 2)$ por potencias de $\gamma=(1\ 2\ \dots\ n)$ con [Proposición 4.5](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-conj-ciclos) y usa [Corolario 4.7](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-adyacentes).

**Solución.** $\gamma(1\ 2)\gamma^{-1}=(\gamma(1)\ \gamma(2))=(2\ 3)$, y en general $\gamma^{i-1}(1\ 2)\gamma^{-(i-1)}=(i\ i{+}1)$. El subgrupo generado contiene todas las transposiciones de vecinos y es $S_n$ por [Corolario 4.7](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-adyacentes).

## Con la IA

### Prompt para la IA: Calcula conmigo y verifica

```
Dame tres pares de permutaciones de $S_5$ en notación de ciclos. Para cada par voy a calcular a mano $\sigma\tau$ (primero $\tau$), su orden y su signo, y tú me dices si acerté sin darme el resultado antes. Si me equivoco, pídeme que siga un número por las dos permutaciones, paso por paso, y luego verifica con `sympy.combinatorics` recordándome que ahí `p*q` aplica primero `p`.
```

### Prompt para la IA: Mi ciclo del cubo

```
Voy a elegir una secuencia de tres giros del cubo de Rubik (como $R\,U\,F'$). Ayúdame a razonar, sin darme la respuesta, cuántas veces hay que repetirla para volver al inicio: ¿qué tengo que calcular? ¿Por qué el orden es un mcm? Después dime cómo comprobarlo con SymPy usando `rubik_cube_generators`.
```

## La idea clave

Toda simetría finita se puede escribir como una permutación, y su orden sale de sus ciclos.

## Pruébate

### Pruébate

- **¿Cómo se compone en este curso?**
  Respuesta: De derecha a izquierda: $\sigma\tau$ es primero $\tau$ y después $\sigma$ (SymPy lo hace al revés).
- **¿Cuántos elementos tiene $S_n$?**
  Respuesta: $n!$.
- **¿Cómo se calcula el orden de una permutación?**
  Respuesta: Con el mcm de las longitudes de sus ciclos disjuntos.
- **¿Por qué $(1\ 2\ 3)(4\ 5)$ tiene orden $6$ y signo $-1$?**
  Respuesta: Orden $\operatorname{mcm}(3,2)=6$; signo $(-1)^{2}\cdot(-1)^{1}=-1$.
- **¿Qué cambia en el número de ciclos al multiplicar por una transposición?**
  Respuesta: Aumenta o disminuye en uno (se parte o se funde un ciclo), y por eso el signo está bien definido.
- **¿Qué es $A_n$ y cuántos elementos tiene?**
  Respuesta: El núcleo del signo, las permutaciones pares; $n!/2$.
- **¿Qué afirma el teorema de Cayley?**
  Respuesta: Que todo grupo de orden $n$ es isomorfo a un subgrupo de $S_n$, por la acción $x\mapsto gx$.
- **¿Qué relaciona $P_\sigma$ con el signo?**
  Respuesta: $\det P_\sigma=\operatorname{sgn}\sigma$.
- **¿Por qué $RU$ en el cubo tiene orden $105$?**
  Respuesta: Sus ciclos tienen longitudes $15,7,7,3$ y $\operatorname{mcm}=105$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de Schreier-Sims y cómo calcula el orden de un grupo de permutaciones con generadores, sin listar sus elementos?
   Pista: busca «Schreier-Sims algorithm stabilizer chain».
2. ¿Qué es una representación de un grupo y cómo se descompone la representación regular de Cayley en piezas irreducibles?
   Pista: busca «regular representation irreducible decomposition».
3. ¿Por qué $A_n$ es simple para $n\ge5$ y qué tiene que ver con que la ecuación de quinto grado no se resuelva con radicales?
   Pista: busca «alternating group simple n≥5».
4. ¿Qué es el índice de ciclos de un grupo de permutaciones y cómo cuenta objetos «salvo simetría»?
   Pista: busca «cycle index Pólya enumeration».
5. ¿Cuántas posiciones del cubo requieren exactamente $20$ giros y qué es la métrica de cuartos de vuelta?
   Pista: busca «God's number quarter turn metric».

## Para saber más

### Para saber más

- [Symmetric group](https://en.wikipedia.org/wiki/Symmetric_group) · ciclos, signo, clases de conjugación y generadores, en inglés
- [Cayley's theorem](https://en.wikipedia.org/wiki/Cayley%27s_theorem) · enunciado, prueba e historia, en inglés
- [Permutation matrix](https://en.wikipedia.org/wiki/Permutation_matrix) · definición y propiedades, en inglés
- [Rubik's Cube group](https://en.wikipedia.org/wiki/Rubik%27s_Cube_group) · el grupo del cubo, su orden y sus subgrupos, en inglés
- [Ejemplo del cubo de Rubik en GAP](https://www.gap-system.org/Doc/Examples/rubik.html) · la numeración de las 48 pegatinas y los giros como permutaciones, en inglés
- [Permutaciones en SymPy](https://docs.sympy.org/latest/modules/combinatorics/permutations.html) · documentación de Permutation, en inglés
- [God's Number is 20](https://www.cube20.org/) · la demostración de 2010 y su historia, en inglés
- [15 puzzle](https://en.wikipedia.org/wiki/15_Puzzle) · por qué la mitad de las posiciones son imposibles, en inglés

---

# Acciones de grupos y conteo

*Hasta aquí un grupo era una tabla. Ahora es algo que mueve cosas: las simetrías del cuadrado mueven sus vértices, los giros de un cubo mueven sus caras, las rotaciones del plano mueven los puntos. Esa mirada, la acción de un grupo, da dos herramientas de conteo sorprendentes: el teorema órbita-estabilizador y el lema de Burnside, que cuenta los collares distintos sin listar ninguno. Con la misma idea salen la ecuación de clases, el hecho de que un grupo de orden potencia de primo nunca es «sin centro» y los teoremas de Sylow.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Acciones de un grupo sobre un conjunto

En el [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) las ocho simetrías del cuadrado eran movimientos: girar, reflejar, componer. Pero un movimiento mueve *algo*: el cuadrado entero, sus cuatro vértices, sus dos diagonales. Hasta ahora estudiamos el grupo por dentro, con su tabla. Este capítulo lo estudia por lo que hace por fuera, sobre un conjunto. Con esa mirada se cuenta mucho más rápido.

> **Imagínalo así.** Un grupo que actúa es como un reglamento de baile: cada paso del reglamento (el elemento del grupo) reubica a los bailarines (los puntos del conjunto), dos pasos seguidos equivalen a un solo paso del reglamento y el paso «quedarse quieto» no mueve a nadie.

**Definición 5.1** (acción de un grupo). Una **acción** (*group action*) de un grupo $G$ sobre un conjunto $X$ es una función $G\times X\to X$, $(g,x)\mapsto g\cdot x$, con dos propiedades: $e\cdot x=x$ para todo $x$, y $g\cdot(h\cdot x)=(gh)\cdot x$ para todo $g,h\in G$ y $x\in X$. Se dice que $G$ **actúa** sobre $X$.

El ejemplo guía es $D_4$ actuando sobre los vértices $1,2,3,4$ del cuadrado: $g\cdot v$ es el vértice adonde $g$ lleva a $v$. La segunda propiedad es justo la regla de composición de derecha a izquierda del curso: $h$ primero y $g$ después. Por ejemplo, $r\cdot1=2$, $s\cdot1=4$ y $(rs)\cdot1=r\cdot(s\cdot1)=r\cdot4=1$, que coincide con $rs=(2\ 4)$, la permutación que deja fijo el vértice $1$.

*Diagrama: **El cuadrado como conjunto sobre el que actúa $D_4$.** Cada simetría lleva cada vértice a otro; el reflejo $rs$ deja fijos los vértices 1 y 3 y cambia el 2 con el 4.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-1))

No toda fórmula plausible es una acción. En $S_3$, la regla $g\cdot x=xg$ (multiplicar a la derecha) falla: $g\cdot(h\cdot x)=xhg$, pero $(gh)\cdot x=xgh$, y esos productos difieren si $g$ y $h$ no conmutan. Arreglarla cuesta un inverso: $g\cdot x=xg^{-1}$ sí es una acción.

**Proposición 5.2** (una acción es un homomorfismo a las permutaciones). Si $G$ actúa sobre $X$, cada $\rho_g\colon x\mapsto g\cdot x$ es una biyección de $X$ y $\rho\colon G\to\operatorname{Sym}(X)$, $g\mapsto\rho_g$, es un homomorfismo ([Definición 3.1](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-homomorfismo)), donde $\operatorname{Sym}(X)$ es el grupo de las biyecciones de $X$ (es $S_n$ si $X=\{1,\dots,n\}$, [Definición 4.1](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-permutacion)). Recíprocamente, todo homomorfismo $\rho\colon G\to\operatorname{Sym}(X)$ define una acción con $g\cdot x=\rho(g)(x)$.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-accion-hom).** Por la segunda propiedad de [Definición 5.1](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-accion), $\rho_g\circ\rho_h=\rho_{gh}$ y $\rho_e=\mathrm{id}$. Entonces $\rho_g\circ\rho_{g^{-1}}=\rho_e=\mathrm{id}$ y $\rho_{g^{-1}}\circ\rho_g=\mathrm{id}$: cada $\rho_g$ es biyectiva, con inversa $\rho_{g^{-1}}$, y $\rho$ respeta el producto. Para el recíproco, que $\rho$ sea homomorfismo da $\rho(e)=\mathrm{id}$ y $\rho(gh)=\rho(g)\circ\rho(h)$, que son las dos propiedades. $\blacksquare$

∎

Así, actuar es lo mismo que «representar $G$ como permutaciones de $X$». El núcleo de $\rho$ son los elementos que no mueven nada; la acción es **fiel** (*faithful*) si ese núcleo es $\{e\}$. El teorema de Cayley ([Teorema 4.12](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html#c04-cayley)) es el caso en que $G$ actúa sobre sí mismo.

*Diagrama: **Cinco acciones, un mismo marco.** Para cada acción: quién actúa, sobre qué, cuántas órbitas deja y qué elementos no mueven nada (el núcleo del homomorfismo a las permutaciones).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-2))

Tres de esas acciones son fundamentales. Por **traslación**, $G$ actúa sobre sí mismo con $g\cdot x=gx$. Por **conjugación** ([Definición 3.16](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-conjugacion)), con $g\cdot x=gxg^{-1}$: es una acción porque $g(hxh^{-1})g^{-1}=(gh)x(gh)^{-1}$. Y sobre las clases laterales ([Definición 2.1](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-clase)) de un subgrupo $H$, con $g\cdot(xH)=(gx)H$.

## Órbitas y estabilizadores

**Definición 5.3** (órbita, estabilizador y puntos fijos). Sea $G$ actuando sobre $X$ y $x\in X$. La **órbita** (*orbit*) de $x$ es $G\cdot x=\{g\cdot x: g\in G\}$, el conjunto de los lugares adonde $G$ puede llevarlo. El **estabilizador** (*stabilizer*) de $x$ es $G_x=\{g\in G: g\cdot x=x\}$. Para $g\in G$, $\operatorname{Fix}(g)=\{x\in X: g\cdot x=x\}$ es el conjunto de **puntos fijos** (*fixed points*) de $g$. El conjunto de órbitas se escribe $X/G$ y su tamaño, $|X/G|$. La acción es **transitiva** (*transitive*) si hay una sola órbita.

**Proposición 5.4** (las órbitas parten el conjunto). Las órbitas son las clases de la relación de equivalencia $x\sim y\iff y=g\cdot x$ para algún $g$ (ver [relaciones de equivalencia](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)), así que $X$ es unión disjunta de sus órbitas. Además cada $G_x$ es un subgrupo de $G$.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-particion).** Reflexiva: $x=e\cdot x$. Simétrica: si $y=g\cdot x$, entonces $g^{-1}\cdot y=(g^{-1}g)\cdot x=x$. Transitiva: si $y=g\cdot x$ y $z=h\cdot y$, entonces $z=(hg)\cdot x$. Sobre $G_x$: $e\in G_x$; si $g,h\in G_x$, $(gh)\cdot x=g\cdot(h\cdot x)=x$; y $g^{-1}\cdot x=g^{-1}\cdot(g\cdot x)=x$. $\blacksquare$

∎

En $D_4$ sobre los vértices hay una sola órbita, $G\cdot1=\{1,2,3,4\}$, y $G_1=\{e,rs\}$, porque $rs=(2\ 4)$ deja fijo el $1$. Los puntos fijos de las ocho simetrías son: $4$ para $e$, $2$ para $rs$ y para $r^3s$ (los vértices $\{1,3\}$ y $\{2,4\}$), y ninguno para los otros cinco. Las cuentas $4+2+2=8$ y $8/8=1$ órbita volverán en la sección de Burnside.

Un ejemplo con órbitas más variadas: $D_4$ (o solo los giros $\langle r\rangle$) actúa sobre las $16$ maneras de pintar los vértices de blanco o negro, rotando la pintura. Las órbitas son las pinturas «iguales salvo girar»: seis en total.

*Diagrama: **Dieciséis pinturas, seis órbitas.** Los giros de $\langle r\rangle$ reparten las pinturas de cuatro vértices en seis familias de tamaños $1,1,4,4,4,2$; cada una es una órbita y suman $16$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-3))

> **Laboratorio interactivo: Una acción en vivo: las rotaciones del plano actúan sobre los puntos; mira las órbitas como círculos y el origen como punto fijo**
>
> Arrastra el punto $P$ y elige qué rotaciones forman el grupo (todas, o solo los múltiplos de un ángulo). Se dibuja la órbita de $P$, el punto $g\cdot P$ para el giro $g$ elegido y se leen la órbita, el estabilizador y los puntos fijos de $g$.
>
> Arrastra el punto P por el plano, o usa los deslizadores. Las órbitas son circunferencias con centro en el origen; el origen es la única órbita de un solo punto.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-2

## El teorema órbita-estabilizador

La órbita de $x$ y su estabilizador no son independientes: cuanto más grande es uno, más chico es el otro. El producto de sus tamaños es siempre el mismo, y eso es el **teorema órbita-estabilizador** (*orbit-stabilizer theorem*).

**Teorema 5.5** (órbita-estabilizador). Sea $G$ actuando sobre $X$ y $x\in X$. La función $\beta\colon G/G_x\to G\cdot x$, $gG_x\mapsto g\cdot x$ es una biyección entre las clases laterales de $G_x$ y la órbita de $x$. Por tanto $|G\cdot x|=[G:G_x]$, y si $G$ es finito,

$$
|G|=|G\cdot x|\,|G_x|.\tag{5.1}
$$

La idea: dos elementos mandan $x$ al mismo lugar si y solo si «difieren» por un elemento que deja fijo $x$, y eso es estar en la misma clase lateral.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador).** $gG_x=hG_x\iff h^{-1}g\in G_x\iff(h^{-1}g)\cdot x=x\iff g\cdot x=h\cdot x$. La implicación hacia la derecha dice que $\beta$ está bien definida; hacia la izquierda, que es inyectiva. Es sobreyectiva porque todo punto de la órbita es $g\cdot x$ para algún $g$. La fórmula para $G$ finito es el teorema de Lagrange, [Teorema 2.4](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-lagrange). $\blacksquare$

∎

*Diagrama: **La biyección del teorema.** Las cuatro clases laterales de $G_1=\{e,rs\}$ en $D_4$ corresponden a los cuatro vértices: cada clase reúne las simetrías que mandan el vértice 1 al mismo lugar.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-4))

Con $D_4$ y el vértice $1$ la cuenta es $|G|=4\cdot2=8$. De regalo, el tamaño de toda órbita divide al orden del grupo.

El teorema sirve para *contar el grupo* sin listarlo. Sea $G$ el grupo de giros del cubo, los movimientos rígidos que lo dejan ocupando su lugar. Los giros que dejan fijo un vértice son los del eje que pasa por ese vértice y el opuesto: $3$ (de $0^\circ$, $120^\circ$ y $240^\circ$). Hay giros que llevan cualquier vértice a cualquier otro, así que la órbita tiene $8$ vértices y $|G|=8\cdot3=24$. Con las aristas sale $12\cdot2$ y con las caras $6\cdot4$: otra vez $24$. Los $24$ giros se reparten por su eje: la identidad, $9$ giros de caras opuestas ($3$ ejes por $90^\circ$, $180^\circ$ y $270^\circ$), $8$ de vértices opuestos ($4$ ejes por $120^\circ$ y $240^\circ$) y $6$ de aristas opuestas ($6$ ejes por $180^\circ$): $1+9+8+6=24$.

*Diagrama: **Los 24 giros del cubo, por su eje.** Tres ejes por los centros de caras opuestas, cuatro por vértices opuestos y seis por los puntos medios de aristas opuestas. A la derecha, la cuenta de ciclos de cada tipo sobre las seis caras, que se usa en la sección de Burnside.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-5))

> **Laboratorio interactivo: Órbita y estabilizador en el cubo: toca un vértice, una arista o una cara y mira su órbita, su estabilizador y que el producto de sus tamaños da 24**
>
> Elige el tipo de elemento y toca uno de los puntos del cubo (o elígelo en la lista). El laboratorio calcula con los 24 giros la órbita y el estabilizador del elemento y comprueba la fórmula $|G|=|G\cdot x|\,|G_x|$.
>
> Toca un punto del cubo para elegirlo, o usa la lista. Arrastra en un lugar vacío para girar la vista. Los giros siguen la regla de la mano derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-3

## El lema de Burnside: contar collares y coloraciones

¿Cuántos collares (*necklaces*) distintos se pueden armar con $6$ cuentas de $3$ colores, si dos collares son el mismo cuando uno es el otro girado? Hay $3^6=729$ maneras de pintar las posiciones, pero muchas son el mismo collar. Contar órbitas a mano es tedioso; el lema de Burnside lo hace mirando solo los puntos fijos.

**Teorema 5.6** (lema de Burnside). Si un grupo finito $G$ actúa sobre un conjunto finito $X$, el número de órbitas es el promedio de los puntos fijos:

$$
|X/G|=\frac1{|G|}\sum_{g\in G}|\operatorname{Fix}(g)|.\tag{5.2}
$$

La idea: se cuentan de dos maneras los pares $(g,x)$ con $g\cdot x=x$. Por $g$, cada uno aporta $|\operatorname{Fix}(g)|$; por $x$, aporta $|G_x|$, que según el teorema anterior es $|G|/|G\cdot x|$, y cada órbita suma exactamente $|G|$.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-burnside).** Sea $P=\{(g,x)\in G\times X: g\cdot x=x\}$. Contando por $g$, $|P|=\sum_g|\operatorname{Fix}(g)|$; contando por $x$, $|P|=\sum_x|G_x|$. Por [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador), $|G_x|=|G|/|G\cdot x|$, de modo que $|P|=|G|\sum_{x\in X}1/|G\cdot x|$. Si $O$ es una órbita, $|G\cdot x|=|O|$ para todos sus $|O|$ puntos, y estos suman $|O|\cdot\frac1{|O|}=1$. Cada órbita contribuye $1$ a la suma, así que $|P|=|G|\,|X/G|$. $\blacksquare$

∎

Verificación con $D_4$ sobre los vértices: los puntos fijos eran $4,0,0,0,0,2,0,2$ y $\frac18(4+2+2)=1$ órbita, como se vio. Sobre las $16$ pinturas con los giros de $\langle r\rangle$: el giro $r$ deja fijas las $2$ pinturas de un solo color, $r^2$ deja fijas $4$ (colores iguales en vértices opuestos), $r^3$ otra vez $2$ y $e$ las $16$; $\frac14(16+2+4+2)=6$.

Para los collares hay que saber cuántas pinturas fija cada giro, y eso depende del *máximo común divisor*.

**Proposición 5.7** (collares de n cuentas y k colores). Sea $\rho$ el giro de un lugar de $n$ posiciones en círculo. El giro $\rho^j$ ($0\le j<n$) fija exactamente $k^{\operatorname{mcd}(j,n)}$ de las $k^n$ pinturas, con $\operatorname{mcd}(0,n)=n$. Por tanto el número de collares es

$$
\frac1n\sum_{j=0}^{n-1}k^{\operatorname{mcd}(j,n)}.\tag{5.3}
$$

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-gcd).** La permutación $i\mapsto i+j$ de $\mathbb Z/n\mathbb Z$ tiene por ciclos las clases de $i$ módulo $d=\operatorname{mcd}(j,n)$: el subgrupo generado por $j$ en $\mathbb Z/n\mathbb Z$ es el de los múltiplos de $d$ ([Teorema 1.16](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-subgrupos-ciclico)). Hay $d$ ciclos. Una pintura queda fija si y solo si es constante en cada ciclo, lo que deja $k$ opciones por ciclo. Se aplica [Teorema 5.6](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-burnside). $\blacksquare$

∎

**Ejemplo 5.8** (130 collares). Con $n=6$ y $k=3$ los giros $\rho^0,\dots,\rho^5$ fijan $3^6,3^1,3^2,3^3,3^2,3^1$ pinturas, es decir, $729,3,9,27,9,3$. La suma es $780$ y $780/6=130$ collares. Con $n=4$ y $k=2$: $\frac14(16+2+4+2)=6$, las seis familias de pinturas de la figura de las dieciséis pinturas.

*Diagrama: **Burnside en una tabla.** Para cada uno de los seis giros de un collar de 6 cuentas, el número de ciclos, las pinturas que fija con tres colores y el total que da $130$ collares.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-6))

Los mismos puntos fijos sirven para cualquier objeto con simetrías. Para pintar las seis caras de un cubo con $k$ colores, salvo girar el cubo, hay que contar los ciclos que cada giro hace sobre las caras (la figura de los 24 giros): la identidad tiene $6$, un giro de $90^\circ$ por un eje de caras $3$ (dos caras fijas y un ciclo de cuatro), uno de $180^\circ$ por un eje de caras $4$, uno de $120^\circ$ por un eje de vértices $2$ y uno de $180^\circ$ por un eje de aristas $3$. Con dos colores,

$$
\tfrac1{24}\bigl(2^6+6\cdot2^3+3\cdot2^4+8\cdot2^2+6\cdot2^3\bigr)=\tfrac{240}{24}=10.
$$

Hay $10$ cubos distintos de dos colores.

> **Laboratorio interactivo: Collares distintos: colorea las cuentas de un collar y mira qué coloraciones son la misma al girarlo; compara con Burnside**
>
> Elige el número de cuentas y de colores y pinta las cuentas. Se muestran los giros de tu collar, cuántos collares distintos hay contados por fuerza bruta y por la fórmula de Burnside.
>
> Cada pintura de arriba es un punto del conjunto X de las k^n pinturas; los giros son el grupo que actúa. Las pinturas sin atenuar son la órbita de tu collar.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-1

### Práctica (en la terminal): Collares: fuerza bruta contra Burnside

Vas a contar los collares de $n$ cuentas y $k$ colores de dos maneras: generando todas las pinturas y quedándote con una por órbita, y con la fórmula de Burnside. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `collares.py` dentro de `algebra-abstracta`. SymPy numera las posiciones desde 0, no desde 1.

```
"""Collares de n cuentas y k colores: fuerza bruta contra el lema de Burnside.

Uso: python collares.py
"""
from itertools import product
from math import gcd

from sympy.combinatorics.named_groups import CyclicGroup

def canon(c):
    """El representante de la órbita: la menor de todas las rotaciones."""
    return min(c[i:] + c[:i] for i in range(len(c)))

def fuerza_bruta(n, k):
    return len({canon(c) for c in product(range(k), repeat=n)})

def burnside(n, k):
    fijos = [k ** gcd(j, n) for j in range(n)]
    return fijos, sum(fijos) // n

for n, k in [(4, 2), (5, 3), (6, 3), (8, 4)]:
    fijos, b = burnside(n, k)
    print(f"n={n} k={k}: fuerza bruta {fuerza_bruta(n, k)}, Burnside {b}, puntos fijos {fijos}")

# Los ciclos de cada rotación (SymPy numera las posiciones desde 0)
g = CyclicGroup(6).generators[0]
for j in range(6):
    print(f"giro {j}: {(g**j).cyclic_form}  ciclos con los puntos fijos: {(g**j).cycles}  gcd({j}, 6) = {gcd(j, 6)}")
```

2. Córrelo:

```
# Windows
python collares.py

# macOS y Linux
python3 collares.py
```

En esta máquina, la salida fue:

```
n=4 k=2: fuerza bruta 6, Burnside 6, puntos fijos [16, 2, 4, 2]
n=5 k=3: fuerza bruta 51, Burnside 51, puntos fijos [243, 3, 3, 3, 3]
n=6 k=3: fuerza bruta 130, Burnside 130, puntos fijos [729, 3, 9, 27, 9, 3]
n=8 k=4: fuerza bruta 8230, Burnside 8230, puntos fijos [65536, 4, 16, 4, 256, 4, 16, 4]
giro 0: []  ciclos con los puntos fijos: 6  gcd(0, 6) = 6
giro 1: [[0, 1, 2, 3, 4, 5]]  ciclos con los puntos fijos: 1  gcd(1, 6) = 1
giro 2: [[0, 2, 4], [1, 3, 5]]  ciclos con los puntos fijos: 2  gcd(2, 6) = 2
giro 3: [[0, 3], [1, 4], [2, 5]]  ciclos con los puntos fijos: 3  gcd(3, 6) = 3
giro 4: [[0, 4, 2], [1, 5, 3]]  ciclos con los puntos fijos: 2  gcd(4, 6) = 2
giro 5: [[0, 5, 4, 3, 2, 1]]  ciclos con los puntos fijos: 1  gcd(5, 6) = 1
```

**Qué observar:** los dos métodos dan lo mismo en los cuatro casos, y para $n=6$, $k=3$ ambos dan $130$. La fuerza bruta recorre $3^6=729$ pinturas (o $4^8=65\,536$ en el último caso); Burnside solo suma seis potencias. La última parte muestra por qué: el giro $j$ tiene $\operatorname{mcd}(j,6)$ ciclos y fija $3^{\operatorname{mcd}(j,6)}$ pinturas. Para contar pulseras (*bracelets*: collares que además se pueden voltear), se agregan los reflejos al grupo y se divide entre $2n$.

En una pulsera el grupo pasa de los giros a $D_n$ (los giros y los reflejos) y se pierde el atajo de $\operatorname{mcd}$. La versión con pesos, que cuenta por colores usados, es el teorema de Pólya con el **índice de ciclos** (*cycle index*); ambos viven en [Combinatoria algebraica](https://aaramirez.github.io/mate-combinatoria-algebraica/temario.html).

## La ecuación de clases y el centro de un p-grupo

Hay una acción que todo grupo tiene: la conjugación sobre sí mismo ([capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)). Sus órbitas son las **clases de conjugación** (*conjugacy classes*) $\operatorname{cl}(x)=\{gxg^{-1}: g\in G\}$; el estabilizador de $x$ es el **centralizador** (*centralizer*) $C_G(x)=\{g: gx=xg\}$; y los puntos que quedan fijos por todo el grupo son los que conmutan con todos: el **centro** (*center*) $Z(G)$. Con [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador) sale de inmediato que $|\operatorname{cl}(x)|=[G:C_G(x)]$, y que las clases de tamaño $1$ son los elementos centrales. Sumar los tamaños de todas las clases da la **ecuación de clases** (*class equation*).

**Teorema 5.9** (ecuación de clases). Sea $G$ un grupo finito y $x_1,\dots,x_m$ un representante de cada clase de conjugación con más de un elemento. Entonces

$$
|G|=|Z(G)|+\sum_{i=1}^m[G:C_G(x_i)],\tag{5.4}
$$

y cada índice $[G:C_G(x_i)]$ es mayor que $1$ y divide a $|G|$.

**Demostración · [Teorema 5.9](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-ecuacion-clases).** Las clases de conjugación son las órbitas de la conjugación y parten $G$ ([Proposición 5.4](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-particion)). Las de un solo elemento son los $x$ con $gxg^{-1}=x$ para todo $g$, es decir, $Z(G)$. Cada una de las otras tiene $[G:C_G(x_i)]$ elementos por órbita-estabilizador, un número mayor que $1$ que divide a $|G|$ por Lagrange. Se suman los tamaños. $\blacksquare$

∎

En $D_4$: el centro es $\{e,r^2\}$ y las otras clases son $\{r,r^3\}$, $\{s,r^2s\}$ y $\{rs,r^3s\}$; la ecuación es $8=2+2+2+2$, o separando el centro, $8=1+1+2+2+2$. En $S_3$ las clases son $\{e\}$, los dos $3$-ciclos y las tres transposiciones: $6=1+2+3$. En $A_4$: $12=1+3+4+4$. En $S_4$: $24=1+3+6+6+8$.

*Diagrama: **La ecuación de clases en cuatro grupos.** Cada barra es el grupo y cada bloque, una clase de conjugación. Los bloques de tamaño $1$ (en verde) son el centro.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-7))

> **Laboratorio interactivo: La ecuación de clases: parte un grupo pequeño en clases de conjugación y mira los tamaños sumar el orden del grupo**
>
> Elige un grupo de permutaciones. El laboratorio calcula sus clases de conjugación, el centro y el centralizador de cada clase, y comprueba que $|G|=|Z(G)|+\sum[G:C_G(x_i)]$.
>
> Toca un bloque para ver los elementos de esa clase, su representante y su centralizador. Las permutaciones se componen de derecha a izquierda; D₄ usa los nombres r y s del capítulo 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-4

La ecuación tiene una consecuencia fuerte cuando el orden del grupo es potencia de un primo. Un grupo así se llama **$p$-grupo** (*$p$-group*). Primero un lema sobre acciones.

**Lema 5.10** (puntos fijos de un p-grupo). Si un $p$-grupo $P$ actúa sobre un conjunto finito $X$ y $X^P=\{x: g\cdot x=x\ \forall g\}$ es el conjunto de puntos que ningún elemento mueve, entonces $|X|\equiv|X^P|\pmod p$.

**Demostración · [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo).** Por [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador) el tamaño de cada órbita divide a $|P|=p^n$, así que es $1$ o múltiplo de $p$. Las órbitas de tamaño $1$ son los puntos de $X^P$. Sumando todas las órbitas, $|X|=|X^P|+(\text{múltiplo de }p)$. $\blacksquare$

∎

**Teorema 5.11** (el centro de un p-grupo). Si $|G|=p^n$ con $n\ge1$, entonces $p$ divide a $|Z(G)|$; en particular $Z(G)\ne\{e\}$.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-p-grupo).** Se aplica [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo) a $G$ actuando sobre sí mismo por conjugación: el conjunto de puntos fijos es $Z(G)$ y $|G|\equiv|Z(G)|\pmod p$. Como $p\mid|G|$, también $p\mid|Z(G)|$, y $|Z(G)|\ge1$ porque $e$ es central; luego $|Z(G)|\ge p$. $\blacksquare$

∎

**Corolario 5.12** (orden p²). Todo grupo de orden $p^2$ es abeliano.

**Demostración · [Corolario 5.12](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-p2).** Por [Teorema 5.11](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-p-grupo), $|Z(G)|$ es $p$ o $p^2$. Si fuera $p$, el cociente $G/Z(G)$ tendría orden $p$ y sería cíclico ([Corolario 2.6](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-primo)). Por [Ejercicio 2.7](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-ejr-7), un grupo cuyo cociente por el centro es cíclico es abeliano, así que $G$ sería abeliano y $Z(G)=G$, contradicción. Por tanto $|Z(G)|=p^2$, es decir, $Z(G)=G$ y $G$ es abeliano. $\blacksquare$

∎

*Diagrama: **Por qué un p-grupo tiene centro.** De la conjugación a la ecuación de clases y de ahí a que $p$ divida al centro.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-8))

La misma técnica prueba que, si un primo divide al orden, hay un elemento de ese orden.

**Teorema 5.13** (Cauchy). Si $p$ es un primo que divide a $|G|$, $G$ tiene un elemento de orden $p$.

La idea es de James McKay: se hace actuar $\mathbb Z/p\mathbb Z$ por desplazamiento sobre las $p$-tuplas de producto $e$ y se cuentan sus puntos fijos con el lema.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-cauchy).** Sea $X=\{(g_1,\dots,g_p)\in G^p: g_1g_2\cdots g_p=e\}$. Las primeras $p-1$ entradas son libres y la última queda determinada, así que $|X|=|G|^{p-1}$, múltiplo de $p$. El desplazamiento $(g_1,\dots,g_p)\mapsto(g_2,\dots,g_p,g_1)$ deja a $X$ en sí mismo, porque $g_2\cdots g_pg_1=g_1^{-1}(g_1\cdots g_p)g_1=e$, y es una acción de $\mathbb Z/p\mathbb Z$. Por [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo), el número de puntos fijos es congruente con $|X|$ módulo $p$, o sea múltiplo de $p$. Un punto fijo es una tupla constante $(g,\dots,g)$ con $g^p=e$, y $(e,\dots,e)$ es uno. Como el número de puntos fijos es un múltiplo de $p$ que es al menos $1$, es al menos $p\ge2$: hay $g\ne e$ con $g^p=e$, y su orden divide a $p$ sin ser $1$, luego es $p$. $\blacksquare$

∎

## Los teoremas de Sylow: enunciados y usos

El teorema de Lagrange dice que el orden de un subgrupo *divide* al del grupo, pero no dice si existe. Cauchy da subgrupos de orden primo. Sylow (1872) da el subgrupo más grande posible de cada primo.

**Definición 5.14** (subgrupo de Sylow). Si $|G|=p^am$ con $p$ primo y $p\nmid m$, un **$p$-subgrupo de Sylow** (*Sylow $p$-subgroup*) es un subgrupo de orden $p^a$. Se escribe $n_p$ el número de $p$-subgrupos de Sylow de $G$.

**Teorema 5.15** (teoremas de Sylow). Sea $G$ finito con $|G|=p^am$, $p\nmid m$. Entonces: (a) existe un $p$-subgrupo de Sylow; (b) todos los $p$-subgrupos de Sylow son conjugados entre sí, y todo $p$-subgrupo está contenido en uno; (c) $n_p\equiv1\pmod p$ y $n_p$ divide a $m$. En particular, $n_p=1$ si y solo si el $p$-subgrupo de Sylow es normal.

La demostración completa es de un curso de teoría de grupos; la idea usa justo lo de este capítulo. Para (a) se hace inducción sobre $|G|$ con la ecuación de clases: si $p\nmid|Z(G)|$, algún índice $[G:C_G(x_i)]$ no es múltiplo de $p$, y entonces $C_G(x_i)$, un grupo menor, contiene un subgrupo de orden $p^a$; si $p\mid|Z(G)|$, Cauchy da un subgrupo normal $N$ de orden $p$, se toma un subgrupo de Sylow de $G/N$ y se levanta. Para (b) y (c) se hace actuar un $p$-subgrupo de Sylow $P$ por conjugación sobre el conjunto de todos ellos: por [Lema 5.10](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-punto-fijo), el número de puntos fijos es congruente con $n_p$ módulo $p$, y el único punto fijo es el propio $P$.

*Diagrama: **Sylow como filtro.** Para un orden dado, $n_p$ debe dividir a $m$ y ser $1$ módulo $p$; en cada caso se muestran las opciones y los grupos conocidos que las realizan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-diagrama-9))

Los usos son del tipo «el orden obliga»:

**Ejemplo 5.16** (todo grupo de orden 15 es cíclico). Sea $|G|=15=3\cdot5$. Entonces $n_5$ divide a $3$ y es $1$ módulo $5$: $n_5=1$. Y $n_3$ divide a $5$ y es $1$ módulo $3$; como $5\equiv2$, $n_3=1$. Los dos subgrupos de Sylow, $P$ de orden $5$ y $Q$ de orden $3$, son normales y se cortan solo en $e$. Para $a\in P$, $b\in Q$, el conmutador $aba^{-1}b^{-1}$ está en $P\cap Q=\{e\}$, así que $G=PQ\cong\mathbb Z/5\mathbb Z\times\mathbb Z/3\mathbb Z\cong\mathbb Z/15\mathbb Z$ (teorema chino del resto, [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)).

**Ejemplo 5.17** (un grupo de orden 12 siempre tiene un Sylow normal). Si $|G|=12=2^2\cdot3$: $n_3\in\{1,4\}$ y $n_2\in\{1,3\}$. Supón $n_3=4$. Los cuatro subgrupos de orden $3$ se cortan de a dos en $\{e\}$, así que aportan $4\cdot2=8$ elementos de orden $3$. Quedan $12-8=4$ elementos, que deben formar el único $2$-subgrupo de Sylow: $n_2=1$. Entonces o $n_3=1$ o $n_2=1$, y $G$ tiene un subgrupo normal propio. Ejemplos: $A_4$ tiene $n_3=4$ y $n_2=1$ (el normal es $V_4$); $D_6$ tiene $n_3=1$ y $n_2=3$.

Un grupo es **simple** (*simple group*) si $G\ne\{e\}$ y sus únicos subgrupos normales son $\{e\}$ y $G$; no se puede «partir» en un cociente más chico. Los $\mathbb Z/p\mathbb Z$ con $p$ primo son simples (no tienen más subgrupos, [Corolario 2.6](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-orden-primo)). Para probar que un grupo **no** es simple basta mostrar un subgrupo normal propio, uno que no sea $\{e\}$ ni $G$, y Sylow suele darlo: es lo que hizo el ejemplo del orden $12$.

Hay un uso que reaparece en el [capítulo 14](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html): el grupo $A_5$, de orden $60$, tiene $n_5\in\{1,6\}$, y en realidad son $6$, que dan $6\cdot4=24$ elementos de orden $5$ (los $5$-ciclos). Sylow no resuelve nada solo, pero siempre limita las opciones.

> **Laboratorio interactivo: Sylow como calculadora: elige el orden de un grupo y mira las opciones posibles para el número de p-subgrupos de Sylow**
>
> Escribe un orden $n$. El laboratorio lo factoriza, lista para cada primo las opciones de $n_p$ que permiten los teoremas de Sylow y comprueba si una elección cabe: los subgrupos de orden primo se cortan solo en $e$, así que contar sus elementos puede ser imposible.
>
> Para cada primo, n_p divide a m y es 1 módulo p. Elige un valor de n_p por primo y mira si los elementos que obliga a contar caben en un grupo de orden n.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#05-lab-5

> **En la práctica.** **Grupos de automorfismos en la práctica.** Un grafo (una red social, una molécula, un circuito) tiene un grupo de simetrías: las permutaciones de sus vértices que respetan las aristas. Los programas **nauty** y **Traces**, de Brendan McKay y Adolfo Piperno, calculan ese grupo y una *etiqueta canónica* (*canonical label*) del grafo: dos grafos son isomorfos si y solo si tienen la misma etiqueta. Bajo el capó es este capítulo: las órbitas de los vértices dicen cuáles son indistinguibles y, por órbita-estabilizador, el orden del grupo es el producto de los tamaños de las órbitas a lo largo de una cadena de estabilizadores, sin listar ninguna simetría. En Python hay un envoltorio, `pynauty`.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Comprueba que $g\cdot x=gxg^{-1}$ es una acción de $G$ sobre $G$ y que el núcleo de la acción es $Z(G)$.

**Pista.** Para la segunda propiedad, calcula $g\cdot(h\cdot x)$. El núcleo son los $g$ que fijan todos los $x$.

**Solución.** $e\cdot x=x$ y $g\cdot(h\cdot x)=g(hxh^{-1})g^{-1}=(gh)x(gh)^{-1}=(gh)\cdot x$. Un $g$ actúa trivialmente si $gxg^{-1}=x$, es decir $gx=xg$, para todo $x$: eso es $g\in Z(G)$.

**Ejercicio 5.2** ★☆☆. $S_3$ actúa sobre $\{1,2,3\}$. Halla la órbita y el estabilizador de $1$ y comprueba [Teorema 5.5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-orbita-estabilizador).

**Pista.** El estabilizador son las permutaciones que dejan fijo el $1$.

**Solución.** La órbita es $\{1,2,3\}$ (hay una transposición que lleva $1$ a cada otro punto), de tamaño $3$. El estabilizador es $\{\mathrm{id},(2\ 3)\}$, de tamaño $2$. Y $3\cdot2=6=|S_3|$.

**Ejercicio 5.3** ★★☆. Calcula con [Proposición 5.7](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-gcd) los collares de $5$ cuentas con $3$ colores, y los de $6$ cuentas con $2$ colores.

**Pista.** Para $n=5$, $\operatorname{mcd}(j,5)=1$ si $j\ne0$. Para $n=6$ usa los mcd de la tabla de la sección.

**Solución.** Para $n=5$, $k=3$: $\frac15(3^5+4\cdot3)=\frac{255}5=51$. Para $n=6$, $k=2$: $\frac16(2^6+2+2^2+2^3+2^2+2)=\frac{84}6=14$.

**Ejercicio 5.4** ★★☆. ¿De cuántas maneras se pintan las seis caras de un cubo con $3$ colores, si dos pinturas que se obtienen girando el cubo son la misma?

**Pista.** Usa los ciclos sobre las caras de la figura de los 24 giros: $6,3,4,2,3$ ciclos, con $1,6,3,8,6$ giros.

**Solución.** $\frac1{24}(3^6+6\cdot3^3+3\cdot3^4+8\cdot3^2+6\cdot3^3)=\frac{729+162+243+72+162}{24}=\frac{1368}{24}=57$.

**Ejercicio 5.5** ★★☆. Halla las clases de conjugación de $D_5$ (orden $10$, con $r$ de orden $5$) y comprueba la ecuación de clases.

**Pista.** $sr^ks^{-1}=r^{-k}$, así que $r^k$ y $r^{-k}$ son conjugados. Los cinco reflejos están todos en una clase, porque $5$ es impar.

**Solución.** Las clases son $\{e\}$, $\{r,r^4\}$, $\{r^2,r^3\}$ y los cinco reflejos. El centro es $\{e\}$ y $10=1+2+2+5$. Cada tamaño divide a $10$.

**Ejercicio 5.6** ★★☆. Cuenta con Burnside las pinturas de los vértices de un cuadrado con $2$ colores, salvo las ocho simetrías de $D_4$, y compara con las seis salvo giros.

**Pista.** Cuenta los ciclos de cada simetría sobre los vértices: $e$, $4$; $r$ y $r^3$, $1$; $r^2$, $2$; los reflejos por diagonales, $3$; los otros dos reflejos, $2$.

**Solución.** $\frac18(2^4+2+2^2+2+2^2+2^3+2^2+2^3)=\frac{48}8=6$. Con $D_4$ hay también $6$: cada órbita de los giros ya contiene los reflejos de sus pinturas.

**Ejercicio 5.7** ★★★. Demuestra que un grupo de orden $56$ no es simple.

**Pista.** $56=2^3\cdot7$. Mira $n_7$ y cuenta los elementos de orden $7$ si $n_7\ne1$.

**Solución.** $n_7$ divide a $8$ y es $1$ módulo $7$: $n_7\in\{1,8\}$. Si $n_7=1$, el subgrupo de orden $7$ es normal y propio. Si $n_7=8$, los ocho subgrupos de orden $7$ se cortan de a dos en $\{e\}$ y aportan $8\cdot6=48$ elementos de orden $7$. Quedan $56-48=8$ elementos, que deben formar el único $2$-subgrupo de Sylow (de orden $8$): $n_2=1$, un subgrupo normal propio. En ambos casos $G$ no es simple.

**Ejercicio 5.8** ★★★. Con $p$ primo, demuestra que hay $\frac1p(k^p+(p-1)k)$ collares de $p$ cuentas con $k$ colores y deduce el pequeño teorema de Fermat: $p\mid k^p-k$.

**Pista.** $\operatorname{mcd}(j,p)=1$ para $0<j<p$. El número de collares es un entero.

**Solución.** Por [Proposición 5.7](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html#c05-gcd), $\frac1p(k^p+(p-1)k)$. Es un entero, así que $p\mid k^p+(p-1)k=(k^p-k)+pk$, y por tanto $p\mid k^p-k$. Es una prueba distinta de la de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html) (permutación de restos) y de la del capítulo 2 (Lagrange).

## Con la IA

### Prompt para la IA: Burnside paso a paso

```
Quiero contar cuántas maneras hay de pintar las aristas de un tetraedro con dos colores, salvo girar el tetraedro. No me des la respuesta: dime qué grupo actúa y sobre qué conjunto, y guíame a calcular los puntos fijos de cada tipo de giro, uno por uno. Al final dime el resultado para que lo compare con el mío y, si no coincide, ayúdame a encontrar el giro mal contado.
```

### Prompt para la IA: Sylow con un orden mío

```
Elige un orden $n$ entre $30$ y $100$ que no sea potencia de primo y dame, sin resolverlo, el problema «demuestra que un grupo de orden $n$ no es simple». Guíame con preguntas: qué dicen los teoremas de Sylow para cada primo, qué pasa si todos los $n_p$ son mayores que $1$ y cuántos elementos se cuentan. Después revisa si olvidé algún caso.
```

## La idea clave

El tamaño de una órbita por el de su estabilizador es el orden del grupo.

## Pruébate

### Pruébate

- **¿Qué es una acción de un grupo sobre un conjunto?**
  Respuesta: Una regla $g\cdot x$ con $e\cdot x=x$ y $g\cdot(h\cdot x)=(gh)\cdot x$; equivale a un homomorfismo de $G$ en las permutaciones de $X$.
- **¿Qué son la órbita y el estabilizador de $x$?**
  Respuesta: La órbita son los puntos adonde $G$ lleva a $x$; el estabilizador, los elementos que lo dejan fijo (un subgrupo).
- **¿Cuál es la relación entre sus tamaños?**
  Respuesta: $|G|=|G\cdot x|\,|G_x|$.
- **¿Qué dice el lema de Burnside?**
  Respuesta: El número de órbitas es el promedio, sobre $g\in G$, de los puntos fijos de $g$.
- **¿Cuántos collares de $6$ cuentas y $3$ colores hay?**
  Respuesta: $130$, porque $\frac16(3^6+3+3^2+3^3+3^2+3)=130$.
- **¿Qué dice la ecuación de clases?**
  Respuesta: $|G|=|Z(G)|+\sum[G:C_G(x_i)]$, con un representante de cada clase de más de un elemento.
- **¿Qué se concluye si $|G|=p^n$?**
  Respuesta: Que $p$ divide a $|Z(G)|$, así que el centro no es trivial.
- **¿Qué restricciones pone Sylow a $n_p$?**
  Respuesta: $n_p\equiv1\pmod p$ y $n_p$ divide a $m$, el cofactor de $p^a$ en $|G|$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el índice de ciclos de un grupo de permutaciones y cómo el teorema de Pólya cuenta coloraciones con una cantidad dada de cada color?
   Pista: busca «Pólya enumeration theorem cycle index».
2. ¿Qué son los grupos cristalográficos (los 17 del plano y los 230 del espacio) y cómo se usan acciones de grupos para clasificar cristales y papeles tapiz?
   Pista: busca «wallpaper group crystallographic group classification».
3. ¿Qué es el normalizador $N_G(H)$ de un subgrupo y por qué $n_p=[G:N_G(P)]$?
   Pista: busca «normalizer of a subgroup Sylow».
4. ¿Por qué el lema de Burnside se llama a veces lema de Cauchy–Frobenius, y de quién es en realidad?
   Pista: busca «Burnside lemma Cauchy Frobenius history».
5. ¿Qué es un grupo de Frobenius, una acción transitiva en la que ningún elemento distinto de la identidad fija más de un punto, y qué dice el teorema de Frobenius sobre su núcleo?
   Pista: busca «Frobenius group Frobenius kernel theorem».

## Para saber más

### Para saber más

- [Group action](https://en.wikipedia.org/wiki/Group_action) · definiciones, ejemplos y el teorema órbita-estabilizador, en inglés
- [Burnside's lemma](https://en.wikipedia.org/wiki/Burnside%27s_lemma) · enunciado, demostración y ejemplos con collares y cubos, en inglés
- [Sylow theorems](https://en.wikipedia.org/wiki/Sylow_theorems) · enunciados, demostraciones y aplicaciones, en inglés
- [Conjugacy class](https://en.wikipedia.org/wiki/Conjugacy_class) · clases de conjugación, ecuación de clases y su uso en los p-grupos, en inglés
- [nauty y Traces](https://pallini.di.uniroma1.it/) · el programa y la documentación del grupo de automorfismos de grafos, en inglés
- [Grupos de permutaciones en SymPy](https://docs.sympy.org/latest/modules/combinatorics/perm_groups.html) · PermutationGroup, órbitas, estabilizadores y subgrupos de Sylow, en inglés

---

# Anillos, ideales y anillos cociente

*Un grupo tiene una sola operación; los números que usamos todos los días tienen dos, sumar y multiplicar, atadas por la propiedad distributiva. Este capítulo aísla esa estructura, los anillos, y encuentra su versión del subgrupo normal: el ideal, el subconjunto que absorbe los productos y permite cocientar. Con los ideales se explica de golpe por qué los relojes de 5 horas son cuerpos y los de 6 no, qué falla cuando dos matrices no nulas se multiplican a cero y cuándo un cociente conserva la propiedad de «si un producto es cero, uno de los factores lo era».*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Anillos: los enteros, los enteros módulo n, las matrices, los polinomios

En el [capítulo 1](https://aaramirez.github.io/mate-algebra/01-grupos.html) bastó una operación para definir los grupos. Pero casi nada de lo que se calcula en la vida cotidiana es tan austero. En un reloj de 12 horas se **suma** (las 9 más 5 horas son las 2) y también se **multiplica** (cinco vueltas de 5 horas hacen 25 horas, que son la 1). En una hoja de cálculo se suman y se multiplican números, y en gráficos por computadora se suman y se multiplican matrices. Las dos operaciones van juntas porque se llevan bien entre sí: es la propiedad distributiva.

> **Imagínalo así.** Piensa en una cocina con dos aparatos. La licuadora **mezcla** (suma): admite deshacer lo mezclado y no importa el orden. El horno **escala** (multiplica): duplica o reduce una receta. La regla que los une dice que escalar una mezcla es mezclar las partes ya escaladas, $a(b+c)=ab+ac$. Un anillo es una cocina en la que esas dos máquinas están conectadas así, y nada más se exige.

**Definición 6.1** (anillo). Un **anillo** (*ring*) es un conjunto $R$ con dos operaciones, suma $+$ y producto $\cdot$ (se escribe $ab$), tales que:

(a) $(R,+)$ es un grupo abeliano, con neutro $0$ y opuesto $-a$ de cada $a$;

(b) el producto es asociativo, $a(bc)=(ab)c$, y tiene un neutro $1$: $1a=a1=a$;

(c) el producto distribuye sobre la suma: $a(b+c)=ab+ac$ y $(a+b)c=ac+bc$.

En este curso todo anillo tiene $1$ (los libros que no lo exigen llaman *rng* al que no lo tiene). El único anillo con $1=0$ es $\{0\}$, y se deja aparte. Cuatro ejemplos recorren el capítulo.

- **Los enteros** $\mathbb Z$, con la suma y el producto de siempre.
- **Los enteros módulo $n$**, $\mathbb Z/n\mathbb Z$, con la suma y el producto de restos, como en las [congruencias de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html): $5\cdot5=25=1$ en $\mathbb Z/12\mathbb Z$.
- **Las matrices** $M_n(\mathbb R)$ de $n\times n$ con entradas reales. La suma es entrada por entrada y el producto es el de matrices, que **no es conmutativo**: $AB\ne BA$ en general. El neutro es la identidad $I$.
- **Los polinomios** $R[x]$ con coeficientes en un anillo $R$ (los de [Funciones](https://aaramirez.github.io/mate-funciones/06-polinomios.html), pero sin pensarlos como funciones): se suman por coeficientes y se multiplican distribuyendo, como en la escuela. $\mathbb Z[x]$ y $\mathbb Q[x]$ son los casos de uso.

Contraejemplos: los naturales $\mathbb N$ no son un anillo, porque $(\mathbb N,+)$ no tiene opuestos; los pares $2\mathbb Z$ son cerrados bajo suma y producto, pero no tienen $1$. Y $\mathbb Z/n\mathbb Z$ solo es un anillo porque la suma y el producto de clases no dependen del representante, lo que es el [Teorema 2.11](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-cociente) de los grupos más la compatibilidad con el producto, que se prueba en la tercera sección.

**Proposición 6.2** (reglas elementales). En todo anillo, $0\,a=a\,0=0$ y $(-a)b=a(-b)=-(ab)$. En particular $(-1)a=-a$.

**Demostración · [Proposición 6.2](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-reglas).** $0a=(0+0)a=0a+0a$, y restando $0a$ queda $0a=0$; igual por el otro lado. Luego $ab+(-a)b=(a+(-a))b=0b=0$, así que $(-a)b$ es el opuesto de $ab$. $\blacksquare$

∎

Con una sola operación los grupos de orden pequeño caben en una tabla de Cayley; con dos, cada anillo finito pide dos tablas. La de la suma de $\mathbb Z/n\mathbb Z$ es la del grupo cíclico, que ya se conoce. La del producto cuenta lo nuevo, y por eso se dibuja.

*Diagrama: **Multiplicar en un reloj de 5 horas y en uno de 6.** Dos tablas de multiplicar lado a lado. A la izquierda, $\mathbb Z/5\mathbb Z$, de $0$ a $4$: cada fila no nula es una permutación de $0,1,2,3,4$ y el $0$ solo aparece en la fila y la columna del $0$. A la derecha, $\mathbb Z/6\mathbb Z$, de $0$ a $5$: aparecen ceros dentro, en las casillas $2\cdot3$, $3\cdot2$, $3\cdot4$ y $4\cdot3$, marcados en rojo, y las filas de $2$, $3$ y $4$ repiten valores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-1))

## Clases especiales: conmutativos, con unidad, dominios de integridad, de división y cuerpos

La tabla de $\mathbb Z/6\mathbb Z$ muestra algo que en $\mathbb Z$ no pasa: dos números distintos de cero cuyo producto es cero, $2\cdot3=0$. Es como multiplicar dos cantidades que no se anulan por separado y obtener nada. Los matemáticos le dieron nombre y con él ordenan los anillos.

**Definición 6.3** (clases de anillos). Sea $R$ un anillo (con $1\ne0$). Se dice que es:

- **conmutativo** (*commutative*) si $ab=ba$ para todos $a,b$;
- **dominio de integridad** (*integral domain*) si es conmutativo y $ab=0$ implica $a=0$ o $b=0$;
- **anillo de división** (*division ring*) si todo $a\ne0$ tiene un inverso, un $b$ con $ab=ba=1$;
- **cuerpo** (*field*) si es un anillo de división conmutativo.

Ejemplos: $\mathbb Z$ es un dominio que no es cuerpo (el 2 no tiene inverso); $\mathbb Q$, $\mathbb R$ y $\mathbb C$ son cuerpos; $\mathbb Z/p\mathbb Z$ con $p$ primo también, como se verá. Contraejemplos: $\mathbb Z/6\mathbb Z$ es conmutativo y no es dominio, y $M_2(\mathbb R)$ no es conmutativo. Los **cuaterniones** (*quaternions*) $\mathbb H$ de Hamilton (1843) son un anillo de división que no es conmutativo: en ellos $ij=-ji$.

*Diagrama: **Los anillos se ordenan por cajas.** Una caja grande, «anillos», con dos zonas. A la izquierda, los no conmutativos, como las matrices $M_2(\mathbb R)$, y dentro de ellos una caja pequeña, «de división», con los cuaterniones. A la derecha, los conmutativos, y dentro de ellos, cada vez más pequeñas, los dominios de integridad y los cuerpos. $\mathbb Z/6\mathbb Z$ está en los conmutativos pero fuera de los dominios; $\mathbb Z$ y $\mathbb Z[x]$, en los dominios pero fuera de los cuerpos; $\mathbb Q$, $\mathbb R$, $\mathbb C$ y $\mathbb Z/p\mathbb Z$, en los cuerpos. Una línea punteada une los cuerpos con la caja de división: un cuerpo es un anillo de división conmutativo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-2))

Ahora, el vocabulario de los elementos.

**Definición 6.4** (unidad y divisor de cero). Sea $R$ un anillo. Una **unidad** (*unit*) es un elemento $a$ con inverso, es decir, con un $b$ tal que $ab=ba=1$. El conjunto de las unidades se escribe $R^\times$. Un **divisor de cero** (*zero divisor*) es un $a\ne0$ para el cual existe $b\ne0$ con $ab=0$ o $ba=0$.

Ejemplos: en $\mathbb Z$ las unidades son $1$ y $-1$ y no hay divisores de cero. En $\mathbb Z/6\mathbb Z$, las unidades son $1$ y $5$ y los divisores de cero son $2,3,4$. En $M_2(\mathbb R)$ hay divisores de cero porque

$$
E_{11}E_{22}=\begin{pmatrix}1&0\\0&0\end{pmatrix}\begin{pmatrix}0&0\\0&1\end{pmatrix}=\begin{pmatrix}0&0\\0&0\end{pmatrix},\tag{6.1}
$$

y con $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ se tiene $AE_{11}=O$ pero $E_{11}A=A\ne O$: aquí un lado sí y el otro no.

**Proposición 6.5** (una unidad no es divisor de cero). Si $a$ es una unidad de $R$ y $ab=0$, entonces $b=0$. Por tanto, en un cuerpo no hay divisores de cero, y todo cuerpo es un dominio de integridad. Además, en un dominio se puede **cancelar**: $ab=ac$ con $a\ne0$ implica $b=c$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidad-divisor).** Si $ab=0$ y $a^{-1}$ existe, $b=a^{-1}ab=a^{-1}0=0$. En un cuerpo todo $a\ne0$ es unidad. Para cancelar, $ab=ac$ equivale a $a(b-c)=0$, y como $a\ne0$ no es divisor de cero en un dominio, $b-c=0$. $\blacksquare$

∎

En $\mathbb Z/n\mathbb Z$ se puede decir exactamente quién es quién, con el máximo común divisor y la identidad de Bézout de [Teoría de números](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html).

**Proposición 6.6** (unidades y divisores de cero en Z/nZ). Sea $0<a<n$. Si $\operatorname{mcd}(a,n)=1$, $a$ es una unidad de $\mathbb Z/n\mathbb Z$. Si $\operatorname{mcd}(a,n)=d>1$, $a$ es un divisor de cero. Así, todo elemento no nulo de $\mathbb Z/n\mathbb Z$ es una cosa o la otra.

La idea: Bézout da el inverso cuando el máximo común divisor es 1; cuando no, se multiplica $a$ por $n/d$ y el producto es un múltiplo de $n$.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidades-zn).** Si $\operatorname{mcd}(a,n)=1$, existen enteros $u,v$ con $ua+vn=1$, y módulo $n$ queda $ua=1$. Si $d=\operatorname{mcd}(a,n)>1$, sea $b=n/d$, que cumple $0<b<n$, así que $b\ne0$ en $\mathbb Z/n\mathbb Z$; pero $ab=\frac ad\,n$ es múltiplo de $n$, es decir, $ab=0$. $\blacksquare$

∎

En $\mathbb Z/12\mathbb Z$ las unidades son $1,5,7,11$ y los divisores de cero son $2,3,4,6,8,9,10$: $3\cdot4=0$, $6\cdot2=0$, $8\cdot3=0$. Y de ahí sale lo que se veía en las tablas.

**Corolario 6.7** (cuándo Z/nZ es cuerpo). Para $n\ge2$ son equivalentes: $\mathbb Z/n\mathbb Z$ es un cuerpo, es un dominio de integridad y $n$ es primo.

**Demostración · [Corolario 6.7](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-zn-cuerpo).** Si $n$ es primo, todo $0<a<n$ cumple $\operatorname{mcd}(a,n)=1$ y es unidad. Si $n=ab$ con $1<a,b<n$, entonces $ab=0$ con $a,b\ne0$ y no es dominio. Como todo cuerpo es dominio, las tres afirmaciones son equivalentes. $\blacksquare$

∎

*Diagrama: **Qué es un elemento de Z/nZ.** Un diagrama de decisión. Se parte de un elemento $a$ de $\mathbb Z/n\mathbb Z$. Primera pregunta: ¿$a=0$? Si sí, es el cero. Si no, segunda pregunta: ¿$\operatorname{mcd}(a,n)=1$? Si sí, es una unidad, y su inverso sale de Bézout. Si no, es un divisor de cero, y $n/\operatorname{mcd}(a,n)$ lo anula. Abajo, el ejemplo $n=12$ con las tres cajas llenas: cero $\{0\}$, unidades $\{1,5,7,11\}$ y divisores de cero $\{2,3,4,6,8,9,10\}$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-3))

> **Laboratorio interactivo: Z/nZ por dentro: elige n y mira la tabla de multiplicar; los divisores de cero se iluminan cuando n no es primo**
>
> Elige $n$ de 2 a 30. La tabla muestra el producto $a\cdot b$ en $\mathbb Z/n\mathbb Z$: las casillas con producto 0 entre elementos no nulos se pintan de rojo, las filas de unidades se pintan de azul y se pueden elegir un $a$ y un $b$ para ver su producto. La lectura cuenta las unidades, los divisores de cero y dice si $\mathbb Z/n\mathbb Z$ es dominio o cuerpo, con el producto que lo prueba.
>
> Toca una casilla de la tabla para elegir a (fila) y b (columna), o escribe los valores. Los números se muestran mientras las casillas sean lo bastante grandes.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-1

Hay una consecuencia que parece magia y es un conteo. En un dominio **finito** nadie puede escaparse de ser unidad.

**Teorema 6.8** (un dominio finito es un cuerpo). Todo dominio de integridad finito es un cuerpo.

La idea: multiplicar por $a\ne0$ no repite resultados, y en un conjunto finito una función que no repite alcanza todos los valores, entre ellos el $1$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-dominio-finito).** Sea $D$ un dominio finito y $a\ne0$. La función $m_a\colon D\to D$, $x\mapsto ax$, es inyectiva: $ax=ay$ da $x=y$ por cancelación ([Proposición 6.5](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidad-divisor)). Una función inyectiva de un conjunto finito en sí mismo es sobreyectiva, así que algún $b$ cumple $ab=1$. $\blacksquare$

∎

El hecho recíproco es falso para infinitos: $\mathbb Z$ es un dominio que no es cuerpo. Y el teorema de Wedderburn (1905), que se enuncia sin demostrar, dice que ni siquiera hay anillos de división finitos que no sean conmutativos: los finitos de división ya son cuerpos.

Un anillo no conmutativo esconde divisores de cero a plena vista. Para encontrar dos matrices no nulas que se multiplican a cero conviene mirar adónde manda cada una al plano: $AB=O$ significa que $A$ aplasta todo lo que sale de $B$, es decir, que la imagen de $B$ cabe en el núcleo de $A$.

> **Laboratorio interactivo: Productos nulos: multiplica dos matrices 2×2 no nulas y busca un producto igual a cero; el anillo de matrices no es dominio**
>
> Edita las ocho entradas de $A$ y $B$ (enteros de $-3$ a $3$). La lectura calcula $AB$ y $BA$ y avisa cuando uno es la matriz nula con $A$ y $B$ no nulas. La figura dibuja, en el plano, el núcleo de $A$ y la imagen de $B$: el producto es nulo exactamente cuando la imagen de $B$ queda dentro del núcleo de $A$. Hay ejemplos precargados y un botón «Buscar uno al azar».
>
> AB = O exactamente cuando la imagen de B cabe en el núcleo de A. Cambia las entradas, usa un ejemplo o busca uno al azar (semilla visible, botón «Otra»).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-2

## Ideales y anillos cociente

Para fabricar el grupo cociente $G/N$ ([capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html)) no vale cualquier subgrupo: hay que pedir que sea normal, para que las clases se puedan multiplicar sin depender del representante. En un anillo pasa lo mismo, y la condición es más fuerte porque ahora hay que hacer compatibles la suma **y** el producto.

> **Imagínalo así.** Los números pares son una esponja: sumas dos pares y sigue siendo par, y **multiplicas un par por cualquier entero** y también sale un par. Por eso se puede trabajar en «par o impar» sin mirar los números en sí. En cambio $\mathbb Z$ dentro de $\mathbb Q$ no absorbe: es cerrado bajo suma y producto, pero $\tfrac12\cdot1=\tfrac12$ se sale. Lo que absorbe a todo el anillo, y no solo a sí mismo, es un ideal.

**Definición 6.9** (ideal). Un **ideal** (*ideal*) de un anillo $R$ es un subconjunto $I\subseteq R$ tal que $(I,+)$ es un subgrupo de $(R,+)$ y $I$ **absorbe productos**: $ra\in I$ y $ar\in I$ para todo $r\in R$ y todo $a\in I$.

(En un anillo conmutativo basta una de las dos condiciones. **Desde aquí, salvo aviso, los anillos son conmutativos**, como en el resto del curso.)

Ejemplos: $\{0\}$ y $R$ son ideales de cualquier anillo; $n\mathbb Z$ es un ideal de $\mathbb Z$; los polinomios de $\mathbb Z[x]$ con término constante cero forman un ideal. Contraejemplos: $\mathbb Z$ no es un ideal de $\mathbb Q$ (es un **subanillo**, *subring*, que es otra cosa), y $\{0,1,2\}$ no es ni subgrupo de $\mathbb Z$.

Un ideal es **propio** (*proper ideal*) si es distinto de $R$. Y hay una prueba rápida de cuándo no lo es.

**Proposición 6.10** (un ideal con una unidad es todo el anillo). Un ideal $I$ de $R$ es igual a $R$ si y solo si contiene el $1$, si y solo si contiene alguna unidad. En particular, un cuerpo solo tiene los ideales $\{0\}$ y $R$.

**Demostración · [Proposición 6.10](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal-unidad).** Si $u\in I$ es unidad, $1=u^{-1}u\in I$, y entonces $r=r\cdot1\in I$ para todo $r\in R$. En un cuerpo, un ideal $I\ne\{0\}$ contiene un $a\ne0$, que es unidad. $\blacksquare$

∎

La manera de fabricar ideales es partir de unos elementos y hacerlos absorber todo. El **ideal generado** (*generated ideal*) por $a$ es $(a)=\{ra:r\in R\}$, los múltiplos de $a$, y el generado por $a$ y $b$ es $(a,b)=\{ra+sb:r,s\in R\}$. Un ideal generado por un solo elemento se llama **principal** (*principal ideal*). Se comprueba que son ideales, y que $a\mid b$ equivale a $(b)\subseteq(a)$: dividir es contener al revés.

En $\mathbb Z$ todo es principal, y esa es la forma moderna de la identidad de Bézout.

**Teorema 6.11** (los ideales de Z son principales). Todo ideal de $\mathbb Z$ es de la forma $n\mathbb Z=(n)$ con $n\ge0$. En particular, $(a,b)=(\operatorname{mcd}(a,b))$.

La idea: el menor entero positivo del ideal debe generarlo todo, porque si algo no fuera múltiplo suyo, la división con resto fabricaría un elemento positivo todavía menor.

**Demostración · [Teorema 6.11](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideales-z).** Sea $I\ne\{0\}$ un ideal y $n$ su menor elemento positivo. Todo múltiplo de $n$ está en $I$. Recíprocamente, si $a\in I$, la división con resto da $a=qn+r$ con $0\le r<n$, y $r=a-qn\in I$; como $n$ es el menor positivo, $r=0$. Entonces $I=(n)$. Para $(a,b)=(n)$: como $a,b\in(n)$, $n$ divide a ambos, así que $n\mid d$ con $d=\operatorname{mcd}(a,b)$; y $n=ra+sb$ es un múltiplo de $d$, de modo que $d\mid n$. Luego $n=d$. $\blacksquare$

∎

Ejemplo: $(12,18)=(6)$, porque $6=18-12$, $12=2\cdot6$ y $18=3\cdot6$. En cambio, en $\mathbb Z[x]$ el ideal $(2,x)$, los polinomios con término constante par, **no** es principal: ningún polinomio lo genera. Eso se demuestra en el [capítulo 8](https://aaramirez.github.io/mate-algebra/08-factorizacion-unica.html), y es la diferencia entre $\mathbb Z$ y $\mathbb Z[x]$.

*Diagrama: **El ideal generado por 12 y 18 es el de 6.** Tres rectas de enteros, de $-36$ a $36$, una encima de otra. La primera marca los múltiplos de 12 ($12\mathbb Z$) en azul; la segunda, los múltiplos de 18 ($18\mathbb Z$) en rosa; la tercera, los múltiplos de 6 en verde. Líneas finas muestran que cada marca de las dos primeras cae sobre una de la tercera, y que sumando una de cada una se llega a todas las marcas de la tercera: $6=18-12$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-4))

> **Laboratorio interactivo: Ideales de Z: elige números y mira el ideal que generan como los múltiplos de su máximo común divisor**
>
> Elige dos o tres enteros $a$, $b$ y $c$ (el tercero puede ser 0). Sobre la recta de los enteros se marcan sus múltiplos y, en verde, el ideal que generan. La lectura da el generador, el mcd, una combinación $ua+vb=d$ obtenida con Euclides y comprueba que $d$ divide a cada elemento del ideal que se prueba.
>
> El ideal (a, b, c) es el conjunto de todas las combinaciones ra + sb + tc. La recta verde muestra que son exactamente los múltiplos de un solo número.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-3

Y ahora, el cociente.

**Definición 6.12** (anillo cociente). Sea $I$ un ideal de $R$. El **anillo cociente** (*quotient ring*) $R/I$ es el conjunto de las clases $a+I$ con las operaciones

$$
(a+I)+(b+I)=(a+b)+I,\qquad (a+I)(b+I)=ab+I.\tag{6.2}
$$

Su cero es $0+I=I$ y su uno es $1+I$. Se tiene $a+I=b+I$ si y solo si $a-b\in I$.

Dos clases coinciden cuando difieren en un elemento del ideal: es la congruencia módulo $I$ del [capítulo 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html), aplicada al grupo $(R,+)$.

**Teorema 6.13** (R/I es un anillo). Las operaciones de [(6.2)](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#eq:c06-operaciones) están bien definidas y hacen de $R/I$ un anillo. Si $R$ es conmutativo, $R/I$ lo es.

La idea: la suma funciona porque $I$ es subgrupo de un grupo abeliano; el producto, porque $I$ absorbe.

**Demostración · [Teorema 6.13](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-anillo).** Para la suma ya está en [Teorema 2.11](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html#c02-cociente), porque en un grupo abeliano todo subgrupo es normal. Para el producto, supón $a+I=a'+I$ y $b+I=b'+I$, es decir, $a'=a+i$ y $b'=b+j$ con $i,j\in I$. Entonces

$$
a'b'=ab+aj+ib+ij,
$$

y los tres últimos sumandos están en $I$ porque $I$ absorbe: $aj\in I$, $ib\in I$, $ij\in I$. Así $a'b'-ab\in I$. Los axiomas de anillo (asociativa, distributiva, $1+I$ neutro) se heredan de $R$ porque cada identidad en $R/I$ es la identidad de $R$ entre representantes. $\blacksquare$

∎

Ejemplos. Con $R=\mathbb Z$ e $I=(n)$ sale **$\mathbb Z/n\mathbb Z$**: el anillo de los relojes es un cociente. Con $R=\mathbb Z[x]$ e $I=(2)$ las clases son los polinomios con los coeficientes tomados módulo 2, es decir, polinomios con coeficientes en $\mathbb Z/2\mathbb Z$. El cociente $\mathbb R[x]/(x^2+1)$ es el que, en el [capítulo 9](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html), resulta ser $\mathbb C$: se obliga a $x^2=-1$.

*Diagrama: **Las clases de $\mathbb Z/(6)$.** Los enteros de $-6$ a $11$ escritos en seis columnas, una por cada resto $0,1,2,3,4,5$; cada columna es una clase $a+(6)$ y tiene su color. Debajo, un ejemplo de buena definición: $7$ y $1$ están en la misma columna, $9$ y $3$ también; $7+9=16$ y $1+3=4$ caen en la misma columna (la del 4), y $7\cdot9=63$ y $1\cdot3=3$ caen ambos en la del 3.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-5))

## Homomorfismos de anillos y el teorema de isomorfismo

Los homomorfismos de grupos ([capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)) son las funciones que respetan la operación. Los de anillos respetan las dos y el uno. Aquí aparece la razón profunda de los ideales: son exactamente los núcleos, y de ahí sale el **teorema de isomorfismo** (*isomorphism theorem*).

**Definición 6.14** (homomorfismo de anillos). Un **homomorfismo de anillos** (*ring homomorphism*) es una función $f\colon R\to S$ con $f(a+b)=f(a)+f(b)$, $f(ab)=f(a)f(b)$ y $f(1)=1$. Su **núcleo** es $\ker f=\{a:f(a)=0\}$ y su **imagen** $\operatorname{Im}f=f(R)$. Un **isomorfismo** es un homomorfismo biyectivo, y se escribe $R\cong S$.

La condición $f(1)=1$ no es un capricho: la función $\mathbb Z\to\mathbb Z\times\mathbb Z$, $n\mapsto(n,0)$ respeta suma y producto y no es un homomorfismo de anillos, porque $1\mapsto(1,0)\ne(1,1)$.

Ejemplos: la reducción $\mathbb Z\to\mathbb Z/n\mathbb Z$, con núcleo $(n)$; la evaluación $\mathbb Z[x]\to\mathbb Z$, $f\mapsto f(0)$, con núcleo $(x)$; y $x\mapsto x\bmod4$ de $\mathbb Z/12\mathbb Z$ a $\mathbb Z/4\mathbb Z$, el mismo homomorfismo del [capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) ahora con su producto, con núcleo $\{0,4,8\}$. Un contraejemplo: $f(x)=x^2$ de $\mathbb Z$ en sí mismo respeta el producto, pero $(a+b)^2\ne a^2+b^2$.

**Proposición 6.15** (el núcleo es un ideal). El núcleo de un homomorfismo de anillos $f\colon R\to S$ es un ideal de $R$, y la imagen es un subanillo de $S$. Además, $f$ es inyectivo si y solo si $\ker f=\{0\}$.

**Demostración · [Proposición 6.15](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-nucleo-ideal).** $\ker f$ es subgrupo de $(R,+)$ por [Teorema 3.6](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html#c03-nucleo). Si $a\in\ker f$ y $r\in R$, $f(ra)=f(r)f(a)=f(r)\cdot0=0$, así que $ra\in\ker f$. La imagen es cerrada bajo suma y producto y contiene a $f(1)=1$. Y $f(a)=f(b)\iff a-b\in\ker f$. $\blacksquare$

∎

Recíprocamente, **todo ideal es un núcleo**: el de la reducción $R\to R/I$, $a\mapsto a+I$. Los ideales son, ni más ni menos, los núcleos de los homomorfismos.

**Teorema 6.16** (teorema de isomorfismo para anillos). Si $f\colon R\to S$ es un homomorfismo de anillos, entonces

$$
R/\ker f\;\cong\;\operatorname{Im}f,\qquad a+\ker f\;\longmapsto\;f(a).
$$

La idea: $f$ no distingue elementos que difieren en el núcleo, y eso es exactamente lo que el cociente identifica.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-iso-anillos).** Sea $K=\ker f$ y $\bar f(a+K)=f(a)$. Está bien definida e inyectiva a la vez: $a+K=b+K\iff a-b\in K\iff f(a)=f(b)$. Es sobreyectiva sobre $\operatorname{Im}f$ por definición. Respeta suma y producto porque $f$ lo hace: $\bar f((a+K)(b+K))=f(ab)=f(a)f(b)$, y $\bar f(1+K)=1$. $\blacksquare$

∎

Dos consecuencias. La evaluación en cero, $\mathbb Z[x]\to\mathbb Z$, es sobreyectiva con núcleo $(x)$, así que $\mathbb Z[x]/(x)\cong\mathbb Z$: apagar $x$ deja los enteros. Y la reducción $\mathbb Z/12\mathbb Z\to\mathbb Z/4\mathbb Z$ da $(\mathbb Z/12\mathbb Z)/\{0,4,8\}\cong\mathbb Z/4\mathbb Z$, el primer y el tercer teoremas de isomorfismo ([capítulo 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)) en pequeño.

*Diagrama: **El triángulo del teorema de isomorfismo.** Un triángulo de tres anillos. Arriba a la izquierda, $R$; abajo a la izquierda, $R/\ker f$; a la derecha, $S$. Una flecha horizontal larga, $f$, va de $R$ a $S$; una flecha vertical, $\pi$ («reducir»), baja de $R$ a $R/\ker f$; una flecha inclinada, $\bar f$, va de $R/\ker f$ a $S$ y es inyectiva. Abajo, el caso $R=\mathbb Z[x]$, $f=$ evaluar en 0, $S=\mathbb Z$, $\ker f=(x)$, así que $\bar f\colon\mathbb Z[x]/(x)\to\mathbb Z$ es un isomorfismo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-6))

**Proposición 6.17** (un homomorfismo desde un cuerpo es inyectivo). Si $f\colon K\to S$ es un homomorfismo de anillos, $K$ es un cuerpo y $S\ne\{0\}$, entonces $f$ es inyectivo.

**Demostración · [Proposición 6.17](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cuerpo-inyectivo).** $\ker f$ es un ideal de $K$ ([Proposición 6.15](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-nucleo-ideal)), así que es $\{0\}$ o $K$ ([Proposición 6.10](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal-unidad)). No es $K$, porque $f(1)=1\ne0$ en $S\ne\{0\}$. Luego $\ker f=\{0\}$ y $f$ es inyectivo, de nuevo por [Proposición 6.15](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-nucleo-ideal). $\blacksquare$

∎

> **Laboratorio interactivo: Un homomorfismo de anillos: manda cada matriz triangular a su diagonal y mira que el núcleo, las estrictamente triangulares, absorbe los productos**
>
> Las matrices triangulares superiores $\begin{pmatrix}a&b\\0&d\end{pmatrix}$ forman un anillo $T$. Elige dos y la función $f(M)=(a,d)$, que las manda a su diagonal. La lectura comprueba que $f(MM')=f(M)f(M')$ y que $f(M+M')=f(M)+f(M')$. Después elige una matriz del núcleo, con diagonal 0, y mira que al multiplicarla por cualquier otra, por la izquierda o por la derecha, el resultado sigue en el núcleo.
>
> Cambia las entradas de M y M′ (enteros de −3 a 3). La función f toma la diagonal (a, d) de una matriz triangular superior.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-4

## Ideales primos e ideales maximales

En $\mathbb Z$, $(6)$ y $(5)$ se comportan distinto. El 6 se puede partir: $2\cdot3\in(6)$ sin que 2 ni 3 estén en $(6)$. El 5 no: si 5 divide a un producto, divide a un factor, el lema de Euclides. Eso se vuelve una definición. Hay una segunda propiedad, de otra clase: el $(6)$ está dentro de $(2)$ y de $(3)$, así que todavía quedan ideales más grandes por encima; el $(5)$ solo tiene encima al total, $(1)=\mathbb Z$.

**Definición 6.18** (ideal primo e ideal maximal). Sea $R$ conmutativo. Un ideal $P$ es **primo** (*prime ideal*) si $P\ne R$ y, siempre que $ab\in P$, se tiene $a\in P$ o $b\in P$. Un ideal $M$ es **maximal** (*maximal ideal*) si $M\ne R$ y no hay ningún ideal $J$ con $M\subsetneq J\subsetneq R$.

Ejemplos en $\mathbb Z$. $(p)$ con $p$ primo es primo (lema de Euclides) y maximal: los ideales que lo contienen son $(d)$ con $d\mid p$, o sea $(1)$ y $(p)$. $(6)$ no es primo ($2\cdot3\in(6)$) ni maximal ($(6)\subsetneq(2)\subsetneq\mathbb Z$). $(0)$ sí es primo, porque $\mathbb Z$ no tiene divisores de cero, y no es maximal, porque $(0)\subsetneq(2)$. En general, en $\mathbb Z$, $(n)$ es maximal si y solo si $n$ es primo.

*Diagrama: **Los ideales de Z que contienen a $(30)$.** Un diagrama de Hasse de ideales ordenados por inclusión, con el más grande arriba. Arriba, $(1)=\mathbb Z$. En el segundo nivel, los maximales $(2)$, $(3)$ y $(5)$. En el tercero, $(6)$, $(10)$ y $(15)$. Abajo, $(30)$. Cada línea es una inclusión, y se lee como la divisibilidad al revés: $(6)\subset(2)$ porque $2\mid6$. Los tres ideales de la fila de los maximales van resaltados.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-7))

En $\mathbb Z[x]$ los dos conceptos se separan. $(x)$ es **primo**: si $fg$ tiene término constante cero, alguno de los dos factores lo tiene. Pero **no es maximal**:

$$
(x)\subsetneq(2,x)\subsetneq\mathbb Z[x],
$$

porque $2\in(2,x)\setminus(x)$ y $1\notin(2,x)$ (todos sus polinomios tienen término constante par). En cambio, $(2,x)$ sí es maximal, como se verá en un momento.

## R/I es dominio si I es primo, y cuerpo si I es maximal

Las dos propiedades del ideal se leen en el cociente, y es la respuesta a la pregunta con que empezó el capítulo.

**Teorema 6.19** (el cociente de un ideal primo o maximal). Sea $R$ un anillo conmutativo e $I\ne R$ un ideal. Entonces:

(a) $R/I$ es un dominio de integridad si y solo si $I$ es primo;

(b) $R/I$ es un cuerpo si y solo si $I$ es maximal.

La idea: en $R/I$, «$ab=0$» quiere decir «$ab\in I$»; si esto fuerza «$a\in I$ o $b\in I$», el cociente no tiene divisores de cero. Y para el inverso, si $a\notin I$, el ideal $I+(a)$ es mayor que $I$ y, por maximalidad, contiene al $1$: eso es un inverso.

**Demostración · [Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal).** (a) $R/I$ es conmutativo con $1+I\ne0+I$ porque $1\notin I$. Además $(a+I)(b+I)=0+I$ significa $ab\in I$. Entonces «$ab\in I\Rightarrow a\in I$ o $b\in I$» dice exactamente «$(a+I)(b+I)=0\Rightarrow a+I=0$ o $b+I=0$».

(b) Si $I$ es maximal y $a+I\ne0$, es decir $a\notin I$, el conjunto $J=\{i+ra:i\in I,\ r\in R\}$ es un ideal que contiene a $I$ y a $a$, así que $I\subsetneq J$ y, por maximalidad, $J=R$. Luego $1=i+ra$ y $(r+I)(a+I)=ra+I=1+I$: $a+I$ tiene inverso. Recíprocamente, supón que $R/I$ es un cuerpo y que $I\subsetneq J$ con $J$ un ideal. Sea $a\in J\setminus I$. Como $a+I\ne0$ tiene inverso, hay un $b$ con $ab-1\in I\subseteq J$; y $ab\in J$. Entonces $1=ab-(ab-1)\in J$, y $J=R$ por [Proposición 6.10](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-ideal-unidad). Así $I$ es maximal. $\blacksquare$

∎

**Corolario 6.20** (maximal implica primo). Todo ideal maximal de un anillo conmutativo es primo.

**Demostración · [Corolario 6.20](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-maximal-primo).** Si $I$ es maximal, $R/I$ es un cuerpo por (b), y todo cuerpo es un dominio ([Proposición 6.5](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidad-divisor)), así que $I$ es primo por (a). $\blacksquare$

∎

Con el teorema, los ejemplos del capítulo quedan en una sola línea.

- $\mathbb Z/n\mathbb Z$ es dominio $\iff$ $(n)$ es primo $\iff$ $n$ es primo (o $n=0$); es cuerpo $\iff$ $(n)$ es maximal $\iff$ $n$ es primo. Es el [Corolario 6.7](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-zn-cuerpo), con otra demostración.
- $\mathbb Z[x]/(x)\cong\mathbb Z$ es un dominio que no es cuerpo: $(x)$ es primo y no maximal.
- $\mathbb Z[x]/(2,x)\cong\mathbb Z/2\mathbb Z$, porque $f\mapsto f(0)\bmod2$ es sobreyectiva con núcleo $(2,x)$: un cuerpo, así que $(2,x)$ es maximal.
- $\mathbb Z[x]/(6)\cong(\mathbb Z/6\mathbb Z)[x]$ tiene divisores de cero: $(6)$ no es primo.

*Diagrama: **Qué implica qué.** Un esquema de cuatro cajas con flechas. En la fila de arriba, «$I$ maximal» a la izquierda y «$I$ primo» a la derecha; en la de abajo, «$R/I$ cuerpo» y «$R/I$ dominio». Flechas dobles verticales $\Leftrightarrow$ unen cada ideal con su cociente. Una flecha horizontal $\Rightarrow$ une «maximal» con «primo», y otra, «cuerpo» con «dominio». Un recuadro dice que la recíproca falla, con el ejemplo $(x)\subset\mathbb Z[x]$. Debajo, el caso de $\mathbb Z$: $(0)$ es primo, $(p)$ es maximal, $(6)$ no es ninguno.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-8))

> **Laboratorio interactivo: ¿Primo o maximal? Elige un ideal y mira el cociente; el laboratorio dice si es dominio, cuerpo o ninguno**
>
> Elige un anillo ($\mathbb Z$, $\mathbb Z[x]$ o $\mathbb R[x]$) y un ideal. Para $\mathbb Z$ se elige $n$ y se dibujan los ideales que contienen a $(n)$. La lectura identifica el cociente, dice si es dominio y si es cuerpo, y da el producto $ab\in I$ con $a,b\notin I$ cuando el ideal no es primo, o el ideal intermedio cuando no es maximal.
>
> Cada línea es una inclusión (el de abajo cabe en el de arriba). Un ideal es maximal si está justo debajo de todo el anillo; es primo si el cociente es un dominio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-lab-5

> **En la práctica.** **La aritmética de la máquina es aritmética de un anillo.** Un entero sin signo de 64 bits suma y multiplica módulo $2^{64}$: sus valores son $\mathbb Z/2^{64}\mathbb Z$. El «desbordamiento» (*overflow*) no es un error de cálculo, sino el anillo funcionando. Como $2^{64}$ solo tiene el factor primo 2, por [Proposición 6.6](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-unidades-zn) las unidades son exactamente los **impares**, y los pares distintos de cero son divisores de cero: $2\cdot2^{63}=0$. Que los impares tengan inverso se aprovecha: los compiladores sustituyen una división exacta entre una constante impar por una multiplicación por su inverso módulo $2^{64}$, mucho más barata (la idea está en un artículo de Granlund y Montgomery de 1994). Y como $\mathbb Z/2^{64}\mathbb Z$ no es dominio, de $ab=0$ no se concluye $a=0$ o $b=0$, y hay que tenerlo presente al razonar sobre sumas de comprobación (*checksums*) y funciones de dispersión (*hash functions*).

### Práctica (en la terminal): Qué relojes son cuerpos, y los enteros de 64 bits

Vas a recorrer $\mathbb Z/n\mathbb Z$ para $n$ de 2 a 30 y marcar cuándo todo elemento no nulo tiene inverso, y después a mirar el anillo $\mathbb Z/2^{64}\mathbb Z$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-abstracta`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-abstracta
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-abstracta
source .venv/bin/activate
```

1. Guarda este programa como `anillos.py` dentro de `algebra-abstracta`.

```
"""Z/nZ: unidades, divisores de cero y cuándo es cuerpo. Uso: python anillos.py"""
from math import gcd
from sympy import isprime

print(" n  unidades  divisores_de_cero  cuerpo  n_primo")
for n in range(2, 31):
    unidades = [a for a in range(1, n) if any(a * b % n == 1 for b in range(1, n))]
    divisores = [a for a in range(1, n) if any(a * b % n == 0 for b in range(1, n))]
    cuerpo = len(unidades) == n - 1
    print(f"{n:2d}  {len(unidades):8d}  {len(divisores):17d}  {str(cuerpo):6}  {isprime(n)}")
    assert cuerpo == isprime(n)
    assert set(unidades) == {a for a in range(1, n) if gcd(a, n) == 1}
    assert len(unidades) + len(divisores) == n - 1

m = 2 ** 64
inv3 = pow(3, -1, m)
print("inverso de 3 módulo 2^64:", inv3, " 3 * inverso =", 3 * inv3 % m)
print("21 / 3 con una multiplicación:", 21 * inv3 % m)
print("divisor de cero: 2 * 2^63 =", 2 * 2 ** 63 % m)
```

2. Córrelo:

```
# Windows
python anillos.py

# macOS y Linux
python3 anillos.py
```

**Qué observar:** en la columna «cuerpo» sale `True` exactamente cuando `n_primo` es `True` (y los `assert` no fallan): $\mathbb Z/n\mathbb Z$ es cuerpo si y solo si $n$ es primo, es decir, si y solo si $n\mathbb Z$ es maximal. Cuando $n$ no es primo, las unidades son las que cumplen $\operatorname{mcd}(a,n)=1$ y todo lo demás es un divisor de cero (por eso unidades y divisores de cero suman siempre $n-1$). En $\mathbb Z/2^{64}\mathbb Z$ el 3 tiene inverso y dividir $21$ entre 3 es multiplicar por él, mientras que $2\cdot2^{63}$ da 0: un par distinto de cero que anula a otro.

El nombre «ideal» es una herencia de la historia: la factorización única se pierde en algunos anillos de enteros, y Kummer la recuperó inventando números «ideales» que no estaban en el anillo. Dedekind vio que lo que importaba era el conjunto de múltiplos de un número ideal, y ese conjunto es un ideal.

*Diagrama: **De los números ideales a los anillos.** Una línea de tiempo con cuatro hitos: en 1846-47, Kummer introduce los «números ideales» para rescatar la factorización única en los enteros ciclotómicos; en 1871, Dedekind los reemplaza por los conjuntos de números que hoy se llaman ideales; en 1897, Hilbert usa la palabra «anillo» (*Zahlring*) en su informe sobre los números algebraicos; en 1921, Emmy Noether publica «Teoría de ideales en dominios de anillos» y pone los ideales en el centro del álgebra abstracta.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#06-diagrama-9))

## Ejercicios

**Ejercicio 6.1** ★☆☆. Halla las unidades y los divisores de cero de $\mathbb Z/15\mathbb Z$, y un producto $ab=0$ con $a,b\ne0$.

**Pista.** Una clase $a$ es unidad si $\operatorname{mcd}(a,15)=1$; para el divisor, multiplica por $15/\operatorname{mcd}(a,15)$.

**Solución.** Las unidades son los $a$ con $\operatorname{mcd}(a,15)=1$: $1,2,4,7,8,11,13,14$ (ocho). Los divisores de cero son los demás distintos de 0: $3,5,6,9,10,12$. Por ejemplo $3\cdot5=15=0$ y $6\cdot10=60=0$.

**Ejercicio 6.2** ★☆☆. Con $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ y $B=\begin{pmatrix}1&0\\0&0\end{pmatrix}$, calcula $AB$ y $BA$. ¿Qué dice esto del anillo $M_2(\mathbb R)$?

**Solución.** $AB=O$ y $BA=\begin{pmatrix}0&1\\0&0\end{pmatrix}=A\ne O$. $M_2(\mathbb R)$ tiene divisores de cero y no es conmutativo: no es dominio ni cuerpo.

**Ejercicio 6.3** ★★☆. En un anillo conmutativo, $(a+b)^2=a^2+2ab+b^2$. Da un contraejemplo en $M_2(\mathbb R)$ con $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ y $B=\begin{pmatrix}0&0\\1&0\end{pmatrix}$.

**Pista.** Calcula $A^2$, $B^2$, $AB$ y $BA$ por separado; el desarrollo correcto es $A^2+AB+BA+B^2$.

**Solución.** $A^2=B^2=O$, $AB=\begin{pmatrix}1&0\\0&0\end{pmatrix}$, $BA=\begin{pmatrix}0&0\\0&1\end{pmatrix}$. Luego $(A+B)^2=AB+BA=I$, mientras que $A^2+2AB+B^2=2AB=\begin{pmatrix}2&0\\0&0\end{pmatrix}\ne I$. Falla porque $AB\ne BA$.

**Ejercicio 6.4** ★★☆. Halla todos los ideales de $\mathbb Z/12\mathbb Z$ y señala cuáles son primos y cuáles maximales.

**Pista.** En $\mathbb Z/12\mathbb Z$ multiplicar por $r$ es sumar $r$ veces, así que todo subgrupo aditivo es ideal. Los subgrupos del cíclico son uno por cada divisor de 12 ([Teorema 1.16](https://aaramirez.github.io/mate-algebra/01-grupos.html#c01-subgrupos-ciclico)).

**Solución.** Hay seis: $(0)$, $(6)=\{0,6\}$, $(4)=\{0,4,8\}$, $(3)=\{0,3,6,9\}$, $(2)=\{0,2,4,6,8,10\}$ y $(1)$, todo el anillo. Los cocientes son $\mathbb Z/12$, $\mathbb Z/6$, $\mathbb Z/4$, $\mathbb Z/3$, $\mathbb Z/2$ y $0$. Son primos $(2)$ y $(3)$ (los cocientes $\mathbb Z/2$ y $\mathbb Z/3$ son cuerpos), y también son los maximales. $(0)$, $(4)$ y $(6)$ no son primos: $3\cdot4=0\in(0)$, $2\cdot2=4\in(4)$ sin que $2\in(4)$, y $2\cdot3=6\in(6)$.

**Ejercicio 6.5** ★★☆. Demuestra que la suma $I+J=\{a+b:a\in I,b\in J\}$ y la intersección $I\cap J$ de dos ideales son ideales. Halla $(2)\cap(3)$ y $(2)+(3)$ en $\mathbb Z$.

**Solución.** Ambos contienen a 0 y son cerrados bajo diferencia. Si $r\in R$: $r(a+b)=ra+rb\in I+J$, y si $x\in I\cap J$, $rx$ está en $I$ y en $J$. Un entero está en $(2)\cap(3)$ si es múltiplo de 2 y de 3, es decir, de 6: $(2)\cap(3)=(6)$. Y $(2)+(3)=(\operatorname{mcd}(2,3))=(1)=\mathbb Z$, porque $1=3-2$.

**Ejercicio 6.6** ★★☆. Usa [Proposición 6.17](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cuerpo-inyectivo) para demostrar que no existe ningún homomorfismo de anillos $\mathbb Q\to\mathbb Z/7\mathbb Z$ ni $\mathbb R\to\mathbb Q$.

**Pista.** Un homomorfismo que sale de un cuerpo es inyectivo: compara los tamaños de los dos conjuntos.

**Solución.** Un homomorfismo $\mathbb Q\to\mathbb Z/7\mathbb Z$ sería inyectivo, pero $\mathbb Q$ es infinito y $\mathbb Z/7\mathbb Z$ tiene $7$ elementos. Uno $\mathbb R\to\mathbb Q$ también sería inyectivo, pero $\mathbb R$ no es numerable y $\mathbb Q$ sí.

**Ejercicio 6.7** ★★★. Demuestra que en $\mathbb Z/n\mathbb Z$ todo ideal primo es maximal.

**Pista.** Si $P$ es primo en $R=\mathbb Z/n\mathbb Z$, ¿cómo es $R/P$? ¿Es finito? Usa [Teorema 6.8](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-dominio-finito).

**Solución.** Si $P$ es primo, $R/P$ es un dominio de integridad ([Teorema 6.19](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-cociente-primo-maximal)(a)). Como $R$ es finito, $R/P$ es finito, y un dominio finito es un cuerpo ([Teorema 6.8](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html#c06-dominio-finito)). Por (b), $P$ es maximal.

**Ejercicio 6.8** ★★★. Demuestra que $\mathbb Z/6\mathbb Z\cong\mathbb Z/2\mathbb Z\times\mathbb Z/3\mathbb Z$ como anillos, con las operaciones por coordenadas, y que el producto tiene divisores de cero aunque ambos factores son cuerpos.

**Pista.** Define $f(a)=(a\bmod2,\ a\bmod3)$. ¿Está bien definida? ¿Cuál es su núcleo? Cuenta elementos.

**Solución.** $f(a)=(a\bmod2,a\bmod3)$ está bien definida en $\mathbb Z/6\mathbb Z$ porque $2\mid6$ y $3\mid6$, y es un homomorfismo de anillos con $f(1)=(1,1)$. Su núcleo son los $a$ con $2\mid a$ y $3\mid a$, es decir, múltiplos de 6: solo el $0$. Es inyectiva, y como los dos conjuntos tienen 6 elementos, es biyectiva. En el producto, $(1,0)\cdot(0,1)=(0,0)$ con los dos factores distintos de cero.

## Con la IA

### Prompt para la IA: Ideales con contraejemplos

```
Dame cinco subconjuntos de $\mathbb Z[x]$ y pregúntame, sin justificar, si son ideales. Yo respondo y justifico; tú revisas mis razones. Incluye uno que sea subanillo y no ideal, uno que sea ideal primo y no maximal, y uno que sea maximal. Si me equivoco, no me des la respuesta: pídeme un elemento concreto que rompa la condición.
```

### Prompt para la IA: Cocientes que no conozco

```
Explícame con una analogía de la vida diaria por qué $\mathbb Z/n\mathbb Z$ es cuerpo solo si $n$ es primo, y luego propón tres anillos cociente de $\mathbb Z[x]$ para que yo diga, sin cálculos largos, si son dominio, cuerpo o ninguno. Después revísame con el teorema del capítulo.
```

## La idea clave

Los ideales son a los anillos lo que los subgrupos normales a los grupos: permiten cocientar.

## Pruébate

### Pruébate

- **¿Qué hace que un subconjunto de un anillo sea un ideal y no solo un subanillo?**
  Respuesta: Que absorba productos: $ra\in I$ para todo $r\in R$ y $a\in I$.
- **¿Cuándo es $a$ una unidad de $\mathbb Z/n\mathbb Z$?**
  Respuesta: Cuando $\operatorname{mcd}(a,n)=1$; si no, es un divisor de cero.
- **¿Qué ideal genera $(12,18)$ en $\mathbb Z$?**
  Respuesta: $(6)$, el generado por el máximo común divisor.
- **¿Qué dice el teorema de isomorfismo para anillos?**
  Respuesta: $R/\ker f\cong\operatorname{Im}f$.
- **¿Cuál es la diferencia entre ideal primo e ideal maximal?**
  Respuesta: Primo: $ab\in P$ implica $a\in P$ o $b\in P$. Maximal: no cabe un ideal propio más grande. Maximal implica primo y no al revés.
- **¿Cuándo es $R/I$ un dominio y cuándo un cuerpo?**
  Respuesta: Dominio si $I$ es primo, cuerpo si $I$ es maximal.
- **¿Por qué un dominio finito es un cuerpo?**
  Respuesta: Multiplicar por $a\ne0$ es inyectivo, luego sobreyectivo en un conjunto finito, y alcanza el 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los cuaterniones y por qué forman un anillo de división sin ser un cuerpo?
   Pista: busca «quaternions division ring Hamilton».
2. ¿Qué dice el teorema chino del resto en lenguaje de ideales (ideales comaximales)?
   Pista: busca «Chinese remainder theorem ring ideals coprime».
3. ¿Qué es el espectro primo $\operatorname{Spec}R$ de un anillo y por qué los ideales primos se tratan como «puntos»?
   Pista: busca «spectrum of a ring prime ideals Zariski topology».
4. ¿Cómo calcula un compilador el inverso de un impar módulo $2^{64}$ sin dividir?
   Pista: busca «modular multiplicative inverse Newton iteration power of two».
5. ¿Qué dice el teorema de Wedderburn–Artin sobre los anillos semisimples y por qué en él aparecen anillos de matrices?
   Pista: busca «Artin–Wedderburn theorem semisimple ring matrix».

## Para saber más

### Para saber más

- [Anillo (matemática)](https://es.wikipedia.org/wiki/Anillo_(matem%C3%A1tica)) · definición, ejemplos y clases de anillos, en español
- [Ideal (ring theory)](https://en.wikipedia.org/wiki/Ideal_(ring_theory)) · ideales, ideales generados y su historia, en inglés
- [Quotient ring](https://en.wikipedia.org/wiki/Quotient_ring) · anillos cociente y los teoremas de isomorfismo, en inglés
- [Prime ideal](https://en.wikipedia.org/wiki/Prime_ideal) · ideales primos y maximales y su relación con los cocientes, en inglés
- [Division by invariant integers using multiplication](https://gmplib.org/~tege/divcnst-pldi94.pdf) · Granlund y Montgomery, 1994, sobre dividir con multiplicaciones, en inglés
- [Ring (mathematics)](https://en.wikipedia.org/wiki/Ring_(mathematics)) · definición, ejemplos e historia de los anillos, en inglés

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
