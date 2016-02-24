**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# Stream Examples overview

This is a list of some example Stream operations available in Cyclops. SequenceM provides an interface over an augmented java.util.stream.Stream with a host of additional operators (it also implements org.jooq.lambda.Seq). Most of the same operations are available on standard JDK 8 Streams via the static utility methods in StreamUtils. There is also an equivalent StreamUtils class that can augment Javaslang Streams. Used in conjunction with [Lombok ExtensionMethods](https://projectlombok.org/features/experimental/ExtensionMethod.html) this can even add methods directly to the Javaslang or JDK Stream interface.

These methods are available via [SequenceM](http://static.javadoc.io/com.aol.cyclops/cyclops-sequence-api/6.2.2/com/aol/cyclops/sequence/SequenceM.html) or to plain JDK 8 Streams via [com.aol.cyclops.streams.StreamUtils](http://static.javadoc.io/com.aol.cyclops/cyclops-streams/6.2.2/com/aol/cyclops/streams/StreamUtils.html), for Javaslang Streams use [com.aol.cyclops.javaslang.streams.StreamUtils](http://static.javadoc.io/com.aol.cyclops/cyclops-javaslang/6.2.2/com/aol/cyclops/javaslang/streams/StreamUtils.html).

# HotStream examples

## Write to the console

A HotStream starts emitting values imediatately. To write to the console, in a similar manner to forEach, but still be 'connnectable' or non-terminal.

 ```java
Executor exec = Executors.newFixedThreadPool(1);
SequenceM.of(1,2,3)
	 .peek(v->v+1)
	 .peek(System.out::println)
	 .hotStream(exec);
 ```

## Connect to a HotStream

In the example below 5,000 entries will be written out on the HotStreams executing thread, and 100 of those will also be written out on the current thread.
 ```java
SequenceM.range(0,Integer.MAX_VALUE)
					.limit(5000)
					.peek(System.out::println)
					.hotStream(exec)
					.connect()
					.limit(100)
					.forEach(next->System.out.println("Current thread : " + next);
 ```

# Asynchronous execution examples

The futureOperations operator moves Stream execution to another thread. 

## Max example

```java
SequenceM.of(1,2,3,4,5).futureOperations(exec).max((t1,t2) -> t1-t2);

//CompletableFuture[5]
```
## Min example

```java
SequenceM.of(1,2,3,4,5).futureOperations(exec).min((t1,t2) -> t1-t2);

//CompletableFuture[1]
```

## Reduce example

```java
SequenceM.of(1,2,3,4,5).map(it -> it*100).futureOperations(exec)
					.reduce( (acc,next) -> acc+next);

//CompletableFuture[1500]
```

## FindFirst Example

```java
SequenceM.of(1,2,3,4,5).filter(it -> it <3).futureOperations(exec)
				.findFirst();

//CompletableFuture[1]
```

## xMatch
```java
SequenceM.of(1,2,3,5,6,7).futureOperations(exec).xMatch(3, i-> i>4 );

//true
```

# Batching examples

## BatchWhile Example

```java
SequenceM.of(1,2,3,4,5,6)
				.batchWhile(i->i%3!=0)
				.toList()

//[1,2,3],[4,5,6]
```
## BatchUntil example

```java
SequenceM.of(1,2,3,4,5,6)
				.batchUntil(i->i%3==0,()->new ArrayList<>())
				.toList().size()
//[1,2,3],[4,5,6]
```
## BatchByTime example

```java
SequenceM.of(1,2,3,4,5, 6)
							.map(n-> n==6? sleep(1) : n)
							.batchByTime(10,TimeUnit.MICROSECONDS)
							.toList()
//[1,2,3,4,5],[6]
```
## BatchBySize example

```java
SequenceM.of(1,2,3,4,5, 6)
							.map(n-> n==6? sleep(1) : n)
							.batchBySize(4)
							.toList()
//[1,2,3,4],[5,6]
```


## WindowByTime

```java
SequenceM.of(1,2,3,4,5, 6)
							.map(n-> n==6? sleep(1) : n)
							.windowByTime(10,TimeUnit.MICROSECONDS)

//Streamable[1,2,3,4,5],Streamable[6]
```

## WindowWhile
```java
SequenceM.of(1,2,3,4,5,6)
				.windowWhile(i->i%3!=0)
				.toList()
//Streamable[1,2,3],Streamable[4,5,6]
```

## WindowStatefullyWhile

WindowStatefullyWhile recieves the window being generated as a Streamable and also the current value, and can choose to include the current value in the window or start a new window.

```java
SequenceM.of(1,2,3,4,5,6)
				.windowStatefullyWhile((s,i)->s.sequenceM().toList().contains(4) ? true : false)
				.toList()
//streamable[1], streamable[2], streamable[3],streamable[4], streamable[5, 6]

```
## Sliding

Create a sliding list over the data in a Stream (unlike window which produces a Streamable, sliding produces a List)
```java
SequenceM.of(1, 2, 3, 4, 5, 6).sliding(2).collect(Collectors.toList())

//[1,2],[2,3],[3,4],[4,5],[5,6]
```

## Sliding with increment
```java
		List<List<Integer>> list = SequenceM.of(1, 2, 3, 4, 5, 6).sliding(3, 2).collect(Collectors.toList());

//[[1, 2, 3], [3, 4, 5], [5, 6]]
```

## Grouped

```java
SequenceM.of(1, 2, 3, 4, 5, 6).grouped(3).collect(Collectors.toList());
//[[1, 2, 3], [4, 5, 6]]
```

# Zipping

## Zip two Streams

```java
SequenceM.of(1,2,3,4,5,6).zip(SequenceMof(100,200,300,400))
		        .collect(Collectors.toList());

//[(1, 100), (2, 200), (3, 300), (4, 400)]
```

## Zip three streams
```java
SequenceM.of(1,2,3,4,5,6).zip3(SequenceM.of(100,200,300,400),SequenceM.of('a','b','c'))
			.collect(Collectors.toList());
//[(1, 100, a), (2, 200, b), (3, 300, c)]
```
## Zip four streams
```java
SequenceM.of(1,2,3,4,5,6).zip4(SequenceM.of(100,200,300,400),SequenceM.of('a','b','c'),SequenceM.of("hello","world"))
					.collect(Collectors.toList());
//[(1, 100, a, hello), (2, 200, b, world)]
```

## Unzip

```java
SequenceM.of(new Tuple2(1, "a"), new Tuple2(2, "b"), new Tuple2(3, "c"));

//Tuple2[SequenceM[1,2,3],SequenceM[a,b,c]]
```

## ZipWithIndex

SequenceM.of('a','b','c').zipWithIndex()

//SequenceM[Tuple['a',0],Tuple['b',1],Tuple['c',2]]

# Time control examples

## Jitter example
```java
SequenceM.fromIntStream(IntStream.range(0, 1000))
				.map(it -> System.currentTimeMillis())
				.jitter(10_000l)
                                .forEach(System.out::println);

//random wait up to 10 seconds between each value being printed
```

## FixedDelay example
```java
SequenceM.fromIntStream(IntStream.range(0, 1000))
				.fixedDelay(1l, TimeUnit.MICROSECONDS)
                                .forEach(System.out::println)
				
//wait 1 second between each value being printed
```

## OnePer example
```java
SequenceM.iterate(0, it -> it + 1)
				.limit(100)
				.onePer(1, TimeUnit.MICROSECONDS)
				.map(seconds -> "hello!")
				.peek(System.out::println)
				.toList();
				
//one value emitted per second
```

# Extraction 

## HeadAndTail extraction

```java
SequenceM<String> helloWorld = anyM("hello","world","last").toSequence();
HeadAndTail<String> headAndTail = helloWorld.headAndTail();
String head = headAndTail.head();
//hello
		
SequenceM<String> tail =  headAndTail.tail();
//[world,last]
```

## Get at index examples

Get at 0, this extracts the first value and returns a Stream of the remaining values (as a Tuple2)

```java
SequenceM.of(1,2,3,4).get(0)
//[1],SequenceM[2,3,4]

```
Get at 1

```java
SequenceM.of(1,2,3,4).get(1)
//[2],SequenceM[1,3,4]
```

## ElementAt examples

Returns an optional containing the element at index (if exists) otherwise optional empty
```java
SequenceM.of(1).elementAt(0)
//Optional[1]
```

```java
SequenceM.of().elementAt(0).isPresent()
//false
```

# Error handling and recovery

## recover

```java
SequenceM.of(1,2,3,4)
					.map(u->{throw new RuntimeException();})
					.recover(e->"hello")
					.firstValue()
//hello
```

# recover with type

```java
SequenceM.of(1,2,3,4)
					.map(i->i+2)
					.map(u->{ExceptionSoftener.throwSoftenedException( new IOException()); return null;})
					.recover(IOException.class,e->"hello")
					.firstValue()
//hello
```
# Retry

```java
SequenceM.of( 1,  2, 3)
				.retry(this::remoteCall)
          .map(this::continueProcessing)

//if remote call fails, it will be retried with a backoff
```
# skipping / limiting

## LimitTime example
```java
SequenceM.range(1,1_000_000)
										.peek(i->sleep(i*100))
										.limit(1000,TimeUnit.MILLISECONDS)
										.toList()
//takes from the range for 1,000ms (1 sec)
```
## SkipTime example
```java
SequenceM.range(1,Integer.MAX_VALUE)
										.peek(i->sleep(i*100))
										.skip(1000,TimeUnit.MILLISECONDS)
										.toList()
//skips values from the range until 1 second has elapsed, then accept values
```

## SkipLast

Skip the specified number of entries from the end of the stream
```java
SequenceM.of(1,2,3,4,5)
							.skipLast(2)
							.collect(Collectors.toList());
//List[1,2,3]
```

## LimitLast

```java
SequenceM.of(1,2,3,4,5)
							.limitLast(2)
							.collect(Collectors.toList())
//List[4,5]
```

## SkipWhile 

```java
SequenceM.of(1, 2, 3, 4, 5).skipWhile(i->i<5);

//SequenceM[5]
```

## LimitWhile 

```java
SequenceM.of(1, 2, 3, 4, 5).limitWhile(i->i<5);

//SequenceM[1,2,3,4]
```
## SkipUntil

```java
SequenceM.of(1, 2, 3, 4, 5).skipUntil(i->i==4);

//SequenceM[4,5]
```

## LimitUntil

```java
SequenceM.of(1, 2, 3, 4, 5).limitWhile(i->i==4);

//SequenceM[1,2,3]
```
# Assertions

## EndsWith example

```java
SequenceM.of(1,2,3,4,5,6)
				.endsWith(Arrays.asList(5,6))
//true
```

```java
SequenceM.of(1,2,3,4,5,6)
				.endsWith(Stream.of(5,6))

//true
```

## StartsWith example

```java
SequenceM.of(1,2,3,4,5,6)
				.startsWith(Arrays.asList(5,6))
//false
```

```java
SequenceM.of(1,2,3,4,5,6)
				.startsWith(Stream.of(1,2))

//true
```

# Streamable examples

## Repeating
```java
Streamable<Integer> repeat = SequenceM.of(1,2,3,4,5,6)
												.map(i->i*2)
												.toStreamable();
		
repeat.sequenceM().toList(); //List[2,4,6,8,10,12]
repeat.sequenceM().toList()//List[2,4,6,8,10,12]
```

## Lazy & Thread safe

```java
Streamable<Integer> repeat = SequenceM.of(1,2,3,4,5,6)
												.map(i->i*2)
												.toConcurrentLazyStreamable();
		
Thread1 : repeat.sequenceM().toList() //List[2,4,6,8,10,12]
Thread2 : repeat.sequenceM().toList() //List[2,4,6,8,10,12]
```

# Lazy Collection

Lazy collection only materializes the Stream when the returned collection is *accessed*. If it is never accessed, the Stream is never executed, if it is only partially accessed - the Stream is only partially processed.

## Lazy Collection example

```java
Collection<Integer> col = SequenceM.of(1,2,3,4,5)
											.peek(System.out::println)
											.toLazyCollection();

for(Integer next : col){
    System.out.println(next); //stream is executed here.
}
```

## Thread safe Lazy Collection example

Involves a synchronization overhead, but the Lazy Collection can be shared across threads.
```java
Collection<Integer> col = SequenceM.of(1,2,3,4,5)
											.peek(System.out::println)
											.toConcurrentLazyCollection();
```

# Time handling

## Timestamp example

```java
SequenceM.of(1,2,3,4,5)
							.timestamp()

//[1,timestampInMillis],[2,timestampInMillis],[3,timestampInMillis] etc
```

## Elapsed example

(Elasped time between each emission)

```java
SequenceM.of(1,2,3,4,5).elapsed().noneMatch(t->t.v2<0)
```

# Replication examples

## Duplicate a Stream

```java
 Tuple2<SequenceM<Integer>, SequenceM<Integer>> copies =SequenceM.of(1,2,3,4,5,6).duplicateSequence();
```

## Triplicate a Stream

```java
 Tuple3<SequenceM<Integer>, SequenceM<Integer>, SequenceM<Integer>> copies =SequenceM.of(1,2,3,4,5,6).triplicate();
```

## Quadruplicate a Stream 
```java
 Tuple4<SequenceM<Integer>, SequenceM<Integer>, SequenceM<Integer>,SequenceM<Integer>> copies =SequenceM.of(1,2,3,4,5,6).quadruplicate();
```

# Manipulating a Stream

## Prepending

 ```java
List<String> result = 	SequenceM.of(1,2,3).prepend(100,200,300)
				.map(it ->it+"!!").collect(Collectors.toList());

List<String> result = 	SequenceM.of(1,2,3).prependStream(SequenceM.of(100,200,300))
				.map(it ->it+"!!").collect(Collectors.toList());

//["100!!","200!!","300!!","1!!","2!!","3!!"] 
```
## Appending

```java
List<String> result = 	SequenceM.of(1,2,3).append(100,200,300)
				.map(it ->it+"!!").collect(Collectors.toList());

List<String> result = 	SequenceM.of(1,2,3).appendStream(SequenceM.of(100,200,300))
				.map(it ->it+"!!").collect(Collectors.toList());

//["1!!","2!!","3!!","100!!","200!!","300!!"] 
```

## InsertAt

```java
List<String> result = 	SequenceM.of(1,2,3).insertAt(1,100,200,300)
				.map(it ->it+"!!").collect(Collectors.toList());

List<String> result = 	SequenceM.of(1,2,3).insertStreamAt(1,SequenceM.of(100,200,300))
				.map(it ->it+"!!").collect(Collectors.toList());
//["1!!","100!!","200!!","300!!","2!!","3!!"]
 ```
## DeleteBetween

```java
List<String> result = 	SequenceM.of(1,2,3,4,5,6).deleteBetween(2,4)
				.map(it ->it+"!!").collect(Collectors.toList());

//["1!!","2!!","5!!","6!!"]
```

# Partitioning

## SplitBy

```java
SequenceM.of(1, 2, 3, 4, 5, 6).splitBy(i -> i % 2 != 0)
//tuple[SequenceM[1,3,5],SequenceM[2,4,6]]
```

## SplitAt

```java
SequenceM.of(1, 2, 3, 4, 5, 6).splitAt(2)
//tuple[SequenceM[1,2,3],SequenceM[4,5,6]]
```

# Scan examples

```java
SequenceM.of("a", "b", "c").scanLeft("", String::concat).toList()
//List("", "a", "ab", "abc")

SequenceM.of("a", "ab", "abc").map(str -> str.length()).scanLeft(0, (u, t) -> u + t).toList(), 
//List(0, 1, 3, 6)))

SequenceM.of("a", "b", "c").scanLeft(Reducers.toString("")).toList()
//List("", "a", "ab", "abc")

SequenceM.of("a", "ab", "abc").map(str -> str.length()).scanLeft(Reducers.toTotalInt()).toList()
//List(0, 1, 3, 6)));

SequenceM.of("a", "b", "c").scanRight("", String::concat).toList()
//List("", "c", "bc", "abc")
	
SequenceM.of("a", "ab", "abc").map(str -> str.length()).scanRight(0, (t, u) -> u + t).toList()
//List(0, 3, 5, 6)

	
SequenceM.of("a", "b", "c").scanRight(Reducers.toString("")).toList()
//List("", "c", "bc", "abc")
	
SequenceM.of("a", "ab", "abc").map(str -> str.length()).scanRight(Reducers.toTotalInt()).toList()
//List(0, 3, 5, 6)

```

# Reduce examples

```java
SequenceM.of("hello","2","world","4").mapReduce(Reducers.toCountInt())
//4

SequenceM.of("one","two","three","four").mapReduce(this::toInt,Reducers.toTotalInt())
//10

SequenceM.of("hello","2","world","4").join(",");
SequenceM.of("hello","2","world","4").reduce(Reducers.toString(",");
//",hello,2,world,4"


List result = SequenceM.of(1,2,3)
	.collectStream(Stream.of(Collectors.toList(),Collectors.summingInt(Integer::intValue),Collectors.averagingInt(Integer::intValue)));
		
//List[List(1,2,3),6.2.0]

SequenceM.of(1, 2, 3).join()
//"123"
SequenceM.of(1, 2, 3).join(", ")
//"1, 2, 3"
SequenceM.of(1, 2, 3).join("|", "^", "$")
"^1|2|3$"

Monoid<Integer> sum = Monoid.of(0,(a,b)->a+b);
Monoid<Integer> mult = Monoid.of(1,(a,b)->a*b);
List<Integer> result = SequenceM.of(1,2,3,4)).reduce(Arrays.asList(sum,mult) );
//List[10,24]

SequenceM.of(1,2,3).toList()
//List[1,2,3]

SequenceM.of(1,2,3,1,2,3).toSet()
//Set[1,2,3]

SequenceM.of(1,2,3).toMap(v->"key:"+v,v->v)
//Map["key:1":1,"key:2":2,"key:3":3]

SequenceM.of("a","b","c").foldRight(Reducers.toString(""))
//"cba"

SequenceM.of("a","b","c").foldLeft(Reducers.toString(""))
//"abc"

```

# Reversing examples

```java
SequenceM.range(0,10).skip(8).reverse()
//SequenceM[10,9]

SequenceM.reversedOf(1,2)
							.toList()
//List[2,1]

List<Integer> list= Arrays.asList(1,2);
SequenceM.reversedListOf(list)
	.toList()

//List[2,1]
```

# flatMap examples

```java

file://input.file ={
hello
world
}
SequenceM.of("input.file")
	 .map(getClass().getClassLoader()::getResource)
	 .peek(System.out::println)
	 .map(URL::getFile)
	 .flatMapFile(File::new)
	 .toList();
//List["hello","world"]

SequenceM.of("input.file")
	 .flatMapURL(getClass().getClassLoader()::getResource)
	 .toList();
//List["hello","world"]

SequenceM.of("input.file")
	 .flatMapCharSequence(i->"hello world")
	 .toList()
//List['h','e','l','l','o',' ','w','o','r','l','d']

SequenceM.of("input.file")
	 .map(getClass().getClassLoader()::getResourceAsStream)
	 .map(InputStreamReader::new)
	 .flatMapBufferedReader(BufferedReader::new)
	 .toList()
//List["hello","world"]

SequenceM.of(1,2,3,null)
	 .flatMapOptional(Optional::ofNullable)
	 .collect(Collectors.toList())
//List[1,2,3]

SequenceM.of(1,2,3)
	 .flatMapCompletableFuture(i->CompletableFuture.completedFuture(i+2))
	.collect(Collectors.toList())
//List[1,2,3]

SequenceM.of(1,2,3,null)
	 .flatMapCollection(i->Arrays.asList(1,2,i))
	 .collect(Collectors.toList())
//List[1,2,1,1,2,2,1,2,3]

```
# singleOptional exmaples 

```java
//Optional[1]
SequenceM.of(1).singleOptional(); 

//Optional.empty
SequenceM.of().singleOpional();

//Optional.empty
SequenceM.of(1,2,3).singleOptional();
```
# single exmaples 

```java
//1
SequenceM.of(1).single(); 

//NoSuchElementException
SequenceM.of().single();

//NoSuchElementException
SequenceM.of(1,2,3).single();
```