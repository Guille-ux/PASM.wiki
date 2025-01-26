# How the Asembler Works
- the asembler isn't very complex, for this reason i have shorted a few instructions (LOAD → LOA, STORE → STR)
- more things....
## SINTAX

### Instructions
- Jump Group
    - JMP jumps always
    - JQT jumps only if the register is equal to 0 (register is the register you choose)
    - JNT jumps only if is not 0
    - JGT only if is greater than 0
    - JLT if is minus than 0
- Registers copy/paste operations
    - MOV copy data to a reg
- For Maths
    - ADD add number
    - SUB substract number
    - MUL multiplicate number
    - DIV divide number
- Ram Access
    - STR Store data in the ram
    - LOA Load data from the ram to one var
### General Sintax for greater part of instructions

- INSTRUCTION REG REG/NUM REG/NUMBER
    - in  the third word, (reg/num)

### Use of RAM instructions Interrupts and Jumps (mov instructions and maths are less confusing)
- RAM INSTRUCTIONS
    - STR (STORE DATA) → for store the register ax at a position pointed to by the register bx in VASM we write "STR BX REG AX" so the second operand (bx) is the register who points to the RAM position and the fourth operand says the register with the data to store.
    - LOA (LOAD DATA) → for load the ram position pointed to by the register ax at the register bx we write "LOA BX REG AX" so the second operand bx says in wich register the data is stored and the last operand (ax) is the register who point to the ram position.
- JUMPS 