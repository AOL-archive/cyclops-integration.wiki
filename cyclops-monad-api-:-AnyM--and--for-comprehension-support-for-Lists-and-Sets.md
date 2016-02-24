**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

Although java.util.List and java.util.Set don't implement flatMap / map methods directly, it is possible to externaly implement equivalent methods. Cyclops provides monad  'comprehenders' for both interfaces that allows Cyclops to treat them as monads.

To create an AnyM for a List or Set

```java
AnyM<Integer> list = AnyM.fromList(Arrays.asList(1,2,3));
assertThat(list.unwrap(),instanceOf(List.class));

AnyM<Integer> set = AnyM.fromSet(new HashSet<>(Arrays.asList(1,2,3)));
assertThat(set.unwrap(),instanceOf(Set.class));
```

for-comprehension example 

```java
List<Double> s = Do.add(asList(10.00,5.00,100.30))
						.withCollection( d -> asList(2.0))
						.yield( base -> bonus-> base*(1.0+bonus)).unwrap()
```