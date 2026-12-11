# Linked List in Java – Easy Explanation with Code

A Linked List is a data structure where elements are stored in separate objects called Nodes.

Each node contains two things:

1. `data` – stores the value.
2. `next` – stores the address of the next node.

## 1. Understand Node, Head and Next

Complete DSA Series Part 6: Linked Lists - Wasil Zafar

[wasilzafar.com](<https://www.wasilzafar.com/pages/series/data-structures/dsa-linked-lists-guide.html?utm_source=chatgpt.com>)

- Node: Stores data.
- head: Points to the first node.
- next: Points to the next node.
- null: Indicates the end of the linked list.

Example:

text

```text
head
 |
 v
[10 | next] -> [20 | next] -> [30 | null]
```

## 2. Create a Linked List

First, create a `Node` class.

java

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}
```

Now create a linked list:

java

```java
public class Main {
    public static void main(String[] args) {

        Node head = new Node(10);

        Node second = new Node(20);
        Node third = new Node(30);

        head.next = second;
        second.next = third;

        System.out.println(head.data);
    }
}
```

Output:

text

```text
10
```

## 3. Traversal – Print All Nodes

Traversal means visiting each node one by one.

java

```java
Node temp = head;

while (temp != null) {
    System.out.print(temp.data + " -> ");
    temp = temp.next;
}

System.out.println("null");
```

Output:

text

```text
10 -> 20 -> 30 -> null
```

Remember: `temp = temp.next` moves to the next node.

## 4. Insert at Beginning

Suppose the list is:

text

```text
10 -> 20 -> 30 -> null
```

Insert `5` at the beginning.

java

```java
Node newNode = new Node(5);

newNode.next = head;
head = newNode;
```

Result:

text

```text
5 -> 10 -> 20 -> 30 -> null
```

Logic:

1. Create a new node.
2. Connect its `next` to the current head.
3. Make the new node the head.

## 5. Insert at End

Suppose the list is:

text

```text
10 -> 20 -> 30 -> null
```

Insert `40` at the end.

java

```java
Node newNode = new Node(40);

Node temp = head;

while (temp.next != null) {
    temp = temp.next;
}

temp.next = newNode;
```

Result:

text

```text
10 -> 20 -> 30 -> 40 -> null
```

Logic:

1. Create a new node.
2. Traverse until the last node.
3. Connect the last node to the new node.

## 6. Delete a Node

Suppose we want to delete `20`.

Before:

text

```text
10 -> 20 -> 30 -> null
```

Code:

java

```java
int value = 20;

Node temp = head;

while (temp.next != null && temp.next.data != value) {
    temp = temp.next;
}

if (temp.next != null) {
    temp.next = temp.next.next;
}
```

After:

text

```text
10 -> 30 -> null
```

Logic: Skip the node that you want to delete.

6. Understanding Tail
A tail reference points to the last node of the linked list.


text
head                    tail
 |                        |
 v                        v
[10] -> [20] -> [30] -> null
head points to the first node.

tail points to the last node.

tail.next is always null.

2. Create a Linked List Using Tail

java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

public class Main {
    public static void main(String[] args) {

        Node head = new Node(10);
        Node tail = head;

        Node second = new Node(20);
        tail.next = second;
        tail = second;

        Node third = new Node(30);
        tail.next = third;
        tail = third;
    }
}
## 7. Search for a Value

Suppose we want to search for `30`.

java

```java
int value = 30;

Node temp = head;
boolean found = false;

while (temp != null) {

    if (temp.data == value) {
        found = true;
        break;
    }

    temp = temp.next;
}

if (found) {
    System.out.println("Value Found");
} else {
    System.out.println("Value Not Found");
}
```

Output:

text

```text
Value Found
```

# 8. Complete Java Program – All Operations

Practice this complete code. It includes all five operations.

java

```java

class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

public class Main {

    static Node head = null;

    // 1. Insert at Beginning
    static void insertBeginning(int data) {

        Node newNode = new Node(data);

        newNode.next = head;
        head = newNode;
    }

    // 2. Insert at End
    static void insertEnd(int data) {

        Node newNode = new Node(data);

        if (head == null) {
            head = newNode;
            return;
        }

        Node temp = head;

        while (temp.next != null) {
            temp = temp.next;
        }

        temp.next = newNode;
    }

    // 3. Delete a Node
    static void deleteNode(int value) {

        if (head == null) {
            return;
        }

        if (head.data == value) {
            head = head.next;
            return;
        }

        Node temp = head;

        while (temp.next != null &&
               temp.next.data != value) {

            temp = temp.next;
        }

        if (temp.next != null) {
            temp.next = temp.next.next;
        }
    }

    // 4. Search a Value
    static void search(int value) {

        Node temp = head;

        while (temp != null) {

            if (temp.data == value) {
                System.out.println("Found!");
                return;
            }

            temp = temp.next;
        }

        System.out.println("Not Found!");
    }

    // 5. Traversal
    static void display() {

        Node temp = head;

        while (temp != null) {
            System.out.print(temp.data + " -> ");
            temp = temp.next;
        }

        System.out.println("null");
    }

    public static void main(String[] args) {

        insertEnd(10);
        insertEnd(20);
        insertEnd(30);

        System.out.println("Original List:");
        display();

        insertBeginning(5);

        System.out.println("After Insertion at Beginning:");
        display();

        insertEnd(40);

        System.out.println("After Insertion at End:");
        display();

        deleteNode(20);

        System.out.println("After Deletion:");
        display();

        search(30);
    }
}
```

Expected Output:

text

```text
Original List:
10 -> 20 -> 30 -> null

After Insertion at Beginning:
5 -> 10 -> 20 -> 30 -> null

After Insertion at End:
5 -> 10 -> 20 -> 30 -> 40 -> null

After Deletion:
5 -> 10 -> 30 -> 40 -> null

Found!
```
