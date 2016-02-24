**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">
All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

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