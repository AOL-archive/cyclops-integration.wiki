# Scheduling Streams 

Since cyclops 7.1.0 it is possible to schedule Stream events (whereby the next element will travel through the pipeline), using a cron expression, fixed rate delimiter or fixed delay delimiter.

Supported Stream types are 

* JDK 8 Stream ([java.util.stream.Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)) via [StreamUtils](http://static.javadoc.io/com.aol.cyclops/cyclops-streams/7.1.0/com/aol/cyclops/streams/StreamUtils.html)
* Javaslang Stream (via cyclops-javaslang [StreamUtils](http://static.javadoc.io/com.aol.cyclops/cyclops-javaslang/7.1.0/com/aol/cyclops/javaslang/streams/StreamUtils.html))
* [ReactiveSeq](http://static.javadoc.io/com.aol.cyclops/cyclops-sequence-api/7.1.0/com/aol/cyclops/sequence/ReactiveSeq.html) (java.util.stream.Stream and [jOOλ](https://github.com/jOOQ/jOOL) [Seq](http://www.jooq.org/products/jOO%CE%BB/javadoc/0.9.7/org/jooq/lambda/Seq.html) extension).

## Coming Soon

[ReactiveSeq equivalent for Javaslang Streams](https://github.com/aol/cyclops/issues/95)

## Examples

### Cron


#### ReactiveSeq

Send one element of a Stream through every second.
```java
ReactiveSeq.of(1,2,3,4)
	 .peek(System.out::println)
	.schedule("* * * * * ?", ex)
```
This will print
1
2
3
4
With a new line per second.

We can connect to the output of this stream
```java
HotStream<Integer> connectable = ReactiveSeq.of(1,2,3,4)
				.peek(System.out::println)
				.schedule("* * * * * ?", ex);

Stream<Integer> connected = connectable.connect();
				
				

```

And further process the connected Stream, in this case only processing one element per day via the debounce operator

```java
ReactiveSeq.of(1,2,3,4)
	 .peek(System.out::println)
	 .schedule("* * * * * ?", ex)
	 .connect()
	 .debounce(1,TimeUnit.DAYS)
	 .peek(this::writeToDB)
	 .toList()

```
#### JDK 8

The final example again with JDK 8 via the static methods in StreamUtils.
```java
StreamUtils.debounce(StreamUtils.schedule(Stream.of(1,2,3,4)
				.peek(i->count.incrementAndGet())
				.peek(System.out::println)
				,"* * * * * ?", ex)
				.connect()
				,1,TimeUnit.DAYS)
				.peek(this::writeToDB)
				.toList()
```


#### Javaslang
The final example again with Javaslang via the static methods in cyclops-javaslang StreamUtils.
```java
StreamUtils.debounce(StreamUtils.schedule(Stream.ofAll(1,2,3,4)
				.peek(System.out::println)
				,"* * * * * ?", ex)
				.connect()
				,1,TimeUnit.DAYS)
				.peek(this::writeToDB)
				.toList()
```

### Fixed Rate

#### ReactiveSeq

This time we will execute the Stream every second using a Fixed Rate delimiter
```java
ReactiveSeq.of(1,2,3,4)
	 .peek(System.out::println)
	 .scheduleFixedRate(1000, ex)
	 .connect()
	 .debounce(1,TimeUnit.DAYS)
	 .peek(this::writeToDB)
	 .toList()
```
#### JDK 8

```java
StreamUtils.debounce(StreamUtils.scheduleFixedRate(Stream.of(1,2,3,4)
				.peek(i->count.incrementAndGet())
				.peek(System.out::println)
				,1000, ex)
				.connect()
				,1,TimeUnit.DAYS)
				.peek(this::writeToDB)
				.toList()
```

#### Javaslang
```java
StreamUtils.debounce(StreamUtils.scheduleFixedRate(Stream.ofAll(1,2,3,4)
				.peek(i->count.incrementAndGet())
				.peek(System.out::println)
				,1000, ex)
				.connect()
				,1,TimeUnit.DAYS)
				.peek(System.out::println)
				.toList()
```
### FixedDelay

And now the same again with a 2 second delay between events

#### ReactiveSeq

```java
ReactiveSeq.of(1,2,3,4)
	 .peek(System.out::println)
	 .scheduleFixedDelay(2000, ex)
	 .connect()
	 .debounce(1,TimeUnit.DAYS)
	 .peek(this::writeToDB)
	 .toList()
```
#### JDK 8
```java
StreamUtils.debounce(StreamUtils.scheduleFixedDelay(Stream.of(1,2,3,4)
				.peek(System.out::println)
				,2000, ex)
				.connect()
				,1,TimeUnit.DAYS)
				.peek(this::writeToDB)
				.toList()

```
#### Javaslang
```java
StreamUtils.debounce(StreamUtils.scheduleFixedDelay(Stream.ofAll(1,2,3,4)
				.peek(System.out::println)
				,2000, ex)
				.connect()
				,1,TimeUnit.DAYS)
				.peek(this::writeToDB)
				.toList()
```
