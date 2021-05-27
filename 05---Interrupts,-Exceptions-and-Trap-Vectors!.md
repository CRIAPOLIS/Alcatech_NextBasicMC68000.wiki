  NEXTBasic generates the Vector Table (if the -v directive is passed as an argument to the compiler) and the start of the code is defined after the label "inicio_src:" This label was inserted into the file "genesis_header.asm", because when compiling for Mega Drive / Genesis, we must put at the beginning of the ROM the Header containing the ROM data, as well as Sega's Trademark security check (all of this is done automatically in the file genesis_header.asm). However, if you do not use the genesis_header.asm file, you will need to insert the label "inicio_src:" manually to mark the beginning of your code.

 To define a point to which the program should jump when an exception occurs, just create a subroutine without parameters, with the same name referenced in the vector table.
 Example: to create a subroutine where the program should jump whenever a Level 7 Interruption occurs (Vertical Interruption in the specific case of Mega Drive / Genesis) we can use this code:

```VB
sub isr_07_vector()
'[...] 
end sub
```
  If the vectors are not specified in the code, they will always be inserted at the end of the source code, and interrupts are followed by the RTE instruction, while the other exception's and Traps converge to an Infinite Loop if they occur!

  The complete list of Vector Table:
| Name of Each Exception |
| -------------------- |
|isr_buserror|
|isr_addreserror|
|isr_illegalinstruction|
|isr_divisionbyzero|
|isr_chk|
|isr_trapv|
|isr_privilegeviolation|
|isr_Errortrap|
|isr_01_vector|
|isr_02_vector|
|isr_03_vector|
|isr_04_vector|
|isr_05_vector|
|isr_06_vector|
|isr_07_vector|
|trap_00_vector|
|trap_01_vector|
|trap_02_vector|
|trap_03_vector|
|trap_04_vector|
|trap_05_vector|
|trap_06_vector|
|trap_07_vector|
|trap_08_vector|
|trap_09_vector|
|trap_10_vector|
|trap_11_vector|
|trap_12_vector|
|trap_13_vector|
|trap_14_vector|
|trap_15_vector|






