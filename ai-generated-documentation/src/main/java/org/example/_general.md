![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Get The Future You Want!

---

## General Documentation for example package
The `example` package provides a set of Java classes designed to interact with services and generate personalized greetings based on the length of input names. The package consists of two main files: `Client.md` and `Service.md`, which together offer a comprehensive solution for handling name-based greetings.

### Client.md
The `Client` class interacts with a `Service` object to generate personalized greetings. It ensures the input name is not null or empty and delegates the check for an even-length name to the `Service` object. Depending on the result, it formats and returns the greeting in uppercase if the name length is even or as is if the name length is odd.

### Service.md
The `Service` class contains two methods: `isEven` and `highComplexityMethod`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers. These methods are used by the `Client` class to determine the appropriate greeting format.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** The provided Java code defines a `Client` class that interacts with a `Service` object to generate personalized greetings based on the length of the input name. The `Client` class ensures the input name is not null or empty and then delegates the check for an even-length name to the `Service` object. Depending on the result, it formats and returns the greeting in uppercase if the name length is even or as is if the name length is odd.
- [Service.md](Service.md)
  - **Description:** The provided Java code defines a class named `Service` with two methods: `isEven` and `highComplexityMethod`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers. These methods are used by the `Client` class to determine the appropriate greeting format.