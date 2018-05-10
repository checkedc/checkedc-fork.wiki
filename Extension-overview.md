# New types

The Checked C extension adds new checked [pointer](https://github.com/Microsoft/checkedc/wiki/New-pointer-and-array-types#pointer-types-without-pointer-arithmetic)  and
[array](https://github.com/Microsoft/checkedc/wiki/New-pointer-and-array-types#checked-single-dimensional-arrays)
types to C.   These 
types do not have undefined behavior, unlike existing C pointer and array types.
Runtime errors such as dereferencing a null pointer or accessing out-of-bounds 
memory result in signals that stop programs.  For some pointer
and array types, programmers must [declare](https://github.com/Microsoft/checkedc/wiki/Bounds-declarations) bounds for variables and members with those types to be able to access memory.  

# Conversions

The Checked C extension provides 
[implicit](https://github.com/Microsoft/checkedc/wiki/Conversion-operations#implicit-type-conversions)
and 
[explicit](https://github.com/Microsoft/checkedc/wiki/Conversion-operations#explicit-type-conversions)
conversion operations between the different pointer types.
Implicit conversions must always be provably correct at compile time; they
cannot be potential points of runtime errors.

# Interoperation support

Checked C provides support for interoperation between code that uses
existing unchecked types and code that uses new checked types.  Programmers
can provide bounds-safe interfaces for existing functions and data structures.
The interfaces describe the behavior and requirements of thoese functions
and data structures when using them with checked types.  Programmers
provide bounds declarations and can specify alternate checked types.
A bounds declaration implies an alternate checked type, if one is
not specified.
The existing types of the functions and data structures remain unchanged.
When the functions and data structures are used
with checked types, implicit conversions are inserted and additional static
checking is done.

# Checked scopes

To avoid the accidental use of unchecked types, Checked C introduces 
checked scopes. In a checked scope, declarations can use only
checked pointer and array types, or they must have bounds-safe interfaces
that describe the checked types to use.   Programmers can use
unchecked scopes within checked scopes if necessary.

# More information 

These pages describe more about the extension.  For a comprehensive description,
see the PDF of the 
[Checked C specification](https://github.com/Microsoft/checkedc/releases).

- [New checked pointer and array types](https://github.com/Microsoft/checkedc/wiki/New-pointer-and-array-types)
- [Bounds declarations](https://github.com/Microsoft/checkedc/wiki/Bounds-declarations)
- [Conversion operations](https://github.com/Microsoft/checkedc/wiki/Conversion-operations)
- [Bounds-safe interfaces](https://github.com/Microsoft/checkedc/wiki/Bounds-safe-interfaces)
- [Checked scopes](https://github.com/Microsoft/checkedc/wiki/Checked-scopes)

For Checked C sample code, see the
[samples directory](https://github.com/Microsoft/checkedc/tree/master/samples).
We have also most of the
[Olden](https://github.com/Microsoft/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Olden)
and [PtrDist](https://github.com/Microsoft/checkedc-llvm-test-suite/tree/master/MultiSource/Benchmarks/Ptrdist)
benchmarks to Checked C. Click on the links to browse the code.