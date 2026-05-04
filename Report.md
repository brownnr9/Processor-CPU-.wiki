# Processor / CPU on an FPGA

## What is this?
The goal of this project is to create the [Risc-V](https://riscv.org/) computer architecture on a FPGA. I used the [Altera DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836) board. The architecture must be able to execute a program.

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

## Benchmark 
See all of the benchmarks [here](https://github.com/brownnr9/Processor-CPU-/tree/main/Reference_Files/Benchmarks). This section will discuss my final benchmark- as it is the cumulation of the other 3. 
This program implements an exponent calculator method. The benchmark tests 
* Simple ALU instructions
* Memory instructions
* Branch and jump instructions 

C- code
```
int main(void)
{
	int base = 2;
	int power = 3;
	int num = 10;

	base = exp(base,power);
}


int exp(int base, int power)
{
	int output = base;
	power = power - 2;
	while(power >= 0)
	{
		output = base * base;
		power = power - 1;
	}
	return output;
}

// base = 8, power = 3, num = 10
```

This program is translated to assembly code before a compiler turns it into code the computer can understand. The assembly language I used is Risc-V and I used the compiler [Rars](https://github.com/thethirdone/rars). 
```
li s1, 500 		# start writing memory at address 500
li t0, 2 		#a=2
li t1, 3 		#b=3
li t2, 10 		#c=10

addi a0, t0, 0
addi a1, t1, 0
jal exp

addi t0, a0, 0 		# a = exp(a,b)

j end



# int square (int n) return n^2
exp:
	sw t0, 0(s1)
	sw t1, 1(s1)

	addi t0, a0, 0 		# temp = base
	addi a1, a1 -2
	exp_loop: 		#while(exp >=0) { base *= base; exp--;}
		mul a0, a0, t0
		addi a1, a1, -1
		bge a1, zero, exp_loop

	lw t1, 1(s1)
	lw t0, 0(s1)
	jr ra

end:
```

Finally Rars converts the assembly code into computer code.
```
BEGIN
    0   :   1f400493; 
    1   :   00200293;
    2   :   00300313;
    3   :   00a00393;
    4   :   00028513;
    5   :   00030593;
    6   :   00c000ef;
    7   :   00050293;
    8   :   02c0006f;
    9   :   0054a023;
    10  :   0064a0a3;
    11  :   00050293;
    12  :   ffe58593;
    13  :   02550533;
    14  :   fff58593;
    15  :   fe05dce3;
    16  :   0014a303;
    17  :   0004a283;
    18  :   00008067;
    
    [19..1023]  :   00000000;
END;
```

Results 
| Switches | Register | Binary | Decimal |
| ----- | ------ | ----- | ----- |
| 00000 | x5 |    0000000100  | 8 |
| 00001 | x6 |   0000000011  | 3 |
| 00010 | x7 |   0000001010  | 10 |
| 00011 | x8 |    0000000000  | 0 | 
<img width="600" height="672" alt="getsitecontrol__convert-video-to-gif__free (4)" src="https://github.com/user-attachments/assets/5c69f815-1281-44bd-93ac-231e8d662e36" />

