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
Two components, one extracts an a from an s, another produces a t from b
</td><td>
</td></tr>
<tr>
  <td>Lens</td><td><b>C</b>(s,a)×<b>D</b>(s•b,t)</td><td>
Two components, one exracts an a from an s, another,
given an s and a b, produces a t (here <b>C</b> acts on <b>D</b> via (•)
</td><td>

```scala
 view: s => a
 update: s => b => t
```


</td>
</tr>
<tr>
  <td>Monoidal Lens</td><td><b>CCom</b>(s,a)×<b>C</b>(<i>U</i>s×b,t)</td>
<td><b>CCom</b> is the category of cocommutative comonoids; <i>U</i> is the forgetful functor
</td><td></td>
</tr>
<tr>
  <td>Algebraic Lens</td><td><b>C</b>(s,a) × <b>D</b>(Ψs • b, t)</td><td></td><td></td>
</tr>
<tr>
  <td>Monadic Lens</td><td><b>C</b>(s,a) × <b>C</b>b>(s×b, Mt)</td><td>Same as the regular lens, but M is a monad, and so we have a side effect when updating</td><td>

```scala
 view: s => a
 update: s => b => M[t]
```

</td>
</tr>
<tr>
  <td>Linear Lens</td><td><b>C</b>(s, {b, t} • a)</td><td></td><td></td>
</tr>
<tr>
  <td>Prism </td><td><b>C</b>(s, t•a) × <b>D</b>(b, t)</td><td></td><td></td>
</tr>
<tr>
  <td>Coalg. Prism</td><td><b>C</b>(s, Θt • a) × <b>D</b>(b, t)</td><td></td><td></td>
</tr>
<tr>
  <td>Grate</td><td><b>D</b>({s, a} • b, t)</td><td></td><td></td>
</tr>
<tr>
  <td>Glass</td><td><b>C</b>(s × [[s, a], b], t)</td><td></td><td></td>
</tr>
<tr>
  <td>Affine Traversal</td><td><b>C</b>(s, t + a × {b, t})</td><td></td><td></td>
</tr>
<tr>
  <td>Traversal</td><td>V(s,∫<sup>n</sup>a<sup>n</sup>×[b<sup>n</sup>,T])×[b<sup>n</sup>,t])</td><td></td><td></td>
</tr>
<tr>
  <td>Kaleidoscope</td><td>∫<sub>n</sub> V([a<sup>n</sup>, b], [s<sup>n</sup>, t])</td><td></td><td></td>
</tr>
<tr>
  <td>Setter</td><td>V([a, b], [s, t])</td><td></td><td></td>
</tr>
<tr>
  <td>Fold</td><td>V(s,La)</td><td></td><td></td>
</tr>
</table>

