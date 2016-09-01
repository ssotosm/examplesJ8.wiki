
***

### List to primitive array 

`List<Integer> listNumbers = new ArrayList<Integer>() --> int[] array = new int[] {};`

* Stream
* mapToInt

[Source](https://github.com/ssotosm/examplesJ8/blob/master/SamplesJ8/test/samples/TestArrays.java)

***

## Fibonacci 

### FibonacciFirst with map iterate

* Stream.iterate 
* limit
* map
* forEach(System.out::println)


### FibonacciSecond with function IntSupplier

* IntStream.generate(fib)
* limit(10)
* forEach(System.out::println)

[Source](https://github.com/ssotosm/examplesJ8/blob/master/SamplesJ8/test/samples/TestFibonacci.java)


***
