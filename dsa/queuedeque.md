
# Deque in Java – Easy Coding Notes for Beginners

A **Deque** (Double-Ended Queue) lets you insert and remove elements from **both ends** (Front / First and Back / Last).

It can act like:
- **Queue (FIFO):** `addLast()` + `removeFirst()`
- **Stack (LIFO):** `addFirst()` + `removeFirst()` (or `addLast()` + `removeLast()`)

---

## 1. Core Deque Methods to Remember

| Action | Front (First) | Back (Last) |
| :--- | :--- | :--- |
| **Insert** | `addFirst(x)` | `addLast(x)` |
| **Remove** | `removeFirst()` | `removeLast()` |
| **View (no remove)** | `peekFirst()` | `peekLast()` |

Remember the rule:
- **First** = Front end
- **Last** = Rear / Back end

---

## 2. Create a Deque Using `ArrayDeque`

In Java, `ArrayDeque` is the fastest and most common way to use a `Deque`.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();
        System.out.println("Is empty? " + dq.isEmpty());
    }
}

```

**Note:** `ArrayDeque` does **not** allow `null` elements.

---

## 3. Insert Elements at Both Ends (`addFirst`, `addLast`)

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();

        dq.addLast(10);   // [10]
        dq.addLast(20);   // [10, 20]
        dq.addFirst(5);   // [5, 10, 20]
        dq.addFirst(1);   // [1, 5, 10, 20]

        System.out.println("Deque: " + dq);
        System.out.println("First element: " + dq.peekFirst()); // 1
        System.out.println("Last element: " + dq.peekLast());   // 20
    }
}

```

**Output:**

```text
Deque: [1, 5, 10, 20]
First element: 1
Last element: 20

```

---

## 4. Remove Elements from Both Ends (`removeFirst`, `removeLast`)

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();
        dq.addLast(10);
        dq.addLast(20);
        dq.addLast(30);
        dq.addLast(40); // [10, 20, 30, 40]

        int firstRemoved = dq.removeFirst(); // removes 10 -> [20, 30, 40]
        int lastRemoved = dq.removeLast();   // removes 40 -> [20, 30]

        System.out.println("Removed first: " + firstRemoved);
        System.out.println("Removed last: " + lastRemoved);
        System.out.println("Remaining Deque: " + dq);
        System.out.println("New first: " + dq.peekFirst()); // 20
        System.out.println("New last: " + dq.peekLast());   // 30
    }
}

```

**Output:**

```text
Removed first: 10
Removed last: 40
Remaining Deque: [20, 30]
New first: 20
New last: 30

```

---

## 5. Reverse a Sequence Using Deque

**Easy logic:**

1. Push/add each element into the `Deque` using `addLast()`.
2. Pop/take elements from the back using `removeLast()` to get them in reverse order.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] nums = {10, 20, 30, 40};
        Deque<Integer> dq = new ArrayDeque<>();

        // Insert sequence
        for (int n : nums) {
            dq.addLast(n);
        }

        // Remove from back to reverse
        List<Integer> reversed = new ArrayList<>();
        while (!dq.isEmpty()) {
            reversed.add(dq.removeLast());
        }

        System.out.println("Original: " + Arrays.toString(nums));
        System.out.println("Reversed: " + reversed);
    }
}

```

**Output:**

```text
Original: [10, 20, 30, 40]
Reversed: [40, 30, 20, 10]

```

---

## 6. Separate Two Types of Elements While Preserving Original Order

Example: Separate **even** and **odd** numbers while keeping the relative order of even numbers and odd numbers as they appeared.

**Easy logic:**

* Put **even** numbers at the **front** (`addFirst()`) or collect them in one structure, and put **odd** numbers at the **back** (`addLast()`).
* If you add even numbers with `addFirst()`, their order reverses—so use **two Deques** (one for Even, one for Odd) when you want **exact original order** for both groups!

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5, 6, 7, 8};

        Deque<Integer> evens = new ArrayDeque<>();
        Deque<Integer> odds = new ArrayDeque<>();

        for (int x : arr) {
            if (x % 2 == 0) {
                evens.addLast(x); // preserves original order of evens
            } else {
                odds.addLast(x);  // preserves original order of odds
            }
        }

        // Combine: all evens in order, followed by all odds in order
        Deque<Integer> result = new ArrayDeque<>();
        while (!evens.isEmpty()) {
            result.addLast(evens.removeFirst());
        }
        while (!odds.isEmpty()) {
            result.addLast(odds.removeFirst());
        }

        System.out.println("Evens: " + Arrays.toString(arr));
        System.out.println("Separated (Evens then Odds): " + result);
    }
}

```

**Output:**

```text
Evens: [1, 2, 3, 4, 5, 6, 7, 8]
Separated (Evens then Odds): [2, 4, 6, 8, 1, 3, 5, 7]

```

---

## 7. Quick Cheat Sheet

```java
Deque<Integer> dq = new ArrayDeque<>();

dq.addFirst(1);     // Insert at front
dq.addLast(2);      // Insert at back

dq.peekFirst();     // Look at front (does not remove)
dq.peekLast();      // Look at back (does not remove)

dq.removeFirst();  // Remove from front
dq.removeLast();   // Remove from back

```

---

## 8. Practice Checklist

* [ ] Create an `ArrayDeque` and check `isEmpty()`
* [ ] Practice `addFirst()` and `addLast()` and trace the order
* [ ] Practice `removeFirst()` and `removeLast()` and trace remaining items
* [ ] Check front and back values with `peekFirst()` and `peekLast()`
* [ ] Reverse an array/list using a `Deque`
* [ ] Separate two categories (like even/odd or positive/negative) while keeping original order

--
