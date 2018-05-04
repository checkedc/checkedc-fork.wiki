# Extension summary

## New types

The Checked C extension adds new array and pointer types.   

### Checked single-dimensional arrays

A programmer can declare a _checked_ array by prefixing the dimension of the
array with the keyword `_Checked`.   Here is an example:
```
double a _Checked[10]
```
This declares an array with 10 elements. Accesses to this array will be
bounds checked at runtime.  The index to the array must be be >= 0 and < 10.  
If a runtime bounds check fails, a runtime error is signalled.  This typically
causes the program to exit immediately:
```
a[0] = e;   // works fine.
a[-1] = e;  // program exits
```
Existing C array types do not check out-of-bounds array accesses, so they
are called _unchecked_ array types.  In contrast to Checked C, they have undefined
behavior when an out-of-bounds access occurs (typically they read or write
the memory location that would correspond to the out-of-bounds
array element, unless the memory is not mapped by the operating system).

### Checked multi-dimensional arrays

Multi-dimensional arrays in C are simply arrays of arrays.  The `_Checked`
prefix can be placed before the first array dimension size.  It propagates
to the nested arrays in the declaration.
```
// checked 10 dimensional array of checked 5 element arrays
double m _Checked[10][5];
m[0][0] = e;      // works fine.
int x = m[-1][0]; // program exits
```
The prefix can be specified explicitly if desired:
```
double m _Checked[10]_Checked[5];  // equivalent to original declaration.
```
The prefix does not propagate into typedef'ed types.  It only propagates
to arrays declared as part of the declaration.

The runtime bounds checking checks that multi-dimensional array accesses
are within the entire bounds of the array.  It does not check that 
accesses for an individual dimension are within the range for that
dimension.   This allows runtime bounds checking to be efficient
for multi-dimensional arrays, while preserving type safety.
The cost of checking individual dimensions can cause performance problems
in Java and C# programs.
```
m[-1][10];   // runtime check does not fail because this accesses m[0][0]
```
A multi-dimensional array is either checked or unchecked.  If an
array has an element type that is also an array, the array and
the element array both must be checked or unchecked.  If a typedef'ed
array type is used an element of another array, the checkedness
must match.
```
typedef double vec[10];
vec a _Checked[10];   // incorrect - mismatch in checked property.
```
### Null-terminated checked single-dimensional arrays

Strings in C are arrays of characters that are null-terminated.   A programmer
can declare a checked null-terminated array type by prefixing the dimension
with `_Nt_checked`:
```
char s _Nt_checked[6] = "hello";
```
The array element type of an `_Nt_checked` array must be an integer
type, an enumeration type, or a pointer type.   The null terminator is defined
to be `0`:
```
int a _Nt_checked[5];    // OK
double b _Nt_checked[5]; // compile-time error
struct S {
    int x;
    int y;
};
S _Nt_checked[5];        // compile-time error

The bounds checking for null-terminated array accesses is slightly
different than for regular arrays.  All elements of the array can be read.
Any value can be written to any element except the last element of the
array.  Only a null value can be written to the last element of the array:
```
char c;
c = s[0];   // OK
c = s[5];   // OK.
s[0] = 'c'; // OK
s[5] = 'c'; // Prorgram exits. Cannot ovewrite last element with non-zero value.
```
By themselves, null-terminated array types are not terribly useful.  The sizes
of the arrays are known, after all.  Their usefulness will become apparent
when we discuss pointers to null-terminated arrays.

### Pointer types without pointer arithmetic

There are many uses of pointers in C programs where pointers are just that:
pointers.  The pointer may point to a single object or be null. Checked
C provides a new pointer type `_Ptr` that declares a pointer to a singleton
object.  The same syntax as C++ templates is used to declare these pointers:
```
int x = 0;
_Ptr<int> x = &x;

struct binary_tree_node {
  int val;
  _Ptr<struct binary_tree_node> left, right;
};
```
Pointer arithmetic is not allowed on these pointers because they
never point to elements of arrays.
```
 x = x + 1;  // compile-time error: pointer arithmetic not allowed on _Ptr
```
Measurements show that 30-60% of pointers declared in C programs could
be declared as `_Ptr` types.

A runtime null check is done before accessing memory with a _Ptr type.  If
the check fails, a runtime error is signaled. This typically causes the
program to exit immediately.
```
_Ptr<int> p = 0;
*p = 0;      // program exits
int y = *p;  // program exits
```
### Pointer types with pointer arithmetic

In C, most uses of array variables are converted implicitly to pointers
 (there are a few cases, such as the `&` and sizeof operators,
where they aren't).  It makes sense to allow pointer arithmetic on such
pointers.   Checked C provides a new pointer type `_Array_ptr` that declares
a pointer to an array element.   Pointer arithmetic is allowed on such pointers.
```
int a[5];
_Array_ptr<int> p = a;
_Array_ptr<int> t = p + 1;
```
A programmer must declare the bounds of an `_Array_ptr` to be able
to access memory using the pointer or a pointer derived from the pointer.
We'll explain bounds declarations in detail elsewhere.   For
now, we'll just intrduce a simple bounds declaratio here so that
we can explain explain how `_Array_ptr`s work.  The count bounds
expression declares the number of array elements that a pointer
points to:
```
int a[5] = { 0, 1, 2, 3, 4};
_Array_ptr<int> p : count(5) = a;  // p points to 5 elements.
```
The bounds are part of the declaration of the variable and are
placed after the declarator using a `:`.
The expression `count(5)` say that p points to 5 elements.  This means
that it is valid to access memory at or above p and below p + 5 (the lower 
bound is included and the upper bound is excluded).
```
p     // valid to access
p + 4 // valid to access
p + 5 // not valid to access
```
For expressions that use an _Array_ptr to access memory, the
compiler infers bounds for the _Array_ptr-typed subexpression.
These bounds are then used to check accesses to memory.  The
simplest case is an _Array_ptr-typed subexpression that is a
variable:
```
int y = *p;  // bounds of p are (p, p + 5), so this access is  OK.
*p = y + 1;  // same here.
```
The more interesting case is pointer arithmetic.  The bounds
for a pointer arithmetic expression are the same as the bounds for
its pointer-typed subexpression.
```
p + 1    // has the same bounds as p.  The bounds are (p, p + 5).
```
The inferred bounds are used to check bounds at memory accesses:
```
int sum = 0;
for (int = 0; i < 5; i++) {
  int v = *(p + i);  // check that p + i is within (p, p + 5)
  sum += v;
}
```
If we were to make an off-by-one error in the for-loop, the
program would terminate when `i == 5`.
```
for (int = 0; i < 6; i++) {
  int v = *(p + i);  // check that p + i is within (p, p + 5)
  ...
}
```
### How checked array accesses work.

In C, arrays are converted implicitly to pointers at most uses.
When a `_Checked` array is converted to a pointer, it is converted
to an `_Array_ptr`.   The inferred bounds for the converted
value are the bounds of the `_Checked` array:
```
int a _Checked[5];
 ... a ...  // bounds are (a, a + 5)
```

C defines `e1[e2]` to be the same as `*(e1 + e2)`.  Given:
```
int a _Checked[5];
a[i] = ...
```
this is the same as:
```
int a _Checked[5];
*(a + i) = ...
```
Because `*` is a memory access using a checked pointer, the bounds will be checked
there.  The inferred bounds of `a + i` will be  `(a, a + 5)`, leading to:
```
int a _Checked[5];
*(a + i) = ...  // check that a + i is within (a, a + 5).
```
