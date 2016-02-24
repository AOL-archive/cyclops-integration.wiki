**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# The Decomposable Interface

Implementing **com.aol.cyclops.lambda.api.Decomposable** adds a default unapply method that decomposes the host Object into an Iterable over it's fields. This can be very useful for pattern matching recursively against fields.



## Coercing to Decomposable

Any Object can be coerced to a Decomposable via the following methods

* AsDecomposable.asDecomposable
* As.asDecomposable

# When unapply() is called on coerced Decomposable

* If the Object is an iterable it will be returned
* Otherwise, the values of the Object fields will be returned in an Immutable Array List

## Example 

With Lombok @Value

      assertThat(As.asDecomposable(new MyCase("key",10))
				.unapply(),equalTo(Arrays.asList("key",10)));
     
      @Value static class MyCase { String key; int value;}