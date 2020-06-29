# Logic of Elementary Topos

## Definition
A topos T is a CCC with a subobject classifier Ω - such an object, with a monomorphism true: 1 ↣ Ω that any monomorphism f: A ↣ B is a pullback <a href="http://presheaf.com/?d=du6s2f71183h5t82z1f4h6k202v5s22"><img src="http://presheaf.com/cache/du6s2f71183h5t82z1f4h6k202v5s22.png" title="click to go to presheaf.com for editing"/></a><br/>
for some χ<sub>f</sub>. This arrow, χ<sub>f</sub>, is called a classifying arrow for f (it's like a characteristic function for a set inclusion).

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
Implication is a classifying arrow χ<sub>(Ω<sub>1</sub> ↣ Ω×Ω)</sub>:<br/>
<a href="http://presheaf.com/?d=d4d5d5u6m6r5d1yv2864542d4of6l63"><img src="http://presheaf.com/cache/d4d5d5u6m6r5d1yv2864542d4of6l63.png" title="click to go to presheaf.com for editing"/></a></a><br/>
Where Ω<sub>1</sub> is a "partial order" on Ω, that is, an equalizer of first projection π<sub>1</sub> and conjunction ∧:<br/>
<a href="http://presheaf.com/?d=d4i2y3n135z1h5j3q2m2s6r6a634g5r3m"><img src="http://presheaf.com/cache/d4i2y3n135z1h5j3q2m2s6r6a634g5r3m.png" title="click to go to presheaf.com for editing"/></a>

(source: Johnstone, 3.51)

### Disjunction ∨: Ω×Ω → Ω
This is the hardest part.
Disjunction is build using union of subobjects. So, let's build a union first.

#### Union of Subobjects
Given X<sub>1</sub> ↣ X and X<sub>2</sub> ↣ X, we build X<sub>1</sub>∩X<sub>1</sub> ↣ X, and then a pushout<br/>
<a href="http://presheaf.com/?d=d5g71d2o4s3s3g2a67582w52n26223z"><img src="http://presheaf.com/cache/d5g71d2o4s3s3g2a67582w52n26223z.png" title="click to go to presheaf.com for editing"/></a>.<br/>
It's easy to show that we have a subobject, X<sub>1</sub>∪X<sub>2</sub>↣ X.

Now let's build a disjunction ∨.
Ω×Ω has two subobjects, <a href="http://presheaf.com/?d=d6u46533j61p6m2f3x455y5t32gmo"><img src="http://presheaf.com/cache/d6u46533j61p6m2f3x455y5t32gmo.png" title="click to go to presheaf.com for editing"/></a> and <a href="http://presheaf.com/?d=d731t3j6y273555705n5fs515lh201v"><img src="http://presheaf.com/cache/d731t3j6y273555705n5fs515lh201v.png" title="click to go to presheaf.com for editing"/></a>; denote the union of these two subobjects as Ω<sub>U</sub>.<br/>
Disjunction ∨: Ω×Ω → Ω is the classifying arrow χ<sub>Ω<sub>U</sub> ↣ Ω×Ω</sub>:<br/>
<a href="http://presheaf.com/?d=d1z62631w1g6l6v575c6a3z48371736b"><img src="http://presheaf.com/cache/d1z62631w1g6l6v575c6a3z48371736b.png" title="click to go to presheaf.com for editing"/></a>

(source: Johnstone 3.51, 1.55)

### Negation ¬: Ω → Ω
Negation is a composition of <a href="http://presheaf.com/?d=d1c2q422w6qr6h46104v5t272a6q1m27"><img src="http://presheaf.com/cache/d1c2q422w6qr6h46104v5t272a6q1m27.png" title="click to go to presheaf.com for editing"/></a> and implication ⇒.

Source: [Johnstone, "Topos Theory"](https://www.amazon.com/Topos-Theory-Dover-Books-Mathematics/dp/0486493369)