# 03 | Variables and Data Types in C

![Language](https://img.shields.io/badge/Language-C-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

> Understanding how C stores and manages different types of data.

---

## 📌 Table of Contents

1. Introduction to Variables
2. Rules for Naming Variables
3. Data Types in C
4. Declaration and Initialization
5. Format Specifiers
6. Practical Implementation
7. Key Takeaways

---

## 1. Introduction to Variables

A **variable** is a named memory location used to store data in a program.

The value stored in a variable can change during program execution.

### Example

```c
int age = 18;
```

| Component | Description |
|:---|:---|
| `int` | Data type |
| `age` | Variable name |
| `18` | Assigned value |

---

## 2. Rules for Naming Variables

- A variable name can contain letters, digits and underscores.
- It cannot start with a digit.
- Spaces are not allowed.
- C keywords cannot be used as variable names.
- Variable names are case-sensitive.

### Valid and Invalid Names

| Valid Names | Invalid Names |
|:---|:---|
| `age` | `1age` |
| `student_marks` | `student marks` |
| `total1` | `float` |
| `myVariable` | `my-variable` |

---

## 3. Data Types in C

Data types define the kind of data a variable can store.

| Data Type | Description | Example |
|:---|:---|:---|
| `int` | Whole numbers | `25` |
| `float` | Decimal numbers | `85.5` |
| `char` | Single character | `'A'` |
| `double` | Higher precision decimal numbers | `85.56789` |

---

## 4. Declaration and Initialization

### Declaration

Creating a variable by specifying its data type and name.

```c
int age;
```

### Initialization

Assigning an initial value to a variable.

```c
int age = 18;
```

---

## 5. Format Specifiers

Format specifiers identify the type of data used with input and output functions.

| Specifier | Data Type |
|:---:|:---|
| `%d` | Integer |
| `%f` | Float |
| `%c` | Character |
| `%lf` | Double (commonly with `scanf()`) |

---

## 6. Practical Implementation

### Source Code

```c
#include <stdio.h>

int main()
{
    int age = 18;
    float marks = 85.5;
    char grade = 'A';

    printf("Age: %d\n", age);
    printf("Marks: %f\n", marks);
    printf("Grade: %c\n", grade);

    return 0;
}
```

### Expected Output

```text
Age: 18
Marks: 85.500000
Grade: A
```

---

## 7. Key Takeaways

- Variables store data in a program.
- Data types define the kind of data stored.
- Variable names must follow specific rules.
- Variables can be declared and initialized.
- Format specifiers help display different data types.

---

## What I Learned

- Variable declaration and initialization.
- Basic data types in C.
- Rules for naming variables.
- Using format specifiers.
- Displaying different values using `printf()`.
