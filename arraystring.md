
### 1. Problem-Solving Recipe (4 Steps)

1. **Identify the goal type:** Is the question asking to **filter/print**, **find max/min**, **count**, **find pairs/duplicates**, or **reorder/sort**?
2. **Set up variables outside the loop:**
* Counter: `int count = 0;`
* Best/longest tracker: `String best = arr[0];` and `int bestLen = arr[0].length();`
* Swap helper (for sorting): `String temp;`


3. **Choose the loop structure:**
* **Single loop (`for`):** Best for filtering, counting, or finding the longest string.
* **Nested loops (`i` and `j`):** Best for comparing elements against each other (duplicates or sorting).


4. **Write the `if` condition using the right `String` method:**
* Prefix check: `str.startsWith("A")`
* Substring/character check: `str.contains("w")` or `str.contains(String.valueOf(ch))`
* Value equality: `str1.equals(str2)` (never `==` for content)
* Alphabetical order: `str1.compareTo(str2) > 0`



### 2. Quick Decision Table

| Question Pattern | Loop Type | Key `String` / Array Expression | Action Inside `if` |
| --- | --- | --- | --- |
| Print items matching a rule | Single `for` | `names[i].startsWith("A")` | Print `names[i]` |
| Find longest string | Single `for` | `words[i].length() > maxLen` | Update `maxLen` and `longest` |
| Count matching strings | Single `for` | `s.contains(String.valueOf(ch))` | Increment `count++` |
| Find duplicate strings | Nested `for` (`j = i + 1`) | `arr[i].equals(arr[j])` | Mark/print duplicate |
| Sort alphabetically | Nested `for` (`j = i + 1`) | `arr[i].compareTo(arr[j]) > 0` | Swap `arr[i]` and `arr[j]` using `temp` |

### 3. Common Mistakes to Avoid

* Using `arr.length()` instead of `arr.length` (arrays have a `length` field; `String` has a `length()` method).
* Writing `i <= arr.length` instead of `i < arr.length` (causes `ArrayIndexOutOfBoundsException`).
* Resetting `count = 0` inside the loop.
* Comparing strings with `==` instead of `.equals()`.

---

## Answers to the 5 Questions

### 1. Store names in an array and print names starting with A

```java
public class Q1NamesStartingWithA {
    public static void main(String[] args) {
        String[] names = {"Aarav", "Riya", "Ananya", "Kabir", "Akash"};

        for (int i = 0; i < names.length; i++) {
            if (names[i].startsWith("A")) {
                System.out.println(names[i]);
            }
        }
    }
}

```

**Output:**

```text
Aarav
Ananya
Akash

```

### 2. Find the longest string in an array

```java
public class Q2LongestString {
    public static void main(String[] args) {
        String[] words = {"java", "programming", "code", "array"};

        String longest = words[0];
        int maxLength = words[0].length();

        for (int i = 1; i < words.length; i++) {
            if (words[i].length() > maxLength) {
                maxLength = words[i].length();
                longest = words[i];
            }
        }

        System.out.println("Longest string: " + longest);
    }
}

```

**Output:**

```text
Longest string: programming

```

### 3. Count strings containing a given character

```java
public class Q3CountContainingChar {
    public static void main(String[] args) {
        String[] items = {"apple", "banana", "grape", "kiwi", "plum"};
        char target = 'a';
        int count = 0;

        for (int i = 0; i < items.length; i++) {
            if (items[i].contains(String.valueOf(target))) {
                count++;
            }
        }

        System.out.println("Strings containing '" + target + "': " + count);
    }
}

```

**Output:**

```text
Strings containing 'a': 3

```

### 4. Find duplicate strings

```java
public class Q4FindDuplicates {
    public static void main(String[] args) {
        String[] arr = {"red", "blue", "red", "green", "blue", "blue"};

        for (int i = 0; i < arr.length; i++) {
            boolean alreadySeenBefore = false;
            for (int k = 0; k < i; k++) {
                if (arr[i].equals(arr[k])) {
                    alreadySeenBefore = true;
                    break;
                }
            }

            if (alreadySeenBefore) {
                continue;
            }

            for (int j = i + 1; j < arr.length; j++) {
                if (arr[i].equals(arr[j])) {
                    System.out.println("Duplicate: " + arr[i]);
                    break;
                }
            }
        }
    }
}

```

**Output:**

```text
Duplicate: red
Duplicate: blue

```

### 5. Sort names alphabetically without using built-in sorting

```java
public class Q5SortNamesAlphabetically {
    public static void main(String[] args) {
        String[] names = {"Zara", "Mohan", "Asha", "Dev"};

        for (int i = 0; i < names.length - 1; i++) {
            for (int j = i + 1; j < names.length; j++) {
                if (names[i].compareTo(names[j]) > 0) {
                    String temp = names[i];
                    names[i] = names[j];
                    names[j] = temp;
                }
            }
        }

        for (int i = 0; i < names.length; i++) {
            System.out.println(names[i]);
        }
    }
}

```

**Output:**

```text
Asha
Dev
Mohan
Zara

```
