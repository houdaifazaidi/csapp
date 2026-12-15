### **The compilation system**
hello.c -> **pre-processor** -> hello.i -> **compiler** -> hello.s -> **Assembler** -> hello.o (+ printf.o) -> **Linker** -> hello

### **Hardware organization of a system**
- _**Buses:**_ conduits that transfer *words* (fixed-size chunks of bytes) between the components.
- _**I/O devices:**_ the system's connection to the external world. They are connected to the the *I/O bus* by either a *controller* or an *adapter*. 
- _**Main memory:**_ 