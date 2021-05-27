# Subroutines


 Sub Routines are pieces of code that we can jump to arbitrarily and return to later, they are generally used to automate tasks that need to be done several times, so that instead of rewriting procedures it is only possible to "jump" to the subroutine when necessary .

  A Subroutine can receive parameters, however, it cannot return any value, and they must always be called out of a mathematical expression (as opposed to functions).

  The parameters are passed via Stack and can be passed by Value or by Reference, and parameters passed by reference can be accessed as an Array, working in a very similar way to pointers.

```VB
do
subroutine(i,j)
loop


Sub subroutine (Byval x as integer, Byref y as integer)

'[... code ...]

End Sub
```


# Functions

  The functions are very similar to subroutines, however, in contrast, they can return values, and a function must always be called within the scope of a mathematical expression, and it is also necessary to specify in its declaration what type of value the function returns.

```VB
do
var = function_sum(i,j)
loop


Function function_sum(Byval x as integer, Byval y as integer) as Integer

return x+y

End Function
```

  The automatic casting of variables works both for the parameters passed to the functions / subroutines and for the return values, so a value passed as a parameter will be automatically converted to the Data Type required by that function / Subroutine. Example:

```VB
dim x as long

do
'x is a Long typed variable, however it will be automatically converted to Integer before being passed as a parameter
var = twice(x) 
loop


Function twice(Byval J as integer) as Integer

return J*2

End Function
```




