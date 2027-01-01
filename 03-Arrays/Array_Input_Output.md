# 📥 Taking Array Input and Displaying Output in C

## 1. Introduction

In C, we can take multiple values from the user and store them in an array.

We use:
- `scanf()` to take input.
- `printf()` to display output.
- A `for` loop to access each array element.

## 2. Taking Input in an Array

We can use a `for` loop to take input for every element.

### Syntax

```c
for(int i = 0; i < size; i++)
{
    scanf("%d", &array[i]);
}
```

### Example Program

```c
#include <stdio.h>

int main()
{
    int numbers[5];

    printf("Enter 5 numbers:\n");

    for(int i = 0; i < 5; i++)
    {
        scanf("%d", &numbers[i]);
    }

    printf("Array elements are:\n");

    for(int i = 0; i < 5; i++)
    {
        printf("%d ", numbers[i]);
    }

    return 0;
}
```

### Sample Input

```text
10 20 30 40 50
```

### Output

```text
Array elements are:
10 20 30 40 50
```

## 3. Understanding the Code

| Code | Explanation |
|---|---|
| `int numbers[5];` | Creates an array of 5 integers. |
| `i = 0` | Starts from the first index. |
| `i < 5` | Runs the loop 5 times. |
| `scanf("%d", &numbers[i]);` | Takes input and stores it at the current index. |
| `printf("%d ", numbers[i]);` | Displays the current element. |

**Important:** We use `&` with `scanf()` because it needs the address where the input value should be stored.

## 4. Taking Input and Printing Using One Loop

We can also take input and print each value in the same loop.

```c
#include <stdio.h>

int main()
{
    int a[3];

    for(int i = 0; i < 3; i++)
    {
        printf("Enter a number: ");
        scanf("%d", &a[i]);

        printf("You entered: %d\n", a[i]);
    }

    return 0;
}
```

## 5. Important Points to Remember

- Use `scanf()` to take array input.
- Use `&array[i]` when reading an integer element.
- Use a loop to take multiple inputs.
- Array indexing starts from `0`.
- For an array of size 5, valid indexes are `0` to `4`.

## 6. Practice Questions with Answers

### Q1. Which function is used to take input in C?

**Answer:** `scanf()`.

### Q2. Why do we use `&` in `scanf("%d", &a[i])`?

**Answer:** Because `scanf()` needs the memory address where the input value will be stored.

### Q3. What will be the output?

```c
int a[3] = {10, 20, 30};

printf("%d", a[1]);
```

**Answer:**
```text
20
```

**Explanation:** Index `1` refers to the second element.

### Q4. Write a program to take 3 integers from the user and print them.

**Answer:**

```c
#include <stdio.h>

int main()
{
    int a[3];

    for(int i = 0; i < 3; i++)
    {
        scanf("%d", &a[i]);
    }

    for(int i = 0; i < 3; i++)
    {
        printf("%d ", a[i]);
    }

    return 0;
}
```

## 🎯 Try Yourself

Write a program to:
1. Take 5 numbers from the user.
2. Store them in an array.
3. Print all the numbers.
4. Print each number on a new line.

---

**Next Topic:** Sum and Average of Array Elements.
