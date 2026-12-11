# Stack in Java – Simple Explanation of Each Part

Let's understand the Stack program step by step in very simple language.

## 1. What is Stack?

A Stack is like a pile of plates.

Linked List (Single, Doubly), Stack, Queue, Deque - VisuAlgo

[visualgo.net](<https://visualgo.net/en/list?slide=3-13&utm_source=chatgpt.com>)

- We place a new plate on top → `push()`
- We remove the top plate → `pop()`
- We see the top plate → `peek()`

LIFO = Last In, First Out

The last plate we keep is the first plate we remove.

## 2. Explanation of Java code parts

### Part 1: Creating a Stack class

java

```java
class Stack {
    int arr[];
    int top;
    int size;
}
```

Meaning:

- `class Stack` – Creates a class named Stack.
- `int arr[]` – Stores stack elements.
- `int top` – Keeps track of the top element.
- `int size` – Stores the maximum capacity of the stack.

### Part 2: Constructor

java

```java
Stack(int size) {
    this.size = size;
    arr = new int[size];
    top = -1;
}
```

Meaning:

- `Stack(int size)` – Constructor to create a stack.
- `this.size = size` – Stores the stack capacity.
- `arr = new int[size]` – Creates an array.
- `top = -1` – Means the stack is empty.

Why -1?

Because array indexing starts at 0. When the stack is empty, there is no top element.

### Part 3: Push operation

java

```java
void push(int value) {
    if (top == size - 1) {
        System.out.println("Stack Overflow!");
    } else {
        arr[++top] = value;
    }
}
```

Meaning:

- `push()` – Adds a new element.
- `if` – Checks whether the stack is full.
- `top == size - 1` – Checks the last array position.
- `arr[++top] = value` – Increases top and inserts the value.

Example:

java

```java
s.push(10);
s.push(20);
s.push(30);
```

Stack becomes:

TOP

30

20

10

### Part 4: Pop operation

java

```java
void pop() {
    if (top == -1) {
        System.out.println("Stack Underflow!");
    } else {
        System.out.println(arr[top] + " popped");
        top--;
    }
}
```

Meaning:

- `pop()` – Removes the top element.
- `top == -1` – Checks whether the stack is empty.
- `arr[top]` – Accesses the top element.
- `top--` – Decreases top by one.

Example:

Before pop: 10, 20, 30

After pop: 10, 20

30 is removed first.

### Part 5: Peek operation

java

```java
void peek() {
    if (top == -1) {
        System.out.println("Stack is Empty");
    } else {
        System.out.println("Top element: " + arr[top]);
    }
}
```

Meaning:

- `peek()` – Displays the top element.
- `arr[top]` – Gets the top value.
- It does not remove the element.

Example: If stack contains 10, 20, 30, peek displays 30.

### Part 6: isEmpty operation

java

```java
boolean isEmpty() {
    return top == -1;
}
```

Meaning:

- Checks whether the stack is empty.
- If `top == -1`, returns `true`.
- Otherwise, returns `false`.

### Part 7: Display operation

java

```java
void display() {
    if (isEmpty()) {
        System.out.println("Stack is Empty");
    } else {
        for (int i = top; i >= 0; i--) {
            System.out.println(arr[i]);
        }
    }
}
```

Meaning:

- `display()` – Shows all stack elements.
- `isEmpty()` – Checks whether the stack is empty.
- `int i = top` – Starts from the top.
- `i >= 0` – Continues until the first element.
- `i--` – Moves down one position.

### Part 8: Main method

java

```java
public class Main {
    public static void main(String[] args) {

        Stack s = new Stack(5);

        s.push(10);
        s.push(20);
        s.push(30);

        s.display();

        s.peek();

        s.pop();

        s.display();
    }
}
```

Meaning:

- `public class Main` – Main class of the program.
- `main()` – Program execution starts here.
- `Stack s = new Stack(5)` – Creates a stack with capacity 5.
- `s.push(10)` – Inserts 10.
- `s.display()` – Displays elements.
- `s.peek()` – Displays top element.
- `s.pop()` – Removes top element.
  ## stack using array

  
class Stack {

    int arr[];
    int top;
    int size;

    // Constructor
    Stack(int size) {
        this.size = size;
        arr = new int[size];
        top = -1;
    }

    // Push operation
    void push(int value) {
        if (top == size - 1) {
            System.out.println("Stack Overflow!");
        } else {
            arr[++top] = value;
            System.out.println(value + " pushed");
        }
    }

    // Pop operation
    void pop() {
        if (top == -1) {
            System.out.println("Stack Underflow!");
        } else {
            System.out.println(arr[top] + " popped");
            top--;
        }
    }

    // Peek operation
    void peek() {
        if (top == -1) {
            System.out.println("Stack is Empty");
        } else {
            System.out.println("Top element: " + arr[top]);
        }
    }

    // Check empty
    boolean isEmpty() {
        return top == -1;
    }

    // Display operation
    void display() {
        if (isEmpty()) {
            System.out.println("Stack is Empty");
        } else {
            System.out.println("Stack elements:");

            for (int i = top; i >= 0; i--) {
                System.out.println(arr[i]);
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {

        Stack s = new Stack(5);

        // Push five elements
        s.push(10);
        s.push(20);
        s.push(30);
        s.push(40);
        s.push(50);

        // Display stack
        s.display();

        // Pop two elements
        s.pop();
        s.pop();

        // Display top without removing
        s.peek();

        // Display remaining elements
        s.display();

        // Check empty
        System.out.println("Is Empty: " + s.isEmpty());

        // Test overflow
        s.push(60);
        s.push(70);
        s.push(80);

        // Test underflow
        s.pop();
        s.pop();
        s.pop();
        s.pop();
    }
}

## 3. Important words to remember

| Java code | Simple meaning |
| --- | --- |
| `arr[]` | Stores values |
| `top` | Position of top element |
| `size` | Maximum capacity |
| `top = -1` | Empty stack |
| `push()` | Add element |
| `pop()` | Remove element |
| `peek()` | See top element |
| `isEmpty()` | Check empty |
| `top--` | Move top down |
| `++top` | Move top up |
| `void` | Does not return a value |
| `boolean` | Returns true or false |

## 4. Easy way to remember the complete program
