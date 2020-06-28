# Logic of Elementary Topos

## Definition
A topos T is a CCC with a subobject classifier Ω - such an object, with a monomorphism true: 1 ↣ Ω that any monomorphism f: A ↣ B is a pullback <a href="http://presheaf.com/?d=du6s2f71183h5t82z1f4h6k202v5s22"><img src="http://presheaf.com/cache/du6s2f71183h5t82z1f4h6k202v5s22.png" title="click to go to presheaf.com for editing"/></a>

It was a definition. For a topos, we can define logical operations in Ω.

## Logical Values

### true: 1 ↣ Ω
Provided by the definition.

### false: 1 ↣ Ω

false is an arrow that classifies 0 ↣ 1, where 0 is an initial object of T:<br/>
<a href="http://presheaf.com/?d=d2l4o4h2z1s662p1x623f232s5t1o1v20"><img src="http://presheaf.com/cache/d2l4o4h2z1s662p1x623f232s5t1o1v20.png" title="click to go to presheaf.com for editing"/></a>

Ω does not have to have just two points, and it does not have to consist of just points. More, 0 and 1 don't have to be two distinct points; they can be the same point, in which case the topos T is degenerate (or is there a better word?)

## Logical Connectives
We can define the three usual connectives, ∧, ∨, ⇒

### Conjunction ∧: Ω×Ω → Ω
It's a classifying arrow χ<sub>(true,true)</sub> for the monomorphism (true,true): 1 ↣ Ω×Ω:<br/>
<a href="http://presheaf.com/?d=d3h23711m2k28j325c62522o5m2h2226"><img src="http://presheaf.com/cache/d3h23711m2k28j325c62522o5m2h2226.png" title="click to go to presheaf.com for editing"/></a>
(source: Johnstone, 1.49)

### Implication ⇒: Ω×Ω → Ω
Implication is a classifying arrow χ<sub>(Ω<sub>1</sub> ↣ Ω×Ω)</sub><br>:
<a href="http://presheaf.com/?d=d232qj533j1m262vd73601j1w126d2e"><img src="http://presheaf.com/cache/d232qj533j1m262vd73601j1w126d2e.png" title="click to go to presheaf.com for editing"/></a><br/>
Where Ω<sub>1</sub> is a "partial order" on Ω, that is, an equalizer of first projection \pi<sub>1</sub> and conjunction ∧:<br/>
<a href="http://presheaf.com/?d=d4i2y3n135z1h5j3q2m2s6r6a634g5r3m"><img src="http://presheaf.com/cache/d4i2y3n135z1h5j3q2m2s6r6a634g5r3m.png" title="click to go to presheaf.com for editing"/></a>




Source: [Johnstone, "Topos Theory"](https://www.amazon.com/Topos-Theory-Dover-Books-Mathematics/dp/0486493369)