# 📚 Arrays in C – Introduction

## 1. What is an Array?

An **array** is a collection of multiple values of the same data type stored under a single variable name.

Instead of creating separate variables for every value, we can store them together in an array.

### Example: Without an Array

```c
int marks1 = 80;
int marks2 = 75;
int marks3 = 90;
int marks4 = 85;
int marks5 = 95;
```

Here, we need five different variables to store five marks.

### Example: With an Array

```c
int marks[5] = {80, 75, 90, 85, 95};
```

Now, all five marks are stored in one array called `marks`.

---

## 2. Why Do We Use Arrays?

Arrays make programs easier to manage when we need to store many values of the same data type.

**Advantages:**
- Store multiple values using one variable name.
- Reduce the need for many separate variables.
- Access values using their index.
- Work easily with loops.
- Make handling large amounts of similar data easier.

---

## 3. Declaring an Array

To declare an array, we use this syntax:

```c
data_type array_name[size];
```

**Example:**

```c
int numbers[5];
```

**Explanation:**

| Part | Meaning |
|---|---|
| `int` | Data type |
| `numbers` | Array name |
| `[5]` | Number of elements |

This creates an integer array that can store five values.

---

## 4. Initializing an Array

Initializing means assigning values to an array.

**Example:**

```c
int numbers[5] = {10, 20, 30, 40, 50};
```

We can also let C calculate the size:

```c
int numbers[] = {10, 20, 30, 40, 50};
```

---

## 5. Accessing Array Elements

Each element in an array has an index (position).

**Important:** Array indexing in C starts from `0`, not `1`.

Example:

```c
int numbers[5] = {10, 20, 30, 40, 50};
```

| Element | Index | Value |
|---|---:|---:|
| First | 0 | 10 |
| Second | 1 | 20 |
| Third | 2 | 30 |
| Fourth | 3 | 40 |
| Fifth | 4 | 50 |

To access an element:

```c
printf("%d", numbers[0]);
```

**Output:**
```text
10
```

To change an element:

```c
numbers[1] = 25;
```

Now the second element is `25`.

---

## 6. Printing Array Elements Using a Loop

Loops are very useful when working with arrays.

Instead of writing multiple `printf()` statements, we can use a `for` loop.

### Program:

```c
#include <stdio.h>

int main()
{
    int numbers[5] = {10, 20, 30, 40, 50};

    for(int i = 0; i < 5; i++)
    {
        printf("%d\n", numbers[i]);
    }

    return 0;
}
```

**Output:**
```text
10
20
30
40
50
```

**Explanation:**
- `i = 0` starts from the first index.
- `i < 5` runs the loop five times.
- `i++` increases the index by one.
- `numbers[i]` accesses the current array element.

---

## 7. Important Points to Remember

- An array stores multiple values of the same data type.
- Array indexing starts from `0`.
- The last index is `size - 1`.
- Array elements are accessed using square brackets `[]`.
- Loops can be used to access and print array elements.
- Accessing an index outside the array's valid range is unsafe.

---

## 8. Practice Questions with Answers

### Q1. What is an array in C?

**Answer:** An array is a collection of elements of the same data type stored under one variable name.

### Q2. What is the index of the first element?

**Answer:** `0`, because array indexing in C starts from zero.

### Q3. What will be the output?

```c
int a[3] = {5, 10, 15};

printf("%d", a[2]);
```

**Answer:**
```text
15
```

**Explanation:** `a[2]` accesses the third element.

### Q4. How many elements can this array store?

```c
int marks[10];
```

**Answer:** 10 elements.

### Q5. Write a program to print all elements of an array.

**Answer:**

```c
#include <stdio.h>

int main()
{
    int a[5] = {1, 2, 3, 4, 5};

    for(int i = 0; i < 5; i++)
    {
        printf("%d ", a[i]);
    }

    return 0;
}
```

**Output:**
```text
1 2 3 4 5
```

---

## 🎯 Try Yourself

Write a C program to:
1. Create an array of five integers.
2. Store five numbers in it.
3. Print all five numbers using a `for` loop.

---

**Next Topic:** Taking Array Input from the User using `scanf()`.
