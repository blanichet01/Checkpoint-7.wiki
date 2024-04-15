# Documentacion

## 1.¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?

Javascript se diferencia de cualquier otro lenguaje de programacion porque es el unico que puede ser interpretado por el navegador directamente, no necesita de servidor para procesar el codigo.
JavaScript es dinámico, por lo que sus variables pueden ir cambiando, haciendolo mas flexible y sencillo a la hora de aprenderlo y trabajar en él.

Entre las caracteristicas de JavaScrip tenemos:

* Posee una estructura sencilla que lo vuelve más fácil de aprender e implementar. 
* Se ejecuta más rápido que otros lenguajes y favorece la detección de los errores.
* Es compatible con otros lenguajes, como: PHP y Java. Además, hace que la ciencia de datos y el aprendizaje automático sean accesibles.
* Existen numerosos recursos y foros disponibles para ayudar a los principiantes con habilidades y conocimientos limitados.
* La validación de datos puede realizarse a través del navegador web y las actualizaciones solo se aplican a ciertas secciones de la página web.
* Se actualiza de forma continua con nuevos frameworks y librerías, esto le asegura relevancia dentro del sector.

## 2.¿Cuáles son algunos tipos de datos JS?

Los tipos de datos nos sirven para definir el comportamiento de los datos. Algunos tipos de datos en JavaScript son los siguientes.
* **Numero (number):** Estos pueden incluir numeros enteros o numeros flotantes, por ejemplo el 33 o -54
* **BigInt:** representa valores numéricos que son demasiado grandes para ser representados por el tipo de dato number.
* **String:** Un string en JavaScript es una cadena de caracteres y debe colocarse entre comillas simples(') o dobles("), asi 'Hola mundo'. Es importante saber que las cadenas de caracteres son inmutables. Es decir, que una vez creada una cadena, su contenido no se puede modificar. En su lugar, cuando quieras modificar una cadena, debes crear una nueva que represente la versión modificada. por ejemplo:  

  `let nombre = "Aroa Caicedo"`  

  `nombre = "Saioa Caicedo"`
* **Boolean:** El booleano es de tipo logico lo cual quiere decir que tiene sólo dos valores posibles: true y false.
* **Undefined (indefinido):** El significado de undefined es una variable que no ha sido declarada y que no tiene un valor asignado.
* **Null(nulo):** El valor especial null representa vacio, cuando no hay ningun valor.

Cuando no sabemos el tipo de dato de alguna variable podemos usar el operador typeof para conocerlo, por ejemplo:
`console.log(typeof 'Hola, mundo'); // string`.

## 3.¿Cuáles son las tres funciones de String en JS?

Existen tres tipos de funciones en JavaScript:

### Por declaración
Es probablemente la más utilizada y la más fácil de recordar, sobre todo si ya conoces algún otro lenguaje de programación. Consiste en declarar la función con un nombre y sus parámetros de entrada entre paréntesis.

`function add(a, b){  `  

`return a+b;  `  
 
`}; `   

`add(5,6); `  **_//Resultado: 11_**

### Por expresión
Este tipo de declaración consiste básicamente en guardar una función en una variable, para así ejecutar la variable como si fuera una función. 

`const plus = function (a, b){ `   

`return a+b;  `  

`};  `  

`plus(5,6); `**_//Resultado: 11_**

### Por constructor de objeto
Este tipo de declaración es la menos recomendada y casi no se utiliza. Únicamente nos ayuda a recordar que las funciones también son tipos de objetos en JavaScript.

`const greetings = new Function("return 'Hola';");`  
`greetings (); ` **_// Resultado: 'Hola'_**

Estos tres tipos de funciones las podemos definir nosotros mismos; sin embargo, los tipos de datos en JavaScript tienen un conjunto propio de funciones disponibles con los que podemos trabajar. 

En JavaScript los strings tienen funciones bastante interesantes, las cuales se ejecutan sobre el propio texto del string devolviendo información modificada a partir de este. A continuacion veremos algunas funciones:  

Relizaremos Modificacion sobre la siguiente cadena de texto para ir viendo como se ejecutan las funciones `const text = "Los bebes son adorables";`

![](https://github.com/blanichet01/Checkpoint-7/blob/main/Captura.PNG)

## 4.¿Qué es un condicional?

Como su mismo nombre lo indica un condicional, es una condición que permite tomar una opción u otra según se necesite, podemos implementarlas con las declaraciones if...else, o con declaraciones switch, las veremos a continuacion:

### Declaraciones if...else

La forma de implementar condiciones if... else es:  
  
 ``if (condición) { ``

  ``código a ejecutar si la condición es verdadera``

``} else {``

  ``ejecuta este otro código si la condición es falsa``

``}  ``

Por ejemplo si tengo dos números y quiero sumar esos dos números si son mayores que 5 y restarlos si son menores que 5, el uso de condicionales me permite estructurar mi código de manera que pueda cumplir con estas condiciones teniendo en cuenta todas las opciones que se puedan presentar, asi.

`var num_uno = 6;`  

`var num_dos = 8;`  

`if (num_uno && num_dos > 5) {`   _**//&& es el operador logico y**_ 

  `var suma = num_uno + num_dos;`  

  `console.log(suma);` // _**Resultado: 14 aqui termina de ejecutarse el codigo porque ya se cumplio la condicion **_

`} else {`  

  `var resta = num_uno - num_dos;`  

  `console.log(resta);`  

`}`

Cuando tenemos una situacion en la que necesitas ejecutar mas de dos condiciones podemos usar else if(condicion){} de la siguiente forma, por ejemplo si tengo dos números y quiero sumar esos dos números si son mayores que 5 y menores que 10, restarlos si son menores que 5 y multiplicarlos si son mayores que 10, lo puedo hacer de la siguiente manera:

`var num_uno = 11;`  

`var num_dos = 11;`  

`if ((num_uno && num_dos > 5 ) && (num_uno && num_dos < 10)){`  

  `var suma = num_uno + num_dos;`  

  `console.log(suma);`  

`} else if(num_uno && num_dos > 10){`  

  `var plus = num_uno * num_dos;`  //_**Resultado: 121 aqui termina de ejecutarse el codigo porque ya se cumplio la condicion**_

  `console.log(plus);`  

`}`  

`else {`  

 `var  resta = num_uno - num_dos;`  

  `console.log(resta);`  

`}`
### Declaraciones switch

Hay situaciones donde necesitaremos realizar varias elecciones, y cada una requiere una cantidad de código para ser ejecutado y/o sus condicionales son complejas aqui son de mucha ayuda las declaraciones switch, estas toman una sola expresión / valor como una entrada, y luego pasan a través de una serie de opciones hasta que encuentran una que coincida con ese valor, ejecutando el código correspondiente y se declara asi:

switch (expresion) {
  case choice1:
    ejecuta este código
    break;

  case choice2:
    ejecuta este código
    break;

  // Se pueden incluir todos los casos que quieras

  default:
    por si acaso, corre este código
}

## 5.¿Qué es un operador ternario?

Es otra forma de aplicar condicionales en nuestro codigo y devuelve un valor/expresión, si es true, y otro si es false, esta forma puede ser útil en algunas situaciones, y puede ocupar mucho menos código que un bloque if...else si simplemente tienes dos opciones que se eligen a través de una condición true/false y su sintaxis es la siguiente:

( condición ) ? ejecuta este código : ejecuta este código en su lugar

Por ejemplo:

`var num_uno = 5;`  

`var num_dos = 1;`  

`(num_uno && num_dos > 5) ? console.log(num_uno + num_dos) : console.log(num_uno - num_dos);`_**//Resultado: 4**_

## 6.¿Cuál es la diferencia entre una declaración de función y una expresión de función?

La diferencia entre una u otra es la forma en que construye, las funciones expresivas consisten en guardar la función en una variable. Tienen la misma declaración e invocacion que las funciones declarativas, no se especifica un nombre en la función, sino que se utiliza el nombre de la variable.

Las diferencias de sintaxis son claras, las expresiones de funciones principalmente están a la derecha del símbolo igual, y las declaraciones no lo tienen. otras diferencia es que puedes llamar a una declaración de función antes de la declaración y con las expresiones de funciones no.

### Ejemplo expresion de funcion:

 `var suma = function (a, b) {`  

  `return a + b`  

`}`  
`var resultado = suma(2, 2)`

`console.log(resultado) ` _**//Resultado: 4**_

### Ejemplo de declaracion de funcion:

 `function suma(a, b) {`  

  `return a + b`  

`}`  
`var resultado = suma(2, 2)`

`console.log(resultado) ` _**//Resultado: 4**_

## 7.¿Qué es la palabra clave "this" en JS?

La palabra clave "this" en JavaScript es muy utiliza en funciones y clases para hacer referencia a un objeto, la palabra clave this se usa para representar o llamar al objeto que dicha función está modificando y puede ser diferente cada vez que la función es invocada. por ejemplo:

`const hola = {`  

  `texto: 'Hola mundo!',`  

  `func: function () {`  

    `return this.texto;`  

  `},`  

`};`  

`console.log(hola.func());`  **_//Resultado: "Hola mundo!"_**

Esta variable tiene dos propiedades, texto y func. Aquí, this hace referencia a la constante hola, pues es el objeto al que pertenece en este contexto. Entonces, al hacer que la función nos devuelva la propiedad this.texto, el programa entiende que lo que hará realmente es devolvernos la propiedad hola.texto.
