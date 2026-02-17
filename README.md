# Investigación de Operadores en JavaScript
**Estudiante:** Bridgette Toro Quiceno  
**Institución:** C.U.E Alexander von Humbolt  
**Materia:** Algoritmo y lógica computacional  

## 1. Operadores de Asignación Compuesta
Estos operadores combinan una operación aritmética con la grabación del resultado en la memoria.

| Operador | Nombre | Funcionamiento Técnico | Ejemplo (a=10) | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| += | Suma y asigna | Toma el valor actual, le suma el operando derecho y guarda el nuevo total. | a += 5 | 15 |
| -= | Resta y asigna | Toma el valor, resta el operando derecho y actualiza la variable. | a -= 4 | 6 |
| *= | Multiplica y asigna | Realiza el producto entre el valor actual y el nuevo, y lo sobrescribe. | a *= 2 | 20 |
| /= | Divide y asigna | Divide el valor actual por el derecho y guarda el cociente. | a /= 2 | 5 |
| %= | Módulo y asigna | Calcula el residuo de la división y guarda solo ese sobrante. | a %= 3 | 1 |
| **= | Exponente y asigna | Eleva el valor actual a la potencia del operando derecho. | a **= 2 | 100 |

## 2. Operadores de Comparación (Relacionales)
Comparan dos datos y devuelven un estado electrónico de 0 (Falso) o 1 (Verdadero).

| Operador | Nombre | Funcionamiento Técnico | Ejemplo | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| == | Igualdad | Compara si el contenido de dos valores es el mismo. | "5" == 5 | True |
| === | Igualdad Estricta | Compara que el valor y el tipo de dato sean idénticos. | "5" === 5 | False |
| != | Diferencia | Evalúa si los valores son distintos. | 10 != 5 | True |
| > | Mayor que | Verifica si el valor de la izquierda es superior al de la derecha. | 8 > 12 | False |
| < | Menor que | Verifica si el valor de la izquierda es inferior al de la derecha. | 3 < 7 | True |
| >= | Mayor o igual | Incluye el valor límite en la comparación positiva. | 10 >= 10 | True |

## 3. Operadores Lógicos y de Negación
Funcionan bajo la Lógica de Cortocircuito, evaluando condiciones en cadena.

| Operador | Nombre | Funcionamiento Técnico | Ejemplo |
| :--- | :--- | :--- | :--- |
| && (AND) | Conjunción | Devuelve True solo si todas las condiciones son verdaderas. | (5>3 && 2<4) |
| \|\| (OR) | Disyunción | Devuelve True si al menos una condición se cumple. | (5<2 \|\| 10>5) |
| ! (NOT) | Negación | Invierte el estado lógico (de True a False y viceversa). | !(10 == 10) |

## 4. Operador Ternario
Es una bifurcación de una sola línea que utiliza tres operandos.
**Estructura:** `condición ? expresión_si_true : expresión_si_false`

| Parte | Función | Descripción |
| :--- | :--- | :--- |
| Condición | (A > B) | El procesador evalúa si la premisa es cierta o falsa. |
| Símbolo ? | Disparador | Indica que sigue la respuesta positiva. |
| Símbolo : | Separador | Indica el camino del "si no" (else). |

---
**Bibliografía:** MDN Web Docs, Python 3 Documentation, W3Schools.
