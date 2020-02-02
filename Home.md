# RoodBoi Wiki Main Page
RoodBoi is a compact, portable open source GameBoy Color emulator written in C++11 and SFML. 

The purpose of this wiki is to collect and present RoodBoi’s software design documentation.

# Software Architecture
RoodBoi consists of a set of modules, each of which defines a model of a particular function of the GameBoy system. The primary modules are CPU, Memory, Graphics, and Sound.

Main is a special module that manages the execution of the other simulation modules. It is the primary entry point for the program.

Functional logic can be further encapsulated into sub-modules (or components) within a given module.

## Modules
* Main
* CPU
* Memory
* Graphics
* Sound