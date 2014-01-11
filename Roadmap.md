Scalaz 7.1
----------

### `Unapply`

Currently, the `Unapply` instances are hand-written. This does not make a lot of sense, since this is a very repetitive task and can probably be handled better by code generation.

Task: Investigate whether this is feasible.

Furthermore, things like that don't work yet:

```scala
def unapplyNested[FGA](fga: FGA)(implicit u1: Unapply[Monad, FGA], u2: Unapply[Monad, u1.A]) = ???
```

This can be made to work by adding a type-parameter variant of `Unapply`, as generally done in shapeless:

```scala
trait UnapplyAux[TC[_[_]], MA, M[_], A] {
 // the usual stuff
}
```

`UnapplyAux` can be defined in terms of `Unapply` or the other way round. Task: Find out whether we actually need that, and incorporate it into scalaz.


### Classify traits

**Status: Mostly done as of 7.1.0-M2**

Currently, there are a lot of traits in scalaz which could actually be (abstract, case) classes. For example, `NonEmptyList` could easily be turned into a `case class`. Such a transition is still source-compatible (and will even increase usefulness: pattern matching possible), and helps improving the binary-compatibility story. Transformers are likely affected, too (e.g. `Kleisli`).

Task: `git grep trait`


### SIP-14

**Status: Mostly done as of 7.1.0-M5**

Scala 2.9.3 has SIP-14 (Futures and Promises), too. Since support for 2.9.2 has recently been dropped, we should start moving instances from [scalaz-contrib](https://github.com/typelevel/scalaz-contrib/tree/v0.1.4/scala210) to scalaz proper.


### `FingerTree`, `Rope`, `Cord`

There are almost certainly some bugs and stack overflows hiding in there (look at the tests, and at [b41e157b](https://github.com/scalaz/scalaz/commit/b41e157b0eced814c9c6cc3373eca5dfd7343385), although that one has be fixed already). Also, more fundamentally, [#373](https://github.com/scalaz/scalaz/issues/373).

Task: Fix those bugs. Compare performance to Scala's `Vector`.


### General cleanup

Task: Investigate whether data types like `scalaz.Alpha`, `scalaz.CharSet`, `scalaz.Digit`, ... are actually used, and consider moving them to scalaz-contrib.

Task: Fix some Unicode mess, and make sure that they are consistent, as outlined [here](https://github.com/scalaz/scalaz/issues/482) and [there](https://groups.google.com/d/msg/scalaz/hg78gCuNyXU/XQdwPWetQjUJ).

### Deprecate `typelevel`

**Status: Deprecated as of 7.1.0-M4**

People should really be using shapeless. But `scalaz-typelevel` does have some goodies, e.g. `Func` and type-safe `printf`. Move these to [shapeless-contrib](https://github.com/typelevel/shapeless-contrib), based on shapeless' `HList` implementation.


### More tests

We need more tests. Random ideas: tests for all our instances for tagged types (e.g. `MinVal`/`MaxVal`/...), `Zipper`, `Rope`.


Scalaz 7.2
----------

### Dropping support for Scala 2.9.x

That would allow us to get rid of tagged types and use value classes instead. That would automatically solve problems like [#338](https://github.com/scalaz/scalaz/issues/338).


### Type classes

Finally drop `Length`, `Index` and `Each`.