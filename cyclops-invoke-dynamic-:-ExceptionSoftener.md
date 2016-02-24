**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# ExceptionSoftener

The cyclops ExceptionSoftener converts CheckedExceptions into UncheckedExceptions *without* changing the Exception type. That is, your function or method can still throw IOException, it just no longer needs to declare it.

The JDK functional interfaces don't support CheckedExceptions, so the ExceptionSoftener can prove very useful when working with those.

ExceptionSoftener provides softenXXX methods for all [Checked Functional interfaces in jOOλ](http://www.jooq.org/products/jOO%CE%BB/javadoc/0.9.7/org/jooq/lambda/fi/util/function/package-frame.html)

## Example usage


### Throwing a softened exception
```java
throw ExceptionSoftener.throwSoftenedException(new IOException("hello"));

throw ExceptionSoftener.throwSoftenedException(new Exception("hello"));

//doesn't need softened, but will still work
throw ExceptionSoftener.throwSoftenedException(new RuntimeException("hello"));
```
### Softening a Function
```java
ExceptionSoftener.softenFunction(this::load)
                 .apply("input");

public String load(String file) throws IOException{
        throw new IOException();
}

```

### Softening a Supplier

```java
Supplier<String> supplier = ExceptionSoftener.softenSupplier(this::get);
		
assertThat(supplier.get(),equalTo("hello"));

private String get() throws IOException{
		return "hello";
}
```