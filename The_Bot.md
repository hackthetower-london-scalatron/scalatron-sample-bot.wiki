# The Bot

This section describes the code in the [sample bot](https://github.com/hackthetower-london-scalatron/scalatron-sample-bot). 

The project is a standard Sbt project (currently 0.13.9) using [sbt-assembly](https://github.com/sbt/sbt-assembly) to generate a fat jar. The root of the project includes a `Readme` file with instructions on how to package your bot.

## Packaging your bot

You most likely want to test this bot locally, ensuring it behaves as you expect. But first you need to package it as a jar file so `Scalatron` can interact with it.

This project uses [sbt-assembly](https://github.com/sbt/sbt-assembly) to build a fat Jar that contains all dependencies. Run:

```
$ sbt assembly
```

And `ScalatronBot.jar` will be located under `target\scala-2.11\` folder. Then follow `Scalatron` instructions to run it in your local `Scalatron` instance.

## Progression

The code forces you to use some Cats structures when implementing the bot. Please be aware that some method signatures may have been artificially altered for the only reason of forcing you to use datatypes like `Xor`. 

Also, note that only the first 2 levels have *enforced* constraints via method signature. Later stages expect you to refactor code while preserving as much as you can from previous stages. Did you write good tests? ;)

### Entry level to Scala

The entry level is for somebody who has never used Scala before. The codebase is very small and has very few concepts not belonging to the standard library (which can be pointed at so you ignore them by now). As a result it should be easy to get familiar with the code.

Once you understand the codebase, it's time for some TDD. We have provided some basic tests using ScalaTest (see `test` folder). They are very general and basic. Your aims are:

* Current tests are just checking if a result is of a certain type, not any content inside the type. Fix that by adding new tests to check the contents of the types. For example: verify the exact error message returned in a validation failure.
* Write a few additional tests that would cover more scenarios. For example, 
* Add tests for `ControlCenter.processRequest` method. You will need to create a suite from scratch.

After this level your Bot lacks any logic and still can't be user by the game server, but you should have a better grasp of basic scala syntax.

### Basic level

The basic level wants to introduce the player to common constructs in Cats: `Valitaded` and `Xor`

For this level:

* Implement `Ex1ValidateInput.parseInput` to convert the Strings the server sends into ServerCommand instances
* Implement `Ex2BotLogic.processServerCommand` to add your bot logic

After implementing these methods level your Bot can be run in the game server. Congratulations, you can enter the competition!

Now don't forget to add some logic to help your Bot win! Feel free to augment the current test suites with more detailed tests to verify that logic. Have fun :)

### Advanced level

The Bot protocol allows you to send some data as State to the server, which will store it and send it back to you each iteration. The downside of doing this is that we can't use anything else but `String`, and with some character restrictions.

Fortunately Cats provides the `State` datatype, which is aimed to pass state across. Refactor your code so it uses a `State` instance instead of sending any specific state Strings to the server.

More information: http://typelevel.org/cats/tut/state.html

Note that you will need to store the state between iterations somewhere ;)

### Master level

If you have done all the above steps and you have a working bot with a minimum of logic on it, the next step is to make it more functional.

Please read:

* http://virtuslab.com/blog/arrows-monads-and-kleisli-part-i/
* http://typelevel.org/cats/tut/kleisli.html

Now transform your logic so you use a structure as the one described in the article, via `Kleisli` and `Xor`. 

If you complete this part, please help other people stuck in `Cats` concepts.

