
# 07. Loops in C

![C Programming](https://img.shields.io/badge/C_Programming-Loops-blue?style=for-the-badge)

## 1. Introduction to Loops

A **loop** is a programming concept used to execute a block of code repeatedly as long as a given condition is true.

Instead of writing the same code multiple times, we can use loops to make our program shorter and easier to understand.

### Why do we use loops?

- To repeat a block of code.
- To reduce repetitive statements.
- To perform calculations multiple times.
- To print number and star patterns.

## 2. Types of Loops in C

C provides three main types of loops:

| Loop | Description |
|---|---|
| `for` loop | Used when the number of repetitions is known. |
| `while` loop | Used when repetition depends on a condition. |
| `do-while` loop | Executes the code at least once. |

---

## 3. For Loop

A `for` loop is used when we know how many times a block of code needs to execute.

### Syntax

```c
for (initialization; condition; update)
{
    // Statements
}
```

### Example: Print numbers from 1 to 5

```c
#include <stdio.h>

int main()
{
    int i;

    for (i = 1; i <= 5; i++)
    {
        printf("%d\n", i);
    }

    return 0;
}
```

**Output:**

```text
1
2
3
4
5
```

### Explanation

- **Initialization:** `i = 1` sets the starting value.
- **Condition:** `i <= 5` checks whether the loop should continue.
- **Update:** `i++` increases the value of `i` by 1.
- The loop stops when the condition becomes false.

---

## 4. While Loop

A `while` loop executes a block of code repeatedly as long as the given condition is true.

### Syntax

```c
while (condition)
{
    // Statements
}
```

### Example: Print numbers from 1 to 5

```c
#include <stdio.h>

int main()
{
    int i = 1;

    while (i <= 5)
    {
        printf("%d\n", i);
        i++;
    }

    return 0;
}
```

**Output:**

```text
1
2
3
4
5
```

### Explanation

1. Initialize `i = 1`.
2. Check whether `i <= 5`.
3. Print the value of `i`.
4. Increase `i` by 1.
5. Repeat until the condition becomes false.

**Remember:** Always update the loop variable when needed; otherwise, the loop may run forever.

---

## 5. Do-While Loop

A `do-while` loop executes the statements first and checks the condition afterwards.

Therefore, it executes at least once even if the condition is initially false.

### Syntax

```c
do
{
    // Statements
}
while (condition);
```

### Example: Print numbers from 1 to 5

```c
#include <stdio.h>

int main()
{
    int i = 1;

    do
    {
        printf("%d\n", i);
        i++;
    }
    while (i <= 5);

    return 0;
}
```

**Output:**

```text
1
2
3
4
5
```

**Important:** Notice the semicolon (`;`) after the `while` condition.

---

## 6. Difference Between Loops

| Feature | For | While | Do-While |
|---|---|---|---|
| Condition checked | Before | Before | After |
| Minimum execution | 0 times | 0 times | 1 time |
| Initialization | In loop header | Before loop | Before loop |
| Best used when | Repetitions are known | Condition-based repetition | At least one execution is needed |

---

## 7. Break Statement

The `break` statement immediately terminates the loop.

### Example

```c
#include <stdio.h>

int main()
{
    int i;

    for (i = 1; i <= 5; i++)
    {
        if (i == 3)
        {
            break;
        }

        printf("%d\n", i);
    }

    return 0;
}
```

**Output:**

```text
1
2
```

When `i` becomes 3, the loop terminates.

---

## 8. Continue Statement

The `continue` statement skips the current iteration and moves to the next iteration.

### Example

```c
#include <stdio.h>

int main()
{
    int i;

    for (i = 1; i <= 5; i++)
    {
        if (i == 3)
        {
            continue;
        }

        printf("%d\n", i);
    }

    return 0;
}
```

**Output:**

```text
1
2
4
5
```

When `i` becomes 3, that iteration is skipped.

---

## 9. Key Takeaways

- Loops are used to repeat statements.
- C has three main types of loops.
- `for` and `while` check the condition before execution.
- `do-while` checks the condition after execution.
- `break` terminates the loop.
- `continue` skips the current iteration.

---

## 10. Practice Questions

### Q1. Which loop executes at least once?

**Answer:** `do-while` loop.

**Explanation:** It checks the condition after executing the loop body.

### Q2. What is the output?

```c
int i;

for (i = 1; i <= 3; i++)
{
    printf("%d ", i);
}
```

**Answer:**

```text
1 2 3
```

### Q3. What is the difference between `break` and `continue`?

**Answer:**

- `break` terminates the loop.
- `continue` skips the current iteration.

### Q4. Write a program to print even numbers from 2 to 10.

**Answer:**

```c
#include <stdio.h>

int main()
{
    int i;

    for (i = 2; i <= 10; i += 2)
    {
        printf("%d ", i);
    }

    return 0;
}
```

**Output:**

```text
2 4 6 8 10
```

---

## 11. Try Yourself

Write a C program to print the multiplication table of a number entered by the user.

**Hint:** Use a `for` loop and `scanf()`.

---

<p align="center">
  **Keep Learning | Keep Coding | Keep Building**
</p>
