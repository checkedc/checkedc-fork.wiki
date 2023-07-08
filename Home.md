# Welcome

Welcome to the Wiki for Checked C!  This Wiki is current and actively maintained as of
July 2023.

# The Checked C extension

 Checked C is an opt-in extension to C that adds bound checkng and type safety.
This helps programmers write more secure and reiable code.  This Wiki contains:
- An [overview](https://github.com/checkedc/checkedc/wiki/Checked-C-overview)
of the Checked C extension and how to use it.  
- [Suggestions](https://github.com/checkedc/checkedc/wiki/C-Conversion-Tips) for converting existing C code to Checked C.

A detailed specification is [here](https://github.com/checkedc/checkedc/releases).

# Example code

- For some simple code, see the
[samples directory](https://github.com/checkedc/checkedc/tree/master/samples).
- For some more complicated examples, see our Checked C translations of the
[Olden](https://github.com/checkedc/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Olden)
and [PtrDist](https://github.com/checkedc/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Ptrdist)
benchmarks.
- To see some real-world C code that has been converted to Checked C, see
  - The Checked C [fork](https://github.com/Microsoft/checkedc-parson) of the  [parson](https://github.com/kgabis/parson/) JSon parser.
  - The Checked C [branch](https://github.com/Microsoft/RIoT/tree/checkedc-translation) of the Microsoft Research Robust Internet of Things (RIoT) [project](https://github.com/Microsoft/RIoT).  In this branch, the cryptography code has been converted to use Checked C.

  -For some in-progress conversions to Checked C, see the conversions of one of the following code bases to Checked C:
  1. [Vsftpd](https://github.com/plum-umd/checkedc-eval-vsftpd) (re-port branch)
  2. [Lua](https://github.com/Isweet/checkedc-lua) (checkedc-port branch)
  3. The Checked C [fork](https://github.com/microsoft/checkedc-musl) of the [musl](https://git.musl-libc.org/cgit/musl) C library.
  4. The Checked C [fork](https://github.com/microsoft/checkedc-libc-test) of [libc-test](https://repo.or.cz/w/libc-test.git). Used to test the conversion of musl to Checked C.

# Compiler

To use Checked C, currently you need to build your own copy of the compiler.  Directions are
[here](https://github.com/checkedc/checkedc-llvm-project/blob/master/clang/docs/checkedc/Setup-and-Build.md).


# Participating

Checked C is an open-source research project.  Anyone with time or interest
can participate.  Trying out Checked C, reporting bugs, and  giving us feedback is helpful.
There are other ways to [contribute](https://github.com/checkedc/checkedc/blob/master/CONTRIBUTING.md) too.
