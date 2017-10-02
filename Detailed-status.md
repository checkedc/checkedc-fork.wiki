We are posting detailed status updates on this page.

## 2017 May 14 to 2017 Sept. 18
 
### Implementation news
* We upgraded to clang/LLVM sources as of May, 2017.  We are relatively close to the mainline clang sources.  
* We looked at the performance of Checked C programs with null checks and bounds checks on pointer dereferences, when compiled by the Checked C fork of clang.  Sam Elliott did a 2nd internship this summer and focused on that.  Sam improved the LLVM IR that we are generating to enable better optimization.  For a subset of the Olden and PtrDist benchmarks, Sam found that the runtime overhead was < 2%.   A number of programs had no overhead at all.  I expect the overhead to increase as larger programs are added and null checks on pointer arithmetic are added.    This is a great start, though!
 
    We are pretty happy with the level and sophistication of LLVM optimizations for the runtime checks that we are injecting.   For performance outliers, Sam investigated what runtime checks were being left behind by the compiler in inner loops.   He found two possible improvements: 
    * For bounds checks, we might need an advanced optimization such as partial redundancy elimination of checks (this has been discussed in the literature on bounds checking before.  See the paper “ABCD: eliminating array bounds checks on demand” ).
    * It looks like we need to work on the representation and optimization of null checks.  We represent them as explicit checks in LLVM IR that fault if a pointer is null. The checks could sometimes be combined with subsequent memory accesses (which would fault anyway on most OSes). 

    We were able to optimize C programs by hand to reduce the cost of bounds checking by inserting runtime tests before inner loops, as we had hoped.  We used this to improve the performance of two benchmarks.

    When we upgraded the clang/LLVM sources, the average runtime overhead went down.   It did not get worse for any individual benchmark, which is good.

* Our goal is to implement enough of Checked C that it can be used for runtime bounds checking of real-world code.  This includes implementing bounds-safe interfaces.   We would also like to check the correctness of simple bounds declarations.  We made good progress: 
   * We improved the inference of bounds expressions so that most C expressions are covered now.   Sam extended it to cover function calls and integer operators used in code that treats pointers as integers.   The following work remains to be done: support for current_expr_value, detecting expressions that modify variables that are used in bounds checks in the same expression without an intervening sequence point, bounds for conditional expressions, and bounds for compound literal expressions.
    * Typechecking now works properly for bounds-safe interfaces for callback functions.    We implemented missing functionality for bounds-safe interfaces and function pointers.   Thanks to Saeed Nejati for reporting this issue.
    * The Checked C header files are now included in the system header directory for our fork of clang.  Files don’t need to be copied across repos and programmers do not need to figure how to add the Checked C headers to build paths.
   * We improved error messages for accidental uses of unchecked pointers in checked scope so that it is easier for programmers to understand what to fix.   With a complicated constructed types such as function pointers and typedefs, it isn’t always obvious what the problem is.

* We would also like to check the correctness of simple bounds declarations.   For any assignment or initializer where the left-hand has declared bounds, we must check that the right-hand side expression implies the validity of the declared bounds.    This is complicated to implement, so we plan to bring this up in stages.  While this is going on, programmers will need to manually review bounds declarations for correctness.  It is helpful to filter out simple bounds declaration that can already be proved correct:
    * We added a compiler flag -Wcheck-bounds-decls that checks bounds declarations for correctness and warns when they cannot be proved correct.  It is disabled by default.  Currently, it only checks for syntactic equality of bounds expressions, as well as uses of bounds(any)/bounds(none) so there are lots of warnings.  David Tarditi has been extending it to handle syntactic equality of bounds expressions modulo dataflow facts about variable equality, but this has not landed yet.
* Jay Lim implemented support for simple generic functions for C (see the design section for more details).
 
### Design news
* We extended the draft Checked C specification 0.7 with a new type for representing pointers to null terminated arrays (_Nt_array_ptr).   The description of the static checking of bounds declaration still needs to be added to the specification.
* We began to design language extensions that programmers can use to replace void pointers in a type-safe fashion.  Our design is inspired by Dan Grossman’s work using polymorphic types to replace uses of void * in Cyclone (see Dan’s thesis)    This was the focus of Jay Lim’s summer  internship.

    Jay analyzed the use of void * pointers in 4 open-source code bases and we looked at OS header files as well.  He found that the use of void pointers by standard library functions was a main cause of the use of void pointers (or void pointer conversions) in these code bases.  It accounted for about 60% of the usage.  This can be addressed by adding language support for simple restricted generic functions.  Type variables are treated as incomplete types in the definitions and declarations of generic functions, so they are restricted to being used as the referent types of pointers.  Jay implemented restricted generic functions in the Checked C fork of clang.
 
### Project news
* We submitted a paper on Checked C to the ACM Computer and Communications Security Conference, but it was not accepted.
* We hope to submit another paper this fall to a different conference, with larger and improved benchmarks.

