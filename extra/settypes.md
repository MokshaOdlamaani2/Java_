# Java Set: HashSet, LinkedHashSet, and TreeSet

A **Set** (`java.util.Set`) is a collection in Java that stores **unique elements only** and does not allow duplicate values (as determined by `equals()` and `hashCode()`).

```java
import java.util.*;

public class SetBasics {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>();

        set.add(10);
        set.add(20);
        set.add(10); // Duplicate ignored
        set.add(30);

        System.out.println(set); // Order is not guaranteed, e.g. [20, 10, 30]
    }
}
```

---

## Types of Set Implementations in Java

### 1. `HashSet`
* **Order:** Does not guarantee insertion or sorted order.
* **Duplicates:** Not allowed.
* **Performance:** Average **O(1)** time for `add()`, `remove()`, and `contains()` assuming good hash distribution.
* **Null elements:** Allows one `null` element.
* **Internal structure:** Hash table (backed by a `HashMap`).

### 2. `LinkedHashSet`
* **Order:** Maintains **insertion order**.
* **Duplicates:** Not allowed.
* **Performance:** Average **O(1)** time for `add()`, `remove()`, and `contains()`.
* **Null elements:** Allows one `null` element.
* **Internal structure:** Hash table + doubly-linked list (backed by a `LinkedHashMap`).

### 3. `TreeSet`
* **Order:** Stores elements in **sorted ascending order** by default (natural ordering via `Comparable`, or custom ordering via `Comparator`).
* **Duplicates:** Not allowed.
* **Performance:** **O(log n)** time for `add()`, `remove()`, and `contains()`.
* **Null elements:** Does **not** allow `null` (throws `NullPointerException` when comparing/inserting `null` in standard usage).
* **Internal structure:** Red-Black tree (backed by a `TreeMap`).

---

## Comparison: HashSet vs. LinkedHashSet vs. TreeSet

| Feature | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :--- | :--- | :--- |
| **Duplicates Allowed** | No | No | No |
| **Iteration Order** | No guarantee | Insertion order | Sorted order (ascending by default) |
| **Time Complexity** (`add`, `remove`, `contains`) | O(1) average* | O(1) average* | O(log n) |
| **Null Allowed** | One `null` | One `null` | No (`NullPointerException`) |
| **Underlying Structure** | Hash table | Hash table + linked list | Red-Black tree |

*\*Average-case complexity assuming good hash distribution.*

---

## Problem 1: Remove Duplicates from an Array

### Concept
Iterate over the array and insert each element into a `HashSet`. Because a `Set` ignores duplicate values, only unique elements remain.

### Java Code
```java
import java.util.*;

public class RemoveDuplicates {
    public static void main(String[] args) {
        int[] arr = {10, 20, 10, 30, 20, 40, 50};

        Set<Integer> set = new HashSet<>();
        for (int num : arr) {
            set.add(num);
        }

        System.out.println("Array after removing duplicates: " + set);
    }
}
```

### Dry Run
Input: `[10, 20, 10, 30, 20, 40]`

| Element Processed | `HashSet` State | Action |
| :--- | :--- | :--- |
| `10` | `[10]` | Added |
| `20` | `[10, 20]` | Added |
| `10` | `[10, 20]` | Duplicate ignored |
| `30` | `[10, 20, 30]` | Added |
| `20` | `[10, 20, 30]` | Duplicate ignored |
| `40` | `[10, 20, 30, 40]` | Added |

* **Time Complexity:** O(n) average (where `n` is the length of `arr`).
* **Space Complexity:** O(n) to store up to `n` unique elements.

---

## Problem 2: Find Common Elements in Two Arrays

### Concept
Store all elements of the first array in a `HashSet`, then scan the second array and collect elements that `set.contains(num)` returns `true` for.

### Java Code
```java
import java.util.*;

public class CommonElements {
    public static void main(String[] args) {
        int[] arr1 = {10, 20, 30, 40, 50};
        int[] arr2 = {30, 40, 50, 60, 70};

        Set<Integer> set = new HashSet<>();
        Set<Integer> common = new HashSet<>();

        for (int num : arr1) {
            set.add(num);
        }

        for (int num : arr2) {
            if (set.contains(num)) {
                common.add(num);
            }
        }

        System.out.println("Common elements: " + common);
    }
}
```

### Dry Run
* `arr1 = [10, 20, 30, 40, 50]` -> `set = [10, 20, 30, 40, 50]`
* `arr2 = [30, 40, 50, 60, 70]`

| Element in `arr2` | Present in `set`? | `common` Set |
| :--- | :--- | :--- |
| `30` | Yes | `[30]` |
| `40` | Yes | `[30, 40]` |
| `50` | Yes | `[30, 40, 50]` |
| `60` | No | `[30, 40, 50]` |
| `70` | No | `[30, 40, 50]` |

* **Time Complexity:** O(n + m) average (where `n` is `arr1.length` and `m` is `arr2.length`).
* **Space Complexity:** O(n + m) including the `common` result set.

---

## Problem 3: Find Union of Two Arrays

### Concept
The **union** contains every unique element present in either `arr1` or `arr2`. You can add elements from both arrays into a `Set`, or build two sets and call `set1.addAll(set2)`.

### Java Code
```java
import java.util.*;

public class UnionOfArrays {
    public static void main(String[] args) {
        int[] arr1 = {10, 20, 30, 40};
        int[] arr2 = {30, 40, 50, 60};

        Set<Integer> set1 = new HashSet<>();
        Set<Integer> set2 = new HashSet<>();

        for (int num : arr1) {
            set1.add(num);
        }

        for (int num : arr2) {
            set2.add(num);
        }

        set1.addAll(set2); // Modifies set1 to hold the union

        System.out.println("Union: " + set1);
    }
}
```

* **Time Complexity:** O(n + m) average.
* **Space Complexity:** O(n + m).

---

## Problem 4: Find Intersection of Two Arrays

### Concept
The **intersection** contains unique elements present in **both** arrays. Using `set1.retainAll(set2)` keeps only elements in `set1` that also exist in `set2`.

### Java Code
```java
import java.util.*;

public class IntersectionOfArrays {
    public static void main(String[] args) {
        int[] arr1 = {1, 2, 3, 4, 5};
        int[] arr2 = {3, 4, 5, 6, 7};

        Set<Integer> set1 = new HashSet<>();
        Set<Integer> set2 = new HashSet<>();

        for (int num : arr1) {
            set1.add(num);
        }

        for (int num : arr2) {
            set2.add(num);
        }

        set1.retainAll(set2); // Keeps only elements present in both set1 and set2

        System.out.println("Intersection: " + set1);
    }
}
```

* **Time Complexity:** O(n + m) average.
* **Space Complexity:** O(n + m).

---

## Problem 5: Compare Output Order of HashSet, LinkedHashSet, and TreeSet

### Concept
All three implementations deduplicate elements, but they iterate in different orders:
* `HashSet`: No order guarantee.
* `LinkedHashSet`: Preserves first-seen insertion order.
* `TreeSet`: Sorts elements in ascending order.

### Java Code
```java
import java.util.*;

public class CompareSetOrder {
    public static void main(String[] args) {
        int[] arr = {50, 20, 40, 10, 30, 20, 50};

        Set<Integer> hashSet = new HashSet<>();
        Set<Integer> linkedHashSet = new LinkedHashSet<>();
        Set<Integer> treeSet = new TreeSet<>();

        for (int num : arr) {
            hashSet.add(num);
            linkedHashSet.add(num);
            treeSet.add(num);
        }

        System.out.println("HashSet:       " + hashSet);
        System.out.println("LinkedHashSet: " + linkedHashSet);
        System.out.println("TreeSet:       " + treeSet);
    }
}
```

### Sample Output
```text
HashSet:       [50, 20, 40, 10, 30]
LinkedHashSet: [50, 20, 40, 10, 30]
TreeSet:       [10, 20, 30, 40, 50]
```
*(Note: `HashSet` order is not guaranteed across runs, inputs, or Java versions.)*

* **Time Complexity:** O(n log n) overall because inserting `n` elements into `TreeSet` takes O(n log n), while `HashSet` and `LinkedHashSet` take O(n) average.
* **Space Complexity:** O(n).

---

## Essential Set Methods for Interviews

| Method | Purpose |
| :--- | :--- |
| `add(E e)` | Adds element `e` if not already present; returns `true` if added |
| `remove(Object o)` | Removes element `o` if present; returns `true` if removed |
| `contains(Object o)` | Returns `true` if element `o` is in the set |
| `size()` | Returns the number of elements in the set |
| `isEmpty()` | Returns `true` if the set has no elements |
| `clear()` | Removes all elements from the set |
| `addAll(Collection c)` | Adds all elements from collection `c` (set **union**) |
| `retainAll(Collection c)` | Retains only elements also in collection `c` (set **intersection**) |
| `removeAll(Collection c)` | Removes all elements also in collection `c` (set **difference**) |
| `iterator()` | Returns an `Iterator<E>` to traverse the set |

### Quick Usage Example
```java
import java.util.*;

public class SetMethodsDemo {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>();
        set.add(10);
        set.add(20);
        set.add(30);

        System.out.println(set.contains(20)); // true
        set.remove(10);
        System.out.println(set.size());       // 2
        set.clear();
        System.out.println(set.isEmpty());    // true
    }
}
```
