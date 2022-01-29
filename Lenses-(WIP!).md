## Intro

This table of lenses is inspired by the following [article](https://arxiv.org/pdf/2001.07488v1.pdf).
All categories are regular small categories, so things are simpler than in the original paper.
 
**C** and **D** are categories, A, B, etc are objects.

|      Name     |   Formula                          | Meaning | Code Sample |
| ------------- | ---------------------------------- | ------- | ----------- |
| Adapter       | **C**(S, A) × **D**(B, T)          |         | |
| Lens          | **C**(S, A) × **D**(S×B, T)        | | |
| Monoidal Lens | **CCom**(S, A) × **C**(US × B, T) | | |
| Algebraic Lens| **C**(S, A) × **D**(ΨS × B, T) | | |
| Monadic Lens | W(S, A) × W(S×B, ΨT )  | | |
| Linear Lens | **C**(S, {B, T } × A)  | | |
| Prism | **C**(S, T×A) × **D**(B, T)  | | |
| Coalg. Prism | **C**(S, ΘT × A) × **D**(B, T)  | | |
| Grate | **D**({S, A} × B, T) | | |
| Glass | **C**(S × [[S, A], B], T)  | | |
| Affine Traversal | **C**(S, T + A × {B, T}) | | |
| Traversal | V(S, ((Coend))<sup>n</sup> A<sup>n</sup> × [B<sup>n</sup>, T])  | | |
| Kaleidoscope | ((End))<sub>n</sub> V([A<sup>n</sup>, B], [S<sup>n</sup>, T]) | | |
| Setter | V([A, B], [S, T]) | | |
| Fold | V(S,LA)  | | |
