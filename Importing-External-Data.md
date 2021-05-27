
  NEXTBasic is capable of importing external source code files, basically in 3 formats:

`.ASM` - Assembly source code file, is added to the Assembly resulting from the compilation in the exact location where it is inserted in the Basic code

`.NBS (or .VB)` - Basic source file, these files are inserted in the main code in the position where they are imported at the time of compilation.

`.NBH` - Header files that are added to the beginning of the Basic source code Before compilation, these files are good for storing definitions using the Equal command and formal declaration of global variables (without assigning value) that are visible anywhere of the code.

  Any other files added to the source code will be included as a Binary (Raw Binary).

  To import a file we use the command "imports", being that NEXTBasic is able to see files in the directory where the source code file is saved or in the "System" folder inside the directory where the compiler is located, the system folder is usually used to store standard system files and libraries, common to all projects.



```VB
Imports "\system\genesis_std.nbs" ' Imports the Genesis Estandard library in the compiler's system folder
Imports "\sprites.bin"            ' Imports a binary file called "Sprites" in the source code directory
```

  For files imported as Binary it is still possible to use directives to define their position in the output file resulting from the compilation, memory alignment or even to define an absolute address where they will be placed (use with caution).
  The following directives are available in the current version of NEXTBasic:

   `-o To insert the imported file in an absolute memory address specified in Hexadecimal`

   `-e Forces the imported file to be aligned with an even memory address`

   `-u Forces data alignment after the imported file with an even memory address`

   `-f Send the imported file to the end of the source file`

   `-a Aligns the imported file with a value specified by the programmer`

  If the parameters are omitted, the compiler will import the file and align it with an even memory address automatically.
 Example of use:

```VB
'Imports data.bin at $4ffff and forces the data to be aligned after this file with an even memory address
import "\data.bin , -o 4FFFF , -u " 
```




