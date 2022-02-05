## Intro

This table of lenses is inspired by the following [article](https://arxiv.org/pdf/2001.07488v1.pdf).
All categories are regular small categories, so things are simpler than in the original paper.

### Notation
- <b>C</b> and <b>D</b> are categories, a, b, etc are objects.
- a∈<b>C</b>, s∈<b>C</b> - objects, where <code>a</code> represents a smaller type, and s represents a larger type.
- b∈<b>D</b>, t∈<b>D</b> - objects, where b represents a smaller type, and t represents a larger type.
- We could think of a as a "member" of type s, and of b as a member of type t - meaning that it's rather actually an arrow, s→a
- (•): <b>C</b> × <b>D</b> → <b>D</b> is a monoidal action of <b>C</b> on <b>D</b>

<table><tr>
  <th>Name</th><th>Formula</th><th>Meaning</th><th>Code Sample</th></tr>
<tr>
  <td>Adapter</td><td><b>C</b>(s, a) × <b>D</b>(b, t)</td><td>
Two components, one extracts an a from an s, another is a factory that produces a t from b
</td><td>
</td></tr>
<tr>
  <td>Lens</td><td><b>C</b>(s,a)×<b>D</b>(s•b,t)</td><td>
Two components, one exracts an a from an s, another is a factory that,
given an s and a b, produces a t (here <b>C</b> acts on <b>D</b> via (•))
</td><td>

```scala
 view: s => a
 build: s => b => t
```


</td>
</tr>
<tr>
  <td>Monoidal Lens</td><td><b>CCom</b>(s,a)×<b>C</b>(<i>U</i>s×b,t)</td>
<td><b>CCom</b> is the category of cocommutative comonoids; <i>U</i> is the forgetful functor
</td><td></td>
</tr>
<tr>
  <td>Algebraic Lens</td><td><b>C</b>(s,a) × <b>D</b>(<i>M</i>s • b, t)</td>
<td> A pair, an extractor of a from s, and a producer of t from Ms • b. <i>M</i> is a monad. Same as regular lense, but the factory takes <i>M</i>s • b.

When <i>M</i> is <code>List</code>, this lens is called <b>Classifying Lens</b>.

When <i>M</i> is <code>Option</code>, this lens is called <b>Achromatic Lens</b>.
</td><td>

```scala
 view: s => a
 build: M[s] => b => t
```

The case of <i>M</i> is <code>Option</code>:
```scala
 view: s => a
 update: s => b => t
 create: b => t
```


</td>
</tr>
<tr>
  <td>Monadic Lens</td><td><b>C</b>(s,a) × <b>C</b>(s×b, <i>M</i>t)</td><td>Same as the regular lens, but <i>M</i> is a monad, and so we have a side effect when updating</td><td>

```scala
 view: s => a
 build: s => b => M[t]
```

</td>
</tr>
<tr>
  <td>Linear Lens</td><td><b>C</b>(s, t<sup>b</sup> • a)</td><td>
Here t<sup>b</sup> is an internal Hom in <b>C</b> (the right adjoint to ×).
</td><td>

```scala
 putget: s => (b => t, a)
```

</td>

</tr>
<tr>
  <td>Prism </td><td><b>C</b>(s, t•a) × <b>D</b>(b, t)</td><td>
 a prism from (S,T) to (A,B) is a lens from (T,S) to (B,A) in
the opposite categories D<sup>op</sup> and C<sup>op</sup>. However, they can also be seen as optics
from (A, B) to (S, T).
</td><td>

```scala
 decompose: s => (t, a)
 create: b => t
```

</td>
</tr>
<tr>
  <td>Coalg. Prism</td><td><b>C</b>(s, Θt • a) × <b>D</b>(b, t)</td><td>

</td><td>

```scala
cMatch: s => Either[(c, t), a]
build:  b => t
```

</td>
</tr>
<tr>
  <td>Grate</td><td><b>D</b>(a<sup>s</sup> • b, t)</td><td>
Grates create a new structure provided a way of creating a new focus from a
view function.</td><td>

```scala
grate: ((s => a) => b) => t
```

</td>
</tr>
<tr>
  <td>Glass</td><td>
<b>C</b>(s × b<sup>a<sup>s</sup></sup>, t)</td><td>
In functional programming, glasses can be implemented by a single
function glass that takes a way of transforming views into new foci
and uses it to update the data structure.
</td><td>

```scala
glass: ((s => a) => b) => (s => t)
````

</td>
</tr>
<tr>
  <td>Affine Traversal</td><td><b>C</b>(s, t + a × t<sup>b</sup>)</td><td></td>

```scala
access : s -> Either[t, (a, b => t)]
```

<td>
</td>
</tr>
<tr>
  <td>Traversal</td><td><b>C</b>(s,&nbsp;∫<sup>n∈ℕ</sup>a<sup>n</sup>×t<sup>b<sup>n</sup></sup>)</td><td></td><td>

```scala
extract: s => (List[a], List[b] => t)
```

</td>
</tr>
<tr>
  <td>Kaleidoscope</td><td>∫<sub>n∈ℕ</sub> V((b<sup>n</sup>)<sup>a<sup>n</sup></sup>, t<sup>s<sup>n</sup></sup>)</td><td>
Kaleidoscopes are optics for the action of applicative functors.
Known in Haskell programming as the FunList applicative
</td><td>

```scala
aggregate: (List[a] => b) => List[s] => t
```

</td>
</tr>
<tr>
  <td>Getter</td><td><b>C</b>(s, a)</td><td></td><td>

```scala
get: s => a
```

</td>
</tr>
<tr>
  <td>Review</td><td><b>D</b>(b, t)</td><td></td><td>

```scala
review: b => t
```

</td>
</tr>
<tr>
  <td>Setter</td><td><b>C</b>(b<sup>a</sup>, t<sup>s</sup>)</td><td></td><td>

```scala
over: (a => b) => s => t
```

</td>
</tr>
<tr>
  <td>Fold</td><td>V(s,La)</td><td>
The category of foldable functors is the slice category on the list functor
L: V → V, also known as the free monoid functor.
Folds are degenerate optics for the action of foldable functors
</td><td></td>
</tr>
</table>

