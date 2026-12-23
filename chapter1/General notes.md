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
### **CPU operations**
- _**Load:**_ Copy a *byte* or a *word* from main memory into a register, *overwriting* the previous contents of the register.
- _**Store:**_ Copy a *byte* or a *word* from from a register to a location in main memory, *overwriting* the previous contents of that location.
- _**Operate:**_ Copy the contents of *two registers* to the *ALU*, perform an arithmetic operation and store the result in a register, *overwriting* the previous contents of that register.
- _**Jump:**_ Extract a *word* from the instruction itself and copy that word into the *program counter (PC)*, overwriting the previous value of the *PC*.
### **Cache Memory**
Cache memory is a memory in the processor. it can usually store less bytes (tens of thousands for L1 cache, and hundred of thousands to millions for L2 cache) than the main memory (billions of bytes), and more bytes than a register (few hundreds of bytes). It can be accessed faster than the main memory, but slower than a register.
### **The Operating System manages the Hardware**
The operating system is a software that manages the interactions between the application program and hardware. It has two primary purposes, (1) protecting the hardware from misuse by the application programs, (2) using the following abstractions (*files* -> I/O devices, *virtual memory* -> main memory and I/O devices, and *processes* -> processor, main memory, and I/O devices) to simplify manipulating complicated hardware devices.
### **Processes**
A *process* is an operating system's abstraction of a _**running program**_. Multiple processes can run concurrently at the same system, and this can be done by having the processor switch among them, which is performed by the operating system (*kernel*) through a mechanism called _**context switching**_.
### **Threads**
A *process* can contain multiple execution units called _**threads**_, they run in the *context* of the process, and they share the same code and global data.
### **Virtual Memory**
Virtual memory gives each *process* the illusion that it has exclusive use of the main memory.
### **Files**
A *file* is a sequence of bytes.
### **Amdahl's law**
The effectiveness of improving the performance of one part of a system. It states that effect of speeding up on part of a system on that overall system performance depends on both *how significant* this part was and *how much* it sped up.
Tnew = (1 − α)Told + (αTold)/k
Tnew = Told[(1 − α) + α/k]
From this, we can compute the speedup S = Told/Tnew as
S = 1 / [(1 − α) + α/k ]
### **Concurrency Vs Parallelism**

