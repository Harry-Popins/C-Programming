# 🔃 Bubble Sort in C

## 1. What is Bubble Sort?

Bubble Sort is a sorting technique used to arrange array elements in ascending or descending order.

It works by comparing two adjacent elements and swapping them if they are in the wrong order.

This process continues until the array is sorted.

## 2. How Bubble Sort Works

Let's take an array:

```c
int a[5] = {5, 3, 8, 1, 2};
```

We want to arrange the elements in ascending order.

**Pass 1:**

| Comparison | Action |
|---|---|
| 5 and 3 | Swap |
| 5 and 8 | No swap |
| 8 and 1 | Swap |
| 8 and 2 | Swap |

After Pass 1:

```text
3 5 1 2 8
```

The largest element has moved to the last position.

**Pass 2:**

```text
3 1 2 5 8
```

**Pass 3:**

```text
1 2 3 5 8
```

**Pass 4:**

```text
1 2 3 5 8
```

Final sorted array:

```text
1 2 3 5 8
```

## 3. Bubble Sort Program

```c
#include <stdio.h>

int main()
{
    int a[5] = {5, 3, 8, 1, 2};
    int temp;

    for(int i = 0; i < 4; i++)
    {
        for(int j = 0; j < 4 - i; j++)
        {
            if(a[j] > a[j + 1])
            {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }

    printf("Sorted array: ");

    for(int i = 0; i < 5; i++)
    {
        printf("%d ", a[i]);
    }

    return 0;
}
```

### Output

```text
Sorted array: 1 2 3 5 8
```

## 4. Understanding the Code

| Statement | Explanation |
|---|---|
| `for(int i = 0; i < 4; i++)` | Controls the number of passes. |
| `for(int j = 0; j < 4 - i; j++)` | Compares adjacent elements. |
| `a[j] > a[j + 1]` | Checks whether two elements are in the wrong order. |
| `temp = a[j]` | Temporarily stores the first element. |
| `a[j] = a[j + 1]` | Moves the second element to the first position. |
| `a[j + 1] = temp` | Completes the swap. |

## 5. What is Swapping?

Swapping means exchanging the values of two variables.

Example:

```c
int a = 10;
int b = 20;
int temp;

temp = a;
a = b;
b = temp;
```

After swapping:

```text
a = 20
b = 10
```

The temporary variable helps us exchange values without losing either value.

## 6. Bubble Sort in Descending Order

To arrange elements from largest to smallest, change the comparison operator.

**Ascending order:**

```c
if(a[j] > a[j + 1])
```

**Descending order:**

```c
if(a[j] < a[j + 1])
```

## 7. Time Complexity

| Case | Time Complexity |
|---|---|
| Best case (optimized Bubble Sort) | O(n) |
| Average case | O(n²) |
| Worst case | O(n²) |

The basic program above does not use an optimization flag, so its best-case time complexity is also O(n²).

## 8. Important Points to Remember

- Bubble Sort compares adjacent elements.
- Swapping takes place when elements are in the wrong order.
- Each pass moves the largest remaining element towards the end.
- `temp` is used to swap values.
- Bubble Sort can arrange elements in ascending or descending order.
- It is easy to understand but inefficient for large arrays.

## 9. Practice Questions with Answers

### Q1. What is Bubble Sort?

**Answer:** Bubble Sort is a sorting technique that compares adjacent elements and swaps them when they are in the wrong order.

### Q2. Which variable is used to swap two elements?

**Answer:** A temporary variable, usually named `temp`.

### Q3. What is the output?

```c
int a[4] = {4, 2, 3, 1};
```

After sorting in ascending order:

**Answer:**

```text
1 2 3 4
```

### Q4. Which operator is used for ascending order in Bubble Sort?

**Answer:** Greater-than operator `>`.

### Q5. What is the worst-case time complexity of Bubble Sort?

**Answer:** O(n²).

### Q6. How can we sort an array in descending order?

**Answer:** Change the comparison from `>` to `<`.
