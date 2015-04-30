# Source code directory structure and dependency tree
This page describes both the directory structure and code dependencies of Atomik's code. First comes a description of each folder and then a dependency tree in which each indentation level represents a dependency from the above folder.

## Directory structure
    |- neftis
        |- common -- common code for use on userland and kernel
        |- microkernel -- kernel code
        |- user -- kernel syscall interface
        |- serv -- microkernel servers providing various functionalities
        |- osabi -- translation layers for binaries designed for other OSs

## Code dependencies
    |- common
        |- user
        |   |- serv
        |   |- osabi
        |- microkernel

