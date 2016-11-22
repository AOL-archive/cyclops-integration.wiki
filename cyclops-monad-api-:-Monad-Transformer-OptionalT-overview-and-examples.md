**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

[User guide](https://github.com/aol/cyclops-react/wiki)
<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# OptionalT


OptionalT class allow you to manipulate an Optional/s wrapped inside any other monad type (via [AnyM](https://github.com/aol/cyclops-react/wiki/AnyM)). Like AnyM, OptionalT has two sub-types OptionalTValue and OptionalTSeq

## OptionalTValue

OptionalTValue represents an Optional that is nested inside another monad that resolves to a single value (e.g. an Optional / Maybe / Either / Try / Future type).

## OptionalTSeq

OptionalTSeq represents an Optional that is nested inside another monad that resolves to a sequence of values (e.g. an Stream or List type).

[OptionalT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/OptionalT.html)

### Other monad transformers in Cyclops

* [StreamT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/StreamT.html)
* [StreamableT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/StreamableT.html)
* [CompletableFutureT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/CompletableFutureT.html)
* [ListT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/ListT.html)
* [SetT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/SetT.html)
* [TryT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/TryT.html)

## Creating an OptionalT

You can build OptionalT from static creational methods on OptionalT such as fromValue or fromIterable

```java
OptionalTValue<Integer> valueT = OptionalT.fromValue(Maybe.just(Optional.of(10));
OptionalTSeq<Integer>  seqT = OptionalT.fromIterable(Arrays.asList(Optional.empty(),Optional.of(10));
```


## Transforming OptionalT


### map

transformation operation

```java
valueT.map(i->i*2);

//OptionalT[Maybe[Optional[20]]
```

### flatMap

flattening transformation

```java
valueT.flatMap(i->Maybe.just(i*2));

//OptionalT[Maybe[Optional[20]]
```

### flatMapT

A flatMap operator where the transforming function returns another monad transformer

```java
valueT.flatMapT(i->MaybeT.fromOptional(Optional.of(Maybe.just(i*2)));

//OptionalT[Maybe[Optional[20]]
```