# Java Strings 
## 1. What is a String?

A String is a sequence of characters.

java

```java
String s = "Java";
```

String indexing starts from 0.

| Character | J | a | v | a |
| --- | --- | --- | --- | --- |
| Index | 0 | 1 | 2 | 3 |

## 2. Important String Methods

| Method | Purpose | Example |
| --- | --- | --- |
| `length()` | Find length | `s.length()` |
| `charAt(i)` | Get character | `s.charAt(0)` |
| `equals()` | Compare content | `s.equals(s1)` |
| `substring()` | Extract part | `s.substring(1,3)` |
| `indexOf()` | Find position | `s.indexOf('a')` |
| `toLowerCase()` | Lowercase | `s.toLowerCase()` |
| `toUpperCase()` | Uppercase | `s.toUpperCase()` |

## 3. Important Character Methods

| Method | Purpose |
| --- | --- |
| `Character.isUpperCase(ch)` | Check uppercase |
| `Character.isLowerCase(ch)` | Check lowercase |
| `Character.isDigit(ch)` | Check digit |
| `Character.isLetter(ch)` | Check alphabet |
| `Character.toLowerCase(ch)` | Convert to lowercase |

## 4. Important Loop Patterns

Forward traversal:

java

```java
for(int i = 0; i < s.length(); i++) {
    char ch = s.charAt(i);
}
```

Reverse traversal:

java

```java
for(int i = s.length()-1; i >= 0; i--) {
    char ch = s.charAt(i);
}
```

Counter:

java

```java
int count = 0;
count++;
```

Create a new String:

java

```java
String s1 = "";
s1 += s.charAt(i);
```

Remember:

- `==` compares characters.
- `equals()` compares String content.
- `||` means OR.
- `&&` means AND.

# 5. Five Important String Programs

## 1. Reverse a String

Logic: Start from the last index and add each character to a new String.

java

```java

class Main {
    public static void main(String[] args) {
        String s = "Java";
        String s1 = "";

        for(int i = s.length()-1; i >= 0; i--) {
            s1 += s.charAt(i);
        }

        System.out.println(s1);
    }
}
```

Output: `avaJ`

## 2. Check Palindrome

Logic: Reverse the String and compare using `equals()`.

java

```java

class Main {
    public static void main(String[] args) {
        String s = "NooN";
        String s1 = "";

        for(int i = s.length()-1; i >= 0; i--) {
            s1 += s.charAt(i);
        }

        if(s.equals(s1)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not Palindrome");
        }
    }
}
```

Output: `Palindrome`

## 3. Count Vowels and Consonants

Logic: Check each character. If it is a vowel, increment `v`; if it is an alphabet but not a vowel, increment `c`.

java

```java

class Main {
    public static void main(String[] args) {
        String s = "Education";
        int v = 0, c = 0;

        for(int i = 0; i < s.length(); i++) {
            char ch = Character.toLowerCase(s.charAt(i));

            if(ch == 'a' || ch == 'e' || ch == 'i' ||
               ch == 'o' || ch == 'u') {
                v++;
            }
            else if(ch >= 'a' && ch <= 'z') {
                c++;
            }
        }

        System.out.println("Vowels: " + v);
        System.out.println("Consonants: " + c);
    }
}
```

Output:

text

```text
Vowels: 5
Consonants: 4
```

## 4. Count Uppercase and Lowercase

Logic: Use `Character.isUpperCase()` and `Character.isLowerCase()`.

java

```java

class Main {
    public static void main(String[] args) {
        String s = "Java PROGRAMMING";
        int upper = 0, lower = 0;

        for(int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);

            if(Character.isUpperCase(ch)) {
                upper++;
            }
            else if(Character.isLowerCase(ch)) {
                lower++;
            }
        }

        System.out.println("Uppercase: " + upper);
        System.out.println("Lowercase: " + lower);
    }
}
```

Output:

text

```text
Uppercase: 9
Lowercase: 7
```

## 5. Frequency of a Given Character

Logic: Compare each character with the target character. If they match, increment the counter.

java

```java

class Main {
    public static void main(String[] args) {
        String s = "programming";
        char target = 'g';
        int count = 0;

        for(int i = 0; i < s.length(); i++) {
            if(s.charAt(i) == target) {
                count++;
            }
        }

        System.out.println(target + " count: " + count);
    }
}


## 6. Count Digits in a String

Logic: Check each character using `Character.isDigit()`. If it is a digit, increment the counter.

java

```java

class Main {
    public static void main(String[] args) {

        String s = "Java12345";
        int count = 0;

        for(int i = 0; i < s.length(); i++) {

            char ch = s.charAt(i);

            if(Character.isDigit(ch)) {
                count++;
            }
        }

        System.out.println("Digits: " + count);
    }
}
```

Output:

text

```text
Digits: 5
```

## 7. Remove Spaces from a String

Logic: Create an empty String. Traverse the original String and add only characters that are not spaces.

java

```java

class Main {
    public static void main(String[] args) {

        String s = "Java is easy";
        String s1 = "";

        for(int i = 0; i < s.length(); i++) {

            char ch = s.charAt(i);

            if(ch != ' ') {
                s1 += ch;
            }
        }

        System.out.println(s1);
    }
}
```

Output:

text

```text
Javaiseasy
```

## 8. Print Duplicate Characters in a String

Logic: Use nested loops to compare each character with the remaining characters. Print it only once if a duplicate exists.

java

```java

class Main {
    public static void main(String[] args) {

        String s = "programming";

        for(int i = 0; i < s.length(); i++) {

            boolean found = false;

            for(int j = i + 1; j < s.length(); j++) {

                if(s.charAt(i) == s.charAt(j)) {
                    found = true;
                    break;
                }
            }

            if(found) {
                System.out.println(s.charAt(i));
            }
        }
    }
}
```

Output:

text

```text
r
g
m
```
