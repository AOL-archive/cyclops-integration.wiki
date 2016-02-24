**Cyclops has merged with simple-react**. Please update your bookmarks (stars :) ) to  https://github.com/aol/cyclops-react 

All new develpoment on cyclops occurs in [cyclops-react](https://github.com/aol/cyclops-react). Older modules are still available in maven central. 

<img width="820" alt="screen shot 2016-02-22 at 8 44 42 pm" src="https://cloud.githubusercontent.com/assets/9964792/13232030/306b0d50-d9a5-11e5-9706-d44d7731790d.png">

# Trampoline Overview


## Stackless recursion

Trampolines can be used to turn tail recursive calls into a more iterative form, lessening the likelihood of StackOverflow errors 
```java
    @Test
    public void trampolineTest(){
        
        assertThat(loop(500000,10).result(),equalTo(446198426));
        
    }
    Trampoline<Integer> loop(int times,int sum){
        
        if(times==0)
            return Trampoline.done(sum);
        else
            return Trampoline.more(()->loop(times-1,sum+times));
    }
```

The code above could be further simplified using static imports
```java
    @Test
    public void trampolineTest(){
        
        assertThat(loop(500000,10).result(),equalTo(446198426));
        
    }
    Trampoline<Integer> loop(int times,int sum){
        
        if(times==0)
            return done(sum);
        else
            return more(()->loop(times-1,sum+times));
    }
``` 

## Simulating coroutines and continuations

Trampolines can be used to interleave the execution of different functions on the same thread, in a generic if ugly way

```java
    List results;
    @Test
    public void coroutine(){
        results = new ArrayList();
        Iterator<String> it = Arrays.asList("hello","world","end").iterator();
        Trampoline[] coroutine = new Trampoline[1];
        coroutine[0] = Trampoline.more( ()-> it.hasNext() ? print(it.next(),coroutine[0]) : Trampoline.done(0));
        withCoroutine(coroutine[0]);
        
        assertThat(results,equalTo(Arrays.asList(0,"hello",1,"world",2,"end",3,4)));
    }
    
    private Trampoline<Integer> print(Object next, Trampoline trampoline) {
        System.out.println(next);
        results.add(next);
        return trampoline;
    }
    public void withCoroutine(Trampoline coroutine){
        
        for(int i=0;i<5;i++){
                print(i,coroutine);
                if(!coroutine.complete())
                    coroutine= coroutine.bounce();
                
        }
        
    } 
```

