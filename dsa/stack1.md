# Stack Applications and Java Stack / ArrayDeque

## 1. Introduction to Stack

A **Stack** is a linear data structure that follows the **LIFO (Last In, First Out)** principle. The element inserted last is removed first.

- **Example:** A pile of plates. The last plate placed on top is the first plate removed.

### Basic Stack Operations

| Operation | Description |
| :--- | :--- |
| `push()` | Inserts an element into the Stack. |
| `pop()` | Removes the top element. |
| `peek()` | Returns the top element without removing it. |
| `isEmpty()` | Checks whether the Stack is empty. |
| `size()` | Returns the number of elements. |

---

## 2. Java Stack and ArrayDeque

Java provides two common ways to implement a Stack.

### A. Using `Stack` Class

```java
import java.util.Stack;

public class Main {
    public static void main(String[] args) {
        Stack<Integer> s = new Stack<>();

        s.push(10);
        s.push(20);
        s.push(30);

        System.out.println(s.pop());
        System.out.println(s.peek());
        System.out.println(s.isEmpty());
    }
}
