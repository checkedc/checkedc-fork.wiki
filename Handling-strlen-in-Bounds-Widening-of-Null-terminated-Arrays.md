Currently, we have a [framework](https://github.com/microsoft/checkedc-clang/blob/master/clang/docs/checkedc/Bounds-Widening-for-Null-Terminated-Arrays.md) to widen bounds for null-terminated arrays pointers. If an `_Nt_array_ptr` is dereferenced at the current upper bound then we can widen its bounds by 1.
```
_Nt_array_ptr<T> p : bounds(p, p) = "";
if (*p) // Widen bounds by 1. New bounds = bounds(p, p + 1)
```
Now, we want to support cases where the length of an `_Nt_array_ptr` is obtained using calls to `strlen`.
```
int x = strlen(p); // New bounds = bounds(p, p + x)
if (*(p + x)) // Widen bounds by 1. New bounds = bounds(p, p + x + 1)
```

**Design for handling `strlen` in bounds widening**
We will support `strlen` in bounds widening only if all the following conditions are satisfied:
1. The `_Nt_array_ptr` is zero-length. Meaning the declared bounds of an `_Nt_array_ptr p` are either `count(0)` or `bounds(p, p)`.
2. The return value of `strlen` is assigned to a variable, like `x = strlen(p)`. Meaning we won't support uses of `strlen` like `if (i < strlen(p))`.
3. The user should redeclare the bounds of the `_Nt_array_ptr` using a `where` clause. For example,
`int x = strlen(p) where p : bounds(p, p + x)`. If a `strlen` call is not annotated with a `where` redeclaring the bounds then we will not consider that `strlen` in bounds widening.