In addition to the actual Scala implementation of Lift, we have tried
two systems for (experimentally) formalizing the language: Idris
and Isabelle.

In this document I'm borrowing the type declarations from
the Idris code.

High Level Combinators
======================

These are the forms in the higher level part of the language, called
"algorithmic skeletons" in the paper.

Currently, they don't generate code directly. They must be rewritten into
low level forms (see below) before code generation. These high level forms
may co-exist with low level forms in the same expression.

Some of these forms, like `reorder`, or `split` produce "views," which are basically
delayed index computations. 

### Map

```idris
map : {a: Type} -> {b: Type} -> {i: Size} ->
      (a -> b) -> Array a i -> Array b i

```

### Zip

```idris
zip : {a: Type} -> {b: Type} -> {i: Size} ->
      Array a i -> Array b i -> Array (a, b) i
```

### Reduce

```idris
reduce : {a: Type} -> {i: Size} ->
         ((a,a) -> a) -> a -> Array a i -> Array a 1
```

### Split

It should be obvious from the type what this function does. It's
breaking up an array into chunks.

```idris
split : {a: Type} -> {i: Size} ->
        (n: Size) -> Array a (n * i) -> Array (Array a n) i
```

### Join

```idris
join : {a: Type} -> {i: Size} -> {j: Size} ->
       Array (Array a i) j -> Array a (j * i)
```

### Iterate

Note that this is not quite a perfect type declaration for `iterate`.
The function passed to iterate should be able to artibrarily change
the size of the array it processes. We haven't come up with a nice
way to represent this in Idris yet.

```idris
iterate : {a: Type} -> {i: Size} -> {j: Size} ->
          (n: Size) -> ( {m: Size} -> Array a (i * m) -> Array a m ) ->
```

### Reorder

This denotes that an array's order is not important. It is intended to be used just before a reduction.

```idris
reorder : {a: Type} -> {i: Size} ->
          Array a i -> Array a i
```

### Transpose

```idris
transpose : {a: Type} -> {i: Size} -> {j: Size} ->
            Array (Array a i) j -> Array (Array a j) i
```


Low Level Combinators
=====================

The low level forms are mostly specializations of the above "skeletons."

There are some restrictions that are not evident in the types of the
functions. For example, nesting: the framework enforces rules on how these
functions may be nested, but the current language design ignores this.

### Map

These functions are just aliases for `map` in the Idris code.

  * mapWorkgroup

  * mapLocal

  * mapGlobal

  * mapSeq

  * mapVec

### Reduce

```idris
reduceSeq : {a: Type} -> {b: Type} -> {i: Size} ->
            ((a,b) -> a) -> a -> Array b i -> Array a 1

reducePart : {a: Type} -> {i: Size} ->
             ((a,a) -> a) -> a -> {n: Size} -> 
             Array a (n * i) -> Array a n
```

### Misc

   * toGlobal

   * toLocal

   * reorderStride

   * splitVec

   * joinVec


Scalar Language
===============

Option 1: black box scalar lang
-------------------------------

In this option we try to make it possible to talk about the semantics of array programs, without getting into the details of scalar programs.

Thus, we need to view scalar programs as black box functions which:

 * Take scalar inputs (as "holes" or free variables) 
 * Optionally read arrays at a given set of indexes (more holes, associated with a simplified index expression language)
 * Take scalar outputs

That is, something like:

```Haskell
  [InputValue] -> [ArrayRef] -> [ReturnValue]
```

Array references are anything of the form `A[i]`.  Again, an `ArrayRef` actually is an index expression in some simplified grammar, capturing the `i` bit.


Option 2: one specific scalar lang
----------------------------------

My proposal (RRN) is that we start with the Accelerate Scalar language here, which is a reasonably full featured scalar numeric lang.  Actually, this option is NOT mutually exclusive with Option (1).  The Accelerate `Exp` scalar language could be *one* implementation/instantiation of the black-box spec above, while not precluding others.

In fact, there are actually some advantages to using raw OpenCL splices as the alternative instantiation of the black box spec.  They can include low-level code that uses shared and register memory and so on.


Other Expression Languages
==========================

Language for Symbolic Size Expressions
--------------------------------------

The Idris formulations above use a `Size` to parameterize the type of arrays.  In the portable IR, these need to exist in some small language of symbolic expressions.  What is it?

Language for Index Expressions
------------------------------

Likewise, for the IR to support `A[i]` expressions in scalar code, there must be a portable notion of what index arithmetic expressions can go in `i`.  This *may* be the same language as for symbolic size expressions.

The Arithmetic Language
-----------------------

In the current Scala implementation, there is an "Arith" language. It appears to be simple arithmetic operations (variable arity?) with some other functions like `min` and `max` and other odds and ends. 

Bounds and Limitations on Nested Parallelism
============================================

UNDER CONSTRUCTION.

Do we allow a `map (map (map (map ... (fold ...) ...) ...) ...) arr` of arbitrary nesting depth?

RRN: I believe we have to.  If we want to support arbitrary-dimensional arrays (like Accelerate), a 50-dim array would require 50-deep nested arrays.  Right?

MV: I think this is fine. The problem comes when we have different kinds of maps.

Haskell Representation
======================

Two examples of simple interpreters are under construction in this repo, under the `skel-haskell` directory. 