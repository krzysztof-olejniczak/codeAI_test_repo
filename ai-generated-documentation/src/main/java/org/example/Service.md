![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

The `Service` class provides utility methods for basic numerical operations. It includes a method to check if a given integer is even and another method (`highComplexityMethod`) that performs a series of conditional checks based on the signs of three input integers. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Class `Service`**:
     - **Description:** This class encapsulates utility methods for handling numerical operations and conditional checks.

   - **Method `isEven(int input)`**:
     - **Description:** Determines if a given integer is even.
     - **Parameters:**
       - `input`: An integer to be checked.
     - **Return Values:**
       - A boolean value (`true` if the input is even, `false` otherwise).
     - **Important Logic:** 
       - Uses the modulo operator (`%`) to check the remainder when the input is divided by 2. If the remainder is 0, the number is even and the method returns `true`; otherwise, it returns `false`.

   - **Method `highComplexityMethod(int a, int b, int c)`**:
     - **Description:** Performs a series of nested conditional checks based on the signs of three input integers. It prints messages to the console indicating the sign of each integer and their combinations.
     - **Parameters:**
       - `a`: An integer.
       - `b`: An integer.
       - `c`: An integer.
     - **Return Values:**
       - None (void method).
     - **Important Logic:**
       - Checks the sign of `a` first:
         - If `a` is 0, it checks the signs of `b` and `c`.
         - If `a` is positive, it checks the signs of `b` and `c`.
         - If `a` is negative, it checks the signs of `b` and `c`.
       - For each combination of signs, it prints a message to the console indicating the sign of each integer.

**5. Pseudo Code:**



```
// Class: Service
// Method: isEven(int input)
  1. Calculate the remainder when 'input' is divided by 2 using the modulo operator (%).
  2. If the remainder is equal to 0, return true (the number is even).
  3. Otherwise, return false (the number is odd).

// Method: highComplexityMethod(int a, int b, int c)
  1. Check the sign of 'a':
    - If 'a' is 0:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is positive, c is positive".
            - Otherwise, print "a is positive, b is positive, c is non-positive".
        - Otherwise (b is non-positive):
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is non-positive, c is positive".
            - Otherwise, print "a is positive, b is non-positive, c is non-positive".
    - If 'a' is positive:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is positive, c is positive".
            - Otherwise, print "a is positive, b is positive, c is non-positive".
        - Otherwise (b is non-positive):
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is non-positive, c is positive".
            - Otherwise, print "a is positive, b is non-positive, c is non-positive".
    - If 'a' is negative:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is positive, c is positive".
            - Otherwise, print "a is non-positive, b is positive, c is non-positive".
        - Otherwise (b is non-positive):
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is non-positive, c is positive".
            - Otherwise, print "a is non-positive, b is non-positive, c is non-positive".



```

**Dependencies and Libraries:**


* **None:** The `Service` class does not explicitly depend on any external libraries. It utilizes built-in Java functionalities for arithmetic operations and conditional statements. 




