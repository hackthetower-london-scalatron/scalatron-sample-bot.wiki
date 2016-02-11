# Discover Cats

[Cats](https://github.com/typelevel/cats) is library for Functional Programming in Scala. Various reasons a group of people decided to split from [Scalaz](https://github.com/scalaz/scalaz) an create their own replacement, under Typelevel's brand. 

## What's Typelevel?

[Typelevel](http://typelevel.org/) is an inclusive community that has provided a lot of great tools to Scala developers. They also provide a [code of conduct](http://typelevel.org/conduct.html) which all their projects comply with. This is very relevant, as it helps to keep an open and inclusive community that will help you.

Typelevel is a great place to start learning advanced Scala and functional programming, you should visit their [Gitter](https://gitter.im/orgs/typelevel/rooms)!

DISCLAIMER: I'm not affiliated with Typelevel but I work with some of their members

## Why Cats? Isn't Std library good enough?

For Java developers, you could think about Cats like an equivalent of Guava. For those who don't know about it, [Guava](https://en.wikipedia.org/wiki/Google_Guava) is a set of libraries that provide very much needed utilities and collections. If you code in Java you don't need Guava, but as many Java developers will tell you, not using it in a serious project is not really an option.

Cats, with caveats, is a library of similar impact in Scala, as is Scalaz. It provides datatypes that are strictly better than the ones in the standard library (Xor is better than std's Either due to its bias). But it also exposes you to functional programming concepts which, as you progress, will help you use Scala in a better way than just "Java without semicolons".


## Why Cats and not Scalaz?

This one is personal :) No, no that way of personal! I'm still a beginner in functional programming. Years ago, when I tried to learn Scalaz it was a wall I couldn't climb. Abuse of symbolic operators plus a community that was quoting Haskell all the time didn't help and I thought that Scalaz wasn't necessary, it was just a 'nerd choice' (yes, me saying that) and I could be happy with just the Stb lib.

Now I know better and I understand how useful Scalaz is, but I still believe Cats is a better gateway. The community aims to make it more accessible, as seen with their [code of conduct](http://typelevel.org/conduct.html). They are using less symbolic operators. They provide good documentation. And they know you want to learn Scala, not Haskell, which helps (although many will be happy to guide you in both!)


## Where to start?

You can start with these links that will you you context on the project. They are from people involved and give a great overview:

- [Underscore](http://underscore.io/blog/posts/2015/06/10/an-introduction-to-cats.html) (slightly outdated but informative): 
- [Cats - a new library for functional programming in Scala](https://www.youtube.com/watch?v=cEVm73XFX4w) (video)

Next you want to read about the datatypes Cats provides:

- Cats documentation on [Data Types](https://non.github.io/cats//datatypes.html)
- [Herding Cats](http://eed3si9n.com/herding-cats/) for a more detailed description of some types

Once you are comfortable with the above, you may want to move to advances topics like typeclasses:

- [Type Programming](http://stackoverflow.com/questions/4415511/scala-type-programming-resources#answer-4443972) (Stackoverflow answer)
- Cats documentation on [typeclasses](https://non.github.io/cats//typeclasses.html)
- [Functors, Applicatives, and Monads](https://thedet.wordpress.com/2012/04/28/functors-monads-applicatives-can-be-so-simple/)

