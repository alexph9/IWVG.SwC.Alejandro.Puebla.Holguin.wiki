# Práctica de Software Colaborativo 
## Descripción de la práctica
El objetivo de desarrollar nuevas habilidades en el desarrollo de software colaborativo.
### Roles
* #### Arquitecto
**Alejandro Puebla Holguín**, su función será coordinar y supervisar la modificación del mismo a través de tickets y la wiki.
* #### Programadores
Su función será realizar las tareas que les sean asignadas en un tiempo estimado dado.


Los desarrolladores del proyecto son:
* **Ramón Roca**
* **Manuel Puchades**
* **Diego Riofrío**
## Descripción de la práctica
Se parte de un proyecto ya derarrollado, y se pretende realizar una ampliación del mismo.

El proyecto consta de cuatro clases:
* **Point**, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* **User**, almacena un identificador, el nombre y el apellido, controlando el formato del mismo y mostrando diferentes representaciones.
* **DecimalCollection**, maneja una colección de valores decimales de tipo double.
* **Fraction**, maneja fracciones matemáticas.

### Point
#### **public boolean isEquals(Point point)**

Determina si dos puntos son iguales o no. Un punto será considerado igual a otro cuando coincidan sus coordenadas x e y, respectivamente.

Devuelve true si son iguales y false si no lo son.

### User
#### **public String toUpperCase()**

Convierte todos los caracteres del nombre de un usuario a mayúsculas y lo devuelve como cadena.

### Decimal Collection
#### **public double multiply()**

Multiplica todos los valores de la colección y devuelve el resultado como un double.

### Fraction
#### **public boolean isProperFraction()**

Comprueba si una fracción es propia, consideramos una función propia cuando su numerador es menor que su denominador.

Devuelve true si la fracción es propia y false si no lo es.


#### **public Fraction multiply(Fraction fraction)**

Multiplica dos fracciones, producto de numeradores entre producto de denominadores.

Devuelve la fracción resultante de la multiplicación.

#### **public Fraction division(Fraction fraction)**

Divide dos fracciones, producto de extremos entre producto de medios.

Devuelve la fracción resultante de la división.

## Release 1.0
Una vez realizada todas las ampliaciones nombradas antes, se liberará la realease-1.0 con toda su funcionalidad.




