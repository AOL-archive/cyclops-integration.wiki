**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# Try.withCatch

Execute a code block and handle specified exceptions from [micro-transactions](https://github.com/aol/micro-server/blob/master/micro-transactions/src/main/java/com/aol/micro/server/transactions/TransactionFlow.java) 
```java
public <Ex extends Throwable> Try<R,Ex> execute(T input,Class<Ex> classes){
		
		return Try.withCatch( ()->transactionTemplate.execute(status-> transaction.apply(input)),classes);
		 
}
```
# Try.withCatch 2

Execute a code block and handle all exceptions from [micro-transactions](https://github.com/aol/micro-server/blob/master/micro-transactions/src/main/java/com/aol/micro/server/transactions/TransactionFlow.java) 
```java
public Try<R,Throwable> execute(T input){
		return Try.withCatch( ()->transactionTemplate.execute(status-> transaction.apply(input)));
		 
}
```
# Success.of / Failure.of

Referentially transparent exception handling, from [micro-reactive](https://github.com/aol/micro-server/blob/master/micro-reactive/src/main/java/com/aol/micro/server/reactive/Reactive.java)

```java
default<K,V> Try<Boolean,MissingPipeException> enqueue(K key,V value){
		Optional<Adapter<V>> queue = Pipes.get(key);
		queue.map(adapter -> adapter.offer(value));
	
		return queue.isPresent() ? Success.of(true) : 
						Failure.of(new MissingPipeException("Missing queue for key : " + key.toString()));
		
		
	}
```

# Try.runWithCatch 

Execute a code block with no success value (Try<Void,Exception).
```java
Try.runWithCatch(this::exceptional,IOException.class)
					.onFail(System.out::println);

//Try[IOEXception]
private void exceptional() throws IOException{
		throw new IOException();
	}
```

# Try.catchExceptions / Try with Resources

```java
Try.catchExceptions(FileNotFoundException.class,IOException.class)
				   .init(()->new BufferedReader(new FileReader("file.txt")))
				   .tryWithResources(this::read);
```

# Try with multiple resources

```java
Try.catchExceptions(FileNotFoundException.class,IOException.class)
				   .init(()->Arrays.asList(new BufferedReader(new FileReader("file.txt")),new FileReader("hello")))
				   .tryWithResources(this::read2);
```

# Handling exceptions inside a Stream with AnyM

```java
List<Integer> list = AnyM.fromStream(Stream.of(1,2,3))
									.<Integer>bind(i -> Try.withCatch( ()-> { if(i==1) { throw new RuntimeException();} else{ return i+2; } }) )
									.asSequence()
									.toList();
		
		
//List[4,5]
```

# Reading a file

```java
Try.catchExceptions(NullPointerException.class,IOException.class)
				.init(() -> new BufferedReader(new FileReader("file.txt")))
				.tryWithResources(this::read)
				.onFail(NullPointerException.class, System.err::println)
				.onFail(System.err::println);
```