This wiki page should have an overview of what steps we're going to
take in the near future toward formalizing the Lift language as it
is actually implemented. 

Possible directions we've talked about (not mutually exclusive):

  * Work out an operational semantics for the language, including formalizing
    the scalar language. I tried a few times to do this for simple
    subsets of the language  while playing around in Isabelle. It's easy
    to define in terms of lists, but that may not be the best way to go.
    We could try to go with representing arrays as functions mapping
    indices to values, which would feel more natural, but it's harder
    (or seems harder to me) to do that mechanically in Isabelle.

  * Define all the Lift functions in Idris, using its native dependent
    types, as functions over lists. We've more-or-less done this,
    minus `iterate` (which should be able to arbitrarily change
    the length of arrays it processes, which we might be able to
    express with Sigma types).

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
