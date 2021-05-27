

   NEXTBasic offers several tools to facilitate the insertion of assembly routines in the Source Code, this can be done by directly importing an `.asm` file as explained here [Importing External Files] (https://github.com/AlcaTechStudio/Alcatech_NextBasicMC68000/ wiki / Importing-External-Files)

  There are several other ways, such as using the _asm () function to include an assembly statement inline, for example:

``` VB
_asm ("Move.l D0, D1")
```

  To insert more than one line, you can use the tags '_asm_block #__' and '__ # _asm_block_end'

```VB
_asm("Move.l D0,D1")
``` 

  To insert more than one line, you can use the tags '_asm_block #__' and '__ # _asm_block_end'

``` VB
_asm_block #__

; Assembly Code

__ # _asm_block_end
```

 In addition to these features, it is still possible to directly manipulate system registers and memory positions using the push (), pop (), peek () and poke () functions, respectively. For example, to declare a Function in Assembly that receives values ​​as parameters in registers D0 and D1 of MC68000 and returns the result in Register D5 we can use:

``` VB
Function funcao_asm (Byval v1 as word, Byval v2 as word) as word
 push (v1 as word, "D0") 'Saves the value of V1 to D0
 push (v2 as word, "D1") 'Saves the value of V2 in D1

_asm_block #__
; [...] Code in Asm
__ # _asm_block_end

return Pop ("D5" as Word) 'Returns the result of the function in ASM saved in D5

End Function
```

 The push command should be used with caution, because if the data type of the variable "set" for the register is different from the value specified in the Push () command, the compiler will try to cast the variable and for that purpose, the register D0 is used , which means that its value will be Overwritten! Example:

``` VB
dim x as long
dim y as integer

push (x as long, "D0") 'D0 contains X
push (y as long, "D1") 'D0 contains Y, as it is used for casting (extending the value of Y from integer to Long before saving to D1)
```

  It is possible to access variables and Labels declared in Basic directly in the assembly code, just knowing the variable name and if it is Global or Local, if it is global just add "\ _global_ \" to the Variable name, for local variables we add " \ _local_ \ "however, local variables are always accessed through the Frame Pointer register (register A6), Example:

  To save a Global variable 'x' in Register D0:


```asm
move.w _global_x,D0
```
  For a local variable 'y' we access it via Frame Pointer displacement:
```asm
move.w _local_y(A6),D0
```

  To skip to any part of the code in Basic, just use the name of the Label / Function / Subroutine since NextBasic does not change or add anything to the names of the labels.
```asm
 jmp Label_Name
```

  It is also possible to manipulate memory positions directly in Basic by means of the functions peek () and poke (), it being necessary only to specify the data wide of the data that we are going to read or write and the address of the memory:

```VB
x = peek (&hA00104 as byte) 'Reads a Byte from Address & hA00104
poke (x as byte, &hA00104) 'Writes the value of X to Address & hA00104
```

  Another effective way to directly access memory is through the sysreg command, it allows you to "declare a variable" linked directly to a specific address in Memoria and manipulate that address by referencing that variable. For example
```VB
Sysreg VDP_CTRL as integer at &hC00004 'Declares a variable associated with the address $ C00004

dim status_reg_value as integer = VDP_CTRL 'Reads the value in the memory address $ C00004
```





