**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# for-comprehensions via AnyM

for-comprehensions can simplify [iteration over multiple different data structures](https://github.com/aol/cyclops/wiki/cyclops-streams---SequenceM---for-comprehension-operators-(forEach2,-forEach3)). Iteration can be implemented via map & flatMap, or [iteration can be generalized to a flatMap operation](http://www.flatmapthatshit.com/). All monad types support flatMapping, and for-comprehensions for monads allow us to nest flatMap operations (for a Stream or List this results in iteration).


[AnyM](http://static.javadoc.io/com.aol.cyclops/cyclops-sequence-api/7.1.0/index.html) has a number of operators that make it easy to flatMap simultaneously over multiple monads generating a new monad in the process - these are the various overloading versions of forEach2 & forEach3.

## Examples 

FlatMap over a Stream containing nulls, flatMapping each value to an Optional
```java 
AnyM.fromArray(1,null,2,null,3)
		         .forEach2(a->AnyM.<Integer>fromOptional(Optional.ofNullable(a)), 
		        		 a->b-> a+b)

//Stream(1,2,3)
```

Also With the  ability to filter 

```java
AnyM.fromArray(1,2,3)
		         	.forEach2(a->AnyM.fromIntStream(IntStream.range(0,10)), 
		        		 a->b->a>2 && b<8,
		        		 a->b-> a+b)

//List(3,4,5,6,7,8,9,10)
```

ForEach3 example 

```java
AnyM.fromArray(1,2,3) //create an AnyM backed by a Stream
		         .forEach3(a->AnyM.fromIntStream(IntStream.range(6,9)),
		        		   a->b->AnyM.fromIntStream(IntStream.range(100,105)),
		        		   a->b->c-> a+b+c)

//List[107, 108, 109, 110, 111, 108, 109, 110, 111, 112, 109, 110, 111, 
		        		 112, 113, 108, 109, 110, 111, 112, 109, 110, 111, 112, 113, 110, 111, 112, 113, 114, 109, 110,
		        		 111, 112, 113, 110, 111, 112, 113, 114, 111, 112, 113, 114, 115]
```

## See also

* [for-comprehensions explained](https://github.com/aol/cyclops/wiki/For-Comprehensions-Explained)
* [for-comprehensions examples](https://github.com/aol/cyclops/wiki/For-Comprehension-Examples)
* [Extensible For Comprehensions for Java 8](https://github.com/aol/cyclops/wiki/Extensible-For-Comprehensions-for-Java-8)
* [cyclops streams SequenceM for comprehension operators (forEach2, forEach3)](https://github.com/aol/cyclops/wiki/cyclops-streams---SequenceM---for-comprehension-operators-(forEach2,-forEach3))
* [The neophytes guide to Java 8 - welcome the the Future](https://medium.com/@johnmcclean/neophytes-guide-to-java-8-welcome-to-the-future-83f432ce82a9#.82x0f8r4m)
