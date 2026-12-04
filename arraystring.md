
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

## Q6. Count vowels in each string of an array

Question: Store multiple words in a String array and count the number of vowels in each word.

Logic to remember:

- Use a nested loop because we need to check every character of every string.
- Outer loop → each string.
- Inner loop → each character.
- Use `charAt(j)` to access a character.
- Use `indexOf()` to check whether it is a vowel.

java

```java
public class Q6CountVowels {
    public static void main(String[] args) {

        String[] words = {"apple", "java", "education", "sky"};

        for (int i = 0; i < words.length; i++) {

            int count = 0;

            for (int j = 0; j < words[i].length(); j++) {

                char ch = Character.toLowerCase(words[i].charAt(j));

                if ("aeiou".indexOf(ch) != -1) {
                    count++;
                }
            }

            System.out.println(words[i] + " = " + count);
        }
    }
}
```

Output:

text

```text
apple = 2
java = 2
education = 5
sky = 0
```

## Q7. Reverse every string in an array

Question: Store strings in an array and print each string in reverse order.

Logic to remember:

- Outer loop → selects each string.
- Inner loop → starts from the last character and moves backward.
- Use `charAt(j)`.
- Use `StringBuilder` to build the reversed string.

java

```java
public class Q7ReverseStrings {
    public static void main(String[] args) {

        String[] words = {"java", "hello", "world"};

        for (int i = 0; i < words.length; i++) {

            StringBuilder reverse = new StringBuilder();

            for (int j = words[i].length() - 1; j >= 0; j--) {
                reverse.append(words[i].charAt(j));
            }

            System.out.println(reverse);
        }
    }
}
```

Output:

text

```text
avaj
olleh
dlrow
```

## Q8. Find strings that are palindromes

Question: Find which strings in an array read the same forward and backward.

Logic to remember:

- Compare the first and last characters.
- Move inward using two pointers.
- If all matching pairs are equal, it is a palindrome.
- Use `.equals()` to compare the original and reversed strings.

java

```java
public class Q8PalindromeStrings {
    public static void main(String[] args) {

        String[] words = {"madam", "java", "level", "hello", "radar"};

        for (int i = 0; i < words.length; i++) {

            String reverse = "";

            for (int j = words[i].length() - 1; j >= 0; j--) {
                reverse = reverse + words[i].charAt(j);
            }

            if (words[i].equals(reverse)) {
                System.out.println("Palindrome: " + words[i]);
            }
        }
    }
}
```

Output:

text

```text
Palindrome: madam
Palindrome: level
Palindrome: radar
```

## Q9. Find the string with the highest number of characters

Question: Find the string containing the maximum number of a given character in an array.

Example: Find the word with the maximum number of `'a'` characters.

Logic to remember:

- Use an outer loop to select each string.
- Use an inner loop to count occurrences of the target character.
- Maintain `maxCount` and `result`.
- Update them whenever a higher count is found.

java

```java
public class Q9MaxCharacterCount {
    public static void main(String[] args) {

        String[] words = {"banana", "apple", "mango", "grapes"};

        char target = 'a';

        int maxCount = -1;
        String result = "";

        for (int i = 0; i < words.length; i++) {

            int count = 0;

            for (int j = 0; j < words[i].length(); j++) {

                if (words[i].charAt(j) == target) {
                    count++;
                }
            }

            if (count > maxCount) {
                maxCount = count;
                result = words[i];
            }
        }

        System.out.println("String: " + result);
        System.out.println("Occurrences: " + maxCount);
    }
}
```

Output:

text

```text
String: banana
Occurrences: 3
```

## Q10. Find common strings between two arrays

Question: Find and print strings that are present in both arrays.

Logic to remember:

- Use two arrays.
- Outer loop → first array.
- Inner loop → second array.
- Compare using `.equals()`.
- Use `break` after finding a match to avoid printing the same first-array element multiple times.

java

```java
public class Q10CommonStrings {
    public static void main(String[] args) {

        String[] arr1 = {"java", "python", "c", "html", "sql"};

        String[] arr2 = {"python", "java", "javascript", "sql"};

        for (int i = 0; i < arr1.length; i++) {

            for (int j = 0; j < arr2.length; j++) {

                if (arr1[i].equals(arr2[j])) {

                    System.out.println(arr1[i]);

                    break;
                }
            }
        }
    }
}
```

Output:

text

```text
java
python
sql
```
