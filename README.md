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
 
- In the `main` method: 
    - Call `positiveDivision` **inside a try block** and print the result.
    - Use **multiple catch blocks** to handle and print an exception message if an exception occurs.
        - catch `IllegalArgumentException`.
        - catch `ArithmeticException`.
    - Use a `finally` block to print a message indicating that the division is complete: "Division of {a} by {b} is complete".

- **Test Cases**
Test the code with the following calls:
  -  `positiveDivision(10, 2);`
  -  `positiveDivision(2, 4);`
  - `positiveDivision(8, 0);`

### Expected Output

For each division, the output should be as follows:

- **Call `positiveDivision(10, 2);`**
```
Result: 5
Division of 10 by 2 is complete
```

- **Call `positiveDivision(2, 4);`**
```
Caught IllegalArgumentException: java.lang.IllegalArgumentException: Result must be positive.
Division of 2 by 4 is complete
```

- **Call `positiveDivision(8, 0);`**
```
Caught ArithmeticException: java.lang.ArithmeticException: Division by zero is not allowed.
Division of 8 by 0 is complete
```


```java
public class Main {

    /* write the method here */

    public static void main(String[] args) {
      /* add your code here */
    
    }

}
```
