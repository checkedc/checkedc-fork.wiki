Acknowledgements: Michael Hicks suggested the initial design of existential structs, on which this proposal is based.

***

This design doc describes a proposal to add existential types to CheckedC (specifically, existentially-quantified structs). The goal of existential structs is to make certain idioms (e.g. callbacks) that currently require unsafe `void *` casts in C, safe in CheckedC.

## Example 1: Abstract Sets

We start by showing an example of how existential structs can be used to keep implementation details hidden from the user of an ADT. Specifically, we implement a set of ints where the representation type remains abstract.

### Creating Existentials (`pack`)
Creating an existential struct is a three-step process.

1) Define a corresponding generic struct.
```C
struct IntSet _For_any(T) {
  T *rep;
  void (*add)(T *rep, int x);
  void (*rem)(T *rep, int x);
  int (*find)(T *rep, int x);
}
```
The definition above says that an `IntSet` is anything with an underlying representation type `T` (about which we know nothing), together with a field `rep` of type `T *` and operations to manipulate the representation.

2) Define an instance of the generic type. The created instance is referred to as the _witness_ for the existential.
Notice that so far we have only used generic structs: the existential struct is introduced in step 3 below.
```C
// A set of ints represented as a linked list.
struct List {
  int head;
  struct List *tail;
};

int find(struct List **elems, int x) {
  struct List *curr = *elems;
  while (curr) {
    if (curr->head == x) return 1;
    curr = curr->tail;
  }
  return 0;
}

void add(struct List **elems, int x) {
  if (find(elems, x)) return;
  struct List *node = malloc(sizeof(struct List));
  node->head = x;
  node->tail = *elems;
  *elems = node;
}

struct IntSet<struct List *> listSet;
listSet.rep = 0;
listSet.find = find;
listSet.add = add;
listSet.rem = rem;
```

3) Invoke a _pack_ builtin function that _hides_ the type of the witness, giving the now-packed witness an existential type.
```C
_Exists(T, struct IntSet<T>) set = pack(listSet, _Exists(T, struct IntSet<T>), struct List *);
```

The invocation `pack(listSet, _Exists(T, struct IntSet<T>), struct List *)` of `pack` can be read as
"pack `listSet` as an `_Exists(T, struct IntSet<T>)` by checking that `listSet` has type `struct IntSet<T>`, where `T` is replaced by `struct List *`".

In general, to typecheck an invocation `call(expr, exist_type, subst_type)` we:
  1. Compute the type `ExprType` of `expr`.
  2. Verify that `exist_type` is an existential type `_Exists(T, InnerType)`.
  3. Check that `ExprType` is equal to `InnerType [subst_type/T]`, that is, the type of the 
     expr should match the inner type, modulo the substitution `subst_type` replaces all bound instances of `T`
    in `InnerType`.

### Using Existentials (`unpack`)
Once we have a value of type `_Exists<IntSet<_> >`, how do we use it?

First, note that we _cannot_ access any of `set`'s fields directly:
```C
struct List **elems = set.rep; // error: 'elems' is an existential struct, so you need to unpack it before accessing its fields
set.add(set.rep, 42); // error: 'elems' is an existential struct, so you need to unpack it before accessing its fields
```

We can still copy `set`, pass it to functions, etc. (we just can't look "inside" of it):
```C
_Exists<struct IntSet<_> > set2 = set; // allowed
void setOp(_Exists<struct IntSet<_> > setArg) {}
setOp(set); // allowed
```
To access the set's fields, we first need to _unpack_ it.

```C
unpack (T, IntSet<T>) intSet = set;
T rep2; // error: `T` is an incomplete type
T *rep = intSet.rep;
(*rep)->head; // error: `T` has no field `head` (even though the underlying type `struct List *` does)
intSet.add(intSet.rep, 42);
int found = intSet.find(intSet.rep, 42); // found == 1
intSet.rem(intSet.rep, 42); 
int found2 = intSet.find(intSet.rep, 42); // found2 == 0
```

In the snippet above, `T` is a user-written type variable whose scope starts after the `unpack` and extends until the end of the current scope:
```C
{
  unpack (T, IntSet<T>) set1 = set;
  T *rep = intSet.rep; // allowed since T is in scope
}
T *rep; // error: T is not in scope 
```
Multiple `unpacks` produce incompatible types:
```C
unpack (T, IntSet<T>) intSet = set;
unpack (U, IntSet<U>) intSet2 = set;
intSet.add(intSet.rep, 42); // allowed: types are consistent
intSet.add(intSet2.rep, 42); // error: expected argument of type `T *` but got `U *`
```

## Example 2: Closures

Closures can be represented via a mixture of existential and generic structs.

```C
struct Fn _ForAny(Env, From, To) {
  Env *env;
  To*(*eval)(Env *env, From *from)
};

struct ComposeEnv _For_any(Env1, Env2, A, B, C) {
  struct Fn<Env1, A, B> fn1;
  struct Fn<Env2, B, C> fn2;
};

_For_any(Env1, Env2, A, B, C) C* composeEval(struct ComposeEnv<Env1, Env2, A, B, C> *env, A *a) {
  struct Fn<Env, A, B> fn1 = env->fn1;
  struct Fn<Env, B, C> fn2 = env->fn2;
  B *b = fn1->eval(fn1->env, a);
  C *c = fn2->eval(fn2->env, b);
  return c;
}

_For_any(A, B, C) _Exists<struct Fn<_, A, C> > compose(_Exists<struct Fn<_, A, B> > f1, _Exists<struct Fn<_, B, C> > f2) {
  unpack (E1, struct Fn<E1, A, B>) unpackF1 = f1;
  unpack (E2, struct Fn<E2, B, C>) unpackF2 = f2;

  struct ComposeEnv<E1, E2, A, B, C> composeEnv;
  composeEnv.fn1 = unpackF1;
  composeEnv.fn2 = unpackF2.

  struct Fn<struct ComposeEnv<E1, E2, A, B, C>, A, C> composeFn;
  composeFn.env = composeEnv;
  composeFn.eval = composeEval<E1, E2, A, B, C>; // TODO: this step currently fails with the error below (need to fix)
  // Assertion failed: getOperand(0)->getType() == cast<PointerType>(getOperand(1)->getType())->getElementType() && "Ptr
  // must be a pointer to Val type!", file C:\cygwin64\home\t-abniet\src\llvm\lib\IR\Instructions.cpp, line 1210

  pack _Exists<struct Fn<_, A, C>> res = composeFn;
  return res;
}
```

## Bindings in `pack` and `unpack`
The bindings generated by `pack` and `unpack` are different.

  - `unpack` generates _two_ bindings: one for the fresh type variable, and one for the unpacked struct.
```C
unpack (T, struct IntSet<T>) intSet = set; // the type of `intSet` is `IntSet<T>`
T *rep = intSet.rep; // T is available until the end of the current scope
```

 - `pack` generates just one binding: the one for the packed struct
```C
pack _Exists<struct IntSet<_>> set2 = intSet; // the type of `set2` is `_Exists<struct IntSet<_>>`
```

## Types of `pack` and `unpack`
The types of `pack` and `unpack` cannot be written down with CheckedC types (it'd require higher-kinded types), but we can explain informally what they are.

`pack` and `unpack` both operate on values of generic types. Given a generic `C<T_1, ..., T_n>` with `n` type arguments, fully-instantiated values of the type `C` can be packed and unpacked up to `n` times.

Below we use `E` as an abbreviation for `_Exists`. Here are some `pack` examples showing the argument and return types:
  * `pack(IntSet<struct List *>) = E<IntSet<_>>`
  * `pack(IntSet<int>) = E<IntSet<_>>` notice how both the list-based and bitset-based representations are mapped to the same existential
  * `pack(E<IntSet<_>>) // error: need at least one non-abstract type argument to create existential`
  * `pack(C<A_1, ..., A_n>) = E<C<_, ..., A_n>>`
  * `pack(E<C<_, A_2, ..., A_n>>) = E<E<C<_, _, ..., A_n>>>`
  * `pack(E<E<...E<C<_1, ..., _{n - 1}, A_n>>...>>) = E<...E<C<_1, ..., _n>>...>` (`pack` iterated `n` times)

That is, `pack` takes a generic type that has been packed 0 or more times _and_ has at least one non-abstract type argument, and returns the same generic type wrapped by the `_Exists<>` constructor one extra time _and_ turns the leftmost non-abstract type argument into an abstract type argument.

Now for `unpack`:
  * `unpack(E<IntSet<_>>) = IntSet<T>` (`T` is fresh)
  * `unpack(E<E<C<_, _>>>) = E<C<T, _>>` (`T` is fresh)
  * `unpack(E<C<int, _>>) = C<int, U>` (`U` is fresh)
  * `unpack(IntSet<int>) // error: only existentials can be unwrapped`
  * `unpack(E<IntSet<int>>) // error: need at least one abstract type argument to unpack`

`unpack` takes an existential type that containing within it a generic with at least one abstract type argument, and returns the same time where the outermost `_Exists<>` has been removed _and_ the leftmost abstract type argument is replaced by a fresh type variable.

