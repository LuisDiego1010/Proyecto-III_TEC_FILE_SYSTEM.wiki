# Algoritmos desarrollados en TECFS:

## Parity Checking: 
El parity check es la adición de un número adicional que indica la paridad del byte, o del
stream de datos.
Existen dos tipos de paridad
● Paridad par: si la cantidad de 1 es impar se agrega un 1, si es par se agrega un 0
● Paridad impar si la cantidad de 1 es par se agrega un 1, si es impar se agrega un 0
Una forma fácil de verlo es que se busca que la cantidad de unos sea igual a la de la paridad, en la par que hayan par cantidad de 1, en la impar que hayan impar cantidad de 1.El bit de paridad se agrega al momento de mandar el mensaje, y se recalcula al momento de
llegar, si en el destino este difiere del calculado en el punto de salida, sabemos que se ha dado un error.

En TEC FILE SYSTEM, este algorimo es utilizado para poder detectar errores en el archivo que se requiere visualizar en el ceSEARCH.

## Data Stripping
Es una técnica de dividir datos lógicamente secuenciales, en TEC FILE SYSTEM dicho algoritmo es utilizado por Controller Node para gestionar la distribución de los libros dentro del RAID.

## Rebuild de Lost Disk with XOR
Esta técnica consiste en aplicar la compuera lógica XOR para recuperar una parte del archivo que se ha pérdido cuando un disco es inhabilitado, para esto primero se hace uso del Parity Checking que detecta el error e informa para posteriormente recuperar la parte que presenta error en el Controller Node.

## Algoritmo de Huffman: 
