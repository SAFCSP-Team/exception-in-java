# Exception Handling Project

### Objective
This project’s main focus is on understanding how to use exception handling in Java.

### Problem
Write a Java program that **handles multiple types of exceptions** in several scenarios.

### Implementation

- Implement a static method `positiveDivision(int a, int b)`:
  - **Throws `ArithmeticException`** if `b` is **zero**.
  - **Throws `IllegalArgumentException`** if the result of `a/b` is **0 or negative**
  - **Returns the result** if no exceptions occur.
- In the `main` method, catch and handle `IllegalArgumentException` and `ArithmeticException` with a `finally` block in three sections:
  -  Section 1: Call `positiveDivision` with **10** and **2**.
  -  Section 2: Call `positiveDivision` with **2** and **4**.
  -  Section 3: Call `positiveDivision` with **8** and **0**.
- For each section:
  - Use a `try` statement with **multiple catch blocks** for `IllegalArgumentException` and `ArithmeticException`.
  - **Display the result** if successful.
  - **Print the exception message** if thrown.
  - Use a `finally` block to print a message indicating that the section is complete: "Section X complete".
 
```java
public class Main {

    /* write the method here */

    public static void main(String[] args) {
      /* add your code here */
    
    }

}
```

**Sample Output**
```
== Section 1 ==
Result: 5
Section 1 complete.

== Section 2 ==
Caught IllegalArgumentException: java.lang.IllegalArgumentException: Result must be positive.
Section 2 complete.

== Section 3 ==
Caught ArithmeticException: java.lang.ArithmeticException: Division by zero is not allowed.
Section 3 complete.
```
