# Cyclops for comprehensions

Two supported formats

1. 'do notation' builder
2. scala like syntax

The Do builder operates at a higher level of abstraction, buidling on top of the 'for' syntax. It is arguably easier to use. Due to Java lack of higher kinded types (roughly the ability to specify generic types on top of generic types i.e. <T<U>>), rather than limit Do builder to types we could think of up front - the Do builder use looser type rules than is possible via the For syntax. Custom highly typed builders can be created on top of either approach.

To extend the available functionality see [How to extend for Comprehension support to other types](https://github.com/aol/cyclops/wiki/Custom-extensions-for-For-Comprehensions-and-Monad-Operations)

For more details on Cyclops For Comprehensions see [For Comprehensions explained](https://github.com/aol/cyclops/wiki/For-Comprehensions-Explained)
# Do Notation

	List<Integer> list= Arrays.asList(1,2,3);
	
	Stream<Integer> stream = Do.with(list)
								.yield((Integer i)-> i +2);
				
										
		
	assertThat(Arrays.asList(3,4,5),equalTo(stream.collect(Collectors.toList())));


Yield, Filter and 'and' take curried functions

(That is a chain of single input parameter functions)

		Stream<Integer> stream = Do.with(asList(20,30))
								   .and((Integer i)->asList(1*i,2+i,3-i))
								   .yield((Integer i)-> (Integer j) -> i + j+2);

Parameters are stack based, the parameter to the first function is an index into the first Collection or Monad, the parameter to the second function is an index into the second Collection or Monad and so on.

The above code could be rewritten as 

		Stream<Integer> stream = Do.with(asList(20,30))
								   .and((Integer any)->asList(1,2,3))
								   .yield((Integer x)-> (Integer y) -> x + y+2);

And it would work in exactly the same way

		List<Integer> list= Arrays.asList(1,2,3);
		Stream<Integer> stream = Do.with(list)
								.filter((Integer a) -> a>2)
								.yield((Integer a)-> a +2);
				
										
		
		assertThat(Arrays.asList(5),equalTo(stream.collect(Collectors.toList())));


