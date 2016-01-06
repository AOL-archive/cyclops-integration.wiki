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