# Lab 02 - Answers

## In the lab

**Part 1. Which line fails, and is it at compile time or at run time?**

- My prediction: The incorrect cast will fail at run time because the actual object is not a String.
- What happened: The original code throws a `ClassCastException` at run time. After changing Box to `Box<T>` and removing the casts, the compiler catches an incorrect type assignment at compile time.

**Part 3. What does the compiler say when `max` has no bound, and why?**

The compiler reports an error because it cannot find the `compareTo` method for type `T`. Without a bound, the compiler does not know that objects of type `T` can be compared. Adding the bound `T extends Comparable<? super T>` allows the method to compare values safely.

**Part 4. Why does Java refuse to pass a `List<Integer>` to `sum(List<Number>)`?**

- My prediction: Java will reject the call because `List<Integer>` is not a subtype of `List<Number>`.
- After the experiment: Java rejects the call because generic types are invariant. If this were allowed, the method could add a Double to a list of Integers, breaking type safety. Using `List<? extends Number>` allows the method to accept lists of different numeric types.

