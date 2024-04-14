# Documentacion

## 1.¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?

Javascript se diferencia de cualquier otro lenguaje de programacion porque es el unico que puede ser interpretado por el navegador directamente, no necesita de servidor para procesar el codigo.
JavaScript es dinámico, por lo que sus variables pueden ir cambiando, haciendolo mas flexible y sencillo a la hora de aprenderlo y trabajar en él.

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

`add(5,6); //11`

### Por expresión
Este tipo de declaración consiste básicamente en guardar una función en una variable, para así ejecutar la variable como si fuera una función. 

`const plus = function (a, b){ `   

`return a+b;  `  

`};  `  

`plus(5,6); //11`

### Por constructor de objeto
Este tipo de declaración es la menos recomendada y casi no se utiliza. Únicamente nos ayuda a recordar que las funciones también son tipos de objetos en JavaScript.

`const greetings = new Function("return 'Hola';");`  
`greetings (); // 'Hola'`

Estos tres tipos de funciones las podemos definir nosotros mismos; sin embargo, los tipos de datos en JavaScript tienen un conjunto propio de funciones disponibles con los que podemos trabajar. 

En JavaScript los strings tienen funciones bastante interesantes, las cuales se ejecutan sobre el propio texto del string devolviendo información modificada a partir de este. A continuacion veremos algunas funciones:  

Relizaremos Modificacion sobre la siguiente cadena de texto para ir viendo como se ejecutan las funciones `const text = "Los bebes son adorables";`

![](https://github.com/blanichet01/Checkpoint-7/blob/main/Captura.PNG)

## 4.¿Qué es un condicional?

Como su mismo nombre lo indica un condicional, es una condición que permite tomar una opción u otra según se necesite.  

La forma de implementar condiciones es:  
  
 ``if (condición) { ``

  ``código a ejecutar si la condición es verdadera``

``} else {``

  ``ejecuta este otro código si la condición es falsa``

``}  ``


Por ejemplo si tengo dos números y quiero sumar esos dos números si son mayores que 5 y restarlos si son menores que 5, el uso de condicionales me permite estructurar mi código de manera que pueda cumplir con estas condiciones teniendo en cuenta todas las opciones que se puedan presentar, asi.

`var num_uno = 6;`  

`var num_dos = 8;`  

`if (num_uno && num_dos > 5) {`  // _**&& es el operador logico y**_ 

  `var suma = num_uno + num_dos;`  

  `console.log(suma);` // _**resultado: 14 aqui termina de ejecutarse el codigo porque ya se cumplio la condicion **_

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

  `var plus = num_uno * num_dos;`  //_**resultado: 121 aqui termina de ejecutarse el codigo porque ya se cumplio la condicion**_

  `console.log(plus);`  

`}`  

`else {`  

 `var  resta = num_uno - num_dos;`  

  `console.log(resta);`  

`}`


## 5.¿Qué es un operador ternario?

## 6.¿Cuál es la diferencia entre una declaración de función y una expresión de función?

## 7.¿Qué es la palabra clave "this" en JS?
