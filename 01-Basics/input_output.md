# 04 | Input and Output in C

![Language](https://img.shields.io/badge/Language-C-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

> Understanding how to take input from users and display output using C programming.

---

## 📌 Table of Contents

1. Introduction to Input and Output
2. The printf() Function
3. The scanf() Function
4. Format Specifiers
5. Practical Implementation
6. Key Takeaways

---

## 1. Introduction to Input and Output

Input and output operations allow a program to communicate with the user.

- **Input:** Receiving data from the user.
- **Output:** Displaying information on the screen.

C uses functions from the standard input/output library (`stdio.h`) to perform these operations.

---

## 2. The printf() Function

The `printf()` function is used to display output on the screen.

### Syntax

```c
printf("message");
```

### Example

```c
printf("Welcome to C Programming");
```

**Output:**

```text
Welcome to C Programming
```

---

## 3. The scanf() Function

The `scanf()` function is used to accept input from the user.

### Syntax

```c
scanf("%d", &variable);
```

Here:
- `scanf()` accepts input.
- `%d` specifies the data type.
- `&` gives the memory address of the variable.

### Example

```c
int age;
scanf("%d", &age);
```

---

## 4. Format Specifiers

Format specifiers define the type of data being accepted or displayed.

| Specifier | Data Type | Example |
|:---:|:---|:---|
| `%d` | Integer | `25` |
| `%f` | Float | `85.5` |
| `%c` | Character | `'A'` |
| `%lf` | Double in `scanf()` | `85.567` |
| `%s` | String | `"Hello"` |

---

## 5. Practical Implementation

### Source Code

```c
#include <stdio.h>

int main()
{
    int age;
    float marks;

    printf("Enter your age: ");
    scanf("%d", &age);

    printf("Enter your marks: ");
    scanf("%f", &marks);

    printf("Your age is: %d\n", age);
    printf("Your marks are: %f\n", marks);

    return 0;
}
```

### Expected Output

```text
Enter your age: 18
Enter your marks: 85.5

Your age is: 18
Your marks are: 85.500000
```

---

## 6. Key Takeaways

- `printf()` is used to display output.
- `scanf()` is used to accept input.
- Format specifiers identify data types.
- The `&` operator is used to pass variable addresses to `scanf()` for ordinary variables.
- `stdio.h` provides standard input and output functions.

---

## What I Learned

- How input and output work in C.
- How to use `printf()` and `scanf()`.
- How to use format specifiers.
- How to accept user input and display results.
