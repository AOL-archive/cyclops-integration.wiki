**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

OptionalT
========

OptionalT class allow you to manipulate an Optional/s wrapped inside any other monad type (via AnyM).

[OptionalT](http://static.javadoc.io/com.aol.cyclops/cyclops-monad-api/7.1.0/com/aol/cyclops/lambda/monads/transformers/OptionalT.html)

### Other monad transformers in Cyclops

* [StreamT](http://static.javadoc.io/com.aol.cyclops/cyclops-monad-api/7.1.0/com/aol/cyclops/lambda/monads/transformers/StreamT.html)
* [StreamableT](http://static.javadoc.io/com.aol.cyclops/cyclops-monad-api/7.1.0/com/aol/cyclops/lambda/monads/transformers/StreamableT.html)
* [CompletableFutureT](http://static.javadoc.io/com.aol.cyclops/cyclops-monad-api/7.1.0/com/aol/cyclops/lambda/monads/transformers/CompletableFutureT.html)
* [ListT](http://static.javadoc.io/com.aol.cyclops/cyclops-monad-api/7.1.0/com/aol/cyclops/lambda/monads/transformers/ListT.html)
* [SetT](http://static.javadoc.io/com.aol.cyclops/cyclops-monad-api/7.1.0/com/aol/cyclops/lambda/monads/transformers/SetT.html)
* [TryT](http://static.javadoc.io/com.aol.cyclops/cyclops-try/7.1.0/com/aol/cyclops/trycatch/TryT.html)

Creating OptionalT
------------------
You can build OptionalT from AnyM using methods `fromAnyM` or `of`.
```java
OptionalT<Integer> optionalInteger = OptionalT.of(AnyM.<Integer> fromArray(4).map(Optional::of));
OptionalT<Integer> optionalInteger2 = OptionalT.fromAnyM(AnyM.<Integer> ofNullable(4));
```


Transforming OptionalT
--------------
Main feature of OptionalT is ability to perform data transformation using it. You can use `map` method

```java
OptionalT<Integer> optionalInteger2 = OptionalT.fromAnyM(AnyM.<Double> ofNullable(4)).map(s -> s.intValue());
```

in case you need to use partial function you can use `flatMap`

```java
private OptionalT<Integer> fromDouble(Double d) {
//either return something or nothing
}
OptionalT<Integer> optionalInteger = OptionalT.fromAnyM(AnyM.<Double> ofNullable(4)).flatMap(this::fromDouble);
```

OptionalT also support lifting. So if you can convert you `A -> B` function to `OptionalT<A> -> OptionalT<B>` 
function using lift method
```java
Function<OptionalT<String>, OptionalT<Integer>> f = OptionalT.lift((String string) -> string.length());
```
In case you need two argument function you can use lift
```java
BiFunction<OptionalT<String>, OptionalT<String>, OptionalT<Integer>> f = OptionalT
				.lift2((String s1, String s2) -> s1.length() * s2.length());
```
