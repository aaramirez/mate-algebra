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
- La propiedad universal: elige un homomorfismo inyectivo de Z en un cuerpo y mira cómo se extiende, de una sola forma, a ℚ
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
- Un cuerpo de 6 elementos: intenta completar sus tablas de suma y producto y mira qué axioma se rompe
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
