# 🔢 Counting Even and Odd Elements in an Array

## 1. Introduction

In C, we can count how many even and odd numbers are present in an array using a loop and the modulus operator (`%`).

- **Even number:** A number divisible by 2.
- **Odd number:** A number not divisible by 2.

The modulus operator `%` gives the remainder after division.

For example:

```c
10 % 2 = 0
7 % 2 = 1
```

## 2. Logic

1. Create an array.
2. Initialize two variables: `even = 0` and `odd = 0`.
3. Use a loop to access every array element.
4. Check whether the element is divisible by 2 using `%`.
5. Increase the even or odd counter accordingly.

## 3. C Program to Count Even and Odd Elements

```c
#include <stdio.h>

int main()
{
    int a[6] = {10, 15, 20, 25, 30, 35};

    int even = 0;
    int odd = 0;

    for(int i = 0; i < 6; i++)
    {
        if(a[i] % 2 == 0)
        {
            even++;
        }
        else
        {
            odd++;
        }
    }

    printf("Even elements = %d\n", even);
    printf("Odd elements = %d", odd);

    return 0;
}
```

### Output

```text
Even elements = 3
Odd elements = 3
```

## 4. Understanding the Code

| Statement | Explanation |
|---|---|
| `even = 0` | Initializes the even counter. |
| `odd = 0` | Initializes the odd counter. |
| `a[i] % 2 == 0` | Checks whether the current element is even. |
| `even++` | Increases the even counter by 1. |
| `odd++` | Increases the odd counter by 1. |

## 5. Counting Even and Odd Elements with User Input

We can also take array elements from the user.

### Program

```c
#include <stdio.h>

int main()
{
    int a[5];
    int even = 0, odd = 0;

    printf("Enter 5 numbers:\n");

    for(int i = 0; i < 5; i++)
    {
        scanf("%d", &a[i]);
    }

    for(int i = 0; i < 5; i++)
    {
        if(a[i] % 2 == 0)
        {
            even++;
        }
        else
        {
            odd++;
        }
    }

    printf("Even elements = %d\n", even);
    printf("Odd elements = %d", odd);

    return 0;
}
```

### Sample Input

```text
12 7 8 15 20
```

### Output

```text
Even elements = 3
Odd elements = 2
```

## 6. Important Points to Remember

- `%` is called the modulus operator.
- If `number % 2 == 0`, the number is even.
- Otherwise, the number is odd.
- Use `even++` and `odd++` to update the counters.
- A loop checks every element in the array.

## 7. Practice Questions with Answers

### Q1. Which operator is used to check whether a number is even or odd?

**Answer:** Modulus operator `%`.

### Q2. What is the remainder of `15 % 2`?

**Answer:** `1`, so 15 is odd.

### Q3. How many even and odd elements are present?

```c
int a[5] = {2, 5, 8, 11, 14};
```

**Answer:**
- Even elements = 3
- Odd elements = 2

### Q4. What does `even++` mean?

**Answer:** It increases the value of `even` by 1.

### Q5. Is zero an even number?

**Answer:** Yes. Zero is even because it is divisible by 2 without a remainder.
