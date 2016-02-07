Starting cats

Cats (https://github.com/non/cats) is library for FP in Scala. Various reasons, scalaz (https://github.com/scalaz/scalaz)  split, under Typelevel wing (accesible to more people, typelevel code of conduct http://typelevel.org/conduct.html )

Why Cats? Std library is good enough?

Cats provide
2 ways of looking at it:

- gateway to FP constructs. FP is becoming the go-to way of building concurrent programs along the 'reactive pattern' and streaming libraries. Growing adoption means (IoT popularity?) you probably want to learn a bit more
- Guava of Scala. Guava in JVM provided better ways of doing stuff, CAts does the same (Xor with default Right implementation, or better Equality constructus for Std library classes like Map or List)


Why Cats over Scalaz?

I'm a beginner in many FP constructs. This is personal choice, but  key points in my opinion:

- community aims make it more accessible (Typelevel code of conduct http://typelevel.org/conduct.html)
- as a consequence of above, all those scary operators from Scalaz (+{>?}) not present
- core code easier to understand for a pure beginner


Where to start?

Quite a few good intros to Cats from people involved, will give you good background

- Underscore (slightly outdated but informative): http://underscore.io/blog/posts/2015/06/10/an-introduction-to-cats.html
- Cats - a new library for functional programming in Scala https://www.youtube.com/watch?v=cEVm73XFX4w
- Cats documentation on typeclasses https://non.github.io/cats//typeclasses.html
- Cats documentation on Data Types https://non.github.io/cats//datatypes.html
- Herding Cats: http://eed3si9n.com/herding-cats/ for an in-depth overview of the project


What should I know?

Info taken from above links and summarised, read/watch previous links for more detail:



As a beginner, probably the only relevant Cats components for you are:

- Core: core: Definitions for widely-used type classes and data types.(https://github.com/non/cats/tree/master/core/src/main/scala/cats) 

In the package cats you will find the basic types. Cats reexports some of the types from algebra, which provides very basic facilities like Order and Monoid.

In cats.data there are data types that work with the abstractions defined in cats. These are the tools you are most likely to use in your day-to-day work.

Cats defines syntax is a separate package, as in Scalaz. The tools in this package enrich types with extra methods that makes working with Cats more convenient. We have already seen an example when we imported cats.syntax.apply._ to get the |@| syntax. T

The package cats.std holds type class instances for classes in the standard library, such as Option, List, and Map.

The most relevant documentation will be the Cats documentation on Data Types https://non.github.io/cats//datatypes.html§


You may want to check both laws and tests once you are more familiar with the constructs:

To get familiar with Typeclasses please read helpful CAts documentation https://non.github.io/cats//typeclasses.html

- laws (https://github.com/non/cats/tree/master/laws/src/main/scala/cats/laws) which you can use to understand laws related to FP constructs a bit better (see Moda laws https://github.com/non/cats/blob/master/laws/src/main/scala/cats/laws/MonadLaws.scala)

- tests (tests: Verifies the laws, and runs any other tests.) to see the laws being tested for the corresponding types (for example for Xor https://github.com/non/cats/blob/master/tests/src/test/scala/cats/tests/XorTests.scala)

Contribute?

-


Thanks, feel free to correct me if mistaken via twitter or email :)