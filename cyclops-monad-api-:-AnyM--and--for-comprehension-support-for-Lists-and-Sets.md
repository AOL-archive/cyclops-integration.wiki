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