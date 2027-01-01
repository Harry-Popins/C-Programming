# 🔢 Count Positive, Negative and Zero Elements in an Array

## 📌 Introduction

An array can contain positive numbers, negative numbers, and zeros.

In this program, we will count how many elements belong to each category.

- **Positive number:** Greater than 0
- **Negative number:** Less than 0
- **Zero:** Equal to 0

## 💻 C Program

```c
#include <stdio.h>

int main()
{
    int arr[7] = {10, -5, 0, 8, -2, 0, 4};
    int positive = 0, negative = 0, zero = 0;

    for(int i = 0; i < 7; i++)
    {
        if(arr[i] > 0)
        {
            positive++;
        }
        else if(arr[i] < 0)
        {
            negative++;
        }
        else
        {
            zero++;
        }
    }

    printf("Positive elements = %d\n", positive);
    printf("Negative elements = %d\n", negative);
    printf("Zero elements = %d\n", zero);

    return 0;
}
```

## 📤 Output

```text
Positive elements = 3
Negative elements = 2
Zero elements = 2
```

## 🧠 How Does It Work?

1. We create an array containing positive numbers, negative numbers, and zeros.
2. We initialize three counters with `0`.
3. The `for` loop checks every array element.
4. If an element is greater than `0`, the positive counter increases.
5. If an element is less than `0`, the negative counter increases.
6. Otherwise, the zero counter increases.

### Important Operators

| Operator | Meaning |
|---|---|
| `>` | Greater than |
| `<` | Less than |
| `==` | Equal to |
| `++` | Increases value by 1 |

## 🔑 Key Takeaways

- Arrays can store positive, negative, and zero values.
- Use `if-else` conditions to classify elements.
- Use separate counters to count each category.
- A loop helps check every element without writing repeated conditions.

## 📝 Practice Questions with Answers

**Q1. What is a positive number?**

**Answer:** A number greater than zero.

**Q2. What does `negative++` do?**

**Answer:** It increases the value of `negative` by 1.

**Q3. What will be the output for `{5, -3, 0, 7, -1}`?**

**Answer:**
- Positive = 2
- Negative = 2
- Zero = 1

**Q4. Why do we use three separate counters?**

**Answer:** To count positive numbers, negative numbers, and zeros separately.
