# Processor / CPU on an FPGA

## What is this?
The goal of this project is to create the [Risc-V](https://riscv.org/) computer architecture on a FPGA. I used the [Altera DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836) board. The architecture must be able to execute a program.

### [Click to skip to the demonstration](https://github.com/brownnr9/Processor-CPU-/wiki/Report#benchmarks)

### Known issues
N/A (as of 5/2/2026)

#### TODO
* Use the 7 segment displays to show register values
* Add lock and unlock instructions for parallel processing 

## Background Info
### Computer Architecture and Instruction Set Architecture (ISA)
Computer architecture is how each component (ALU, memory, registers, etc.) are designed and connected. It includes an Instruction set architecture (ISA)- witch defines the instructions software will use to control the system. 

### FPGA
A Field-Programmable Gate Array (FPGA) is a reprogrammable integrated circuit. The circuit is designed using hardware description language (HDL).
![image of a FPGA](https://www.intel.com/content/dam/developer/articles/technical/fpga-academic-boards/terasic-de1-soc-kit-rwd.png)


## Design
To create an operating computer architecture I modeled the Risc-V architecture and implemented the [Tiny Risc-V ISA](https://www.csl.cornell.edu/courses/ece6745/handouts/ece6745-tinyrv-isa.txt).

## Sub architectures
### ALU 
Responsible for calculating arithmetic and logical operations.  
<img width="598" height="356" alt="Blank diagram" src="https://github.com/user-attachments/assets/2a4c0de8-33c2-4c35-866b-11e7e29af925" />


### Memory
Random access memory (RAM) is responsible for holding the instructions and storing data. In this design the memory requires 2 cycles to fetch the data after an address is input. This design's memory can hold 1024 words, each 32-bits.  
<img width="604" height="347" alt="Blank diagram (1)" src="https://github.com/user-attachments/assets/fd1a0d54-fcae-41cf-8df5-83e1d14acb67" />

### Registers
Registers are responsible for storing data that is immediately accessed. Registers are single cycle access but are limited because they are more expensive to fabricate then memory. This design has 32 32-bit registers.  
<img width="585" height="346" alt="Blank diagram (3)" src="https://github.com/user-attachments/assets/fddd1d31-c3ab-4337-8de2-f290dc858480" />



## Control Unit
The control unit is the central part of the processor. It is responsible for connecting the sub architectures. In this design it is implemented as a finite state machine (FSM). The states are
* Fetch
* Decode
* Execute
* Write Back

### Fetch
The fetch state gets the next instruction out of the memory. The address of the instruction, held in the program counter (PC), is passed into the memory module.  
NOTE: Since the memory requires 2-cycles I included a wait cycle after fetch

### Decode
The decode state identifies the instruction using the opcode (the first 7 bits of the instruction). Most instructions also use a 3 bit function code and some use an extra 7 bit function code on top of that. 
* Sets the alu control signal
* Identifies addresses of destination register, and input registers
* Identifies memory address if a memory instruction is called

### Execute
The execute state does the task identified in the decode state. For most instructions that means feeding the alu the control signal and a combination of register values and constants into the alu module. 

### Write Back
The write back state writes the result of the instruction to the destination (register or memory location). Then it increments the PC to the next instruction's memory address. 

## Result
The result is a functional central processing unit (CPU) that can execute programs. Instructions are entered into Memory.mif in hexadecimal form
### Example .mif file
```
WIDTH=32;
DEPTH=1024;

ADDRESS_RADIX=UNS;
DATA_RADIX=HEX;

CONTENT
BEGIN
    0   :   1f400493;
    1   :   00200293;
    
    [2..1023]  :   00000000;
END;
``` 
Registers x5, x6, x7, and x8 can be viewed on the built in LEDs using the built in switches to change between. The LEDs show the bottom 10 bits of the data stored in the register.
| Switches | Register |
| ----- | ------ |
| 00000 |   x5  |
| 00001 |   x6  |
| 00010 |   x7  |
| 00011 |   x8  |

## Benchmarks
See all of the benchmarks [here](https://github.com/brownnr9/Processor-CPU-/tree/main/Reference_Files/Benchmarks)

### Function Benchmark
This program implements an exponent calculator method. The benchmark tests 
* Simple ALU instructions
* Memory instructions
* Branch and jump instructions 

C- code
```
int base = 2;
int power = 3;

// Main execution
int result = exp(base, power);

// Exponent function
int exp(int base, int power)
{
    int output = 1;         // Start at 1
    while(power != 0)       // Loop until power reaches 0
    {
        output = output * base;
        power = power - 1;
    }
    return output;
}
```

This program is translated to assembly code before a compiler turns it into code the computer can understand. The assembly language I used is Risc-V and I used the compiler [Rars](https://github.com/thethirdone/rars). 
```
addi t1, x0, 2        # x6 = 2   (base)
addi t2, x0, 3        # x7 = 3   (exp)

jal  x0, EXP_FUNC     # jump to exponent function

HALT:
jal  x0, HALT         # infinite loop / halt


# EXPONENT FUNCTION
EXP_FUNC:
addi t0, x0, 1        # x5 = 1   (result)
addi x9, x0, 0        # x9 = 0   (counter)

LOOP:
beq  x9, t2, DONE     # if counter == exp, finish

mul  t0, t0, t1       # result *= base

addi x9, x9, 1        # counter++

jal  x0, LOOP         # repeat loop

DONE:
jal  x0, HALT         # hardcoded return

```

Finally Rars converts the assembly code into computer code.
```
BEGIN
-- MAIN PROGRAM --
0 : 00200313;     -- addi x6, x0, 2 
1 : 00300393;     -- addi x7, x0, 3 
2 : 0200006F;     -- jal x0, 32     
3 : 0000006F;     -- jal x0, 0       

-- EXPONENT FUNCTION (Located at Index 10) --
10 : 00100293;    -- addi x5, x0, 1   
11 : 00000493;    -- addi x9, x0, 0   
12 : 00748863;    -- beq x9, x7, 16   
13 : 026282B3;    -- mul x5, x5, x6    
14 : 00148493;    -- addi x9, x9, 1    
15 : FF5FF06F;    -- jal x0, -12       
16 : FE5FF06F;    -- jal x0, -28        
END;
    
    [20..1023]  :   00000000;
END;
```

Results 
| Switches | Register | Binary | Decimal |
| ----- | ------ | ----- | ----- |
| 00000 | x5 |    0000000100  | 8 |
| 00001 | x6 |   0000000010  | 2 |
| 00010 | x7 |   0000000011  | 3 |
| 00011 | x8 |    0000000000  | 0 | 


https://github.com/user-attachments/assets/f80d82af-1cfa-4193-914a-3c9c24215bc8



### All Registers + All Memory Benchmark
This benchmark tests every register and activates every memory location

C- code
```
int main() {
    int memory[1024] = {0}; 

    // ==========================================
    // PHASE 1: INITIALIZE REGISTERS
    // ==========================================
    int ra = 1,  sp = 2,  gp = 3,  tp = 4,  t0 = 5,  t1 = 6,  t2 = 7;
    int s0 = 8,  s1 = 9,  a0 = 10, a1 = 11, a2 = 12, a3 = 13, a4 = 14;
    int a5 = 15, a6 = 16, a7 = 17, s2 = 18, s3 = 19, s4 = 20, s5 = 21;
    int s6 = 22, s7 = 23, s8 = 24, s9 = 25, s10 = 26, s11 = 27, t3 = 28;
    int t4 = 29, t5 = 30, t6 = 31;

    // ==========================================
    // PHASE 2: SUM ALL REGISTERS INTO t0 (x5)
    // ==========================================
    t0 = zero;
    t0 += 5; // Adding original "x5" value back in
    
    t0 = t0 + ra + sp + gp + tp + t1 + t2 + s0 + s1 + a0 + a1 + a2 + a3 + 
         a4 + a5 + a6 + a7 + s2 + s3 + s4 + s5 + s6 + s7 + s8 + s9 + 
         s10 + s11 + t3 + t4 + t5 + t6;
    
    // Final t0 (x5) value: 496 (0x1F0)

    // ==========================================
    // PHASE 3: MEMORY WRITE LOOP
    // ==========================================
    s1 = 100; // Pointer/Data
    a0 = 1024; // Limit is now 1024

    while (s1 < a0) {
        memory[s1] = s1; // Store value into address
        s1++;
    }

    // ==========================================
    // PHASE 4: VERIFY MEMORY
    // ==========================================
    a1 = 100;         // Address pointer
    t1 = memory[a1];  // Load into t1 (x6) -> Expected: 100

    a1 = 500;         // Address pointer
    t2 = memory[a1];  // Load into t2 (x7) -> Expected: 500

    a1 = 1023;        // Address pointer
    s0 = memory[a1];  // Load into s0 (x8) -> Expected: 1023
}
```
Assembly
```
# ==========================================
# PHASE 1: INITIALIZE ALL 31 REGISTERS
# ==========================================
    addi ra, zero, 1
    addi sp, zero, 2
    addi gp, zero, 3
    addi tp, zero, 4
    addi t0, zero, 5
    addi t1, zero, 6
    addi t2, zero, 7
    addi s0, zero, 8
    addi s1, zero, 9
    addi a0, zero, 10
    addi a1, zero, 11
    addi a2, zero, 12
    addi a3, zero, 13
    addi a4, zero, 14
    addi a5, zero, 15
    addi a6, zero, 16
    addi a7, zero, 17
    addi s2, zero, 18
    addi s3, zero, 19
    addi s4, zero, 20
    addi s5, zero, 21
    addi s6, zero, 22
    addi s7, zero, 23
    addi s8, zero, 24
    addi s9, zero, 25
    addi s10, zero, 26
    addi s11, zero, 27
    addi t3, zero, 28
    addi t4, zero, 29
    addi t5, zero, 30
    addi t6, zero, 31

# ==========================================
# PHASE 2: SUM ALL REGISTERS INTO t0 (x5)
# ==========================================
    addi t0, zero, 0      # Clear t0
    addi t0, t0, 5      # Add original t0 value back in
    add t0, t0, ra
    add t0, t0, sp
    add t0, t0, gp
    add t0, t0, tp
    # (Skip t0)
    add t0, t0, t1
    add t0, t0, t2
    add t0, t0, s0
    add t0, t0, s1
    add t0, t0, a0
    add t0, t0, a1
    add t0, t0, a2
    add t0, t0, a3
    add t0, t0, a4
    add t0, t0, a5
    add t0, t0, a6
    add t0, t0, a7
    add t0, t0, s2
    add t0, t0, s3
    add t0, t0, s4
    add t0, t0, s5
    add t0, t0, s6
    add t0, t0, s7
    add t0, t0, s8
    add t0, t0, s9
    add t0, t0, s10
    add t0, t0, s11
    add t0, t0, t3
    add t0, t0, t4
    add t0, t0, t5
    add t0, t0, t6     # t0 now equals 496	10'b0111110000

# ==========================================
# PHASE 3: MEMORY WRITE LOOP (Address 100 to 1023)
# ==========================================
    addi s1, zero, 100    # s1 = Start address and data value
    addi a0, zero, 1024   # a0 = Loop limit (stop AT 1023)

loop:
    sw s1, 0(s1)        # mem[s1] = s1
    addi s1, s1, 1      # Increment pointer / data by 1 word
    blt s1, a0, loop   # Branch to 'loop' if s1 < 1024

# ==========================================
# PHASE 4: VERIFY MEMORY
# ==========================================
    addi a1, zero, 100   # Set address pointer to 100
    lw t1, 0(a1)       # Load mem[100] into t1 (x6)	10'b0001100100

    addi a1, zero, 500   # Set address pointer to 500 (Middle value)
    lw t2, 0(a1)       # Load mem[500] into t2 (x7)	10'b0111110100

    addi a1, zero, 1023   # Set address pointer to 1023 (Last value)
    lw s0, 0(a1)       # Load mem[1023] into s0 (x8)	10'b1111111111
```
Computer code
```
CONTENT BEGIN
-- ==========================================
-- PHASE 1: INITIALIZE ALL 31 REGISTERS
-- ==========================================
0  : 00100093; -- ADDI x1, x0, 1
1  : 00200113; -- ADDI x2, x0, 2
2  : 00300193; -- ADDI x3, x0, 3
3  : 00400213; -- ADDI x4, x0, 4
4  : 00500293; -- ADDI x5, x0, 5
5  : 00600313; -- ADDI x6, x0, 6
6  : 00700393; -- ADDI x7, x0, 7
7  : 00800413; -- ADDI x8, x0, 8
8  : 00900493; -- ADDI x9, x0, 9
9  : 00A00513; -- ADDI x10, x0, 10
10 : 00B00593; -- ADDI x11, x0, 11
11 : 00C00613; -- ADDI x12, x0, 12
12 : 00D00693; -- ADDI x13, x0, 13
13 : 00E00713; -- ADDI x14, x0, 14
14 : 00F00793; -- ADDI x15, x0, 15
15 : 01000813; -- ADDI x16, x0, 16
16 : 01100893; -- ADDI x17, x0, 17
17 : 01200913; -- ADDI x18, x0, 18
18 : 01300993; -- ADDI x19, x0, 19
19 : 01400A13; -- ADDI x20, x0, 20
20 : 01500A93; -- ADDI x21, x0, 21
21 : 01600B13; -- ADDI x22, x0, 22
22 : 01700B93; -- ADDI x23, x0, 23
23 : 01800C13; -- ADDI x24, x0, 24
24 : 01900C93; -- ADDI x25, x0, 25
25 : 01A00D13; -- ADDI x26, x0, 26
26 : 01B00D93; -- ADDI x27, x0, 27
27 : 01C00E13; -- ADDI x28, x0, 28
28 : 01D00E93; -- ADDI x29, x0, 29
29 : 01E00F13; -- ADDI x30, x0, 30
30 : 01F00F93; -- ADDI x31, x0, 31

-- ==========================================
-- PHASE 2: SUM ALL REGISTERS INTO x5
-- ==========================================
31 : 00000293; -- ADDI x5, x0, 0   (Clear x5 so we can use it as an accumulator)
32 : 00528293; -- ADDI x5, x5, 5   (Add 5 back into x5 to include it in the sum)
33 : 001282B3; -- ADD x5, x5, x1
34 : 002282B3; -- ADD x5, x5, x2
35 : 003282B3; -- ADD x5, x5, x3
36 : 004282B3; -- ADD x5, x5, x4
-- (Skip adding x5, since we manually added 5 above)
37 : 006282B3; -- ADD x5, x5, x6
38 : 007282B3; -- ADD x5, x5, x7
39 : 008282B3; -- ADD x5, x5, x8
40 : 009282B3; -- ADD x5, x5, x9
41 : 00A282B3; -- ADD x5, x5, x10
42 : 00B282B3; -- ADD x5, x5, x11
43 : 00C282B3; -- ADD x5, x5, x12
44 : 00D282B3; -- ADD x5, x5, x13
45 : 00E282B3; -- ADD x5, x5, x14
46 : 00F282B3; -- ADD x5, x5, x15
47 : 010282B3; -- ADD x5, x5, x16
48 : 011282B3; -- ADD x5, x5, x17
49 : 012282B3; -- ADD x5, x5, x18
50 : 013282B3; -- ADD x5, x5, x19
51 : 014282B3; -- ADD x5, x5, x20
52 : 015282B3; -- ADD x5, x5, x21
53 : 016282B3; -- ADD x5, x5, x22
54 : 017282B3; -- ADD x5, x5, x23
55 : 018282B3; -- ADD x5, x5, x24
56 : 019282B3; -- ADD x5, x5, x25
57 : 01A282B3; -- ADD x5, x5, x26
58 : 01B282B3; -- ADD x5, x5, x27
59 : 01C282B3; -- ADD x5, x5, x28
60 : 01D282B3; -- ADD x5, x5, x29
61 : 01E282B3; -- ADD x5, x5, x30
62 : 01F282B3; -- ADD x5, x5, x31  (x5 NOW EQUALS 496 or 0x1F0)

-- ==========================================
-- PHASE 3: MEMORY WRITE LOOP (Address 100 to 120)
-- ==========================================
63 : 06400493; -- ADDI x9, x0, 100  (x9 = Pointer/Data, starts at 100)
64 : 40000513; -- ADDI x10, x0, 1024 (x10 = End limit, 1024)
65 : 0094A023; -- SW x9, 0(x9)      (Store value x9 into memory address x9)
66 : 00148493; -- ADDI x9, x9, 1    (Increment pointer/data)
67 : FEA4CCE3; -- BLT x9, x10, -8   (Loop back to instruction 65 if x9 < 1024)

-- ==========================================
-- PHASE 4: VERIFY MEMORY BY LOADING TO x6, x7, x8
-- ==========================================
-- Load the first written value (100) into x6
68 : 06400593; -- ADDI x11, x0, 100 (Address pointer = 100)
69 : 0005A303; -- LW x6, 0(x11)     (x6 NOW EQUALS 100 / 0x64)

-- Load a middle written value (500) into x7
70 : 1F400593; -- ADDI x11, x0, 500 (Address pointer = 500)
71 : 0005A383; -- LW x7, 0(x11)     (x7 NOW EQUALS 500 / 0x1F4)

-- Load the last written value (1023) into x8
72 : 3FF00593; -- ADDI x11, x0, 1023 (Address pointer = 1023)
73 : 0005A403; -- LW x8, 0(x11)     (x8 NOW EQUALS 1023 / 0x3FF)

-- ==========================================
-- PHASE 5: HALT
-- ==========================================
74 : 00000000; -- FSM jumps to STOP state

-- Fill the rest of the memory with 0s
[75..1023] : 00000000;
END;
```
Results 
| Switches | Register | Binary | Decimal |
| ----- | ------ | ----- | ----- |
| 00000 | x5 |    0111110000  | 496 |
| 00001 | x6 |   0001100100  | 100 |
| 00010 | x7 |   0111110100 | 500 |
| 00011 | x8 |    1111111111  | 1023 | 

https://github.com/user-attachments/assets/da115f5e-7c97-4398-91c7-132259899576



