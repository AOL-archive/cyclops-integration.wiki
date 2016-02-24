**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

We can also create partially applied functions. These are functions were the some of the input values to a function are provided up front, but not all. It converts, for example, a function that takes 3 input parameters, into a function that takes only 1. E.g.
```java
TriFunction<String, String, String, String> concat = (a, b, c) ->  a + b + c;
```

We can create a partially applied concatanator that will concat a supplied parameter to “hello” and “world” e.g.

```java
Function<String, String> pa = PartialApplicator.partial3(“Hello” ,“World”, concat);
```
Using our new concatonator function (pa) with “!!!” should give use “Hello World!!!”

```java
assertThat(concatStrings.apply(“!!!”), equalTo(“Hello World!!!”)); 
```