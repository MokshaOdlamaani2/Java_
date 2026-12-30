
# Java Sorting – Simple Notes for Beginners

Let's understand sorting in the easiest way, with simple logic and code.

## First: What is Sorting?

Sorting means arranging numbers (or items) in order.

**Example:**

Before sorting:
```java
int[] arr = {5, 3, 1, 4, 2};

```

After sorting (ascending order):

```text
1 2 3 4 5

```

There are **3 important sorting techniques** to learn first:

1. **Bubble Sort** – Compare and Swap
2. **Selection Sort** – Find Minimum and Swap
3. **Insertion Sort** – Take and Insert

---

## 1. Bubble Sort

* **Easy trick:** Compare and Swap
* **Logic:**
* Compare two neighbouring numbers.
* If the first number is bigger, swap them.
* Repeat until the biggest number moves to the end.



**Example:**

Before:

```text
5  3  1  4  2

```

After first pass:

```text
3  1  4  2  5

```

`5` is now in its correct position.

**Java Code:**

```java
public class BubbleSort {
    public static void main(String[] args) {

        int[] arr = {5, 3, 1, 4, 2};

        for (int i = 0; i < arr.length - 1; i++) {

            for (int j = 0; j < arr.length - 1 - i; j++) {

                if (arr[j] > arr[j + 1]) {

                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }

        for (int n : arr) {
            System.out.print(n + " ");
        }
    }
}

```

**Output:**

```text
1 2 3 4 5

```

**Remember these 3 lines:**

* `if (arr[j] > arr[j + 1])` → Check which number is bigger.
* `int temp = arr[j];` → Store the first number temporarily.
* `arr[j] = arr[j + 1]; arr[j + 1] = temp;` → Swap the numbers.

---

## 2. Optimised Bubble Sort

**What is the difference?**

* Normal Bubble Sort keeps checking even when the array is already sorted.
* Optimised Bubble Sort stops early if no swapping happens in a pass.

Only one extra flag is added:

```java
boolean swapped = false;

```

After swapping:

```java
swapped = true;

```

After the inner loop:

```java
if (!swapped) {
    break;
}

```

**Complete Code:**

```java
public class OptimisedBubbleSort {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5};

        for (int i = 0; i < arr.length - 1; i++) {

            boolean swapped = false;

            for (int j = 0; j < arr.length - 1 - i; j++) {

                if (arr[j] > arr[j + 1]) {

                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;

                    swapped = true;
                }
            }

            if (!swapped) {
                break;
            }
        }

        for (int n : arr) {
            System.out.print(n + " ");
        }
    }
}

```

**Output:**

```text
1 2 3 4 5

```

---

## 3. Selection Sort

* **Easy trick:** Find Minimum and Swap
* **Logic:**
* Find the smallest number in the unsorted part.
* Put it in the first unsorted position.
* Find the next smallest number and put it in the next position.
* Continue until sorted.



**Example:**

Before:

```text
5  3  1  4  2

```

After finding the smallest number (`1`) and swapping with index `0`:

```text
1  3  5  4  2

```

`1` is placed in its final sorted position.

**Java Code:**

```java
public class SelectionSort {
    public static void main(String[] args) {

        int[] arr = {5, 3, 1, 4, 2};

        for (int i = 0; i < arr.length - 1; i++) {

            int minIndex = i;

            for (int j = i + 1; j < arr.length; j++) {

                if (arr[j] < arr[minIndex]) {
                    minIndex = j;
                }
            }

            int temp = arr[i];
            arr[i] = arr[minIndex];
            arr[minIndex] = temp;
        }

        for (int n : arr) {
            System.out.print(n + " ");
        }
    }
}

```

**Output:**

```text
1 2 3 4 5

```

**Remember these 3 things:**

* `minIndex = i;` → Assume the current element is the smallest.
* `arr[j] < arr[minIndex]` → Check if a smaller number exists.
* `minIndex = j;` → Remember the index of the new smallest number, then swap at the end of the inner loop.

---

## 4. Insertion Sort

* **Easy trick:** Take and Insert
* **Logic:** Think about arranging playing cards in your hand.
* Take one number (`key`).
* Compare it with the previous numbers.
* Shift bigger numbers to the right.
* Insert `key` in the right spot.



**Example:**

Before:

```text
5  3  1  4  2

```

After taking `3` and inserting it before `5`:

```text
3  5  1  4  2

```

**Java Code:**

```java
public class InsertionSort {
    public static void main(String[] args) {

        int[] arr = {5, 3, 1, 4, 2};

        for (int i = 1; i < arr.length; i++) {

            int key = arr[i];
            int j = i - 1;

            while (j >= 0 && arr[j] > key) {

                arr[j + 1] = arr[j];
                j--;
            }

            arr[j + 1] = key;
        }

        for (int n : arr) {
            System.out.print(n + " ");
        }
    }
}

```

**Output:**

```text
1 2 3 4 5

```

**Remember these 3 things:**

* `key = arr[i];` → Take the current element to place.
* `arr[j] > key` → Shift bigger elements right while `j >= 0`.
* `arr[j + 1] = key;` → Insert the key into its spot.

---

## 5. Sort a String Array Alphabetically

**Task:** Arrange names in alphabetical order.

**Java Code:**

```java
public class StringSort {
    public static void main(String[] args) {

        String[] names = {"Rahul", "Amit", "Sneha", "Priya"};

        for (int i = 0; i < names.length - 1; i++) {

            for (int j = 0; j < names.length - 1 - i; j++) {

                if (names[j].compareTo(names[j + 1]) > 0) {

                    String temp = names[j];
                    names[j] = names[j + 1];
                    names[j + 1] = temp;
                }
            }
        }

        for (String name : names) {
            System.out.println(name);
        }
    }
}

```

**Output:**

```text
Amit
Priya
Rahul
Sneha

```

> **Important:** `compareTo()` compares two `String` values lexicographically (alphabetically). A positive return value (`> 0`) means `names[j]` comes after `names[j + 1]`.

---

## 6. Difference Between All 3 Sorting Techniques

| Sorting Technique | Simple Meaning |
| --- | --- |
| **Bubble Sort** | Compare neighbouring numbers and swap |
| **Selection Sort** | Find smallest number and swap |
| **Insertion Sort** | Take number and insert in correct position |

---

## 7. Time Complexity – Quick Reference

| Sorting Technique | Best Case | Worst Case |
| --- | --- | --- |
| **Bubble Sort (Optimised)** | $O(n)$ | $O(n^2)$ |
| **Selection Sort** | $O(n^2)$ | $O(n^2)$ |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ |

---

## 8. Test Your Understanding

1. **Which sorting compares neighbouring elements?**
*Answer:* Bubble Sort
2. **Which sorting finds the smallest element?**
*Answer:* Selection Sort
3. **Which sorting works like arranging playing cards?**
*Answer:* Insertion Sort
4. **Which variable helps optimise Bubble Sort?**
*Answer:* `swapped`

---

## Final Memory Trick

* **Bubble** = Compare neighbours
* **Selection** = Select smallest
* **Insertion** = Insert into position

L
