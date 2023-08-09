# Ejemplos y ejercicios con MARIE.
En este repositorio se documentan los principales ejemplos que se requieren para la comprensión de la arquitectura MARIE en el estudio de arquitectura de computadoras.

La documentación de MARIE está disponible a través de la siguiente [liga](https://marie-js.github.io/), donde se proporciona la forma en la que se puede obtener detalles de la ALU de MARIE y el entorno gráfico proporcionado. El entorno gráfico está disponible en la siguiente [liga](https://marie-js.github.io/MARIE.js). El entorno se muestra a continuación.

![Screenshot from 2023-08-09 11-54-02](https://github.com/etorresr/TC1032_Marie_examples/assets/49214324/bab33189-2091-4eaf-be71-d25afa39ca54)

El menú ejemplos les proporciona códigos donde pueden observar la forma en la que cada instrucción de la ALU es invocada. La ALU de MARIE cuenta con 15 instrucciones con las que vamos a trabajar la situación problema.

### Operadores básicos

Comenzaremos el estudio de la arquitectura MARIE con las instruciiones básicas (```input```, ```store```, ```add```, ```output```, ```halt``` ) del ejemplo suma en el menú ejemplos del entorno gráfico de la herramienta que estamos empleando:

```asm
Input
Store X
Input 
Store Y

Add X
Output
Halt

X, DEC 0
Y, DEC 0
```
Después de ensamblar el programa en la memoria, se podrá observar el código de cada instrucción y la localidad de memoria que hace referencia para su ejecución. Es importante notar la forma en la que cada instrucción se escribe en memoria, siguiendo el orden que aparece en el código original.

![Screenshot from 2023-08-09 12-07-52](https://github.com/etorresr/TC1032_Marie_examples/assets/49214324/9980050c-b548-4962-a0a6-46f8974874b3)

### Comparación

Al igual que en otros lenguajes de ensamblador, podemos hacer saltos en el programa para seguir una secuencia acorde a los valores de entrada proporcionados por el usuario. En este ejemplo usaremos las instrucciones ```subt```, ```skipcond```, ```jump```, ```load```, ```clear```:

``` asm
Input
Subt X
Skipcond 400
Jump fin
Jump finn
fin, Clear
Output
Halt
finn, Load S
Output
Halt

X, Dec 30
S, Dec 1
``` 

El ejemplo compara el valor de la entrada proporcionado por el usuario y el valor de X. Sí son iguales la salida es 1, de lo contrario la salida es cero.

### Almacenamiento indirecto

Para poder trabajar con grandes volúmenes de datos, es necesario usar direccionamiento indirecto de memoria. Para este caso usaremos la instrucción ```storei```, que nos permite dirigir a una localidad específica, la lectura de un registro.

``` asm
loop,   Load Z
        Add bp
        Store Y
        Load bp
        Add one
        Store bp
        Input
        StoreI Y
        Load counter
        Subt one
        Store counter
        Skipcond 400
        Jump loop
Halt

Y, DEC 0
counter, DEC 50
bp, DEC 0
one, DEC 1
Z, HEX 070
```
En el ejemplo vamos a leer 50 datos proporcionados por el usuario (variable ```counter```) y se alamacenan en la localidad ```Z```. Es importante observar en la simulación, la forma en la que se van escribiendo en cada localidad de memoria, el dato proporcionado por el usuario