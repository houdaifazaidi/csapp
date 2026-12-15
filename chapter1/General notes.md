### **The compilation system**
hello.c -> **pre-processor** -> hello.i -> **compiler** -> hello.s -> **Assembler** -> hello.o (+ printf.o) -> **Linker** -> hello
### **Hardware organization of a system**
- _**Buses:**_ conduits that transfer *words* (fixed-size chunks of bytes) between the components.
- _**I/O devices:**_ the system's connection to the external world. They are connected to the the *I/O bus* by either a *controller* or an *adapter*. 
- _**Main memory:**_ a temporary storage device that holds both a *program* and the *data it manipulates* while the *processor is executing* the program.
- _**Processor (CPU):**_ the engine that *executes* the instructions stored in main memory.
- _**Program Counter (PC):**_ a word-sized storage device (register), it contains the address of some machine-language instruction in *main memory*.
- _**Register File:**_ a storage device that consists of a collection of word-size registers, each with its own unique name.
- _**arithmetic logic unit (ALU):**_ computes *new* data and address values.
### **CPU operations:**
- _**Load:**_ Copy a *byte* or a *word* from main memory into a register, *overwriting* the previous contents of the register.
- _**Store:**_ Copy a *byte* or a *word* from from a register to a location in main memory, *overwriting* the previous contents of that location.
- _**Operate:**_ Copy the contents of *two registers* to the *ALU*, perform an arithmetic operation and store the result in a register, *overwriting* the previous contents of that register.
- _**Jump:**_ Extract a *word* from the instruction itself and copy that word into the *program counter (PC)*, overwriting the previous value of the *PC*.