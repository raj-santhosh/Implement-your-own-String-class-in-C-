# Implement Your Own String Class in C++

## Project Overview

This mini project implements a custom `String` class in C++ using a dynamically allocated character array without using the standard `std::string` class.

The main objective is to understand how string operations work internally and gain practical knowledge of dynamic memory allocation, pointers, constructors, operator overloading, and friend functions in C++.

## Features

### 1. String Class

Implemented the following constructors and operators:

- Default Constructor
- Parameterized Constructor
- Copy Constructor
- Assignment Operator (`=`)
- Addition Operator (`+`) for string concatenation
- Subscript Operator (`[]`) for character access
- Stream Insertion Operator (`<<`)
- Stream Extraction Operator (`>>`)
- Comparison Operators:
  - Greater than (`>`)
  - Less than (`<`)
  - Greater than or equal to (`>=`)
  - Less than or equal to (`<=`)
  - Equal to (`==`)
  - Not equal to (`!=`)

### 2. Friend String Functions

Implemented custom string operations using friend functions to directly access and manipulate String class objects.

| Function | Description |
|---|---|
| `strcpy()` | Copies one string into another |
| `strncpy()` | Copies a specified number of characters |
| `strcmp()` | Compares two strings |
| `strncmp()` | Compares a specified number of characters |
| `strcat()` | Concatenates two strings |
| `strncat()` | Concatenates a specified number of characters |
| `strrev()` | Reverses a string |
| `strupr()` | Converts a string to uppercase |
| `strlwr()` | Converts a string to lowercase |
| `strchr()` | Finds the first occurrence of a character |
| `strrchr()` | Finds the last occurrence of a character |
| `strstr()` | Finds the first occurrence of a substring |
| `strlen()` | Returns the length of a string |

### 3. Concepts Used

- Object-Oriented Programming (OOP)
- Classes and Objects
- Dynamic Memory Allocation (`new` and `delete[]`)
- Constructors and Destructor
- Copy Constructor
- Deep Copy
- Operator Overloading
- Friend Functions
- Pointers and Character Arrays
- Memory Management

## Implementation Details

- String data is stored using a dynamically allocated character array.
- Deep copying is implemented in the copy constructor and assignment operator.
- The destructor releases dynamically allocated memory.
- Required string operations are implemented manually without directly using their corresponding standard string functions.
- Memory is reallocated when required for string concatenation and other modifying operations.

## Compilation and Execution

Compile using GCC:

```bash
g++ main.cpp String.cpp -o string_project
```

Run on Linux:

```bash
./string_project
```

Run on Windows:

```bash
string_project.exe
```

*Note: Adjust the source filenames according to your project structure.*

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the internal working of string operations.
- Managing dynamically allocated memory.
- Implementing deep copy to avoid shallow-copy issues.
- Overloading operators for user-defined classes.
- Using friend functions to access private class members.
- Understanding pointer manipulation and memory management in C++.

## Author

**Raj Santhosh**

GitHub: [raj-santhosh](https://github.com/raj-santhosh)

---

**Project:** Implement Your Own String Class in C++  
**Domain:** C++ Programming | Object-Oriented Programming  
**Type:** Mini Project
