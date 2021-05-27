 The assignment of values ​​is done by specifying a variable, an assignment operator and a mathematical expression.

  Within the mathematical expressions we have the following mathematical / Boolean operators:
| Operator | Definition |
| ----- | -------------------------------------------------- --------------------------------------- |
| + | Sum |
| - | Subtraction |
| * | Multiplication |
| / | Division with higher precedence than multiplication (performed before multiplication) |
| \ | Division with less precedence than multiplication (performed after multiplication) |
| MOD | Rest of division |
| ~ | Not Bitwise |
| << | Left shift |
| >> | Shift to the right |
| and | Bitwise and operator |
| or | Bitwise or operator |
| xor | Bitwise xor operator (or exclusive) |
| not | 'Not' operator returns a true value if the tested value is false |
|> | Greather than operator (returns true if the term on the left is greater than that on the right) |
| <| Less than operator (returns true if the term on the left is less than that on the right) |
| <> | Different operator (returns true if the term on the left is different from the one on the right) |
| = | Equal operator (returns true if the term on the left is equal to that on the right) |
|> = | Greater / equal operator (returns true if the term on the left is greater / equal to that on the right) |
| < = | Less / equal operator (returns true if the term on the left is less / equal to the one on the right) |

   And assignment operators can be:
| Operator | Definition |
| -----  | ----------------------------------------------------------------------------------------- |
| = | Equal, solve the mathematical expression and assign the value to the variable |
| + = | More Equal, solve the mathematical expression and add the variable to the value |
| - = | Less Equal, solves the mathematical expression and subtracts the variable from the value |
| * = | Mult. Likewise, solve the mathematical expression and multiply the variable by the value |
| / = | Div Equal, solves the mathematical expression and divides the variable with the value |
| \ = | Div Equal, solves the mathematical expression and divides the variable with the value |
| \ | = | Equal OR, solve the mathematical expression and perform the Or operation with the value the variable |
| & = | AND equal, solves the mathematical expression and performs the and operation with the value the variable |
| ^ = | XOR Equals, solves the mathematical expression and performs the xor operation with the value the variable |
| ~ = | NOT Equals, solves the mathematical expression, inverts the value and saves it in the variable.
| << = | LShift Equal, solves the mathematical expression and shifts the value of the variable to the left |
| >> = | RShift Equal, solves the mathematical expression and shifts the value of the variable to the right |

 Exemplo de uso:
```VB
 var <<= 2 + 3  'Equivalent to var = var << (2 + 3) 
  x  &= 256     'Equivalent to x = x and 256  
```
  Operator precedence exists, with the four mathematical operations always having the highest precedence compared to the other operators. So in the expression

```VB
 x =  y AND x+2 'x will be added with 2 and then the AND operation with Y will be performed
```

  Na expressão:

```VB
x = ~ x + y 'x will be added to y and the result will be inverted.
```

The exact precedence of the operators is given in the order: OR, XOR, AND, NOT (), ~, 'comparison operators', shift operations '<<' '>>', +, -, MOD, \, *, / (since the last operators on this list have the highest precedence, so they are executed first).

  The use of parentheses to establish the order of precedence of the calculations is encouraged, since this does not affect the performance of the generated code (in fact it is even good, since it avoids the saturation of the registers in calculations with multiple associative operators).

When an assignment operation is started, the compiler evaluates the data type of the variable where the result will be saved, and will use this data type as a reference to solve the mathematical expression, in case a different type variable is used in the mathematical expression its value is converted to the DataType of the target variable at the time it is read from memory, for more information on the casting of variables in NEXTBasic access: [Variables and Data Structures] (https://github.com/AlcaTechStudio/Alcatech_NextBasicMC68000/ wiki / Vari% C3% A1vel-and-Data-Structures)