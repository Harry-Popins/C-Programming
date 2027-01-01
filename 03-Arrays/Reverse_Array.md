# 🔄 Reversing an Array in C

## 1. Introduction

Reversing an array means arranging its elements in the opposite order.

For example:

**Original Array:**

```c
int a[5] = {10, 20, 30, 40, 50};
```

**Reversed Array:**

```text
50 40 30 20 10
```

The first element becomes the last, the second becomes the second-last, and so on.

## 2. Logic of Reversing an Array

We can reverse an array by swapping its elements.

Steps:

1. Start with the first and last elements.
2. Swap their values using a temporary variable.
3. Move the first index forward.
4. Move the last index backward.
5. Continue until both indexes meet or cross.

## 3. C Program to Reverse an Array

```c
#include <stdio.h>

int main()
{
    int a[5] = {10, 20, 30, 40, 50};
    int temp;

    int start = 0;
    int end = 4;

    while(start < end)
    {
        temp = a[start];
        a[start] = a[end];
        a[end] = temp;

        start++;
        end--;
    }

    printf("Reversed array: ");

    for(int i = 0; i < 5; i++)
    {
        printf("%d ", a[i]);
    }

    return 0;
}
```

### Output

```text
Reversed array: 50 40 30 20 10
```

## 4. Understanding the Code

| Statement | Explanation |
|---|---|
| `start = 0` | Stores the first index. |
| `end = 4` | Stores the last index. |
| `while(start < end)` | Continues swapping until the indexes meet or cross. |
| `temp = a[start]` | Temporarily stores the first element. |
| `a[start] = a[end]` | Moves the last element to the first position. |
| `a[end] = temp` | Moves the stored element to the last position. |
| `start++` | Moves towards the right. |
| `end--` | Moves towards the left. |

## 5. Understanding the Swapping Process

Consider:

```text
Original:  10  20  30  40  50
```

**First swap:**

Swap `10` and `50`.

```text
50  20  30  40  10
```

**Second swap:**

Swap `20` and `40`.

```text
50  40  30  20  10
```

The middle element `30` remains in the same position.

## 6. Reversing an Array Using a For Loop

We can also reverse an array using a `for` loop.

```c
#include <stdio.h>

int main()
{
    int a[5] = {10, 20, 30, 40, 50};
    int temp;

    for(int i = 0; i < 5 / 2; i++)
    {
        temp = a[i];
        a[i] = a[4 - i];
        a[4 - i] = temp;
    }

    printf("Reversed array: ");

    for(int i = 0; i < 5; i++)
    {
        printf("%d ", a[i]);
    }

    return 0;
}
```

### Output

```text
Reversed array: 50 40 30 20 10
```

## 7. Important Points to Remember

- Reversing means arranging elements in the opposite order.
- Swapping is used to exchange elements.
- A temporary variable helps perform swapping.
- We only need to swap half of the array.
- Both `while` and `for` loops can be used.

## 8. Practice Questions with Answers

### Q1. What does reversing an array mean?

**Answer:** Arranging array elements in the opposite order.

### Q2. What will be the reversed array?

```c
int a[4] = {5, 10, 15, 20};
```

**Answer:**

```text
20 15 10 5
```

### Q3. Why do we use a temporary variable?

**Answer:** To temporarily store a value while swapping two elements, so neither value is lost.

### Q4. How many swaps are needed to reverse an array of 6 elements?

**Answer:** 3 swaps.

### Q5. Can we reverse an array using a `while` loop?

**Answer:** Yes. We can use two indexes, one starting at the beginning and another at the end.
