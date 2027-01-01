
# Nested Loops in C

![C Programming](https://img.shields.io/badge/C_Programming-Nested_Loops-blue?style=for-the-badge)

## 1. Introduction to Nested Loops

A **nested loop** is a loop inside another loop.

In simple words, when one loop is placed inside another loop, it is called a nested loop.

Nested loops are mainly used for:
- Printing star patterns.
- Printing number patterns.
- Working with rows and columns.
- Performing operations on matrices.

## 2. Syntax of Nested For Loop

```c
for (initialization; condition; update)
{
    for (initialization; condition; update)
    {
        // Statements
    }
}
```

### Understanding the Structure

- **Outer Loop:** Controls the number of rows or main repetitions.
- **Inner Loop:** Executes completely for every iteration of the outer loop.

## 3. Example: Simple Nested Loop

Let's print numbers from 1 to 3 in three rows.

```c
#include <stdio.h>

int main()
{
    int i, j;

    for (i = 1; i <= 3; i++)
    {
        for (j = 1; j <= 3; j++)
        {
            printf("%d ", j);
        }

        printf("\n");
    }

    return 0;
}
```

**Output:**

```text
1 2 3
1 2 3
1 2 3
```

### Explanation

- The outer loop runs 3 times.
- The inner loop runs 3 times for every outer loop iteration.
- After the inner loop finishes, a new line is printed.

**Total inner loop executions = 3 × 3 = 9**

## 4. Understanding Loop Execution

Consider this example:

```c
for (int i = 1; i <= 2; i++)
{
    for (int j = 1; j <= 3; j++)
    {
        printf("* ");
    }

    printf("\n");
}
```

**Execution table:**

| Outer Loop (i) | Inner Loop (j) |
|---|---|
| 1 | 1, 2, 3 |
| 2 | 1, 2, 3 |

**Output:**

```text
* * *
* * *
```

Remember: The inner loop starts again whenever the outer loop moves to its next iteration.

## 5. Star Patterns Using Nested Loops

### Example 1: Square Star Pattern

```c
#include <stdio.h>

int main()
{
    int i, j;

    for (i = 1; i <= 4; i++)
    {
        for (j = 1; j <= 4; j++)
        {
            printf("* ");
        }

        printf("\n");
    }

    return 0;
}
```

**Output:**

```text
* * * *
* * * *
* * * *
* * * *
```

### Example 2: Right Triangle Star Pattern

```c
#include <stdio.h>

int main()
{
    int i, j;

    for (i = 1; i <= 5; i++)
    {
        for (j = 1; j <= i; j++)
        {
            printf("* ");
        }

        printf("\n");
    }

    return 0;
}
```

**Output:**

```text
*
* *
* * *
* * * *
* * * * *
```

### Explanation

- The outer loop controls the rows.
- The inner loop controls the number of stars.
- Every new row prints one additional star.

## 6. Number Pattern Using Nested Loops

### Example: Number Triangle

```c
#include <stdio.h>

int main()
{
    int i, j;

    for (i = 1; i <= 5; i++)
    {
        for (j = 1; j <= i; j++)
        {
            printf("%d ", j);
        }

        printf("\n");
    }

    return 0;
}
```

**Output:**

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

## 7. Key Takeaways

- A nested loop is a loop inside another loop.
- The outer loop controls the rows.
- The inner loop controls the columns or repeated operations.
- The inner loop completes all its iterations for each outer loop iteration.
- Nested loops are commonly used in pattern printing and matrices.

## 8. Practice Questions

### Q1. What is a nested loop?

**Answer:** A loop placed inside another loop is called a nested loop.

### Q2. How many times does the inner loop execute?

```c
for (int i = 1; i <= 4; i++)
{
    for (int j = 1; j <= 3; j++)
    {
        printf("* ");
    }
}
```

**Answer:** 12 times.

**Explanation:** Outer loop runs 4 times and inner loop runs 3 times.

Total = 4 × 3 = 12.

### Q3. What is the output?

```c
for (int i = 1; i <= 3; i++)
{
    for (int j = 1; j <= i; j++)
    {
        printf("%d ", j);
    }

    printf("\n");
}
```

**Answer:**

```text
1
1 2
1 2 3
```

### Q4. Write a program to print a square of stars with 4 rows and 4 columns.

**Answer:**

```c
#include <stdio.h>

int main()
{
    int i, j;

    for (i = 1; i <= 4; i++)
    {
        for (j = 1; j <= 4; j++)
        {
            printf("* ");
        }

        printf("\n");
    }

    return 0;
}
```

**Output:**

```text
* * * *
* * * *
* * * *
* * * *
```

## 9. Try Yourself

Write a C program to print the following pattern using nested loops:

```text
1
2 2
3 3 3
4 4 4 4
5 5 5 5 5
```

**Hint:** Use the outer loop for rows and the inner loop to print the value of `i`.

---

<p align="center">
  **Keep Learning | Keep Coding | Keep Building**
</p>
