# Streamable

**com.aol.cyclops.lambda.api.Streamable** represents an Object that can generate a Stream. 

Objects can be *coerced* to Streamable, if they don't implement it already, via

* AsStreamable.asStreamable
* As.asStreamable

# When stream() is called on coerced Streamables

* If the coerced Object is itself a Stream, a new copy will be returned each time.
* If the Object is an iterable a new Stream will be generated from that
* Otherwise, if the object has a stream() or toStream() method it will be called using JDK InvokeDynamic functionality
* If the Object does not have a stream() or toStream() method, it will be coereced to Decomposable which provides a mechanism to create an Iterable for the Object (from it's fields). The Stream will be generated via the Iterable unapply() method.