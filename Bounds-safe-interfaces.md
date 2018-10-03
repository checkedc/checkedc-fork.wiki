## Overview

Checked C is designed so that programs can be changed to use checked pointers
and arrays in an incremental fashion.  A programmer can change just a few 
lines at a time and still have a working program.  This matches the way that
software is developed and maintained.  However, incremental conversion is
problematic for libraries.   Changing argument types and return types
to checked types could break existing unconverted code that uses the libraries.
In addition, some libraries may be external and impossible to modify.

We solve this problem by introducing _bounds-safe interfaces_.  A bounds-safe
interface describes the expected behavior and requirements with respect
to checked types and bounds of existing code.  A programmer speciies
an alternate view of existing functions, members, and global variables
that gives checked types and bounds to use in place of existing unchecked
types.  Code with a bounds-safe interface is simultaneously _checked_
and _unchecked.

When a function, member, or global variable with a bounds-safe interface
is used in a checked scope, the type and bounds given by the bounds-safe
interface are used.  In an unchecked scope, its type and bounds depend on 
what is expected in the context where it is used.   Informally, if an unchecked 
type is expected, the type remains as the original type.  If a checked type is
expected, the type in the bounds-safe interface is used.  We describe the precise
rules for what type is used below.

To add a bounds-safe interface to an existing declaration, a programmer 
redeclares an entity with additional information.   The most
common annotation is the `itype`annotation, which gives an alternate
checked type for a declaration.   For example, `strcmp` is redeclared as:
```
int strcmp(const char *src1 : itype(_Nt_array_ptr<const char>),
           const char *src2 : itype(_Nt_array_ptr<const char>));
```
This allows `strcmp` to be called with checked pointers to null-terminated
arrays of characters.  
However `strcmp` cannot be called with checked pointers to arrays of characters. 
These might not be null-terminated and passing such an argument could cause a 
buffer overrrun:
```
void f(_Nt_array_ptr<const char> arg1, _Nt_array_ptr<const char> arg2) {
  if (strcmp(arg1, arg2)) // OK,
      ...
}

void g(_Array_ptr<const char> arg1, _Array_ptr<const char> arg2) {
  if (strcmp(arg1, arg2)) // Error.
      ...
}
```
Here are examples of other standard C library functions 
annotated with `itype` declarations:
```
size_t strlen(const char *s : itype(_Nt_array_ptr<const char>));
int atoi(const char *s : itype(_Nt_array_ptr<const char>));
double modf(double value, double *iptr : itype(_Ptr<double>));
int fclose(FILE *stream : itype(_Ptr<FILE>));
FILE *tmpfile(void) : itype(_Ptr<FILE>);
```
The itype annotation can also be used with structure members.   Suppose a 
structure has a buffer of integers and pointer to an array of characters:
```
struct S {
  int buf[50];
  char *name;
};
```
It can be modified to have the following bounds-safe interface:
```
struct S {
  int buf[50]: itype(_Checked int[50]);
  char *name : itype(_Nt_array_ptr<char>);
};
```
On Linux, the `'stdin` can be given the follwing bounds-safe interface:
```
FILE *stdin : itype(_Ptr<FILE>);
```
If an entity with an unchecked pointer type is actually a pointer to an array,
it can be given a bounds declaration.  If no interface type is specified for
the entity, this implies that the interface type is an `_Array_ptr` to the
referent type for the original unchecked pointer type.. For example, `strncmp`
has the type:
```
char *strncpy(char * restrict dest, const char * restrict src, size_t n);
```
It can be given the bounds-safe interface:
```
char *strncpy(char * restrict dest : count(n),
              const char * restrict src : count(n),
              size_t n) : bounds(dest, (_Array_ptr<char>)dest + n);
 ```
The function `fread` can be given the bounds-safe interface:
 ```
 size_t fread(void * restrict p : byte_count(size * nmemb),
             size_t size, size_t nmemb,
             FILE * restrict stream : itype(restrict _Ptr<FILE>));
```
The function `memcpy` can be given the bounds-safe interface:
```
void *memcpy(void * restrict dest : byte_count(n),
             const void * restrict src : byte_count(n),
             size_t n) : bounds(dest, (_Array_ptr<char>) dest + n);
```
Note that with this bounds-safe inerface `dest` and `src` both have
the interface type `_Array_ptr<void>`.  This means that calls to
`memcpy` may not preserve type safety.  We can provide a bounds-safe
interface that does better than this, which we describe later.

A programmer can also provide bounds-safe interfaces for function types.
This is done the same way as for function declarations, by providing
bounds-safe interfaces for parameters and the return value.  For
example, `qsort` takes a comparison function and uses it sorts an
array of values:
```
void qsort(void *base, size_t nmemb, size_t size,
           int ((*compar)(const void *, const void *)));
```
`compar` is a pointer to a function that takes two `void *` pointer
and returns an integer.  The pointers are pointers to elements
of the array.  The fucntion type should be right from inside to
out:  `(*compar)` means that `compar` is a pointer to ...`, where
`...` is the function type `int (const void *, const void *)`;
`qsort` can be given the following bounds-safe interface:
```
void qsort(void *base : byte_count(nmemb * size),
           size_t nmemb, size_t size,
           int ((*compar)(const void *, const void *)) :
             itype(_Ptr<int (_Ptr<const void>, _Ptr<const void>)>));
```
In this case, `compar` has a bounds-safe interface type that is
`_Ptr` to a function type that takes two void pointer arguments
and returns an integer.

Note that we can do even better and replace the `_Ptr<void>` types
with type-safe constructs.


## Rules for bounds-safe interface typing in unchecked scopes

In C, casts can be inserted implicitly at three places in programs:
assignments, function calls, and return statements.  
In Checked C,
an expression with an unchecked pointer type can be cast implicitly
to a checked ponter type if:
- The expression occurs as the right-hand side of an assignment
and the left-hand side has a checked pointer type.
- The expression occurs as the argument to a call and the parameter
has a checked pointer type.
- The expression occurs in a return statement and the return type
of the enclosing function is a checked pointer type.

In all these cases, the unchecked expression must meet any bounds
requirements of the checked pointer. When inferring a bounds
expression for an expression, if a variable with unchecked pointer type occurs
in the expression and the variable has a bounds declared in a bound-safe
interface, the bounds declaration is assumed to be true.  This code
is allowed:
```
void f(char *buf : count(n)) {
   _Array_ptr<char> c : count(n) = buf;

}
```
At the assignment to `c`, `buf` is cast implicitly to an `_Array_ptr`.
It has the bounds `count(n)`, which is the same as the bounds declared for`c`.
This code is not allowed:
```
void g(char *buf) {
   _Array_ptr<char> d : count(n) = buf;  // error.

}
```
At the assignment to `d`, `buf` is cast implicitly to an `_Array_ptr`.
However, it has no bounds declared, so it fails to meet the bounds requirement
on `d` of `count(n)`.  The code is rejected by the compiler.

Normally, a checked pointer cannot be converted implicitly to an unchecked
pointer.  This prevents bounds checking from being silently subverted.   However,
if a bounds-safe interface is present, we do allow a checked pointer to be
converted implicitly:
- If the left-hand side of an assignment is a variable with a bounds-safe
interface or a member reference with a bounds-safe interface, and the right-hand
side expression has a checked pointer type, the right-hand expression can
be converted to an unchecked pointer type.
- Similarly, at calls, we determine the function type of the function being
called.  If a parameter of the function type has a bounds-safe interface, 
and the corresponding argument expression has a checked type,  the argument
expression is converted implicitly to the unchecked type of the parameter.
- At return statements, if the return value for the enclosing function
has a bounds-safe interface, and the expression in the return statement
has a checked type, the expression is converted to an unchecked type.

In all these cases, if bounds are declared in the bounds-safe interface,
the converted expression must meet them.  This enforces that checked
pointers meet the requirements of functions, variables, or members.

For example, for 'emcpy`, for example, this prevents `memcpy` from
being called with `_array_ptr` values that are do not point to at
least `n` bytes of data:
```
int a _Checked[3] = {0, 1, 2}
int b _Checked[3] = {3, 4, 5};
memcpy(a, b, sizeof(int) * 3); // correct

int c _Checked[2] = { 6, 7 };
memcpy(a, c, sizeof(int*) * 3); // error.
```



