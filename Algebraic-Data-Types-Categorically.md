# Algebraic Data Types, Categorically

# _<font color="red">WIP</font>_



## Algebraic Theories
You can look them up, or look up [Lawvere theory](https://en.wikipedia.org/wiki/Lawvere_theory).
An algebraic theory **T** consists of, in its simplest form, of one data type and a collection of operation symbols of finite arity.
In addition, an algebraic theory may have axioms of the form expression<sub>1</sub> = expression<sub>2</sub>. 

A model of an algebraic theory in a CCC(cartesian-closed category) **C** is an object **X** and an arrow **X<sup>n</sup> → X**, defined for each operation of arity n. If the theory has axioms, these axioms should hold in the model (that is, a certain square should be commutative).

If a theory **T** does not have axioms, it's also known as language. It is the language of legitimate expressions of the theory, and it can be expressed in BNF. When we talk about types, we may not need axioms (probably, not sure, axioms introduce dependent types).

## Multisorted Algebraic Theories
A slightly more complicated kind of algebraic theory is the one where there's more than one data type (aka 'sort'). In this case operations have signatures that specify argument types and the result types.

As an example, take vector spaces over ℝ - we have operations on ℝ, operations (addition) for vectors, and multiplication of vectors by numbers; there are also some axioms. 

Or you can take a theory of matrices, where we have a distinct type of matrix for each pair of dimensions, <code>n</code> and <code>m</code>, and operations of addition and multiplications defined accordingly.

## Types

Keep in mind that there lurks an algebraic theory somewhere behind all those "types".

Suppose we are in a CCC **C**, as may functional programmers imagine themselves in. In the terms of such category, I'm trying to express the notions of ADT and GADT.

Now, a couple of definitions.

### Polynomial Functor
Any functor **P[X]** that takes an object **X** and maps it to a polynomial object, **P[X] = Σ c<sub>i</sub>× X<sup>i</sup>**.

As you see, an algebraic theory (with no axioms) **T**, when modeled in a category **C**, gives us a polynomial functor **P(T)**,  built out of **T**'s signatures, and also a natural transformation from **P[X]** to **X**. That is, a model of **T** is an algebra over the functor **P(T)**. We can also go into whether **P(T)** is a monad, but that's a different story.

### Fixed point of a functor **F**
Fixed point of **F** is an object **X** such that **F[X] ≅ X**. There may be more than one fixed point. The smallest one is an initial object in the category of **F**-algebras **C<sup>F</sup>** (arrows of the form **F[X]→X**); the biggest one is a terminal object in the category of **F**-coalgebras (arrows of the form **X→F[X]**).

It's pretty obvious how an initial object **I** in the category of algebras over **F** is a fixed point of **F** (hint: look how algebras **F[I]→I** and **F[F[I]]→F[I]** can be mapped to each other).

Now, for a given theory **T**, in the category of algebras over **P(T)** there can exist an initial object, that is, the one that has a unique algebra morphism to any algebra **P[I] → I**. How can it be produced? Since **P** is a polynomial, we can view the solution as a root of a polynomial equation **P[X] ≅ X**, but traditionally things are done in a different way. People call the solution an "algebraic data type".

## Algebraic Data Type (ADT) _aka_ Recursive Data Type
These types are the following:
- a "constant value" (there can be more than one such value)
- a value of a polynomial functor on a given;
- a fixed point of an algebraic data type.

E.g., given a "base type" **A**, the functor **1+A×X** is polynomial; its fixpoint, **X=1+A×X**, is an ADT that represents the type of lists of values of **A**.

Here we have just a free model of a single-sorted algebraic theory; it is an initial algebra.

## Generalized Algebraic Data Type (GADT)

For a "generalized" type, we extends our theory with more than one type. If you read a wiki page on GADT (in Haskell), they'll tell you, basically, that if you have just one "initial" type, it's not a GADT, it's an ADT. I think, if it's generalized, it should include, right? Let's think logically, if possible

So, keeping in mind a multisorted algebraic theory, we define a GADT like this:

These types are the following:
- a collection of predefined ("base") types (this could be Bool, Int, Char... whatever types are defined as "base" in your category);
- a value of a polynomial functor on base types;
- a fixed point of an algebraic data type.

sources:
  - [Type System (wiki)](https://en.wikipedia.org/wiki/Type_system)
  - [ADT (wiki)](https://en.wikipedia.org/wiki/Algebraic_data_type)
  - [ADT explained on SO](https://stackoverflow.com/questions/16770/haskells-algebraic-data-types/5917133#5917133)
  - [GADT (wiki)](https://en.wikipedia.org/wiki/Generalized_algebraic_data_type)
  - [Cheney, Hinze, "First-Class Phantom Types"](https://ecommons.cornell.edu/bitstream/handle/1813/5614/TR2003-1901.pdf?sequence=1&isAllowed=y)
- [Fritz Henglein, "Kleene meets Church: Regular expressions as types"](http://www.cs.ox.ac.uk/ralf.hinze/WG2.8/27/slides/fritz.pdf)
- [Gordon Plotkin and John Power, "Semantics for algebraic operations"](http://homepages.inf.ed.ac.uk/gdp/publications/sem_alg_ops.pdf)
- [Gordon Plotkin and John Power, "Algebraic Operations and Generic Effects"](http://homepages.inf.ed.ac.uk/gdp/publications/alg_ops_gen_effects.pdf)
- [Andrej Bauer, "What is algebraic about algebraic effects and handlers?"](https://arxiv.org/abs/1807.05923)
- [Andrej Bauer, "Parallelism and Concurrency" (youtube)](https://www.youtube.com/watch?v=atYp386EGo8)
- [effects bibliography (github)](https://github.com/yallop/effects-bibliography)
- [reference compendium by xacid.dreamwidth.org](https://xacid.dreamwidth.org)
