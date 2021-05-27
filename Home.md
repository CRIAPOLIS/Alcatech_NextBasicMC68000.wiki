# Welcome to the Alcatech_NextBasicMC68000 Wiki!

  This is a Basic compiler developed for Motorola MC68000 processors by AlcaTech Studios - Brazil, the focus is develop for the Sega Mega Drive / Genesis, although other platforms are supported as well.

# Where to start

  Compiling with NEXTBasic is very easy. To compile a source code file just run the command:

`NEXTBasic.exe source.nbs -rFF0000 -sFFFFFF -v`

  -r Defines the starting address of the RAM memory where the variables (Heap) will be allocated.

  -s Defines the Start Address of Stack Pointer.

  -v Make the compiler generate the Vector Table.


  If you don't like to deal with the terminal or batch scripts, we also have an available version of NEXTBasic integrated with its own IDE that automatically compiles and runs the emulator: [https://github.com/AlcaTechStudio/Alcatech_NextBasicMC68000_IDE] (https://github.com/AlcaTechStudio/Alcatech_NextBasicMC68000_IDE)

  For the specific case of Mega Drive / Genesis, a set of libraries is available inside the \ System folder, containing the Header necessary to generate a functional Rom and many subroutines to access Hardware functions, an example of Hello_World would look like this:

```VB
imports"\system\genesis_header.asm" ' SegaGenesis Default Header (MUST STAY ALWAYS IN THE BEGINNING OF FILE!)

std_init()
print_init()


print("Hello World!!!")


Do 'main
Loop ' Loop

imports"\system\genesis_std.nbs" ' Standard NEXTBasic library file
imports"\system\print_lib.nbs"   ' NEXTBasic main PRINT function library
```








