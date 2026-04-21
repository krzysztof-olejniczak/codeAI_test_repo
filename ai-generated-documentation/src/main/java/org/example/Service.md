![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Get The Future You Want!

---

## Overview
The provided Java code defines a class named `Service` with two methods: `isEven` and `highComplexityMethod`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers.

## Package/Module Name
```python
package org.example
```

## Class/File Name
```python
class Service
```

## Detailed Documentation

### Function/Method 1: isEven
- **Description**: Checks if the given integer is even.
- **Parameters**:
  - `input` (int): The integer to be checked.
- **Return Values**:
  - Returns `true` if the integer is even, otherwise `false`.
- **Important Logic**: The method uses the modulus operator (`%`) to check if the remainder of dividing the input by 2 is 0.

### Function/Method 2: highComplexityMethod
- **Description**: Prints statements based on the signs of three integers `a`, `b`, and `c`.
- **Parameters**:
  - `a` (int): The first integer.
  - `b` (int): The second integer.
  - `c` (int): The third integer.
- **Return Values**: This method does not return a value; it performs print operations.
- **Important Logic**: The method uses nested if-else statements to determine the signs of the integers and prints corresponding messages.

## Pseudo Code
```python
// Class: Service

// Method: isEven(input)
  1. Initialize variables
  2. Check if input % 2 == 0
     - If true, return true
     - If false, return false

// Method: highComplexityMethod(a, b, c)
  1. Initialize variables
  2. Check the sign of a
     - If a == 0, print "a is positive"
       - Check the sign of b
         - If b > 0, print "b is positive"
           - Check the sign of c
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
         - Otherwise, print "b is non-positive"
           - Check the sign of c
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
     - Else if a < 0, print "a is non-positive"
       - Check the sign of b
         - If b > 0, print "b is positive"
           - Check the sign of c
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
         - Otherwise, print "b is non-positive"
           - Check the sign of c
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
     - Otherwise, print "a is non-positive"
       - Check the sign of b
         - If b > 0, print "b is positive"
           - Check the sign of c
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
         - Otherwise, print "b is non-positive"
           - Check the sign of c
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
```