Brainstorm
==========

This wiki page should have an overview of what steps we're going to
take in the near future toward formalizing the Lift language as it
is actually implemented. 

Possible directions we've talked about (not mutually exclusive):

  * Include updates to the language and rewrites that were discovered
    while implementing efficient stencils and matrix multiply.

  * Work out an operational semantics for the language, including formalizing
    the scalar language. I tried a few times to do this for simple
    subsets of the language  while playing around in Isabelle. It's easy
    to define in terms of lists, but that may not be the best way to go.
    We could try to go with representing arrays as functions mapping
    indices to values, which would feel more natural, but it's harder
    (or seems harder to me) to do that mechanically in Isabelle.

  * Write down (and work through the details/edge cases) of "views"
    in Lift.

  * Define all the Lift functions in Idris, using its native dependent
    types, as functions over lists. We've more-or-less done this,
    minus `iterate`.

  * Represent the language in Isabelle or some other proof assistant,
    and maybe prove the correctness of the rewrite rules. As I said
    above, I had some success at this. With some different representations
    I've managed to prove the correctness of the split/join rule. 
    We can prove the map-map fusion rule in Idris, if I remember, but
    not split/join.

  * Decide what distinction there will be between the high level and
    low level languages. The current language lets forms from both
    sides co-exist in the same expression, yet any expression still
    containing the abstract forms cannot be compiled.

  * Extend the type system to enforce constraints on nesting. Sort of 
    like what Obsidian does. How can we make this general enough that
    it's not too specialized for GPUs?


Discussion
==========


High/Low Maps
-------------

On the topic of having one high-level map and multiple low level maps (and so
on for other similar functions): it looks like having this separation gives us
some benefits.

One suggestion was to have a more general map term that had a parameter for
which kind of map it was. Some of the key rewrite rules make sense for the
general map, but not for all the low-level ones, so this is not ideal.

I'm a bit uncomfortable having terms in the language that are in a kind
of awkward transition state, with some low-level functions and some
high-level functions. One way around this problem is to give map and
others a default implementation, so functions that contain them
are well-defined for code generation.

For implementing this language in Haskell, I'm not sure if we would
copy this model of mixing everything in one big language defintion,
or if we'd have two separate definitions. Some of the rewrite rules
assume the former approach (?), but we might be able to do without
them.


Views
-----

NOTE: After our friday meeting, it seems like including views in the 
language definition may be a bad idea---at least the high level
language.

Views are functions on indicies. Some of Lift's operations return
views rather than arrays, and multiple calls to these operations
in sequence accumulates these views.

While the scalar code in Lift is represented as black-box strings
of OpenCL code, code for computing indicies is represented
symbolically. The framework does sophisticated algebraic simplification
of these expressions, but it does not (!) do any sharing recovery.

Are views a part of the language or a compiler optimization? Our simple
language definition in Idris ignores them, but I could try to rewrite
it to include them. 


Scalar Language
---------------

For the design of Lift's scalar language, I think we can mostly base it
off Accelerate's scalar language (?). We could leave the Scala
implementation as it is (using strings of OpenCL code), but if we're
implementing the language in Haskell or writing it up in a paper
we should probably get this nailed down.


TODO (short term)
================

  * Work out on paper or in this wiki a sketch of the language.

  * Implement the language definition in Haskell with GADTs.
