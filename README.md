# exchange-the-contents-of-two-memory-blocks
 # Aim
To exchange the contents of two memory blocks of equal length in assembly language program.
# Apparatus required
Personal computer with MASM software.
# Algorithm
1. Initialize the register AX with 5000H and load it into the DS and ES segments to set up
memory for data operations.
2. Clear the direction flag using CLD to ensure string instructions increment memory addresses.
3. Set the source index SI to 1000H, the destination index DI to 3000H, and the counter CX to 10.
4. Execute REP MOVSB to copy 10 bytes from the source to the destination memory.
5. Set the source index SI to 2000H, the destination index DI to 1000H, and the counter CX to 10.
6. Execute REP MOVSB to copy the next 10 bytes from the source to the destination memory.
7. Set the source index SI to 3000H, the destination index DI to 2000H, and the counter CX to 10,
then execute REP MOVSB to copy the final 10-byte block.
8. Execute INT 3H to terminate the program and signal the end of execution.
 # Program
 ```
 CODE SEGMENT
ASSUME CS: CODE
START: MOV AX, 5000H
MOV DS, AX
MOV ES, AX
CLD
MOV SI, 1000H
MOV DI, 3000H
MOV CX, 10
REP
MOVSB
MOV SI, 2000H
MOV DI, 1000H
MOV CX, 10
REP
MOVSB
MOV SI, 3000H
MOV DI, 2000H
MOV CX, 10
REP MOVSB
INT 3H
CODE ENDS
END START
```
# Output
(a) Data in the memory before exchanging the data
![WhatsApp Image 2025-10-24 at 20 48 49_b8f628e7](https://github.com/user-attachments/assets/21302925-3044-45e1-947b-50fd399f59c5)

(b) Data in the memory after exchanging the data
![WhatsApp Image 2025-10-24 at 20 48 49_1e8f20a9](https://github.com/user-attachments/assets/e0abf65d-69ad-4708-854e-6276ac39031e)

# Result
Thus, the contents of two memory blocks of equal length is exchanged successfully.
