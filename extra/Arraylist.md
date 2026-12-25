

## 1. What Is an `ArrayList`?

An `ArrayList` is a resizable dynamic array in Java (`java.util.ArrayList`). Unlike a standard fixed-size array, you do not need to declare its capacity in advance, and it grows or shrinks as you add or remove elements.

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();

        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");

        System.out.println(students);
    }
}
```

**Output:**
```text
[Rahul, Priya, Amit]
```

---

## 2. `ArrayList` Methods

### A. `add()` – Add Students

You can append an element to the end of the list or insert one at a specific index.

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();

        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");

        // Insert at index 1
        students.add(1, "Sneha");

        System.out.println(students);
    }
}
```

**Output:**
```text
[Rahul, Sneha, Priya, Amit]
```

**Key Takeaways:**
- `add("Sneha")` appends `"Sneha"` to the end of the list.
- `add(1, "Sneha")` inserts `"Sneha"` at index `1`.
- Existing elements at index `1` and beyond shift one position to the right.

---

### B. `get()` – Get a Student by Index

Use `get(index)` to read the element at a given position.

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();

        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");

        System.out.println(students.get(0));
        System.out.println(students.get(2));
    }
}
```

**Output:**
```text
Rahul
Amit
```

**Index Mapping (0-Based Indexing):**

| Index | Student Name |
| :---: | :--- |
| `0` | Rahul |
| `1` | Priya |
| `2` | Amit |

> **Note:** `ArrayList` indexing starts at `0`, not `1`. Accessing an index outside `0` to `size() - 1` throws `IndexOutOfBoundsException`.

---

### C. `set()` – Update a Student

Use `set(index, newValue)` to replace an existing element at a specific index.

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();

        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");

        students.set(1, "Sneha");

        System.out.println(students);
    }
}
```

**Output:**
```text
[Rahul, Sneha, Amit]
```

Here, `"Priya"` at index `1` is replaced with `"Sneha"`.

---

### D. `remove()` – Remove a Student

You can remove an element by its index or by matching its object value (removes the first occurrence).

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();

        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");

        // Remove by index
        students.remove(1);
        System.out.println("After removing index 1: " + students);

        // Remove by value
        students.remove("Rahul");
        System.out.println("After removing \"Rahul\": " + students);
    }
}
```

**Output:**
```text
After removing index 1: [Rahul, Amit]
After removing "Rahul": [Amit]
```

> **Important (`ArrayList<Integer>` trap):** In an `ArrayList<Integer>`, `list.remove(1)` removes the element at **index** `1`. To remove the integer **value** `1`, pass an `Integer` object: `list.remove(Integer.valueOf(1))`.

---

### E. `contains()` – Search for a Student

Returns `true` if the specified element is present in the list; otherwise, returns `false`.

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();

        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");

        System.out.println(students.contains("Priya"));
        System.out.println(students.contains("Sneha"));
    }
}
```

**Output:**
```text
true
false
```

---

### F. `size()` – Count Students

Returns the number of elements currently stored in the `ArrayList`.

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();

        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");

        System.out.println(students.size());
    }
}
```

**Output:**
```text
3
```

---

### G. Iteration – Loop Through Students

Three common ways to iterate over an `ArrayList`:

#### 1. Standard `for` Loop
```java
for (int i = 0; i < students.size(); i++) {
    System.out.println(students.get(i));
}
```

#### 2. Enhanced `for` Loop (For-Each Loop)
```java
for (String name : students) {
    System.out.println(name);
}
```

#### 3. `forEach()` with Lambda
```java
students.forEach(name -> System.out.println(name));
```

---

## 3. Complete Practical Program

This program combines creating the list, inserting at an index, updating, removing, searching, checking size, deduplicating while keeping insertion order, and iterating.

```java
import java.util.ArrayList;
import java.util.LinkedHashSet;

public class Main {
    public static void main(String[] args) {

        // 1. Create ArrayList with sample student names (including duplicates)
        ArrayList<String> students = new ArrayList<>();
        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");
        students.add("Rahul");
        students.add("Sneha");
        students.add("Priya");

        System.out.println("Original List: " + students);

        // 2. Insert at a particular index
        students.add(2, "Kiran");
        System.out.println("After Insert at index 2: " + students);

        // 3. Update student at index 1
        students.set(1, "Pooja");
        System.out.println("After Update at index 1: " + students);

        // 4. Remove student by value
        students.remove("Amit");
        System.out.println("After Remove \"Amit\": " + students);

        // 5. Search for a student
        if (students.contains("Sneha")) {
            System.out.println("Sneha is Present");
        } else {
            System.out.println("Sneha is Not Present");
        }

        // 6. Retrieve student by index
        System.out.println("Student at index 0: " + students.get(0));

        // 7. Get total count
        System.out.println("Total Students: " + students.size());

        // 8. Remove duplicates while preserving insertion order
        LinkedHashSet<String> uniqueStudents = new LinkedHashSet<>(students);
        ArrayList<String> result = new ArrayList<>(uniqueStudents);
        System.out.println("After Removing Duplicates: " + result);

        // 9. Iterate through final list
        System.out.println("Final Student List:");
        for (String name : result) {
            System.out.println(name);
        }
    }
}
```

---

## 4. Remove Duplicates – Important Interview Concept

Suppose your list has duplicates and you want `[Rahul, Priya, Amit, Sneha]` with original first-seen order preserved:

```java
import java.util.ArrayList;
import java.util.LinkedHashSet;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> students = new ArrayList<>();
        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");
        students.add("Rahul");
        students.add("Priya");
        students.add("Sneha");

        LinkedHashSet<String> unique = new LinkedHashSet<>(students);
        ArrayList<String> result = new ArrayList<>(unique);

        System.out.println(result);
    }
}
```

**Output:**
```text
[Rahul, Priya, Amit, Sneha]
```

### Comparing Common Collection Types

| Collection | Allows Duplicates? | Ordering Behavior |
| :--- | :--- | :--- |
| `ArrayList` | Yes | Preserves insertion order |
| `HashSet` | No | No ordering guarantee |
| `LinkedHashSet` | No | Preserves insertion order |
| `TreeSet` | No | Sorted (natural / `Comparator`) order |

> **Interview Tip:** Passing an `ArrayList` into a `LinkedHashSet` constructor removes duplicates in O(n) average time while keeping the first occurrence of each element in its original insertion order. Wrapping it back in `new ArrayList<>(...)` returns an `ArrayList`.

---

## 5. Practice Exercises

Try solving these on your own before checking the solutions below:

1. Create an `ArrayList` containing `"Apple"`, `"Mango"`, `"Banana"`. Add `"Orange"` at index `1`.
2. Create a student list with `"Rahul"`, `"Priya"`, `"Amit"`. Update `"Priya"` to `"Sneha"`.
3. Check whether `"Amit"` exists in the student list.
4. Remove `"Rahul"` from the list.
5. Print all students using an enhanced `for` loop.
6. Remove duplicates from an `ArrayList` while preserving insertion order.

<details>
<summary><strong>Click to view solutions</strong></summary>

```java
import java.util.ArrayList;
import java.util.LinkedHashSet;

public class Exercises {
    public static void main(String[] args) {
        // 1. Fruits list + insert at index 1
        ArrayList<String> fruits = new ArrayList<>();
        fruits.add("Apple");
        fruits.add("Mango");
        fruits.add("Banana");
        fruits.add(1, "Orange");
        System.out.println("Q1: " + fruits);

        // 2. Update Priya to Sneha
        ArrayList<String> students = new ArrayList<>();
        students.add("Rahul");
        students.add("Priya");
        students.add("Amit");
        students.set(1, "Sneha");
        System.out.println("Q2: " + students);

        // 3. Check if Amit exists
        boolean hasAmit = students.contains("Amit");
        System.out.println("Q3: " + hasAmit);

        // 4. Remove Rahul
        students.remove("Rahul");
        System.out.println("Q4: " + students);

        // 5. Enhanced for loop
        System.out.println("Q5:");
        for (String name : students) {
            System.out.println(" - " + name);
        }

        // 6. Remove duplicates preserving insertion order
        ArrayList<String> withDupes = new ArrayList<>();
        withDupes.add("Rahul");
        withDupes.add("Priya");
        withDupes.add("Rahul");
        withDupes.add("Amit");
        ArrayList<String> deduped = new ArrayList<>(new LinkedHashSet<>(withDupes));
        System.out.println("Q6: " + deduped);
    }
}
```

</details>
