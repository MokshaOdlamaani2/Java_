# Java String Methods – Complete Notes + 5 Important Programs

You are practising the right concepts\! Your code shows that you are learning `trim()`, `split()`, loops, `contains()` and String operations.

Let's correct the mistakes first, then learn the important String methods and solve all five programs.

# Part 1: Important Java String Methods – Notes

## 1\. Basic String methods

| Method | Meaning | Example |
| --- | --- | --- |
| `length()` | Returns number of characters | `a.length()` |
| `charAt(i)` | Returns character at index | `a.charAt(0)` |
| `toLowerCase()` | Converts to lowercase | `a.toLowerCase()` |
| `toUpperCase()` | Converts to uppercase | `a.toUpperCase()` |
| `trim()` | Removes starting and ending spaces | `a.trim()` |
| `strip()` | Removes leading/trailing Unicode whitespace (Java 11+) | `a.strip()` |
| `isEmpty()` | Checks whether length is zero | `a.isEmpty()` |
| `isBlank()` | Checks whether empty or whitespace only (Java 11+) | `a.isBlank()` |

## 2\. Searching methods

| Method | Meaning |
| --- | --- |
| `contains("Java")` | Checks whether text exists |
| `startsWith("Ja")` | Checks beginning of String |
| `endsWith("va")` | Checks ending of String |
| `indexOf('a')` | Returns first matching index |
| `lastIndexOf('a')` | Returns last matching index |

Example:

java

```java
String a = "Hello Java";

System.out.println(a.contains("Java"));    // true
System.out.println(a.startsWith("Hello")); // true
System.out.println(a.endsWith("Java"));    // true
System.out.println(a.indexOf('a'));        // 7
System.out.println(a.lastIndexOf('a'));    // 9
```

## 3\. Modification methods

| Method | Meaning |
| --- | --- |
| `replace('a','b')` | Replaces characters |
| `replace("Java","Python")` | Replaces text |
| `replaceAll(" ","")` | Replaces using regex |
| `replaceFirst("a","b")` | Replaces first matching pattern |

Example:

java

```java
String a = "Java Programming";

System.out.println(a.replace('a', 'o'));
System.out.println(a.replace("Java", "Python"));
System.out.println(a.replaceAll(" ", ""));
```

Output:

text

```text
Jovo Progr omming
Python Programming
JavaProgramming
```

## 4\. Split and substring methods

| Method | Meaning |
| --- | --- |
| `split(" ")` | Splits using spaces |
| `split(",")` | Splits using commas |
| `substring(2)` | Extracts from index 2 to end |
| `substring(2,5)` | Extracts index 2 to 4 |
| `toCharArray()` | Converts String into character array |

Example:

java

```java
String a = "Hello Java";

String[] arr = a.split(" ");

System.out.println(arr[0]); 
System.out.println(arr[1]);

System.out.println(a.substring(0, 5));
```

Output:

text

```text
Hello
Java
Hello
```

## 5\. Comparison methods

| Method | Meaning |
| --- | --- |
| `equals()` | Compares exact content |
| `equalsIgnoreCase()` | Compares ignoring uppercase/lowercase |
| `compareTo()` | Lexicographical comparison |
| `compareToIgnoreCase()` | Lexicographical comparison ignoring case |

Example:

java

```java
String a = "Java";
String b = "java";

System.out.println(a.equals(b)); 
System.out.println(a.equalsIgnoreCase(b));
```

Output:

text

```text
false
true
```

Important: Use `equals()` to compare String content, not `==`.

# Part 2: Corrections to Your Code

Here are the mistakes you made and how to fix them.

## Mistakes in your code

| Your code | Correct code | Reason |
| --- | --- | --- |
| `a.split()` | `a.split(" ")` | `split()` needs a regex argument |
| `a1.length()` | `a1.length` | Array length is a property |
| `a.length` | `a.length()` | String length is a method |
| `a[i].length` | `a1[i].length()` | `a[i]` is a character, not a word |
| `a.tolowercase()` | `a.toLowerCase()` | Correct spelling and capitalisation |
| `a.trim();` | `a = a.trim();` | Store the returned String |
| `if a.length()` | `if (a.length())` | Java requires parentheses around conditions |
| `contains(a.charAt(i))` | `contains(String.valueOf(a.charAt(i)))` | `contains()` accepts a String |
| `a1.length()-1` | `a1.length-1` | Array length does not use parentheses |

One more important mistake: You have written multiple `class Main` definitions. If you are using an online compiler, run one program at a time with one `Main` class.

# Part 3: Solutions to Your 5 Programs

## 1\. Remove all spaces

Question: Given a String, remove all spaces.

Input:

text

```text
A  l  EE v
```

Output:

text

```text
AlEEv
```

Code:

java

```java
class Main {
    public static void main(String[] args) {

        String a = "A  l  EE v";

        String result = a.replace(" ", "");

        System.out.println(result);
    }
}
```

Concept:

- `replace(" ", "")` replaces spaces with nothing.
- This removes spaces from the beginning, middle and end.

Alternative:

java

```java
String result = a.replaceAll("\\s+", "");
```

This removes all whitespace characters, including tabs and line breaks.

## 2\. Count words in a sentence

Input:

text

```text
Java is easy to learn
```

Output:

text

```text
5
```

Code:

java

```java
class Main {
    public static void main(String[] args) {

        String a = "Java is easy to learn";

        String[] arr = a.trim().split("\\s+");

        int count = arr.length;

        System.out.println(count);
    }
}
```

Concept:

- `trim()` removes spaces at the beginning and end.
- `split("\\s+")` splits wherever one or more whitespace characters occur.
- `arr.length` gives the number of words.

For a sentence that might be empty, use:

java

```java
int count = a.isBlank() ? 0 : a.trim().split("\\s+").length;
```

## 3\. Reverse words in a sentence

Input:

text

```text
Java is easy
```

Output:

text

```text
easy is Java
```

Code:

java

```java
class Main {
    public static void main(String[] args) {

        String a = "Java is easy";

        String[] arr = a.split(" ");

        for (int i = arr.length - 1; i >= 0; i--) {

            System.out.print(arr[i] + " ");
        }
    }
}
```

Concept:

Suppose the array is:

# 0

Java

# 1

is

# 2

easy

Original array

## 2 → 1 → 0

## easy is Java

Remember this loop:

java

```java
for (int i = arr.length - 1; i >= 0; i--)
```

It starts from the last word and moves backwards.

## 4\. Find the longest word

Input:

text

```text
Java programming is interesting
```

Output:

text

```text
interesting
```

Code:

java

```java
class Main {
    public static void main(String[] args) {

        String a = "Java programming is interesting";

        String[] arr = a.split(" ");

        String big = "";

        for (int i = 0; i < arr.length; i++) {

            if (arr[i].length() > big.length()) {

                big = arr[i];
            }
        }

        System.out.println(big);
    }
}
```

Concept:

- Initially `big = ""`.
- Check every word's length.
- If the current word is longer than `big`, update `big`.
- Finally, print the longest word.

Let's understand with an example:

| Word | Length | Longest word so far |
| --- | --- | --- |
| Java | 4 | Java |
| programming | 11 | programming |
| is | 2 | programming |
| interesting | 11 | programming |

Since the condition uses `>`, the first word is retained if there is a tie.

## 5\. Check whether two strings are anagrams

What is an anagram?

Two strings are anagrams if they contain exactly the same characters with the same frequencies, but their order can be different.

Example:

text

```text
listen
silent
```

Output:

text

```text
Anagram
```

Another example:

text

```text
hello
world
```

Output:

text

```text
Not Anagram
```

Code using sorting:

java

```java
import java.util.Arrays;

class Main {
    public static void main(String[] args) {

        String a = "listen";
        String b = "silent";

        a = a.toLowerCase().replace(" ", "");
        b = b.toLowerCase().replace(" ", "");

        if (a.length() != b.length()) {

            System.out.println("Not Anagram");

        } else {

            char[] arr1 = a.toCharArray();
            char[] arr2 = b.toCharArray();

            Arrays.sort(arr1);
            Arrays.sort(arr2);

            if (Arrays.equals(arr1, arr2)) {

                System.out.println("Anagram");

            } else {

                System.out.println("Not Anagram");
            }
        }
    }
}
```

Concept:

1. Convert both strings to lowercase.
2. Remove spaces.
3. Check whether their lengths are equal.
4. Convert Strings into character arrays.
5. Sort both arrays.
6. Compare both arrays using `Arrays.equals()`.

Example:

Before sorting

`listen`

`silent`

After sorting

`eilnst`

`eilnst`

Anagram – Both arrays are equal

Your original `contains()` approach is not sufficient for anagrams because it does not check how many times each character occurs.

# Part 4: Very Important Concepts to Remember

## 1. Difference between `length` and `length()`

This is a common interview and coding mistake.

| Data type | Syntax |
| --- | --- |
| String | `a.length()` |
| Array | `arr.length` |

Example:

java

```java
String a = "Java";
int[] arr = {10, 20, 30};

System.out.println(a.length()); // 4
System.out.println(arr.length); // 3
```

## 2. Difference between `trim()` and `replace()`

java

```java
String a = "  Java Programming  ";

System.out.println(a.trim());
System.out.println(a.replace(" ", ""));
```

Output:

text

```text
Java Programming
JavaProgramming
```

- `trim()` removes spaces only from the beginning and end.
- `replace()` can remove spaces from anywhere.

## 3\. Difference between `split(" ")` and `split("\\s+")`

java

```java
String a = "Java   is   easy";

String[] x = a.split(" ");
String[] y = a.split("\\s+");
```

- `split(" ")` splits at each individual space, so consecutive spaces can produce empty elements.
- `split("\\s+")` treats consecutive whitespace as one separator.

For word-counting programs, `split("\\s+")` is usually better.

## 4\. Important loop patterns

Learn these three patterns because you will use them frequently.

Forward loop:

java

```java
for (int i = 0; i < arr.length; i++)
```

Used for normal traversal.

Backward loop:

java

```java
for (int i = arr.length - 1; i >= 0; i--)
```

Used for reversing.

Nested loop:

java

```java
for (int i = 0; i < arr.length; i++) {
    for (int j = 0; j < arr[i].length(); j++) {

    }
}
```

Used for checking individual characters inside each word.

# Part 5: More String Programs to Practise

After completing your five programs, try these:

| No. | Program | Main concept |
| --- | --- | --- |
| 1 | Count vowels and consonants | `charAt()` |
| 2 | Reverse a String | Backward loop |
| 3 | Check palindrome | Reverse and `equals()` |
| 4 | Count occurrence of each character | Nested loops |
| 5 | Find duplicate characters | `charAt()` |
| 6 | Remove duplicate characters | `contains()` |
| 7 | Find the smallest word | `length()` |
| 8 | Count uppercase and lowercase letters | `Character` methods |
| 9 | Find frequency of each word | `split()` |
| 10 | Check whether a String starts with a particular word | `startsWith()` |

