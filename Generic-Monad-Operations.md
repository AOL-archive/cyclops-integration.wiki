# The Monad Interface

Cyclops defines a class AnyM that can wrap any Monad implementation (the JDK comes with three : Stream, Optional and CompletableFuture).  It provides a common way to execute monad operators such map / flatMap / peek / filter etc.

AnyM instances can be created by the companion class AnyMonads.

     AnyM<String> handlesStrings = AnyMonads.anyM(Stream.of("hello","world"));

     AnyM<String> handlesStrings = AnyMonads.anyM(Optional.of("hello"));   

     AnyM<String> handlesStrings = AnyMonads.anyM(CompletableFuture.supplyAsync(()->"hello"));  

For external Monad types, you should define your own typed creational method (that can indirectly call AnyMonads.notTypeSafeAnyM( )).

Monad interface, and will help users attempt to coerce any Monad type to that interface (this can be done via As.asMonad, or AsGenericMonad.asMonad). This offers a number of advantages

* Java code can be more generic (where before separate methods may exist for Stream, Optional, CompletableFuture and / or any custom or 3rd party Monads - a single interface can be defined).
* The Monad interface offers a mechanism to 'lift' non-monads into Monadic form (for example to Stream data from files, urls, Strings or enums - to convert nulls into Optionals, and execute Supplier.get asynchronously)
* The Monad interface offers mechanisms to flatMap across different monadic types
* The Monad interface offers at least some opportunity of integrating across the diverse range of libraries being produced for Java today (e.g. FunctionalJava, JAVASLANG, TotallyLazy, HighJ etc)

See also [how to implement custom extensions for Cyclops Monad handling](https://github.com/aol/cyclops/wiki/Custom-extensions-for-For-Comprehensions-and-Monad-Operations)

## Some example code


### Mixing Stream with Optional to remove nulls

        List<Integer> list = MonadWrapper.<Stream<Integer>,List<Integer>>of(Stream.of(Arrays.asList(1,3),null))
				.bind(Optional::ofNullable)
				.map(i->i.size())
				.peek(System.out::println)
				.toList();

Results  in  [2]
The null entry is removed by the bind (flatMap) across Optional.ofNullable


### Lifting a file to a Stream of text

     List<String> result = AsGenericMonad.<Stream<String>,String>asMonad(Stream.of("input.file"))
								.map(getClass().getClassLoader()::getResource)
								.peek(System.out::println)
								.map(URL::getFile)
								.<Stream<String>,String>liftAndbind(File::new)
								.toList();