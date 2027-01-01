# 🔍 Binary Search in C

## 1. What is Binary Search?

Binary Search is a searching technique used to find an element in a **sorted array**.

Instead of checking every element one by one, Binary Search repeatedly divides the search range into two halves.

It is faster than Linear Search for large sorted arrays.

**Important:** Binary Search works only when the array is sorted.

## 2. How Binary Search Works

Suppose we have this sorted array:

```c
int a[7] = {10, 20, 30, 40, 50, 60, 70};
```

We want to search for `50`.

We use three variables:

- `low` – Starting index.
- `high` – Ending index.
- `mid` – Middle index.

### Step-by-step example

**Step 1:** Find the middle element.

\[
mid = \frac{low + high}{2}
\]

Initially:

```text
low = 0
high = 6
mid = 3
```

The middle element is `40`.

Since `50` is greater than `40`, search the right half.

**Step 2:** Update the search range.

```text
low = 4
high = 6
mid = 5
```

The middle element is `60`.

Since `50` is smaller than `60`, search the left half.

**Step 3:** Update the search range again.

```text
low = 4
high = 4
mid = 4
```

The middle element is `50`.

**Element found at index 4!**

## 3. Binary Search Program

```c
#include <stdio.h>

int main()
{
    int a[7] = {10, 20, 30, 40, 50, 60, 70};

    int key = 50;
    int low = 0;
    int high = 6;
    int mid;
    int found = 0;

    while(low <= high)
    {
        mid = low + (high - low) / 2;

        if(a[mid] == key)
        {
            printf("Element found at index %d", mid);
            found = 1;
            break;
        }
        else if(a[mid] < key)
        {
            low = mid + 1;
        }
        else
        {
            high = mid - 1;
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
Element found at index 4
```

## 4. Understanding the Code

| Statement | Explanation |
|---|---|
| `low = 0` | Starts from the first index. |
| `high = 6` | Represents the last index. |
| `mid = low + (high - low) / 2` | Calculates the middle index. |
| `a[mid] == key` | Checks whether the middle element is the required element. |
| `low = mid + 1` | Searches the right half. |
| `high = mid - 1` | Searches the left half. |
| `while(low <= high)` | Continues while a valid search range exists. |

## 5. Linear Search vs Binary Search

| Linear Search | Binary Search |
|---|---|
| Checks elements one by one. | Divides the search range into halves. |
| Works on sorted and unsorted arrays. | Requires a sorted array. |
| Worst-case O(n). | Worst-case O(log n). |
| Simple to implement. | Slightly more complex. |

## 6. Time Complexity

| Case | Time Complexity |
|---|---|
| Best case | O(1) |
| Average case | O(log n) |
| Worst case | O(log n) |

Binary Search is efficient because it eliminates half of the remaining search range at each step.

## 7. Important Points to Remember

- Binary Search requires a sorted array.
- It uses `low`, `high`, and `mid`.
- It checks the middle element first.
- If the key is larger, search the right half.
- If the key is smaller, search the left half.
- Its worst-case time complexity is O(log n).

## 8. Practice Questions with Answers

### Q1. What is Binary Search?

**Answer:** Binary Search is a searching technique that repeatedly divides a sorted array into two halves to find an element.

### Q2. Does Binary Search work on an unsorted array?

**Answer:** No. The array must be sorted.

### Q3. Which variables are commonly used in Binary Search?

**Answer:** `low`, `high`, and `mid`.

### Q4. What is the middle index of this array?

```c
int a[5] = {10, 20, 30, 40, 50};
```

**Answer:** Index `2`, containing the value `30`.

### Q5. What is the worst-case time complexity of Binary Search?

**Answer:** O(log n).

### Q6. What happens when the middle element is greater than the searching element?

**Answer:** Binary Search continues in the left half of the current search range.
