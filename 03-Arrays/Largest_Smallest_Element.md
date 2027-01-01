# 🔍 Largest and Smallest Element in an Array

## 1. Introduction

In C, we can find the largest and smallest elements in an array using a loop.

- **Largest element:** The element with the highest value.
- **Smallest element:** The element with the lowest value.

We compare each array element to find these values.

## 2. Finding the Largest Element

To find the largest element, we:
1. Assume the first element is the largest.
2. Compare it with the remaining elements.
3. If we find a bigger element, update the largest value.
4. Continue until all elements are checked.

### Program

```c
#include <stdio.h>

int main()
{
    int a[5] = {20, 50, 10, 40, 30};
    int largest = a[0];

    for(int i = 1; i < 5; i++)
    {
        if(a[i] > largest)
        {
            largest = a[i];
        }
    }

    printf("Largest element = %d", largest);

    return 0;
}
```

### Output

```text
Largest element = 50
```

### Explanation

Initially, `largest = 20`.

| Current element | Comparison | Largest |
|---:|---|---:|
| 50 | 50 > 20 | 50 |
| 10 | 10 > 50 | 50 |
| 40 | 40 > 50 | 50 |
| 30 | 30 > 50 | 50 |

Therefore, the largest element is `50`.

## 3. Finding the Smallest Element

To find the smallest element, we:
1. Assume the first element is the smallest.
2. Compare it with the remaining elements.
3. If we find a smaller element, update the smallest value.
4. Continue until all elements are checked.

### Program

```c
#include <stdio.h>

int main()
{
    int a[5] = {20, 50, 10, 40, 30};
    int smallest = a[0];

    for(int i = 1; i < 5; i++)
    {
        if(a[i] < smallest)
        {
            smallest = a[i];
        }
    }

    printf("Smallest element = %d", smallest);

    return 0;
}
```

### Output

```text
Smallest element = 10
```

## 4. Finding Both Largest and Smallest Elements

We can find both values in a single loop.

### Program

```c
#include <stdio.h>

int main()
{
    int a[5] = {20, 50, 10, 40, 30};

    int largest = a[0];
    int smallest = a[0];

    for(int i = 1; i < 5; i++)
    {
        if(a[i] > largest)
        {
            largest = a[i];
        }

        if(a[i] < smallest)
        {
            smallest = a[i];
        }
    }

    printf("Largest = %d\n", largest);
    printf("Smallest = %d", smallest);

    return 0;
}
```

### Output

```text
Largest = 50
Smallest = 10
```

## 5. Important Points to Remember

- Initialize `largest` and `smallest` with the first array element.
- Use `>` to find the largest element.
- Use `<` to find the smallest element.
- Start the comparison loop from index `1`.
- The array must contain at least one element.

## 6. Practice Questions with Answers

### Q1. Which operator is used to find the largest element?

**Answer:** The greater-than operator `>`.

### Q2. Which operator is used to find the smallest element?

**Answer:** The less-than operator `<`.

### Q3. What will be the largest element?

```c
int a[5] = {12, 45, 7, 30, 25};
```

**Answer:** `45`

### Q4. What will be the smallest element?

```c
int a[5] = {12, 45, 7, 30, 25};
```

**Answer:** `7`

### Q5. Why do we initialize `largest = a[0]`?

**Answer:** Because we use the first element as the initial largest value and compare the remaining elements against it.
