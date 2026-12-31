# Java Programming Notes – 5 Important Problem Types

These notes cover the core concepts, syntax, logic, and commonly asked coding patterns across five essential Java topics for lab exams, coding tests, and placement preparation.

---

## 1. String Array Transformation

### What is a String Array?
A `String` array stores multiple `String` values in a single contiguous array variable.

```java
String[] arr = {"java", "python", "c", "html"};
```

### Important Operations

#### 1. Convert Strings to Uppercase
```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        String[] arr = {"java", "python", "c"};

        for (int i = 0; i < arr.length; i++) {
            arr[i] = arr[i].toUpperCase();
        }

        System.out.println(Arrays.toString(arr));
    }
}
```
**Output:**
```text
[JAVA, PYTHON, C]
```

#### 2. Reverse Each String
```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        String[] arr = {"java", "hello"};

        for (int i = 0; i < arr.length; i++) {
            arr[i] = new StringBuilder(arr[i]).reverse().toString();
        }

        System.out.println(Arrays.toString(arr));
    }
}
```
**Output:**
```text
[avaj, olleh]
```

#### 3. Sort String Array (Lexicographical Order)
```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        String[] arr = {"banana", "apple", "mango"};

        Arrays.sort(arr);

        System.out.println(Arrays.toString(arr));
    }
}
```
**Output:**
```text
[apple, banana, mango]
```

#### 4. Find Longest String
```java
public class Main {
    public static void main(String[] args) {
        String[] arr = {"Java", "Programming", "Python"};

        String longest = "";

        for (String s : arr) {
            if (s.length() > longest.length()) {
                longest = s;
            }
        }

        System.out.println(longest);
    }
}
```
**Output:**
```text
Programming
```

### Important String Methods
| Method | Purpose |
| :--- | :--- |
| `length()` | Returns the number of characters in the string |
| `charAt(i)` | Gets the character at index `i` |
| `toUpperCase()` | Converts all characters to uppercase |
| `toLowerCase()` | Converts all characters to lowercase |
| `substring(...)` | Extracts a substring from the string |
| `equals(...)` | Compares two strings for value equality |
| `contains(...)` | Checks whether a substring is present |
| `replace(...)` | Replaces matching characters or substrings |
| `split(...)` | Splits the string into an array using a delimiter |
| `trim()` | Removes leading and trailing whitespace |

### Practice Problems
- Reverse every word in a string array.
- Remove duplicate strings from a string array.
- Sort strings by length.
- Count strings starting with a vowel.
- Convert alternate strings to uppercase and lowercase.

---

## 2. Array + Binary Search

### What is Binary Search?
Binary Search is a divide-and-conquer search algorithm that repeatedly halves a search interval by comparing the target with the middle element.

> **Important Condition:** The array **must be sorted** in ascending order before applying binary search.

### Example Walkthrough
- **Array:** `[10, 20, 30, 40, 50, 60, 70]`
- **Search element (`key`):** `50`

1. Middle element at index `3` is `40`.
2. `50 > 40`, so search the right half (`low = mid + 1`).
3. Middle element of the remaining range is `60`.
4. `50 < 60`, so search the left half (`high = mid - 1`).
5. Element `50` is found at index `4`.

### Manual Binary Search Implementation
```java
public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50, 60, 70};
        int key = 50;

        int low = 0;
        int high = arr.length - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (arr[mid] == key) {
                System.out.println("Found at index " + mid);
                return;
            } else if (arr[mid] < key) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        System.out.println("Element not found");
    }
}
```
**Output:**
```text
Found at index 4
```

### Binary Search Using `Arrays.binarySearch()`
```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};

        int index = Arrays.binarySearch(arr, 30);

        System.out.println(index);
    }
}
```
**Output:**
```text
2
```

### Important Array Methods
| Method | Purpose |
| :--- | :--- |
| `Arrays.sort()` | Sorts an array in ascending order |
| `Arrays.binarySearch()` | Searches a sorted array for a key |
| `Arrays.toString()` | Returns a readable string representation of an array |
| `Arrays.equals()` | Checks whether two arrays have equal elements in order |
| `Arrays.copyOf()` | Copies an array to a specified length |
| `Arrays.fill()` | Assigns a value to elements of an array |

### Time Complexity
| Operation | Time Complexity |
| :--- | :--- |
| Linear Search | `O(n)` |
| Binary Search | `O(log n)` |
| Array Sorting | `O(n log n)` |

### Practice Problems
- Find the first and last occurrence of an element in a sorted array.
- Search an element in a sorted array.
- Find the insertion position of a target element in a sorted array.
- Find the missing number in an array.
- Find the second-largest element in an array.

---

## 3. Deque + Linked List (Train Problem)

### What is a Deque?
A **Deque** (Double Ended Queue) allows inserting and removing elements from both the front and the rear.

### Important Deque Methods
| Method | Purpose |
| :--- | :--- |
| `addFirst(e)` | Inserts element at the front |
| `addLast(e)` | Inserts element at the rear |
| `removeFirst()` | Removes and returns the first element |
| `removeLast()` | Removes and returns the last element |
| `peekFirst()` | Retrieves (without removing) the first element |
| `peekLast()` | Retrieves (without removing) the last element |
| `isEmpty()` | Checks whether the deque has no elements |

### Java `Deque` Example (`ArrayDeque`)
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();

        dq.addFirst(10);
        dq.addLast(20);
        dq.addFirst(5);
        dq.addLast(30);

        System.out.println(dq);

        dq.removeFirst();
        dq.removeLast();

        System.out.println(dq);
    }
}
```
**Output:**
```text
[5, 10, 20, 30]
[10, 20]
```

### What is a `LinkedList`?
A `LinkedList` stores elements as connected nodes rather than a contiguous array block. Each node holds data and references to adjacent nodes (next and previous in a doubly linked list).

### Java `LinkedList` Example
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        LinkedList<String> train = new LinkedList<>();

        train.add("Engine");
        train.add("Coach1");
        train.add("Coach2");

        train.addFirst("NewEngine");
        train.addLast("LastCoach");

        System.out.println(train);

        train.removeFirst();
        train.removeLast();

        System.out.println(train);
    }
}
```
**Output:**
```text
[NewEngine, Engine, Coach1, Coach2, LastCoach]
[Engine, Coach1, Coach2]
```

### Train Problem – Example
**Problem:** Manage a train's coaches by adding coaches to the front and rear, removing a specific coach, displaying the train, and viewing the front and rear coaches.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        LinkedList<String> train = new LinkedList<>();

        train.addLast("Engine");
        train.addLast("Coach1");
        train.addLast("Coach2");

        // Add new coach at front
        train.addFirst("CoachA");

        // Add new coach at rear
        train.addLast("Coach3");

        // Remove specific coach
        train.remove("Coach1");

        System.out.println("Train: " + train);
        System.out.println("First: " + train.getFirst());
        System.out.println("Last: " + train.getLast());
    }
}
```
**Output:**
```text
Train: [CoachA, Engine, Coach2, Coach3]
First: CoachA
Last: Coach3
```

### Practice Problems
- Train coach management (attach, detach, inspect).
- Add and remove passengers from both ends.
- Reverse a deque.
- Check if a sequence is a palindrome using a deque.
- Implement a queue using a `LinkedList`.

---

## 4. Stack or Queue Application

### A. Stack (LIFO – Last In, First Out)
The most recently pushed element is popped first.

#### Stack Methods
| Method | Purpose |
| :--- | :--- |
| `push(e)` | Pushes an element onto the top of the stack |
| `pop()` | Removes and returns the top element |
| `peek()` | Returns the top element without removing it |
| `isEmpty()` | Checks whether the stack is empty |
| `size()` | Returns the number of elements in the stack |

#### Java `Stack` Example
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Stack<Integer> st = new Stack<>();

        st.push(10);
        st.push(20);
        st.push(30);

        System.out.println(st);
        System.out.println("Top: " + st.peek());

        st.pop();
        System.out.println("After pop: " + st);
    }
}
```
**Output:**
```text
[10, 20, 30]
Top: 30
After pop: [10, 20]
```

#### Stack Application: Balanced Parentheses
**Problem:** Check whether parentheses/brackets in a string are balanced.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        String str = "{[()]}";
        Stack<Character> st = new Stack<>();

        for (char ch : str.toCharArray()) {
            if (ch == '(' || ch == '{' || ch == '[') {
                st.push(ch);
            } else if (ch == ')' || ch == '}' || ch == ']') {
                if (st.isEmpty()) {
                    System.out.println("Not Balanced");
                    return;
                }

                char top = st.pop();
                if ((ch == ')' && top != '(') ||
                    (ch == '}' && top != '{') ||
                    (ch == ']' && top != '[')) {
                    System.out.println("Not Balanced");
                    return;
                }
            }
        }

        System.out.println(st.isEmpty() ? "Balanced" : "Not Balanced");
    }
}
```
**Output:**
```text
Balanced
```

### B. Queue (FIFO – First In, First Out)
Elements are inserted at the rear and removed from the front.

#### Queue Methods
| Method | Purpose |
| :--- | :--- |
| `offer(e)` | Inserts an element into the queue |
| `poll()` | Removes and returns the head of the queue |
| `peek()` | Retrieves (without removing) the head of the queue |
| `isEmpty()` | Checks whether the queue is empty |
| `size()` | Returns the number of elements in the queue |

#### Java `Queue` Example (`LinkedList`)
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> q = new LinkedList<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q);
        System.out.println("Front: " + q.peek());

        q.poll();
        System.out.println("After removal: " + q);
    }
}
```
**Output:**
```text
[10, 20, 30]
Front: 10
After removal: [20, 30]
```

#### Queue Applications
- Printer job scheduling
- Ticket booking systems
- CPU task scheduling
- Customer service queues
- Breadth-First Search (BFS)

---

## 5. Collections-Based Problems

### What is the Java Collections Framework?
The Java Collections Framework provides standard interfaces and classes (such as `List`, `Set`, `Map`, `Queue`, `Deque`) to store, search, sort, and manipulate groups of objects.

### Important Collection Classes
| Class | Behavior | Duplicates |
| :--- | :--- | :--- |
| `ArrayList` | Resizable array-backed list | Allowed |
| `LinkedList` | Doubly linked list (`List` and `Deque`) | Allowed |
| `HashSet` | Hash-table set with no guaranteed order | Not allowed |
| `TreeSet` | Red-black tree set sorted in natural/custom order | Not allowed |
| `HashMap` | Key-value map | Unique keys (values can duplicate) |
| `PriorityQueue` | Heap-based priority queue (min-heap by default) | Allowed |

### A. `ArrayList` Example
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> list = new ArrayList<>();

        list.add(10);
        list.add(20);
        list.add(30);

        list.remove(Integer.valueOf(20));
        System.out.println(list);

        Collections.sort(list);
        System.out.println(list);
    }
}
```

### B. `HashSet` – Remove Duplicates
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 10, 30, 20, 40};
        HashSet<Integer> set = new HashSet<>();

        for (int n : arr) {
            set.add(n);
        }

        System.out.println(set);
    }
}
```
**Output (order may vary):**
```text
[10, 20, 30, 40]
```

### C. `HashMap` – Frequency Count
**Problem:** Count how many times each integer appears in an array.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] arr = {1, 2, 2, 3, 3, 3};
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int n : arr) {
            map.put(n, map.getOrDefault(n, 0) + 1);
        }

        System.out.println(map);
    }
}
```
**Output:**
```text
{1=1, 2=2, 3=3}
```

### D. `TreeSet` – Sorting and Removing Duplicates
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        TreeSet<Integer> set = new TreeSet<>();

        set.add(50);
        set.add(20);
        set.add(40);
        set.add(20);
        set.add(10);

        System.out.println(set);
    }
}
```
**Output:**
```text
[10, 20, 40, 50]
```

### E. `PriorityQueue` Example
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();

        pq.offer(30);
        pq.offer(10);
        pq.offer(20);

        while (!pq.isEmpty()) {
            System.out.println(pq.poll());
        }
    }
}
```
**Output:**
```text
10
20
30
```

---

## Quick Java Syntax Revision

| Concept | Syntax |
| :--- | :--- |
| Array declaration | `int[] a = new int[5];` |
| String array literal | `String[] s = {"A", "B"};` |
| Array length | `a.length` |
| String length | `s.length()` |
| `ArrayList` | `ArrayList<Integer> list = new ArrayList<>();` |
| `LinkedList` | `LinkedList<Integer> list = new LinkedList<>();` |
| `Stack` | `Stack<Integer> st = new Stack<>();` |
| `Queue` | `Queue<Integer> q = new LinkedList<>();` |
| `Deque` | `Deque<Integer> dq = new ArrayDeque<>();` |
| `HashSet` | `HashSet<Integer> set = new HashSet<>();` |
| `HashMap` | `HashMap<Integer, Integer> map = new HashMap<>();` |
| Array sorting | `Arrays.sort(a);` |
| Binary search | `Arrays.binarySearch(a, key);` |

---

## 15 Exam Preparation Practice Questions

1. **String Array:** Reverse every string in a string array.
2. **String Array:** Find the longest and shortest strings.
3. **String Array:** Remove duplicate strings from an array.
4. **Binary Search:** Implement binary search without using library methods.
5. **Binary Search:** Find the first and last position of a target element.
6. **Binary Search:** Find the insertion position of a number in a sorted array.
7. **Deque + LinkedList:** Implement train coach insertion and deletion.
8. **Deque + LinkedList:** Reverse a deque using Java.
9. **Deque + LinkedList:** Add and remove elements from both ends.
10. **Stack:** Check balanced parentheses.
11. **Stack:** Reverse a string using a stack.
12. **Queue:** Implement a ticket booking queue.
13. **Collections:** Remove duplicates using `HashSet`.
14. **Collections:** Count frequency using `HashMap`.
15. **Collections:** Sort numbers using `TreeSet` and `PriorityQueue`.

---

## Final Exam Tips
1. Understand the logic and edge cases before memorizing code.
2. Practice writing programs from scratch in a plain editor or IDE without autocomplete crutches.
3. Keep **Stack (LIFO)** and **Queue (FIFO)** clear in your head.
4. Confirm data is sorted before using Binary Search.
5. Practice core methods of `ArrayList`, `HashSet`, `HashMap`, and `TreeSet`.
6. Check `isEmpty()` before removing or peeking elements to avoid empty-structure exceptions.

**Recommended study order:** String Array -> Binary Search -> Stack/Queue -> Deque/LinkedList -> Collections.
