# Welcome

Welcome to the Wiki for Checked C!  This Wiki is current and actively maintained as of
2023.  Checked C is an opt-in extension  to C that adds bound checkng and type safety.
This helps programmers write more secureand reiable systems code.  This Wiki contains an overview
of the Checked C extension and how to use it, along with suggestions for converting existing C code to Checked C.

# The Checked C extension

- For a quick description of the extension, see the
[Extension Overview](https://github.com/secure-sw-dev/checkedc/wiki/Extension-overview).
- For a detailed description, see the PDF of the
[specification](https://github.com/secure-sw-dev/checkedc/releases).


# Example code

- For some simple code, see the
[samples directory](https://github.com/secure-sw-dev/checkedc/tree/master/samples).
- For some more complicated examples, see our Checked C translations of the
[Olden](https://github.com/secure-sw-dev/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Olden)
and [PtrDist](https://github.com/secure-sw-dev/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Ptrdist)
benchmarks.
- To see some real-world C code that has been converted to Checked C, see
  - The Checked C [fork](https://github.com/Microsoft/checkedc-parson) of the  [parson](https://github.com/kgabis/parson/) JSon parser.
  - The Checked C [branch](https://github.com/Microsoft/RIoT/tree/checkedc-translation) of the Microsoft Research Robust Internet of Things (RIoT) [project](https://github.com/Microsoft/RIoT).  In this branch, the cryptography code has been converted to use Checked C.

  -For some in-progress conversions to Checked C, seeon converting the following code bases to Checked C:
  1. [Vsftpd](https://github.com/plum-umd/checkedc-eval-vsftpd) (re-port branch)
  2. [Lua](https://github.com/Isweet/checkedc-lua) (checkedc-port branch)
  3. The Checked C [fork](https://github.com/microsoft/checkedc-musl) of the [musl](https://git.musl-libc.org/cgit/musl) C library.
  4. The Checked C [fork](https://github.com/microsoft/checkedc-libc-test) of [libc-test](https://repo.or.cz/w/libc-test.git). Used to test the conversion of musl to Checked C.

# Compiler

To use Checked C, currently you need to build your own copy of the compiler.  Directions are
[here](https://github.com/secure-sw-dev/checkedc-llvm-project/blob/master/clang/docs/checkedc/Setup-and-Build.md).


# Participating

Checked C is an open-source research project.  Anyone with time or interest
can participate.  Trying out Checked C, reporting bugs, and  giving us feedback is helpful.
There are other ways to [contribute](https://github.com/secure-sw-dev/checkedc/blob/master/CONTRIBUTING.md) too.
