# 🔎 Linear Search in C

## 1. What is Linear Search?

Linear Search is a searching technique used to find an element in an array.

It checks each element one by one until:
- The required element is found.
- All elements have been checked.

It is also called **Sequential Search**.

## 2. How Linear Search Works

Suppose we have an array:

```c
int a[5] = {10, 20, 30, 40, 50};
```

We want to search for `30`.

| Index | Element | Comparison |
|---|---:|---|
| 0 | 10 | Not found |
| 1 | 20 | Not found |
| 2 | 30 | Found! |

The element `30` is found at index `2`.

## 3. Linear Search Program

```c
#include <stdio.h>

int main()
{
    int a[5] = {10, 20, 30, 40, 50};
    int key = 30;
    int found = 0;

    for(int i = 0; i < 5; i++)
    {
        if(a[i] == key)
        {
            printf("Element found at index %d", i);
            found = 1;
            break;
        }
    }

    if(found == 0)
    {
        printf("Element not found");
    }

    return 0;
}
```

### Output

```text
Element found at index 2
```

## 4. Linear Search with User Input

We can also take array elements and the searching value from the user.

### Program

```c
#include <stdio.h>

int main()
{
    int a[5], key, found = 0;

    printf("Enter 5 array elements:\n");

    for(int i = 0; i < 5; i++)
    {
        scanf("%d", &a[i]);
    }

    printf("Enter the element to search: ");
    scanf("%d", &key);

    for(int i = 0; i < 5; i++)
    {
        if(a[i] == key)
        {
            printf("Element found at index %d", i);
            found = 1;
            break;
        }
    }

    if(found == 0)
    {
        printf("Element not found");
    }

    return 0;
}
```

### Sample Input

```text
10 20 30 40 50
30
```

### Output

```text
Element found at index 2
```

## 5. Understanding Important Statements

| Statement | Meaning |
|---|---|
| `key` | Element we want to search |
| `a[i] == key` | Checks whether the current element matches the key |
| `found = 1` | Indicates that the element was found |
| `break` | Stops the loop once the element is found |
| `found == 0` | Checks whether the element was not found |

## 6. Time Complexity

Linear Search checks elements one by one.

- **Best case:** O(1) — element is found at the first position.
- **Worst case:** O(n) — element is at the last position or is not present.

Here, `n` represents the number of elements.

## 7. Important Points to Remember

- Linear Search checks elements one by one.
- It works on both sorted and unsorted arrays.
- `==` is used to compare elements.
- `break` stops the loop when the element is found.
- Array indexing starts from `0`.

## 8. Practice Questions with Answers

### Q1. What is Linear Search?

**Answer:** Linear Search is a technique that checks array elements one by one to find a required element.

### Q2. What is another name for Linear Search?

**Answer:** Sequential Search.

### Q3. What will be the index of element `40`?

```c
int a[5] = {10, 20, 30, 40, 50};
```

**Answer:** Index `3`.

### Q4. Which operator is used to compare the array element with the searching value?

**Answer:** Equality operator `==`.

### Q5. Does Linear Search work on an unsorted array?

**Answer:** Yes. Linear Search works on both sorted and unsorted arrays.

### Q6. What is the worst-case time complexity of Linear Search?

**Answer:** O(n), because it may need to check every element.
