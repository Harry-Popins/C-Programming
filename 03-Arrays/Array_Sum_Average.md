# ➕ Sum and Average of Array Elements in C

## 1. Introduction

We can perform mathematical operations on array elements using loops.

Two common operations are:

- **Sum:** Adding all elements of an array.
- **Average:** Dividing the sum by the total number of elements.

## 2. Finding the Sum of Array Elements

To calculate the sum, we use a variable `sum` and add every array element to it.

### Program

```c
#include <stdio.h>

int main()
{
    int a[5] = {10, 20, 30, 40, 50};
    int sum = 0;

    for(int i = 0; i < 5; i++)
    {
        sum = sum + a[i];
    }

    printf("Sum = %d", sum);

    return 0;
}
```

### Output

```text
Sum = 150
```

### Explanation

| Iteration | Element | Sum |
|---|---:|---:|
| 1 | 10 | 10 |
| 2 | 20 | 30 |
| 3 | 30 | 60 |
| 4 | 40 | 100 |
| 5 | 50 | 150 |

The loop adds every element to `sum`.

## 3. Finding the Average of Array Elements

The average is calculated using:

\[
Average = \frac{Sum}{Number\ of\ Elements}
\]

### Program

```c
#include <stdio.h>

int main()
{
    int a[5] = {10, 20, 30, 40, 50};
    int sum = 0;
    float average;

    for(int i = 0; i < 5; i++)
    {
        sum = sum + a[i];
    }

    average = (float)sum / 5;

    printf("Average = %.2f", average);

    return 0;
}
```

### Output

```text
Average = 30.00
```

### Explanation

- First, we calculate the sum of all elements.
- Then, we divide the sum by the total number of elements.
- We use `float` to store the average because it may contain decimal values.
- `(float)sum` ensures floating-point division.

## 4. Taking Array Input from the User

We can also calculate the sum and average using numbers entered by the user.

### Program

```c
#include <stdio.h>

int main()
{
    int a[5], sum = 0;
    float average;

    printf("Enter 5 numbers:\n");

    for(int i = 0; i < 5; i++)
    {
        scanf("%d", &a[i]);
        sum = sum + a[i];
    }

    average = (float)sum / 5;

    printf("Sum = %d\n", sum);
    printf("Average = %.2f", average);

    return 0;
}
```

### Sample Input

```text
10 20 30 40 50
```

### Output

```text
Sum = 150
Average = 30.00
```

## 5. Important Points to Remember

- Initialize `sum` to `0`.
- Use a loop to access every array element.
- Add each element using `sum = sum + a[i]`.
- Average is calculated by dividing the sum by the number of elements.
- Use `float` when the average may contain decimal values.
- Make sure the array contains at least one element before calculating the average.

## 6. Practice Questions with Answers

### Q1. What is the formula for finding the sum of array elements?

**Answer:** Add all the elements of the array.

### Q2. What is the formula for finding the average?

**Answer:**

\[
Average = \frac{Sum}{Total\ Elements}
\]

### Q3. What will be the output?

```c
int a[4] = {5, 10, 15, 20};
int sum = 0;

for(int i = 0; i < 4; i++)
{
    sum = sum + a[i];
}

printf("%d", sum);
```

**Answer:**

```text
50
```

**Explanation:** \(5 + 10 + 15 + 20 = 50\).

### Q4. Why do we initialize `sum = 0`?

**Answer:** We initialize sum to zero so that we can start adding array elements without including an unwanted initial value.

### Q5. What is the average of `{10, 20, 30}`?

**Answer:**

\[
Average = \frac{10+20+30}{3} = 20
\]

**Output:** `20.00`
