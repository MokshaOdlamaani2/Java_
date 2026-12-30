
# Java Notes: Arrays + Strings + Collections + Searching

Let's learn each problem with simple logic, step-by-step explanation, and Java code.
These problems combine different Java concepts, so first understand what each question is asking.

---

## 1. Transform a String Array into Initials and Uppercase Surnames

### What is the question asking?
Suppose we have student names:
```java
String[] names = {
    "Rahul Sharma",
    "Priya Reddy",
    "Amit Kumar"
};

```

We need to convert them into:

```text
R SHARMA
P REDDY
A KUMAR

```

### Logic

1. Take each name from the array.
2. Split the name into first name and surname.
3. Get the first character of the first name.
4. Convert the surname to uppercase.
5. Combine both.

### Java Code

```java
public class Main {
    public static void main(String[] args) {

        String[] names = {
            "Rahul Sharma",
            "Priya Reddy",
            "Amit Kumar"
        };

        for (String name : names) {

            String[] parts = name.split(" ");

            char initial = parts[0].charAt(0);

            String surname = parts[parts.length - 1]
                                .toUpperCase();

            System.out.println(initial + " " + surname);
        }
    }
}

```

### Output

```text
R SHARMA
P REDDY
A KUMAR

```

### Important Methods

| Method | Meaning |
| --- | --- |
| `split(" ")` | Divides a `String` into words using spaces |
| `charAt(0)` | Gets the first character |
| `toUpperCase()` | Converts text to uppercase |
| `length` | Gets the array size |

---

## 2. Separate Elements Based on a Condition Using Temporary Storage

### What is the question asking?

Given an array:

```java
int[] arr = {1, 2, 3, 4, 5, 6, 7, 8};

```

Separate even and odd numbers.

Expected output:

```text
Even: [2, 4, 6, 8]
Odd: [1, 3, 5, 7]

```

### Logic

1. Create two temporary arrays.
2. Check every number.
3. If the number is even, store it in the even array.
4. Otherwise, store it in the odd array.
5. Trim unused slots with `Arrays.copyOf()` and print both arrays.

### Java Code

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5, 6, 7, 8};

        int[] even = new int[arr.length];
        int[] odd = new int[arr.length];

        int e = 0;
        int o = 0;

        for (int num : arr) {

            if (num % 2 == 0) {

                even[e] = num;
                e++;

            } else {

                odd[o] = num;
                o++;
            }
        }

        System.out.println("Even: " +
            Arrays.toString(Arrays.copyOf(even, e)));

        System.out.println("Odd: " +
            Arrays.toString(Arrays.copyOf(odd, o)));
    }
}

```

### Output

```text
Even: [2, 4, 6, 8]
Odd: [1, 3, 5, 7]

```

### Important Logic

```java
num % 2 == 0

```

Checks whether a number is even (remainder is `0` when divided by `2`).

```java
even[e] = num;
e++;

```

Stores the number and moves to the next index.

> **Remember:** Temporary arrays are used to store separated elements before printing.

---

## 3. Sort an Array and Apply Binary Search

### What is the question asking?

Given:

```java
int[] arr = {50, 10, 40, 20, 30};

```

We need to:

1. Sort the array.
2. Search for a particular number (`40`).
3. Find its index using Binary Search.

### Logic

#### Step 1: Sort the array

```text
Before: 50 10 40 20 30

After:  10 20 30 40 50

```

#### Step 2: Search for `40`

Binary Search works by checking the middle element and cutting the search space in half each step.

Sorted array:

```text
Index:  0   1   2   3   4
Value: 10  20  30  40  50

```

* Middle element at index `2` is `30`.
* `40` is greater than `30`, so search the right half (`[40, 50]`).
* `40` is found at index `3`.

### Java Code

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {50, 10, 40, 20, 30};

        // Step 1: Sort array
        Arrays.sort(arr);

        // Step 2: Search element
        int target = 40;

        int result = Arrays.binarySearch(arr, target);

        if (result >= 0) {
            System.out.println("Element found at index: " + result);
        } else {
            System.out.println("Element not found");
        }
    }
}

```

### Output

```text
Element found at index: 3

```

### Important Points

* Binary Search requires a **sorted** array.
* `Arrays.sort()` sorts the array in ascending order.
* `Arrays.binarySearch()` searches for the target element.
* Array index starts from `0`.

> **Remember:** First **SORT**, then **SEARCH**.

---

## 4. Remove Duplicate Student Names While Preserving Order

### What is the question asking?

Given:

```java
String[] names = {
    "Rahul", "Priya", "Amit",
    "Rahul", "Priya", "Kiran"
};

```

Remove duplicate names while keeping the original order.

Expected output:

```text
[Rahul, Priya, Amit, Kiran]

```

### Logic

Use `LinkedHashSet`.
Why?

* A `Set` does not allow duplicate elements.
* `LinkedHashSet` preserves insertion order.

### Java Code

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        String[] names = {
            "Rahul", "Priya", "Amit",
            "Rahul", "Priya", "Kiran"
        };

        LinkedHashSet<String> uniqueNames =
            new LinkedHashSet<>();

        for (String name : names) {

            uniqueNames.add(name);
        }

        System.out.println(uniqueNames);
    }
}

```

### Output

```text
[Rahul, Priya, Amit, Kiran]

```

### Important Concept

| Collection | Allows Duplicates? | Maintains Insertion Order? |
| --- | --- | --- |
| `HashSet` | No | No guarantee |
| `LinkedHashSet` | No | Yes |
| `TreeSet` | No | Sorted order |

> **Remember:** To remove duplicates and preserve insertion order, use `LinkedHashSet`.

---

## 5. Traverse a Deque and Rearrange Elements into a Linked List

### First Understand the Concepts

* **Deque:** Double-ended queue. You can add and remove elements from both ends.
* **LinkedList:** A collection that stores elements in linked nodes and maintains insertion order.

### What is the question asking?

1. Create a `Deque`.
2. Add elements (`10, 20, 30, 40`).
3. Traverse the `Deque`.
4. Store those elements in a `LinkedList`.
5. Rearrange the elements (in this example, in reverse order: `40, 30, 20, 10`).

### Example

```text
Original Deque:
10  20  30  40

LinkedList (reversed via addFirst):
40  30  20  10

```

### Java Code

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        // Create Deque
        Deque<Integer> deque = new ArrayDeque<>();

        deque.add(10);
        deque.add(20);
        deque.add(30);
        deque.add(40);

        // Create LinkedList
        LinkedList<Integer> list = new LinkedList<>();

        // Traverse Deque
        for (int num : deque) {

            list.addFirst(num);
        }

        System.out.println("Deque: " + deque);

        System.out.println("LinkedList: " + list);
    }
}

```

### Output

```text
Deque: [10, 20, 30, 40]
LinkedList: [40, 30, 20, 10]

```

### Important Methods

| Method | Meaning |
| --- | --- |
| `add()` | Adds element at the end |
| `addFirst()` | Adds element at the beginning |
| `addLast()` | Adds element at the end |
| `removeFirst()` | Removes first element |
| `removeLast()` | Removes last element |
| `poll()` | Retrieves and removes first element |

> **Remember:** `addFirst()` reverses the order when elements are read from front to back and inserted one by one.

---

## Quick Revision – All 5 Problems

| Problem | Main Concept | Key Methods / Tools |
| --- | --- | --- |
| String transformation | String manipulation | `split()`, `charAt()`, `toUpperCase()` |
| Separate even and odd | Arrays + conditions | `%`, temporary arrays, `Arrays.copyOf()` |
| Sort + Binary Search | Searching & sorting | `Arrays.sort()`, `Arrays.binarySearch()` |
| Remove duplicates | Collections (`Set`) | `LinkedHashSet` |
| Deque to LinkedList | Collections (`Deque` & `List`) | `ArrayDeque`, `LinkedList`, `addFirst()` |

---

## Important Java Concepts to Remember

### 1. String

```java
name.split(" ");
name.charAt(0);
name.toUpperCase();

```

### 2. Arrays

```java
Arrays.sort(arr);
Arrays.toString(arr);
Arrays.copyOf(arr, size);

```

### 3. Collections

```java
LinkedHashSet<String> set = new LinkedHashSet<>();
LinkedList<Integer> list = new LinkedList<>();
Deque<Integer> deque = new ArrayDeque<>();

```

### 4. Searching

```java
Arrays.binarySearch(arr, target);

```

---

## Practice Questions

1. **Which collection removes duplicates and maintains insertion order?**
*Answer:* `LinkedHashSet`
2. **Which method converts a `String` to uppercase?**
*Answer:* `toUpperCase()`
3. **What must happen before Binary Search on an unsorted integer array?**
*Answer:* Sort the array
4. **Which method inserts an element at the beginning of a `LinkedList`?**
*Answer:* `addFirst()`
5. **What does `num % 2 == 0` check?**
*Answer:* Whether `num` is an even number

> **Learning tip:** Understand one program at a time. First understand the input, then the expected output, then the logic, and finally the Java code. Don't try to memorise all five programs together.
