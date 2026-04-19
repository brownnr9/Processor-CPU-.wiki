### Objective
The objective of this project is to build a computer architecture on a Field-Programmable Gate Array (FPGA). It will execute using the [Tiny RISC-V Instruction Set Architecture (ISA)](https://www.csl.cornell.edu/courses/ece6745/handouts/ece6745-tinyrv-isa.txt). The finished project will be a programable Central Processing Unit (CPU) that executes a variety of instructions.

### Features
+ Included
    * 32 single cycle registers
    * 2052 word memory
    * 32 bit words

#### Instruction types


> Register-Register Arithmetic Instructions  
Register-Immediate Arithmetic Instructions  
Memory Instructions  
Unconditional Jump Instructions  
Conditional Branch Instructions  

+ Not Included
> Control/Status Register Instructions

### Development plans
The things I need to learn and utilize are the following:
* Architecture of RISC-V
* Format of the Tiny RISC-V instructions
* Built in memory on Quartus

1. Implement the built in memory and instantiate it in the top level
2. Build and instantiate single cycle registers in the top level
3. Build and instantiate combinational ALU in the top level
4. Build the Finite State Machine (FSM)
5. Implement the fetch state
6. Implement decode state for Register-Register Arithmetic Instructions
7. Implement execute state for Register-Register Arithmetic Instructions
8. Implement write-back state for Register-Register Arithmetic Instructions
9. Repeat 6-8 for all instruction types
