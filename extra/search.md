# Java Searching Algorithms – Complete Notes

**Searching** means finding whether a particular element exists in an array and, if it exists, finding its index (position).

## Overview

Core searching algorithms:
1. **Linear Search**
2. **Binary Search**

Key Binary Search variations:
3. **First Occurrence**
4. **Last Occurrence**
5. **Insertion Position**

---

## 1. Linear Search

### What is Linear Search?
Linear Search checks each element of an array one by one until it finds the target element.
- Starts from index `0`.
- Compares each element with `target`.
- If found, returns the index.
- If not found, returns `-1`.

### Example
```java
int[] arr = {10, 20, 30, 40, 50};
int target = 30;
```

### How Linear Search Works
| Index | Element | Action |
| :---: | :---: | :--- |
| `0` | `10` | Check (`10 != 30`) |
| `1` | `20` | Check (`20 != 30`) |
| `2` | `30` | **Found!** Return `2` |
| `3` | `40` | Skipped |
| `4` | `50` | Skipped |

- **Target:** `30` -> Check `10`, then `20`, then `30`.
- **Answer:** Index `2`

### Java Code – Linear Search
```java
public class Main {
    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return i;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        int target = 30;
        int result = linearSearch(arr, target);
        System.out.println(result);
    }
}
```

**Output:**
```text
2
```

### Complexity & Notes
- **Time Complexity:**
  - Best case: `O(1)` (target is at index `0`)
  - Worst case: `O(n)` (target is at the end or absent)
- **Space Complexity:** `O(1)`
- **Important:** Works on **both sorted and unsorted** arrays.

---

## 2. Binary Search

### What is Binary Search?
Binary Search finds an element by repeatedly dividing the search space in half.

> **Important:** Binary Search requires a **sorted** array.

### Key Terms
| Term | Meaning |
| :--- | :--- |
| `low` | Starting index of the current search range |
| `high` | Ending index of the current search range |
| `mid` | Middle index of the current search range |
| `target` | Element to search for |

### Calculating `mid` Safely
```java
int mid = low + (high - low) / 2;
```
Using `low + (high - low) / 2` avoids integer overflow that `(low + high) / 2` can cause for large indices.

### Step-by-Step Example
```text
Index:  0   1   2   3   4   5   6
Array: 10  20  30  40  50  60  70
Target = 50
```

- **Step 1:** `low = 0`, `high = 6`, `mid = 3` -> `arr[3] = 40`. Since `50 > 40`, search the right half (`low = mid + 1 = 4`).
- **Step 2:** `low = 4`, `high = 6`, `mid = 5` -> `arr[5] = 60`. Since `50 < 60`, search the left half (`high = mid - 1 = 4`).
- **Step 3:** `low = 4`, `high = 4`, `mid = 4` -> `arr[4] = 50`. **Found `50` at index `4`.**

### Search Conditions
```java
if (arr[mid] == target) {
    return mid;
} else if (target > arr[mid]) {
    low = mid + 1;
} else {
    high = mid - 1;
}
```
- `arr[mid] == target` -> Found!
- `target > arr[mid]` -> Move right (`low = mid + 1`).
- `target < arr[mid]` -> Move left (`high = mid - 1`).

### Java Code – Binary Search
```java
public class Main {
    public static int binarySearch(int[] arr, int target) {
        int low = 0;
        int high = arr.length - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (arr[mid] == target) {
                return mid;
            } else if (target > arr[mid]) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return -1;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50, 60, 70};
        int target = 50;
        System.out.println(binarySearch(arr, target));
    }
}
```

**Output:**
```text
4
```

### Complexity
- **Time Complexity:**
  - Best case: `O(1)`
  - Worst case: `O(log n)`
- **Space Complexity:** `O(1)` (iterative)

---

## 3. First Occurrence Using Binary Search

### What is First Occurrence?
Given a sorted array that may contain duplicates, find the **earliest (leftmost) index** of `target`.

```java
int[] arr = {10, 20, 20, 20, 30, 40};
int target = 20;
// Occurrences at indices 1, 2, 3 -> First occurrence is index 1
```

### Logic
When `arr[mid] == target`, do **not** return immediately:
1. Store `ans = mid`.
2. Move left (`high = mid - 1`) to check for an earlier occurrence.
3. Return `ans` after the loop ends (`-1` if not found).

### Java Code – First Occurrence
```java
public class Main {
    public static int firstOccurrence(int[] arr, int target) {
        int low = 0;
        int high = arr.length - 1;
        int ans = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (arr[mid] == target) {
                ans = mid;
                high = mid - 1; // Search left for earlier occurrence
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return ans;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 20, 20, 30, 40};
        System.out.println(firstOccurrence(arr, 20));
    }
}
```

**Output:**
```text
1
```

---

## 4. Last Occurrence Using Binary Search

### What is Last Occurrence?
Given a sorted array that may contain duplicates, find the **latest (rightmost) index** of `target`.

```java
int[] arr = {10, 20, 20, 20, 30, 40};
int target = 20;
// Occurrences at indices 1, 2, 3 -> Last occurrence is index 3
```

### Logic
When `arr[mid] == target`, do **not** return immediately:
1. Store `ans = mid`.
2. Move right (`low = mid + 1`) to check for a later occurrence.
3. Return `ans` after the loop ends (`-1` if not found).

### Java Code – Last Occurrence
```java
public class Main {
    public static int lastOccurrence(int[] arr, int target) {
        int low = 0;
        int high = arr.length - 1;
        int ans = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (arr[mid] == target) {
                ans = mid;
                low = mid + 1; // Search right for later occurrence
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return ans;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 20, 20, 30, 40};
        System.out.println(lastOccurrence(arr, 20));
    }
}
```

**Output:**
```text
3
```

---

## 5. Insertion Position Using Binary Search

### What is Insertion Position?
Find the index where `target` should be inserted into a sorted array so the array stays sorted.

```java
int[] arr = {10, 20, 30, 40, 50};
int target = 35;
// Before: 10  20  30  40  50
// After:  10  20  30  35  40  50
// Insertion index = 3
```

### Logic
- If `arr[mid] < target`, move right (`low = mid + 1`).
- Otherwise (`arr[mid] >= target`), move left (`high = mid - 1`).
- When the loop terminates, `low` is the insertion index.

### Java Code – Insertion Position
```java
public class Main {
    public static int searchInsert(int[] arr, int target) {
        int low = 0;
        int high = arr.length - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (arr[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return low;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        System.out.println(searchInsert(arr, 35));
    }
}
```

**Output:**
```text
3
``
