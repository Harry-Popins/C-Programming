
# Pattern Printing in C

![C Programming](https://img.shields.io/badge/C_Programming-Pattern_Printing-blue?style=for-the-badge)

## 1. Introduction

Pattern printing in C means displaying different shapes using symbols, numbers or characters.

We mainly use **nested loops** to print patterns.

### Why do we learn pattern printing?

- To understand nested loops better.
- To improve logical thinking.
- To understand rows and columns.
- To practise loop conditions and iterations.

## 2. Square Star Pattern

### Example 1: Print a Square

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

**Explanation:**
- Outer loop controls the rows.
- Inner loop prints 4 stars in each row.
- Both loops execute 4 times.

## 3. Right Triangle Star Pattern

### Example 2: Increasing Star Pattern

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

**Explanation:**

The inner loop runs according to the value of `i`.

- Row 1 prints 1 star.
- Row 2 prints 2 stars.
- Row 3 prints 3 stars.
- The pattern continues until row 5.

## 4. Decreasing Star Pattern

### Example 3: Reverse Triangle

```c
#include <stdio.h>

int main()
{
    int i, j;

    for (i = 5; i >= 1; i--)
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
* * * * *
* * * *
* * *
* *
*
```

**Explanation:**

The outer loop starts from 5 and decreases by 1. Therefore, every new row contains one less star.

## 5. Number Triangle Pattern

### Example 4: Increasing Number Pattern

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

## 6. Repeated Number Pattern

### Example 5: Print the Same Number in Each Row

```c
#include <stdio.h>

int main()
{
    int i, j;

    for (i = 1; i <= 5; i++)
    {
        for (j = 1; j <= i; j++)
        {
            printf("%d ", i);
        }

        printf("\n");
    }

    return 0;
}
```

**Output:**

```text
1
2 2
3 3 3
4 4 4 4
5 5 5 5 5
```

## 7. Important Concepts

| Concept | Purpose |
|---|---|
| Outer loop | Controls rows |
| Inner loop | Controls columns or symbols |
| `printf("* ")` | Prints a star |
| `printf("%d ", i)` | Prints a number |
| `printf("\n")` | Moves to the next line |
| `i++` | Increases the value |
| `i--` | Decreases the value |

## 8. Key Takeaways

- Pattern printing uses nested loops.
- The outer loop generally controls rows.
- The inner loop controls what gets printed in each row.
- Changing loop conditions changes the pattern.
- `printf("\n")` moves the output to the next line.

## 9. Practice Questions

### Q1. Which loops are mainly used in pattern printing?

**Answer:** Nested loops.

### Q2. What is the output?

```c
for (int i = 1; i <= 3; i++)
{
    for (int j = 1; j <= i; j++)
    {
        printf("* ");
    }

    printf("\n");
}
```

**Answer:**

```text
*
* *
* * *
```

### Q3. How many stars will be printed?

```c
for (int i = 1; i <= 4; i++)
{
    for (int j = 1; j <= 4; j++)
    {
        printf("* ");
    }
}
```

**Answer:** 16 stars.

**Explanation:** 4 rows × 4 columns = 16 stars.

## 10. Try Yourself

Write a C program to print this pattern:

```text
1 2 3 4 5
1 2 3 4
1 2 3
1 2
1
```

**Hint:** Use a decreasing outer loop and an inner loop.

---

<p align="center">
  **Keep Learning | Keep Coding | Keep Building**
</p>
