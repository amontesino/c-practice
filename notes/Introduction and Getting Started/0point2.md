# 0.2 - Introduction to programs and programming languages

A **computer program** is a sequence of instructions that directs a computer to perform certain actions in a specified order. Computer programs are typically written in a **programming language**, which is a language designed to facilitate the writing of instructions for computers. 

When a computer performs actions described by instructions in a program, we say it is **running** or **executing** the program. That typically requires the user to **launch** the program.

Programs are executed on **hardware**, notably including

- A CPU (central processing unit, often called “the brain” of the PC), which actually executes the instructions.
- Memory, where programs are loaded prior to execution
- Interactive devices (monitor, mouse and keyboard etc)
- Storage (hard drive/ssd)

**Software** in contrast refers to programs on a system that are executed on hardware.

**Platform** refers to compatible set of hardware and software providing an environment for software (OS, browser)

Modifying a program to run on a different platform is called **porting**. 

## Machine Language

A computer's CPU cannot understand C++ because it only understands instructions in **machine language** or machine code. THe set of all possible machine langauges a CPU can understand is called an **instruction set.**

Instructions are written in **binary digits** or zeroes and ones. They are also called bits.

## Assembly Languages

Machine language instructions are ideal for a CPU, but are difficult for humans to understand. Since programs are written and maintained by humans, it makes sense that programming langauges should be desgined with human needs in mind.

An **assembly language** or just assembly for short, functions as a human-readable machine lagnauge. An example of this is ```mov al, 0x61```.

The program that translates machine to assembly for the CPU's understanding is called the **assembler.**

## Introduction to low-level lagnauges

Machine/assembly are considered low-level, as they provide minimal abstraction from the architecture of the machine.

Low-level languages have a # of notable downsides:
- Not portable.
- Requires detailed knowledge of architecture.
- Low-level programs are hard to understand
- Only provides primitive capabilities

## Introduction to high-level languages.

the same instruction as the example above in C/C++ is: ```a = 97```.

a **compiler** is a program that reads the source code of one language and translates it into another language. for example, a C++ compiler translates C++ source code into machine code.

![Simplified representation of the compiling process](Compiling-min-1.png)

An **interpreter** is a program that directly executes the instructions in the source code without requiring them to be compiled first. Interpreters tend to be more flexible than compilers, but are less efficient when running programs because the interpreting process needs to be done every time the program is run.

![Simplified representation of the interpretation process](Interpreting-min.png)

## Benefits of high-level languages

High level languages are named as such because they provide a high level of abstraction from the underlying architecture.

consider ```a= 97.```. this instruction lets us store 97 somewhere in the memory without needing to know exactly where it will be placed or what specific instruction is needed by the CPU. nothing is platform-specific about this instruction.