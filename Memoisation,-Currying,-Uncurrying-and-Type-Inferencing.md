**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# The Cyclops Functions Module

## Memoisation

com.aol.cyclops.functions.Memoize contains a number of methods for memoising JDK 8 Functional interfaces. Supplier, Callable, Function, BiFunction and Predicates.

### Example memoising a Supplier
```java
		Supplier<Integer> s = Memoize.memoizeSupplier(()->++called);
		assertThat(s.get(),equalTo(1));
		assertThat(s.get(),equalTo(1));
```

Example use in action - [automatic Memoization / caching in simple-react](https://github.com/aol/simple-react/wiki/autoMemoize-(automatic-caching))

## Currying

com.aol.cyclops.functions.Curry provides methods to curry Functions of up to 8 parameters. The package com.aol.cyclops.functions also defines functions of between 3 and 8 parameters to support this.

com.aol.cyclops.functions.CurryConsumer provides methods to curry Consumers of up to 8 parameters.

### Example Currying a BiFunction
```java
		assertThat(Curry.curry2((Integer i, Integer j) -> "" + (i+j) + "hello").apply(1).apply(2),equalTo("3hello"));
```
### Example Currying a Method Reference
```java
      assertThat(Curry.curry2(this::mult).apply(3).apply(2),equalTo(6));
```
## Uncurrying

com.aol.cyclops.functions.Uncurry has methods to uncurry nested curried Functions of up to 8 levels deep.
com.aol.cyclops.functions.UncurryConsumer does the same thing for curried Consumers up to 5 levels deep.

### Example Uncurrying a function to a function that takes 4 parameters
```java
     assertThat(Uncurry.uncurry4((Integer a)->(Integer b)->(Integer c)->(Integer d)->a+b+c+d)
				.apply(1,2,3,4),equalTo(10));
```
## Type inferencing

The class com.aol.cyclops.lambda.utils.Lambda provides static helper methods for defining curried Lambda expressions of up to 8 nested Functions.

Example in conjunction with Lombok val 
```java
     val fn  = λ3((Integer a)-> (Integer b)->(Integer c) -> a+b+c)
```