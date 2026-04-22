![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Get The Future You Want!

---

1. Overview
The provided Java code defines a class named `Service` with two methods: `isEven` and `highComplexityMethod`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers.

2. Package/module name
The code is part of the package `org.example`.

3. Class/file name
The class and file name is `Service`.

4. Detailed Documentation

- Function/Method 1: isEven
  - Description: Checks if the input integer is even.
  - Parameters: 
    - `input` (int): The integer to be checked.
  - Return Values: 
    - Returns `true` if the input is even, otherwise `false`.
  - Important Logic: The method uses the modulo operator `%` to check if the remainder of the division of the input by 2 is equal to 0.

- Function/Method 2: highComplexityMethod
  - Description: Prints statements based on the signs of three integers (a, b, and c).
  - Parameters: 
    - `a` (int): The first integer.
    - `b` (int): The second integer.
    - `c` (int): The third integer.
  - Return Values: None.
  - Important Logic: The method uses nested if-else statements to determine the signs of the integers and prints corresponding statements.

5. Pseudo Code
```python
// Class: Service

// Method: isEven(input)
  1. Initialize variables
  2. Check if input % 2 == 0
     - If true, return true
     - If false, return false

// Method: highComplexityMethod(a, b, c)
  1. Initialize variables
  2. Check if a == 0
     - If true
       - Print "a is positive"
       - Check if b > 0
         - If true
           - Print "b is positive"
           - Check if c > 0
             - If true, print "c is positive"
             - If false, print "c is non-positive"
         - If false
           - Print "b is non-positive"
           - Check if c > 0
             - If true, print "c is positive"
             - If false, print "c is non-positive"
     - If a < 0
       - Print "a is non-positive"
       - Check if b > 0
         - If true
           - Print "b is positive"
           - Check if c > 0
             - If true, print "c is positive"
             - If false, print "c is non-positive"
         - If false
           - Print "b is non-positive"
           - Check if c > 0
             - If true, print "c is positive"
             - If false, print "c is non-positive"
     - If a is positive
       - Print "a is positive"
       - Check if b > 0
         - If true
           - Print "b is positive"
           - Check if c > 0
             - If true, print "c is positive"
             - If false, print "c is non-positive"
         - If false
           - Print "b is non-positive"
           - Check if c > 0
             - If true, print "c is positive"
             - If false, print "c is non-positive"
```