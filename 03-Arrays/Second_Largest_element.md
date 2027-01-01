# 🥈 Second Largest Element in an Array

## 1. Introduction

The second largest element is the second-highest **distinct** value in an array.

For example:

```c
int a[5] = {10, 50, 30, 40, 20};
```

- Largest element = `50`
- Second largest element = `40`

We can find the second largest element by comparing array elements using a loop.

## 2. Logic

1. Initialize `largest` and `second` with the first element.
2. Check each remaining element.
3. If an element is greater than `largest`, update `second` and `largest`.
4. Otherwise, if it is smaller than `largest` but greater than `second`, update `second`.
5. Check whether a second distinct value exists.

## 3. C Program to Find the Second Largest Element

```c
#include <stdio.h>
#include <limits.h>

int main()
{
    int a[5] = {10, 50, 30, 40, 20};

    int largest = INT_MIN;
    int second = INT_MIN;

    for(int i = 0; i < 5; i++)
    {
        if(a[i] > largest)
        {
            second = largest;
            largest = a[i];
        }
        else if(a[i] < largest && a[i] > second)
        {
            second = a[i];
        }
    }

    if(second == INT_MIN)
    {
        printf("Second largest element does not exist");
    }
    else
    {
        printf("Second largest element = %d", second);
    }

    return 0;
}
```

### Output

```text
Second largest element = 40
```

## 4. Understanding the Code

| Statement | Explanation |
|---|---|
| `#include <limits.h>` | Provides integer limit constants. |
| `INT_MIN` | Represents the smallest possible `int` value. |
| `largest` | Stores the largest value found so far. |
| `second` | Stores the second largest distinct value. |
| `a[i] > largest` | Checks whether a new largest value is found. |
| `a[i] < largest && a[i] > second` | Checks whether the value belongs in second place. |

## 5. Example with Duplicate Values

Consider:

```c
int a[6] = {10, 50, 50, 30, 20, 40};
```

The distinct values in descending order are:

```text
50 40 30 20 10
```

Therefore:

- Largest = `50`
- Second largest = `40`

The program ignores duplicate copies of the largest value.

## 6. Important Points to Remember

- The second largest value should be distinct from the largest.
- Use a loop to compare all elements.
- Update both `largest` and `second` when a new largest value is found.
- An array with fewer than two distinct values has no second largest element.
- `INT_MIN` is used as an initial comparison value.

## 7. Practice Questions with Answers

### Q1. What is the second largest element?

**Answer:** The second-highest distinct value in an array.

### Q2. Find the second largest element:

```c
int a[5] = {5, 20, 15, 10, 25};
```

**Answer:** `20`

### Q3. What is the second largest distinct element?

```c
int a[5] = {10, 40, 40, 30, 20};
```

**Answer:** `30`

### Q4. What happens if all array elements are equal?

**Answer:** A second largest distinct element does not exist.

### Q5. Why do we use `a[i] < largest` in the second condition?

**Answer:** To ensure that the second largest value is distinct from the largest value.
