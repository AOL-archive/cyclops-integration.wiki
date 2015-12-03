# The Matchable Interface

Implementing **com.aol.cyclops.matcher.Matchable** adds a Pattern Matching support to any object. 



## Coercing to Matchable

Any Object can be coerced to a Matchable via the following methods

* AsMatchable.asMatchable
* As.asMatchable

# When a match is called on coerced Matchable

* The host object will be provided as an argument to the Pattern Matcher
* If the host object implements Decomposable that will be used to recursively pattern match (if required)
* If the host doesn't implement Decomposable and recursive pattern matching is being used, it will be coerced to Decomposable

## Example : matchType

```java     
    Switch apply;

    apply.matchType( c -> c.isType((Enabled e)-> comp.of(e.get()))
			               .isType( (Disabled d) -> comp.empty()));
```
## Example Coerce to Matchable

With Lombok @Value

```java
    As.asMatchable(new MyCase2(1,2,3)).match(this::cases),equalTo("hello")
    @Value static class MyCase { String key; int value;}
```