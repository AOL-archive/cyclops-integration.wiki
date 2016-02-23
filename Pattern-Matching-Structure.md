**Cyclops has merged with simple-react**. Please update your bookmarks - https://github.com/aol/cyclops-react 

# Pattern Matching Class Structure

The Matchable interface com.aol.cyclops.matcher.Matchable is the highest level abstraction while Case and Cases are the lowest.

Matchable is the recommended entry point into Pattern Matching and most object types can be coerced to Matchable via As.asMatchable (obj) - if they don't implement the interface already.

Lower level abstractions provide more fine grained control, and while they may be used directly within applications - our recommendation is to use them if neccessary to build customised higher level abstractions specific to your needs.

![pattern matching structure - pattern matching structure](https://cloud.githubusercontent.com/assets/9964792/7893688/1e209d16-0658-11e5-8b43-828199ee309c.png)

## Example querying against a Matchable

        
	
	assertThat(new MyCase(1,2,3).match(this::cases),equalTo("hello"));

	private <I,T> CheckValues<Object, T> cases(CheckValues<I, T> c) {
		return c.with(1,2,3).then(i->"hello")
				.with(4,5,6).then(i->"goodbye");
	}