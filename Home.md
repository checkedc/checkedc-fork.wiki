# Overview

Checked C is an extension to C that adds checking to eliminate common low-level programming errors. C does not provide a way to guarantee that pointer and array accesses stay in bounds at run time. Checked C provides a way to guarantee that they do.   Detecting or preventing out-of-bounds memory accesses allows more secure and reliable programs to be written and improves programmer productivity.

# Status 

Checked C is an open-source project that is under active development.  We are hard at work implementing the Checked C specification in a [fork](http://github.com/microsoft/checkedc-clang) of the clang/LLVM compiler.  

Our initial implementation goal is to have enough of Checked C implemented that it can be used in practice on real-world code bases. We expect to reach that goal by the end of 2017.  We will have dynamic bounds checking. checked scopes, and bounds-safe interfaces fully implemented by then.  For high-level status of the compiler implementation, see the Checked C clang [status page](https://github.com/Microsoft/checkedc-clang/wiki/Implementation-roadmap-and-status).   The step after that will be to check that bounds declarations for pointers are correct (arrays have fixed size in C, so there is no additional static checking needed for them).

For detailed status, see [here](https://github.com/Microsoft/checkedc/wiki/Detailed-status).

# Participants

Checked C is an open-source project - anyone with the time and interest can participate.  Researchers from Microsoft, the University of Maryland, the University of Washington, and Samsung have worked on the language design and implementation have been working on the language design and implementation.

# Quick overview

Here is a brief summary of some key features of Checked C.  For more details, see the [language specification](https://github.com/Microsoft/checkedc/releases).

## New types

## Checked scopes

## Bounds-safe interfaces

# Sample code

If you want to see what Checked C programs look like in practice, we have converted most of the [Olden](https://github.com/Microsoft/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Olden) and [PtrDist](https://github.com/Microsoft/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Ptrdist) benchmarks to Checked C. Click on the links to browse the code.