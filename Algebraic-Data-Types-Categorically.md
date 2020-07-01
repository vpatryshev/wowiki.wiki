# Algebraic Data Types, Categorically


Suppose we are in a CCC(cartesian-closed category) **C**, as may functional programmers imagine themselves in. In the terms of such category, I'm trying to express the notions of ADT and GADT.

First, a couple of definitions.

### Polynomial Functor
Any functor **P[X]** that takes an object **X** and maps it to a polynomial object, **P[X] = Σ c<sub>i</sub>× X<sup>i</sup>**

### Fixed point of a functor **F**
Fixed point of **F** is an object **X** such that **F[X] ≅ X**. There may be more than one fixed point. The smallest one is an initial object in the category of **F**-algebras **C<sup>F</sup>** (arrows of the form **F[X]→X**); the biggest one is a terminal object in the category of **F**-coalgebras (arrows of the form **X→F[X]**).

## Algebraic Data Type (ADT) _aka_ Recursive Data Type
These types are the following:
- a predefined ("base") type (bool, int, whatever is defined as a "base type" in your category (or theory));
- a value of a polynomial functor on base types;
- a fixed point of an algebraic data type.

E.g., given a "base type" **A**, the functor **1+A×X** is polynomial; its fixpoint, **X=1+A×X**, is an ADT that represents the type of lists of values of **A**.

## Generalized Algebraic Data Type (GADT)


sources:
  - [Type System (wiki)](https://en.wikipedia.org/wiki/Type_system)
  - [ADT (wiki)](https://en.wikipedia.org/wiki/Algebraic_data_type)
  - [Recursive types (wiki)](https://en.wikipedia.org/wiki/Recursive_data_type)
  - [ADT explained on SO](https://stackoverflow.com/questions/16770/haskells-algebraic-data-types/5917133#5917133)
  - [SPJ, Washburn, Weirich, slides](https://www.cis.upenn.edu/~sweirich/talks/GADT.pdf)
  - [GADT (wiki)](https://en.wikipedia.org/wiki/Generalized_algebraic_data_type)
  - [Cheney, Hinze, "First-Class Phantom Types"](https://ecommons.cornell.edu/bitstream/handle/1813/5614/TR2003-1901.pdf?sequence=1&isAllowed=y)