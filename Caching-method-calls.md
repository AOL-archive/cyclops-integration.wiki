# Memoising method calls

Cyclops Memoise class makes it simple to cache the result of method calls.

## Example memoise a method reference

        int called = 0; // instance variable
	
	QuadFunction<Integer,Integer,Integer,Integer> cached = Memoise.memoiseQuadFunction(this::addAll);
		
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(cached.apply(1,2,3,4),equalTo(10));
	assertThat(called,equalTo(1));
	
	
	private int addAll(int a,int b,int c, int d){
		called++;
		return a+b+c+d;
	}

## Cleaner type inference with Lombok (entirely optional)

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