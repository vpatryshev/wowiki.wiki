[FP Jargon Reference](https://github.com/hemanth/functional-programming-jargon)
[all morphisms chart](https://twitter.com/bgavran3/status/1527420799950503971/photo/1)

## Misc+
- [Szulc, "Let's write some FP code", youtube](https://www.scalapeno2018.com/videos?pgid=jjnyrr8j-db1d4eae-840e-46ae-8fd5-066f5203d6c1)
- [Course of Advanced Functional Programming (youtube)](https://www.youtube.com/playlist?list=PLF1Z-APd9zK5uFc8FKr_di9bfsYv8-lbc)
- [Functional Programming Jargon](https://functional.works-hub.com/learn/Functional-Programming-Jargon)
- [J. de Goes, Glossary of FP](https://degoes.net/articles/fp-glossary)
- [All Kiselyov's stuff](https://okmij.org/ftp/)
- [Kiselyov etc, Extended Effects](https://legacy.cs.indiana.edu/~sabry/papers/exteff.pdf)
- [Kiselyov et al, Finally Tagless, Partially Evaluated](http://okmij.org/ftp/tagless-final/JFP.pdf)
- [Kiselyov, Typed Tagless Final Interpreters](http://okmij.org/ftp/tagless-final/course/lecture.pdf)
- [Bauer, Pretnar, Programming with Algebraic Effects and Handlers](http://math.andrej.com/wp-content/uploads/2012/03/eff.pdf)
- [Describing Data...with free applicative functors (and more)—Kris Nuttycombe](https://www.youtube.com/watch?v=oRLkb6mqvVM)
- [Capriotti, Free Applicative Functors](https://arxiv.org/abs/1403.0749)
- [Functional Design Patterns](https://www.slideshare.net/ScottWlaschin/fp-patterns-ndc-london2014)
- [VARMO VENE, CATEGORICAL PROGRAMMING WITH INDUCTIVE AND COINDUCTIVE TYPES](https://kodu.ut.ee/~varmo/papers/thesis.pdf)
- [Data.Functor.Foldable](https://hackage.haskell.org/package/recursion-schemes-5.2.1/docs/Data-Functor-Foldable.html)
- [Bird, Patterson, Generalised Folds for Nested Datatypes](http://citeseer.ist.psu.edu/viewdoc/download;jsessionid=19E9FE6EF8EE51EDD2D7959E6D8F2676?doi=10.1.1.42.1517&rep=rep1&type=pdf)
- [J.Reynolds, Using category theory to design implicit conversions and generic operators](http://www.cs.cmu.edu/afs/cs/user/jcr/ftp/cattheodesign.pdf)
- [Gibbons, Comprehending Ringads](http://www.cs.ox.ac.uk/jeremy.gibbons/publications/ringads.pdf)
- [Hinze, Kan Extensions for Program Optimisation](http://www.cs.ox.ac.uk/ralf.hinze/Kan.pdf)
- [The Essence of Iterator Pattern](http://www.comlab.ox.ac.uk/jeremy.gibbons/publications/iterator.pdf)
- [Torre-Borre, Essence of Iterator Pattern](http://etorreborre.blogspot.com/2011/06/essence-of-iterator-pattern.html)
- [Three Popular FP Myths](https://vpatryshev.wordpress.com/2017/01/07/three-popular-fp-myths)
- [Neural Networks, Types, and Functional Programming](http://colah.github.io/posts/2015-09-NN-Types-FP/)
- [Tony Morris, Flip-Cons (youtube)](https://www.youtube.com/watch?v=GPwtT31zKRY)
- [Tony Morris, Zippers](https://github.com/system-f/zippers)
- [Altenkirch, Categories for the lazy functional programmer](https://www.cs.nott.ac.uk/~psztxa/mgs.2022/index.html)
- [Erik Meijer on FP](http://queue.acm.org/detail.cfm?id=2611829)
- [Winitzki, Science of Functional Programming](https://app.box.com/s/6ldj949a42fmt2uqcslfjjcugugxsiee)
- [Chris Penner, Optics by Example](https://leanpub.com/optics-by-example)
i
## Lambda
- [Federico Aschieri, Francesco A. Genco, ⅋ means Parallel: Multiplicative Linear Logic Proofs as
Concurrent Functional Programs)
- [Xiaojuan Cai, Yuxi Fu, The λ-calculus in the π-calculus](http://basics.sjtu.edu.cn/~yuxi/papers/Lambda_in_Pi.pdf)
- [Barendregt, Lambda Calculus (pdf)](https://ttic.uchicago.edu/~dreyer/course/papers/barendregt.pdf)
- [Барендрегт, Ламбда-исчисление (пдф)](http://inis.jinr.ru/sl/vol2/Mathematics/%D0%9C%D0%B0%D1%82.%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0/%D0%91%D0%B0%D1%80%D0%B5%D0%BD%D0%B4%D1%80%D0%B5%D0%B3%D1%82,_%D0%9B%D0%B0%D0%BC%D0%B1%D0%B4%D0%B0-%D0%B8%D1%81%D1%87%D0%B8%D1%81%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5,1985.pdf)
- [History of Lambda-calculus and Combinatory Logic](http://www.users.waitrose.com/~hindley/SomePapers_PDFs/2006CarHin,HistlamRp.pdf)
- [Lambda for dummies](http://palmstroem.blogspot.com/2012/05/lambda-calculus-for-absolute-dummies.html?m=1&goback=.gde_41001_member_5796825318920589312#%21)
- [Y-combinator](https://medium.com/@ayanonagon/the-y-combinator-no-not-that-one-7268d8d9c46)
- [Augustss, "Lambda, polymorphic lambda, etc"](http://augustss.blogspot.com/2007/10/simpler-easier-in-recent-paper-simply.html)
- [Linear Lambda Calculus](http://oleg.fi/gists/posts/2019-06-26-linear-church-encodings.html)
- [Mogensen-Scott encoding](https://en.wikipedia.org/wiki/Mogensen%E2%80%93Scott_encoding)
- [A Theory of Changes for Higher-Order Languages - Incrementalizing λ-Calculi by Static Differentiation](https://arxiv.org/abs/1312.0658)
- [Fokkinga, Data Type Laws without Signatures](https://maartenfokkinga.github.io/utwente/mmf91h.pdf)

### Some Combinators
- <code>ι = λf.((fS)K)</code>
- <code>C = λfλgλx f(gx)</code> // just composition
- <code>L = λxλf = f x x</code> // lifting (?)
- <code>S = λcLc</code> // e.g.

## Languages
### Haskell
- [Where did bind come from](https://stackoverflow.com/questions/21556158/where-did-bind-come-from/21556356#21556356)
- [tio.run](https://tio.run/)
- [Adventures in Classical-Land, by Dan Piponi](https://wiki.haskell.org/wikiupload/1/14/TMR-Issue6.pdf)
- [Д.Шевченко, Хаскель](https://www.ohaskell.guide/) [pdf](https://www.ohaskell.guide/pdf/ohaskell.pdf)
- [Макеев, Haskell](http://greg.southural.ru/science/MakeevGA-Haskell.pdf)
- [djinn: Generate Haskell code from a type](https://hackage.haskell.org/package/djinn)
- [nponeccop/haskell-exercises](https://github.com/nponeccop/haskell-exercises)
- [Write you a Haskell](http://dev.stephendiehl.com/fun/)
- [Set in Haskell](http://hackage.haskell.org/package/containers-0.6.0.1/docs/src/Data.Set.Internal.html#Set)
- [Higher-order Type-level Programming in Haskell](https://www.microsoft.com/en-us/research/uploads/prod/2019/03/ho-haskell.pdf)
- [Kowalnik](https://github.com/kowainik)
- [Ben Rudiak-Gould, Alan Mycroft, and Simon Peyton Jones, Haskell Is Not Not ML](https://www.microsoft.com/en-us/research/wp-content/uploads/2006/01/not-not-ml.pdf)
- [clintonmead/haskell_bits](https://github.com/clintonmead/haskell_bits)
- [Milewski, Recursion Schemes for Higher Algebras](https://bartoszmilewski.com/2018/08/20/recursion-schemes-for-higher-algebras)
- [Conal Elliott, Can functional programming be liberated from the von Neumann paradigm?](http://conal.net/blog/posts/can-functional-programming-be-liberated-from-the-von-neumann-paradigm)
- [Haskell programmer evolution](http://www.willamette.edu/~fruehr/haskell/evolution.html)
#### Monads
- [A Haskell monad for infinite search in finite time](http://math.andrej.com/2008/11/21/a-haskell-monad-for-infinite-search-in-finite-time/)
- [The Mother of All Monads](http://blog.sigfpe.com/2008/12/mother-of-all-monads.html)



### Coq
- [Logical Verification Course Notes](http://cs.ru.nl/~freek/courses/tt-2016/public/notes.pdf)

### Other
- [Eta - modern Haskell for JVM](https://github.com/typelead/eta)
- [Gherkin, a dialect of Lisp](https://github.com/alandipert/gherkin)
- [F* language](https://www.fstar-lang.org/#introduction)
- [Verse (SPJ)](https://simon.peytonjones.org/assets/pdfs/haskell-exchange-22.pdf)

## Types
- [Inheritance is not Subtyping](http://www.cs.utexas.edu/~wcook/papers/InheritanceSubtyping90/CookPOPL90.pdf)
- [Reynolds, Types, Abstraction, and Parametric Polymorphism](http://www.cse.chalmers.se/edu/year/2010/course/DAT140_Types/Reynolds_typesabpara.pdf)
- [Programming in Martin-Löf ’s Type Theory](http://www.cse.chalmers.se/research/group/logic/book/book.pdf)
- [CATEGORICAL PROGRAMMING WITH INDUCTIVE AND COINDUCTIVE TYPES, VARMO VENE](https://kodu.ut.ee/~varmo/papers/thesis.pdf)
- [Typestate-Oriented Programming](http://www.cs.cmu.edu/~aldrich/papers/onward2009-state.pdf)
- [Impredicative Encodings of Inductive Types in HoTT](https://homotopytypetheory.org/2017/10/11/impredicative-encodings-of-inductive-types-in-hott/)
- [Substructural type systems](https://en.wikipedia.org/wiki/Substructural_type_system)
- [Oregon 2014, "Types, Logic, Semantics, and Verification"](https://www.cs.uoregon.edu/research/summerschool/summer14/curriculum.html)
- [The Little Typer](https://ru.b-ok2.org/book/3653198/b93f95)
- [The Little Typer: Pie, github](https://github.com/the-little-typer/pie)
- [A simple type-theoretic language: Mini-TT](http://www.cse.chalmers.se/~bengt/papers/GKminiTT.pdf)
- [On Understanding Data Abstraction, Revisited](http://www.cs.utexas.edu/~wcook/Drafts/2009/essay.pdf)
- [Final data types and their specification](https://dl.acm.org/doi/pdf/10.1145/357195.357202)
- [Tarmo Uustalo, Types for Proofs and Programs](http://www.cse.chalmers.se/research/group/logic/Types/Uustalo-lectures.pdf)
- [Luca Cardelli, Peter Wegner, On Understanding Types, Data Abstraction, and Polymorphism](http://lucacardelli.name/Papers/OnUnderstanding.A4.pdf)
- [A tour of some useful recursive types](https://medium.com/@jaredtobin/a-tour-of-some-useful-recursive-types-8fa8e423b5b9#.y35qaw5sv)
- [Principal Type Schemes for Functional Programs with Overloading and Subtyping](http://users.cis.fiu.edu/~smithg/papers/scp94.pdf)

### ADT
- [Algebraic Data Types in JS (package)](https://www.npmjs.com/package/adt)
- [The Algebra of Algebraic Data Types BY TONY MORRIS](https://about.chatroulette.com/posts/algebraic-data-types/)
- [Scott encoding of Algebraic Data Types](https://kseo.github.io/posts/2016-12-13-scott-encoding.html)

### Dependent Types
- [Andrej Bauer Philipp G. Haselwarter
Peter LeFanu Lumsdaine, A general definition of dependent type theories](https://arxiv.org/pdf/2009.05539.pdf)
- [Linear Dependent Types for Differential Privacy](https://www.cis.upenn.edu/~ahae/papers/dfuzz-popl2013.pdf)
- [Checking Dependent Types with Normalization by Evaluation: A Tutorial](http://davidchristiansen.dk/tutorials/nbe/)
- [Checking Dependent Types with Normalization by Evaluation: A Tutorial (Haskell Version)](https://davidchristiansen.dk/tutorials/implementing-types-hs.pdf)
- [Adam Chlipala, Certified Programming with Dependent Types](http://adam.chlipala.net/cpdt/)
- [Marcin Rzeźnicki, Path dependent types: Modeling algebraic structures has never been easier](http://virtuslab.com/blog/path-dependent-types-modeling-algebraic-structures-has-never-been-easier-2/)

### Optics
- [Optics by Example, book](https://leanpub.com/optics-by-example)
- [An Intuition for Optics BY TONY MORRIS](https://about.chatroulette.com/posts/optics/)
- [Morris, An Intuition for Optics](https://www.scalapeno2018.com/videos?pgid=jjnyrr8j-db1d4eae-840e-46ae-8fd5-066f5203d6c1)
- [Keno Fischer, Terminology, autodifferentiation, optical functors, Julia](https://gist.github.com/Keno/4a6507b75288b1fe671e9d1cc683014f)


## Concurrency
- [Non-blocking transaction atomicity](http://www.bailis.org/blog/non-blocking-transactional-atomicity/)
- [Existential Type Blog](https://existentialtype.wordpress.com/), [Parallelism is not Concurrerncy](https://existentialtype.wordpress.com/2011/03/17/parallelism-is-not-concurrency/)

## Monads, Comonads, Applicatives
- [Roman Cheplyaka, Flavors of Applicative Functors](https://ro-che.info/articles/2013-03-31-flavours-of-free-applicative-functors)
- [gist of applicative functor not a monad, in Scala](https://gist.github.com/vpatryshev/49fec9fc9a49fe45d36234db5af81a03)
- [Stream Monad](https://juan-gandhi.dreamwidth.org/3653359.html)
- [From monoids to near-semirings: the essence of MonadPlus and Alternative](https://legacy.cs.indiana.edu/~rrnewton/papers/icfp15_adaptive_data.pdf)
- [Okmij, Continuations and Delimited Control](http://okmij.org/ftp/continuations/)
- [Partiality is an effect](http://www.cs.ox.ac.uk/ralf.hinze/WG2.8/22/slides/tarmo.pdf) (they discovered Kleisli?)
- [The Continuation Passing Transform and the Yoneda Embedding](https://golem.ph.utexas.edu/category/2008/01/the_continuation_passing_trans.html)
- [Oleg Kiselyov, Hiromi Ishii, "Freer Monads, More Extensible Effects"](http://okmij.org/ftp/Haskell/extensible/more.pdf)
- [Zippers and Comonads](http://mth.io/talks/zippers-and-comonads/#/52)
- [Tim Perrett, Understanding the State Monad](https://timperrett.com/2013/11/25/understanding-state-monad/)
- [Simon PEYTON JONES, Tackling the Awkward Squad: monadic input/output, concurrency, exceptions, and foreign-language calls in Haskell](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/mark.pdf?from=http%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fum%2Fpeople%2Fsimonpj%2Fpapers%2Fmarktoberdorf%2Fmark.pdf)
- [Greg Meredith, CtrlShift](https://drive.google.com/file/d/0B5I9qM5f_1cfeGlMRUllMnRsZGc/view)
- [Монады и Аппликативы (monads and applicatives, in Russian](https://juan-gandhi.dreamwidth.org/1853116.html)
- [De Goes, No More Transformers: High-Performance Effects in Scalaz 8](https://degoes.net/articles/effects-without-transformers)
- [Yokota, Stacking Futures with Either](https://eed3si9n.com/herding-cats/stacking-future-and-either.html)
- [Yokota, Monad Transformers](https://eed3si9n.com/learning-scalaz/Monad+transformers.html)
- [Oleksandr Manzyuk, Calculating monad transformers with category theory](https://oleksandrmanzyuk.files.wordpress.com/2012/02/calc-mts-with-cat-th1.pdf)
- [Lucius Gregory Meredith, Beyond the monadic API for delimited continuations(https://drive.google.com/file/d/0B5I9qM5f_1cfeGlMRUllMnRsZGc/view)
- [Leinster, Where Do Monads Come From](https://golem.ph.utexas.edu/category/2012/09/where_do_monads_come_from.html#c042100)
- [A Comonad of Graph Decomposition](https://blog.higher-order.com/)

## Other links
- [Railway-oriented programming](https://fsharpforfunandprofit.com/posts/recipe-part2/)
- [Zraffer, linvect](https://gist.github.com/zraffer/b79bca5627a103ed5b255233065076aa)
- [Exceeder, Presheaf.js](https://github.com/exceeder/presheaf/tree/master/public/js)
- [de Goes, Tagless Horror](https://degoes.net/articles/tagless-horror)
- [de Goes, Effects without Transformers](https://degoes.net/articles/effects-without-transformers)
- [Shapeless Party Tricks in the Enterprise](https://github.com/ceedubs/shapeless-party-tricks-in-the-enterprise)
- [A.Konovalov](https://alexknvl.com/posts/)
- [A.Konovalov tweets](https://twitter.com/alexknvl)
- [The Scalable Commutativity Rule:
Designing Scalable Software for Multicore Processors](http://www.read.seas.harvard.edu/~kohler/pubs/clements13scalable.pdf)
- [Styles of config propagation: Manual, Implicits, DynamicVariable, Reader](https://gist.github.com/retronym/1395578)
- [Milewski, Tambara Modules](https://bartoszmilewski.com/2016/01/21/tambara-modules/)
- [Milewski, Profunctor Optics](https://bartoszmilewski.com/2017/07/07/profunctor-optics-the-categorical-view/)
- [Tardis. Программируем на машине времени](https://lambdasoft.ru/posts/2016-03-05--tardis.html)
- [Theory of concatenative combinators](http://tunes.org/~iepos/joy.html)
- [Partial Evaluation and Automatic Program Generation](http://www.itu.dk/people/sestoft/pebook/jonesgomardsestoft-a4.pdf)
- [adaptive lock-free maps](https://legacy.cs.indiana.edu/~rrnewton/papers/icfp15_adaptive_data.pdf)
- [Fun with semirings: a functional pearl on the abuse of linear algebra](https://www.semanticscholar.org/paper/Fun-with-semirings%3A-a-functional-pearl-on-the-abuse-Dolan/2e43477e26a54b2d1a046c214055faee7ebc3544?p2df)
- [Ralf Hinze, Lifting Operators and Laws](http://www.cs.ox.ac.uk/ralf.hinze/Lifting.pdf)
- [Extensibility for the Masses. Practical Extensibility with Object Algebras](https://www.cs.utexas.edu/~wcook/Drafts/2012/ecoop2012.pdf)
- [thedeemon. колдунство реификации](http://thedeemon.livejournal.com/67223.html)
- [The exp-log normal form of types](https://arxiv.org/pdf/1502.04634v4.pdf)
- [Combining algebraic effects with continuations](http://www.sciencedirect.com/science/article/pii/S0304397506009157)
- [Y.Lafont, The linear abstract machine](http://www.sciencedirect.com/science/article/pii/0304397588901004)
- [Pierre-Evariste Dagand, Conor McBride, Elaborating Inductive Definitions](https://arxiv.org/pdf/1210.6390.pdf?t=1&cn=ZmxleGlibGVfcmVjcw%3D%3D&refsrc=email&iid=db4ef77c29754736b8d998ba48c93eb2&uid=32086352&nid=244+289476616)
- [union types in C++](https://habr.com/ru/post/415737/)
- [Conor McBride, Turing-Completeness Totally Free](https://personal.cis.strath.ac.uk/conor.mcbride/TotallyFree.pdf)
- [functional TV](https://www.youtube.com/user/FunctionalTV)
- [S<sup>m</sup><sub>n</sub> theorem](https://en.wikipedia.org/wiki/Smn_theorem) (also called the translation lemma, parameter theorem, and the parameterization theorem) for a given programming language and positive integers m and n, there exists a particular algorithm that accepts as input the source code of a program with m + n free variables, together with m values. This algorithm generates source code that effectively substitutes the values for the first m free variables, leaving the rest of the variables free.
- [Abstract Syntax and Variable Binding](http://homepages.inf.ed.ac.uk/gdp/publications/Abstract_Syn.pdf)
- [APLicative Programming with Naperian Functors - Jeremy Gibbons (video)](https://www.youtube.com/watch?v=D1sT0xNrHIQ)
- [Peeling the Banana: Recursion Schemes from First Principles - Zainab Ali (video)](https://www.youtube.com/watch?v=XZ9nPZbaYfE)








