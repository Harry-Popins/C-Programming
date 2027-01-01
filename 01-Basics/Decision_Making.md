Decision Making in C

![Language](https://img.shields.io/badge/Language-C-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

## 1. What is Decision Making?

Decision making allows a program to execute different blocks of code depending on whether a condition is true or false.

For example, we can check whether a number is positive or negative.

C provides the following decision-making statements:

- `if`
- `if-else`
- `else-if`
- Nested `if`
- `switch`

---

## 2. The if Statement

The `if` statement executes a block of code only when the given condition is true.

**Syntax:**

```c
if (condition)
{
    // Code to execute
}
```

### Example Program

```c
#include <stdio.h>

int main()
{
    int age = 20;

    if (age >= 18)
    {
        printf("Eligible to vote");
    }

    return 0;
}
```

**Output:**

```text
Eligible to vote
```

---

## 3. The if-else Statement

The `if-else` statement executes one block when the condition is true and another block when it is false.

**Syntax:**

```c
if (condition)
{
    // If condition is true
}
else
{
    // If condition is false
}
```

### Example Program

```c
#include <stdio.h>

int main()
{
    int number = 7;

    if (number % 2 == 0)
    {
        printf("Even number");
    }
    else
    {
        printf("Odd number");
    }

    return 0;
}
```

**Output:**

```text
Odd number
```

---

## 4. The else-if Ladder

The `else-if` ladder is used when we need to check multiple conditions.

**Syntax:**

```c
if (condition1)
{
    // Code
}
else if (condition2)
{
    // Code
}
else
{
    // Default code
}
```

### Example Program

```c
#include <stdio.h>

int main()
{
    int marks = 75;

    if (marks >= 90)
    {
        printf("Grade A");
    }
    else if (marks >= 60)
    {
        printf("Grade B");
    }
    else
    {
        printf("Grade C");
    }

    return 0;
}
```

**Output:**

```text
Grade B
```

**Important:** Conditions are checked from top to bottom. Once a condition is true, the remaining branches are skipped.

---

## 5. Nested if Statement

A nested `if` means placing one `if` statement inside another `if` statement.

### Example Program

```c
#include <stdio.h>

int main()
{
    int age = 20;
    int hasID = 1;

    if (age >= 18)
    {
        if (hasID == 1)
        {
            printf("Entry allowed");
        }
    }

    return 0;
}
```

**Output:**

```text
Entry allowed
```

---

## 6. The switch Statement

The `switch` statement is used to select one block of code from multiple choices based on the value of an expression.

**Syntax:**

```c
switch (expression)
{
    case value1:
        // Code
        break;

    case value2:
        // Code
        break;

    default:
        // Default code
}
```

### Example Program

```c
#include <stdio.h>

int main()
{
    int choice = 2;

    switch (choice)
    {
        case 1:
            printf("Monday");
            break;

        case 2:
            printf("Tuesday");
            break;

        case 3:
            printf("Wednesday");
            break;

        default:
            printf("Invalid choice");
    }

    return 0;
}
```

**Output:**

```text
Tuesday
```

### Important Points

- `case` represents a possible value.
- `break` stops execution from continuing into the next case.
- `default` executes when no case matches.
- Case labels use constant integral values.

---

## 7. Difference Between if-else and switch

| if-else | switch |
|---|---|
| Checks conditions | Checks expression values |
| Supports relational operators | Uses constant case values |
| Supports logical operators | Does not directly support complex conditions |
| Suitable for ranges | Suitable for fixed choices |

---

## 8. Key Takeaways

- Decision making controls the flow of a program.
- `if` executes code when a condition is true.
- `if-else` provides two possible paths.
- `else-if` checks multiple conditions.
- Nested `if` places one condition inside another.
- `switch` selects a case based on a value.
- `break` prevents fall-through to the next case.

---

## 9. Practice Questions

**Q1. Which statement is used to check multiple conditions?**

Answer: `else-if` ladder.

**Q2. What is the purpose of `break` in switch?**

Answer: It stops execution from continuing into the next case.

**Q3. What happens if no switch case matches and there is no default?**

Answer: No case block executes.

**Q4. What is a nested if?**

Answer: An `if` statement written inside another `if` statement.

**Q5. Write a program to check whether a number is positive, negative or zero.**

```c
#include <stdio.h>

int main()
{
    int number;

    printf("Enter a number: ");
    scanf("%d", &number);

    if (number > 0)
    {
        printf("Positive number");
    }
    else if (number < 0)
    {
        printf("Negative number");
    }
    else
    {
        printf("Zero");
    }

    return 0;
}
```

---

## What I Learned

- How to control program execution using conditions.
- How to use `if`, `if-else` and `else-if`.
- How nested conditions work.
- How to use `switch` and `break`.
- How to solve basic decision-making problems in C.
