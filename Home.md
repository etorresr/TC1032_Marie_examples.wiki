# Ejemplos y ejercicios con MARIE.
En este repositorio se documentan los principales ejemplos que se requieren para la comprensión de la arquitectura MARIE en el estudio de arquitectura de computadoras.

La documentación de MARIE está disponible a través de la siguiente [liga](https://marie-js.github.io/), donde se proporciona la forma en la que se puede obtener detalles de la ALU de MARIE y el entorno gráfico proporcionado. El entorno gráfico está disponible en la siguiente [liga](https://marie-js.github.io/MARIE.js). El entorno se muestra a continuación.

![Screenshot from 2023-08-09 11-54-02](https://github.com/etorresr/TC1032_Marie_examples/assets/49214324/bab33189-2091-4eaf-be71-d25afa39ca54)

El menú ejemplos les proporciona códigos donde pueden observar la forma en la que cada instrucción de la ALU es invocada. La ALU de MARIE cuenta con 15 instrucciones con las que vamos a trabajar la situación problema.

### Operadores básicos

Comenzaremos el estudio de la arquitectura MARIE con las instruciiones básicas (``` input```, ```store```, ```add```, ```output```, ```halt``` ) del ejemplo suma en el menú ejemplos del entorno gráfico de la herramienta que estamos empleando:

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

