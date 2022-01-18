# Welcome

Welcome to the Wiki for the Secure Software Development Project (SSDP) fork of Checked C.
We have created the SSDP fork to continue development of Checked C.  Checked C originally
started as a project at Micosoft Research. Micorosft stopped its work on Checked C
in Septmeber, 2021.  A group of us want to continue further development.

The goal of the SSDP fork of Checked C is
to improve system programming by making fundamental improvements to C, the most
widely-used system programming language.  C was invented more than 40 years ago and
at the time, it was a big step up over assembly code.   As a community, we've learned a lot since
then.  There is a great opportunity to make improvements that would benefit overall computer 
security, given howw C is widely used.

# The Checked C extension

Checked C adds checking to C to prevent or detect common low-level programming errors.
Checked C provides a way for programmers to check that pointer and array accesses stay in bounds at run time.
It also checks for memory accesses via null pointers.  We plan to add more checking, including
checking for pointer arithmetic involving null pointers, pointer arithmetic overflow,
and checking casts.
- For a quick description of the extension, see the
[Extension Overview](https://github.com/secure-sw-dev/checkedc/wiki/Extension-overview).
- For a detailed description, see the PDF of the
[specification](https://github.com/secure-sw-dev/checkedc/releases).

# Status

You can
[build](https://github.com/secure-sw-dev/checkedc-llvm-project/blob/master/clang/docs/checkedc/Setup-and-Build.md)
your own copy of the compiler.
The implementation is not complete, but it is far enough along that you can try out Checked C
[now](https://github.com/secure-sw-dev/checkedc-llvm-project/releases).

A description of the extension features that we are implementing is
[here](https://github.com/secure-sw-dev/checkedc-llvm-project/wiki/Implementation-roadmap-and-status#language-subset).
The implementation status is 
[here](https://github.com/secure-sw-dev/checkedc-llvm-project/wiki/Implementation-roadmap-and-status#status).

# Example code

- For some simple code, see the
[samples directory](https://github.com/secure-sw-dev/checkedc/tree/master/samples).
- For some more complicated examples, see our Checked C translations of the
[Olden](https://github.com/secure-sw-dev/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Olden)
and [PtrDist](https://github.com/secure-sw-dev/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Ptrdist)
benchmarks.
- To see some real-world C code that has been converted to Checked C, see
  - The Checked C [fork](https://github.com/Microsoft/checkedc-parson) of the  [parson](https://github.com/kgabis/parson/) JSon parser.
  - The Checked C [branch](https://github.com/Microsoft/RIoT/tree/checkedc-translation) of the Microsoft Research Robust    Internet of Things (RIoT) [project](https://github.com/Microsoft/RIoT).  In this branch, the cryptography code has been converted to use Checked C.

  -For some in-progress conversions to Checked C, seeon converting the following code bases to Checked C:
  1. [Vsftpd](https://github.com/plum-umd/checkedc-eval-vsftpd) (re-port branch)
  2. [Lua](https://github.com/Isweet/checkedc-lua) (checkedc-port branch)
  3. The Checked C [fork](https://github.com/microsoft/checkedc-musl) of the [musl](https://git.musl-libc.org/cgit/musl) C library.
  4. The Checked C [fork](https://github.com/microsoft/checkedc-libc-test) of [libc-test](https://repo.or.cz/w/libc-test.git). Used to test the conversion of musl to Checked C.

 


# Participating

Checked C is an open-source project.  Anyone with time or interest can participate.
We're happy to have the help!  Just trying out Checked C, reporting bugs, and 
giving us feedback is helpful.  There are other ways to [contribute](https://github.com/secure-sw-dev/checkedc/blob/master/CONTRIBUTING.md) too.

People from Microsoft, the University of Maryland, the University of Washington, and Samsung have
been participating in the project.   Some folks are [experimenting](https://github.com/beduino-project/RIOT-POLICE)
with using Checked C in the [RIOT operating system](http://www.riot-os.org/).
