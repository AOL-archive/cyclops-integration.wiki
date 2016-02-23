**Cyclops has merged with simple-react**. Please update your bookmarks - https://github.com/aol/cyclops-react 

# Memoizing method calls

Cyclops Memoize class makes it simple to cache the result of method calls.

See also [Memoisation,-Currying,-Uncurrying-and-Type-Inferencing](https://github.com/aol/cyclops/wiki/Memoisation,-Currying,-Uncurrying-and-Type-Inferencing)

## Example memozse a method reference
```java
        int called = 0; // instance variable
	
	QuadFunction<Integer,Integer,Integer,Integer> cached = Memoize.memoiseQuadFunction(this::addAll);
		
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(called,equalTo(1));
	
	
	private int addAll(int a,int b,int c, int d){
		called++;
		return a+b+c+d;
	}
```
## Cleaner type inference with [Lombok val](https://projectlombok.org/features/val.html) (entirely optional)

```java
        int called = 0; // instance variable
	
	val cached = memoiseQuadFunction(this::addAll);
		
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(called,equalTo(1));
	
	
	private int addAll(int a,int b,int c, int d){
		called++;
		return a+b+c+d;
	}
```