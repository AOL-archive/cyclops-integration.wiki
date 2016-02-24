**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">
**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# Matching against an Optional

```java
Matchable.of(Optional.of(3))
	 .matches(
	           o-> o.isEmpty().then(i->"hello"),
	           o-> o.hasValues(1).then(i->""+2),
	           o-> o.hasValues(2).then(i->""+3),
	           o-> o.hasValues(3).then(i->""+4)
	          )

//4
```

# mayMatch against an Optional

```java
Optional<String> result = Matchable.of(Optional.empty()).mayMatch(c->c.isEmpty().then(i->"hello"))

//Optional["hello"]
```
# Match by type, any value acceptable

```java
Matchable.of(1)
	 .matches(c->c.isType((Integer it)->"hello").anyValues())
//hello
```

# Match against a list of values (syntax sugar for list creation)

```java
Matchable.listOfValues(1,2,3)
							        .matches(c->c.hasValuesWhere((Object i)->(i instanceof Integer)).then(i->2)
//2
```

# Recursive example 

```java
Matchable.listOfValues(1,new MyCase(4,5,6))
	 .matches(c->c.hasValues(Predicates.__,Predicates.hasValues(4,5,6)).then(i->"rec"));

//rec

```

# Recursive example with static imports 


```java
Matchable.listOfValues(1,new MyCase(4,5,6))
	 .matches(c->c.hasValues(__,hasValues(4,5,6)).then(i->"rec"));

//rec

```

# Match by type with values 

```java
Matchable.of(new Child(10,20))
         .matches(
		  c-> c.isType( (Child child) -> child.val).hasValues(10,20)
		)

@Value
static class Child extends Parent{
       int nextVal;
       public Child(int val,int nextVal) { super(val); this.nextVal = nextVal;}
}
@AllArgsConstructor(access=AccessLevel.PACKAGE)
static class Parent{
	int val;
}
```

# Examples from simple-react

## Convert integer to either even or odd

```java
List<String> result = LazyFutureStream.of(1,2,3,4)
				      .capture(e->e.printStackTrace())
				      .patternMatch("",
							c->c.hasValuesWhere( (Integer i)->i%2==0 ).then(i->"even"),
							c->c.hasValuesWhere( (Integer i)->i%2!=0).then(i->"odd")
						    )
						    .toList();
assertThat(result,equalTo(Arrays.asList("odd","even","odd","even")));

```

## Decompose values in a Stream

```java
List<String> result = LazyFutureStream.of(new MyCase(1,2),new MyCase(3,4))
					.capture(e->e.printStackTrace())
					.patternMatch("n/a",
							 c->c.hasValues(1,2).then(i->"one"),
							 c->c.hasValues(3,4).then(i->"two"),
							 c->c.hasValues(1,4).then(i->"three"),
							 c->c.hasValues(2,3).then(i->"four")
													  
							)
							.toList();
assertThat(result,equalTo(Arrays.asList("one","two")));
```