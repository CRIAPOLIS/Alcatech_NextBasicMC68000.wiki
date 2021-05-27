# Declaring Variables and Data Structures
  
  The NEXTBasic syntax is slightly inspired by Visual Basic .NET, so many grammatical structures are very similar, for example to declare a variable of type integer:

```VB
Dim var as integer
```

  Variables declared within functions or subroutines will always be local (allocated in the Stack and therefore destroyed at the end of the function / Subroutine execution), unless they are declared using the "Global" tag instead of "Dim", in this case the variables become Global, regardless of where they are declared. Variables declared outside functions / Subroutines will be allocated in the Heap and therefore will be visible in any part of the code from the point where they are declared.

  The types of Variables supported natively by NEXTBasic are:
| Type 		     | Size    |
| -----------    | -----   |
| Byte           | 8 Bits  |
| Integer / Word | 16 Bit  |
| Fixed          | 16 Bits |
| Long           | 32 Bits |

  Fixed variables can represent values ​​from 0.00 to 511.99 if they are Unsigned or -255.00 to +255.99 if they are Signed, By default a declared Variable is automatically defined as Unsigned, unless the "Signed" tag is inserted before the variable type.

  Two-dimensional arrays(matrices) and arrays are supported as well, and we always use square brackets '[' ']' to refer to the elements of the Array
```VB 
Dim vector[10] as integer
Dim matrix[10,10] as long
```

  It is also possible to declare data structures using the 'Structure' tag, in which case it is necessary to use the "new" tag when declaring an element belonging to that structure

```VB
Structure Sprite
 dim x as integer
 dim y as integer
 dim z as integer
End Structure
```
  In this case we use "." (dot) to refer to each element of the structure

```VB
Dim character as new Sprite
character.x = 0
```  

  It is possible to declare arrays of data structures, but only one-dimensional arrays for now. 

# Casting

  The casting of variables is done automatically by the compiler whenever variables of different types are mixed in mathematical expressions or value assignment operations, with the variable of different type being automatically converted (as soon as it is read from memory) to the type of the variable in which the value resulting from the operation will be saved.

  For example, when mixing Fixed variables in an operation in which the result will be saved in a variable of type Integer, the compiler will convert the values ​​of the variables involved as soon as they are read from memory (in the case of fixed variables this is done by discarding the value after the point, or extending / contracting the variable's Data Wide in the other types). 

```VB
dim _fixed_1 as fixed = 3.5
dim _fixed_2 as fixed = 8.5
   
dim var_int as integer = _fixed_1 + _fixed_2 ' In this case the value saved in var_int is 11, the result of 8 + 3
```   
  Casting can also be done manually, using specific system functions, with only the return result of the function being converted, for example:

```VB
dim var_int as integer = _fixed( _fixed_1 + _fixed_2 ) '  In this case the value saved in var_int is 12, the result of 8.5 + 3.5
```	
  Using the _Fixed () function, the values ​​will be calculated as fixed-point and only the result returned by the function will be converted to an integer, similar functions are available for other data types _byte (), _long, etc ...

NOTICE:

 Automatic variable casting does NOT apply to Bit Wise operators (AND, OR, XOR, ~, <<, >>, etc.), only to basic (+, -, *, /) and comparison (= ,>, <>,> =, etc.)

