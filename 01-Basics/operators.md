# 05 | Operators in C




## 1. What are Operators?

Operators are special symbols used to perform operations on variables and values.

**Example:**

```c
int a = 10, b = 5;
int sum = a + b;
```

Here, `+` is an operator used to add two numbers.

---

## 2. Types of Operators in C

| Operator Type       | Purpose                        |
| ------------------- | ------------------------------ |
| Arithmetic          | Mathematical calculations      |
| Relational          | Compare two values             |
| Logical             | Combine conditions             |
| Assignment          | Assign or update values        |
| Increment/Decrement | Increase or decrease a value   |
| Conditional         | Choose between two expressions |

---

## 3. Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations.

| Operator | Meaning             | Example |
| -------- | ------------------- | ------- |
| `+`      | Addition            | `a + b` |
| `-`      | Subtraction         | `a - b` |
| `*`      | Multiplication      | `a * b` |
| `/`      | Division            | `a / b` |
| `%`      | Modulus (remainder) | `a % b` |

### Example Program

```c
#include <stdio.h>

int main()
{
    int a = 10, b = 3;

    printf("Addition = %d\n", a + b);
    printf("Subtraction = %d\n", a - b);
    printf("Multiplication = %d\n", a * b);
    printf("Division = %d\n", a / b);
    printf("Remainder = %d\n", a % b);

    return 0;
}
```

**Output:**

```text
Addition = 13
Subtraction = 7
Multiplication = 30
Division = 3
Remainder = 1
```

**Note:** When both operands are integers, integer division removes the decimal part. For example, `10 / 3` gives `3`.

---

## 4. Relational Operators

Relational operators are used to compare two values. The result is either `1` (true) or `0` (false).

| Operator | Meaning                  |
| -------- | ------------------------ |
| `==`     | Equal to                 |
| `!=`     | Not equal to             |
| `>`      | Greater than             |
| `<`      | Less than                |
| `>=`     | Greater than or equal to |
| `<=`     | Less than or equal to    |

### Example

```c
int a = 10, b = 5;

printf("%d", a > b);
```

**Output:**

```text
1
```

---

## 5. Logical Operators

Logical operators are used to combine or reverse conditions.

| Operator | Meaning     |    |            |
| -------- | ----------- | -- | ---------- |
| `&&`     | Logical AND |    |            |
| \`       |             | \` | Logical OR |
| `!`      | Logical NOT |    |            |

### Example

```c
#include <stdio.h>

int main()
{
    int age = 20;

    printf("%d", age >= 18 && age <= 60);

    return 0;
}
```

**Output:**

```text
1
```

Both conditions are true, so the result is `1`.

---

## 6. Assignment Operators

Assignment operators are used to assign or update values.

| Operator | Example  | Equivalent  |
| -------- | -------- | ----------- |
| `=`      | `a = 10` | Assign 10   |
| `+=`     | `a += 5` | `a = a + 5` |
| `-=`     | `a -= 5` | `a = a - 5` |
| `*=`     | `a *= 5` | `a = a * 5` |
| `/=`     | `a /= 5` | `a = a / 5` |
| `%=`     | `a %= 5` | `a = a % 5` |

---

## 7. Increment and Decrement Operators

These operators increase or decrease a variable by 1.

| Operator | Meaning       |
| -------- | ------------- |
| `++`     | Increase by 1 |
| `--`     | Decrease by 1 |

There are two forms:

- **Pre-increment (`++a`):** Increases the value first, then uses it.
- **Post-increment (`a++`):** Uses the current value first, then increases it.

### Example

```c
#include <stdio.h>

int main()
{
    int a = 5;

    a++;
    printf("%d", a);

    return 0;
}
```

**Output:**

```text
6
```

---

## 8. Conditional Operator

The conditional operator is also called the ternary operator.

It is a shorter way to write a simple `if-else` condition.

**Syntax:**

```c
condition ? expression1 : expression2;
```

### Example

```c
#include <stdio.h>

int main()
{
    int a = 10, b = 20;

    int largest = (a > b) ? a : b;

    printf("Largest = %d", largest);

    return 0;
}
```

**Output:**

```text
Largest = 20
```

---

## 9. Key Takeaways

- Operators perform operations on values and variables.
- Arithmetic operators perform calculations.
- Relational operators compare values.
- Logical operators combine conditions.
- Assignment operators assign or update values.
- Increment and decrement change a value by 1.
- The conditional operator is a short form of `if-else`.

---

## 10. Practice Questions

**Q1. What is the difference between `=` and `==`?**

Answer:

- `=` assigns a value.
- `==` checks whether two values are equal.

**Q2. What is the output of `10 % 3`?**

Answer: `1`, because the remainder is 1.

**Q3. What is the difference between `++a` and `a++`?**

Answer: Pre-increment increases the value before using it, while post-increment uses the value before increasing it.

**Q4. Which operator is used for logical AND?**

Answer: `&&`

**Q5. Write a program to take two numbers and display their sum, difference, product and remainder.**

```c
#include <stdio.h>

int main()
{
    int a, b;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    printf("Sum = %d\n", a + b);
    printf("Difference = %d\n", a - b);
    printf("Product = %d\n", a * b);

    if (b != 0)
    {
        printf("Remainder = %d\n", a % b);
    }
    else
    {
        printf("Remainder is undefined");
    }

    return 0;
}
```

---

## What I Learned

- Different types of operators in C.
- How to perform mathematical calculations.
- How to compare values and combine conditions.
- How to use assignment, increment and decrement operators.
- How to use the conditional operator.
