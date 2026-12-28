# Java HashMap – Complete Explanation with 5 Important Programs

A `HashMap` in Java stores data in **key-value pairs**.

Think of it like a dictionary:
- **Key** = Word
- **Value** = Meaning

In Java:

```java
HashMap<KeyType, ValueType> map = new HashMap<>();
```

Example:

```java
HashMap<String, Integer> map = new HashMap<>();
```

Here:
- `String` = Key type
- `Integer` = Value type

A `HashMap` does not maintain insertion order, and keys must be unique.

---

## 1. Important HashMap Methods

Let's understand six essential methods.

### 1. `put()` – Insert or update a value
Adds a key-value pair. If the key already exists, its value gets updated.

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("Ram", 90);
map.put("Sam", 85);
map.put("John", 95);

map.put("Ram", 100); // Updates Ram's marks

System.out.println(map);
```

Output (order may vary):

```text
{Ram=100, Sam=85, John=95}
```

### 2. `get()` – Get a value using a key

```java
System.out.println(map.get("Ram"));
```

Output:

```text
100
```

If the key doesn't exist, it returns `null`.

### 3. `remove()` – Remove a key-value pair

```java
map.remove("Sam");

System.out.println(map);
```

`Sam` will be removed.

### 4. `containsKey()` – Check whether a key exists
Returns `true` or `false`.

```java
System.out.println(map.containsKey("Ram"));
System.out.println(map.containsKey("Tom"));
```

Output:

```text
true
false
```

### 5. `replace()` – Update an existing value
Updates the value only if the key already exists.

```java
map.replace("Ram", 99);

System.out.println(map.get("Ram"));
```

Output:

```text
99
```

**Important:** Unlike `put()`, `replace()` does not insert a new key.

### 6. `getOrDefault()` – Get value or default value
If the key exists, returns its value. Otherwise, returns the default value.

```java
System.out.println(map.getOrDefault("Ram", 0));
System.out.println(map.getOrDefault("Tom", 0));
```

Output:

```text
99
0
```

### Quick Revision Table

| Method | Purpose |
| :--- | :--- |
| `put(key, value)` | Insert or update |
| `get(key)` | Retrieve value |
| `remove(key)` | Delete entry |
| `containsKey(key)` | Check key exists |
| `replace(key, value)` | Update existing key |
| `getOrDefault(key, default)` | Get value or default |

---

## 2. Five Important HashMap Coding Problems

These problems are commonly asked in Java coding interviews.

### Problem 1: Store Student Names and Marks
**Question:** Store student names and their marks using `HashMap`. Display the marks of a particular student.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        HashMap<String, Integer> students = new HashMap<>();

        // Store student names and marks
        students.put("Ram", 90);
        students.put("Sam", 85);
        students.put("John", 95);
        students.put("Ravi", 80);

        // Get marks
        System.out.println("Ram marks: " + students.get("Ram"));

        // Check student exists
        System.out.println(students.containsKey("Sam"));

        // Update marks
        students.replace("John", 98);

        // Remove student
        students.remove("Ravi");

        // Display all students
        for (String name : students.keySet()) {
            System.out.println(name + " : " + students.get(name));
        }
    }
}
```

Output (order may vary):

```text
Ram marks: 90
true
Ram : 90
Sam : 85
John : 98
```

**Important concepts:**
- `keySet()` gives all keys.
- `get()` retrieves the value for a key.
- `replace()` updates existing values.

---

### Problem 2: Count Character Frequency
**Question:** Given a string, count how many times each character appears.

**Example:**
Input:

```text
banana
```

Output:

```text
b = 1
a = 3
n = 2
```

**Logic:**
1. Create a `HashMap`.
2. Traverse each character.
3. Check whether the character exists.
4. If it exists, increase its count.
5. Otherwise, insert it with count `1`.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        String str = "banana";

        HashMap<Character, Integer> map = new HashMap<>();

        for (char ch : str.toCharArray()) {
            map.put(ch, map.getOrDefault(ch, 0) + 1);
        }

        for (char ch : map.keySet()) {
            System.out.println(ch + " = " + map.get(ch));
        }
    }
}
```

Output (order may vary):

```text
a = 3
b = 1
n = 2
```

**Understand this important line:**

```java
map.put(ch, map.getOrDefault(ch, 0) + 1);
```

Suppose the character is `'a'`:
- First time: `map.getOrDefault('a', 0) + 1` -> `0 + 1 = 1`
- Second time: `1 + 1 = 2`
- Third time: `2 + 1 = 3`

This is one of the most important `HashMap` patterns in coding interviews.

---

### Problem 3: Count Word Frequency
**Question:** Count how many times each word appears in a sentence.

Input:

```text
java is easy java is powerful
```

Output:

```text
java = 2
is = 2
easy = 1
powerful = 1
```

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        String str = "java is easy java is powerful";

        String[] words = str.split(" ");

        HashMap<String, Integer> map = new HashMap<>();

        for (String word : words) {
            map.put(word, map.getOrDefault(word, 0) + 1);
        }

        for (String word : map.keySet()) {
            System.out.println(word + " = " + map.get(word));
        }
    }
}
```

**Explanation:**
- `String[] words = str.split(" ");` splits the sentence into individual words.
- `map.put(word, map.getOrDefault(word, 0) + 1);` counts the frequency of every word.

**Interview tip:** Character frequency and word frequency use the exact same logic. Only the key type changes:
- Character frequency -> `HashMap<Character, Integer>`
- Word frequency -> `HashMap<String, Integer>`

---

### Problem 4: Find the First Non-Repeating Character
**Question:** Find the first character that appears only once in a string.

Input:

```text
aabbcde
```

Output:

```text
c
```

**Why?**

| Character | Frequency |
| :---: | :---: |
| `a` | 2 |
| `b` | 2 |
| `c` | 1 |
| `d` | 1 |
| `e` | 1 |

The first character with frequency `1` is `c`.

**Logic:**
We use two loops:
1. **First loop:** Count the frequency of every character.
2. **Second loop:** Traverse the original string and find the first character with frequency `1`.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        String str = "aabbcde";

        HashMap<Character, Integer> map = new HashMap<>();

        // Step 1: Count frequency
        for (char ch : str.toCharArray()) {
            map.put(ch, map.getOrDefault(ch, 0) + 1);
        }

        // Step 2: Find first non-repeating character
        for (char ch : str.toCharArray()) {
            if (map.get(ch) == 1) {
                System.out.println(ch);
                return;
            }
        }

        System.out.println("No non-repeating character");
    }
}
```

Output:

```text
c
```

**Important interview concept:**
- **Why do we use two loops?** Because a `HashMap` does not guarantee insertion order. Traversing the original string preserves the character order.
- **Time complexity:** $O(n)$
- **Space complexity:** $O(k)$, where $k$ is the number of distinct characters.

---

### Problem 5: Two Sum Using HashMap
**Question:** Given an array and a target, find the indices of two numbers whose sum equals the target.

Input:

```java
int[] arr = {2, 7, 11, 15};
int target = 9;
```

Output:

```text
0 1
```

Because:

```text
arr[0] + arr[1] = 2 + 7 = 9
```

**Logic step by step:**
We use:

```java
HashMap<Integer, Integer> map = new HashMap<>();
```

Here:
- **Key** = Array element
- **Value** = Index of the element

For every element:
1. Calculate `target - arr[i]`.
2. Check whether that number already exists in `HashMap`.
3. If it exists, we found the answer.
4. Otherwise, store the current element and its index.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        int[] arr = {2, 7, 11, 15};

        int target = 9;

        HashMap<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < arr.length; i++) {

            int complement = target - arr[i];

            if (map.containsKey(complement)) {
                System.out.println(map.get(complement) + " " + i);
                return;
            }

            map.put(arr[i], i);
        }

        System.out.println("No solution");
    }
}
```

#### Dry Run

Input:
```text
arr = [2, 7, 11, 15]
target = 9
```

- **Iteration 1 (`i = 0`):**
  - Current element = `2`
  - Complement = `9 - 2 = 7`
  - Is `7` present? No
  - Store `2 -> 0`
  - `HashMap`: `{2=0}`

- **Iteration 2 (`i = 1`):**
  - Current element = `7`
  - Complement = `9 - 7 = 2`
  - Is `2` present? Yes! Its index is `0`.
  - Pair found: `0, 1` (`arr[0] + arr[1] = 9`)

- **Time complexity:** $O(n)$ average
- **Space complexity:** $O(n)$

Without a `HashMap`, two nested loops typically take $O(n^2)$ time. A `HashMap` reduces the average time complexity to $O(n)$.

---

## 3. Important HashMap Patterns to Remember

| Requirement | HashMap Code |
| :--- | :--- |
| Insert | `map.put(key, value)` |
| Retrieve | `map.get(key)` |
| Check key | `map.containsKey(key)` |
| Count frequency | `map.put(key, map.getOrDefault(key, 0) + 1)` |
| Find first unique | `map.get(ch) == 1` |
| Two Sum | `map.containsKey(target - arr[i])` |

---
