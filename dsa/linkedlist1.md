
# Java Linked List Operations – Easy Notes

Let's learn 5 important Linked List operations with simple Java code, examples, and logic.

We will use a Singly Linked List.

## First: Node structure

Every node contains:

- `data` – stores the value.
- `next` – points to the next node.
- `head` – points to the first node.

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

Example linked list:

text

```text
head
 |
 v
10 -> 20 -> 30 -> 40 -> null
```

## 1. Insert at a Given Position

Suppose we want to insert `25` at position `3`.

Before:

text

```text
10 -> 20 -> 30 -> 40 -> null
```

After:

text

```text
10 -> 20 -> 25 -> 30 -> 40 -> null
```

Java Code:

java

```java
static Node insertAtPosition(Node head, int data, int pos) {

    Node newNode = new Node(data);

    // Insert at beginning
    if (pos == 1) {
        newNode.next = head;
        return newNode;
    }

    Node temp = head;

    // Move to previous position
    for (int i = 1; i < pos - 1 && temp != null; i++) {
        temp = temp.next;
    }

    if (temp == null) {
        System.out.println("Invalid Position");
        return head;
    }

    newNode.next = temp.next;
    temp.next = newNode;

    return head;
}
```

Easy logic:

1. Create a new node.
2. Go to the previous position.
3. Connect the new node to the next node.
4. Connect the previous node to the new node.

Remember:

java

```java
newNode.next = temp.next;
temp.next = newNode;
```

## 2. Delete First Node

Suppose:

Before:

text

```text
10 -> 20 -> 30 -> 40 -> null
```

After:

text

```text
20 -> 30 -> 40 -> null
```

Java Code:

java

```java
static Node deleteFirst(Node head) {

    if (head == null) {
        System.out.println("List is Empty");
        return null;
    }

    head = head.next;

    return head;
}
```

Easy logic:

1. Check whether the list is empty.
2. Move head to the next node.
3. First node is removed from the list.

Important:

java

```java
head = head.next;
```

## 3. Delete Last Node

Before:

text

```text
10 -> 20 -> 30 -> 40 -> null
```

After:

text

```text
10 -> 20 -> 30 -> null
```

Java Code:

java

```java
static Node deleteLast(Node head) {

    if (head == null) {
        return null;
    }

    // Only one node
    if (head.next == null) {
        return null;
    }

    Node temp = head;

    while (temp.next.next != null) {
        temp = temp.next;
    }

    temp.next = null;

    return head;
}
```

Easy logic:

1. Check if the list is empty.
2. If only one node exists, return null.
3. Traverse until the second-last node.
4. Make its `next = null`.

Important:

java

```java
while (temp.next.next != null)
```

This stops at the second-last node.

## 4. Reverse Linked List

This is a very important interview question.

Before:

text

```text
10 -> 20 -> 30 -> 40 -> null
```

After:

text

```text
40 -> 30 -> 20 -> 10 -> null
```

Java Code:

java

```java
static Node reverse(Node head) {

    Node prev = null;
    Node current = head;
    Node next = null;

    while (current != null) {

        next = current.next;

        current.next = prev;

        prev = current;

        current = next;
    }

    return prev;
}
```

Easy logic:

We use three variables:

- `prev` – previous node.
- `current` – current node.
- `next` – next node.

Programming Blog & Tutorials - Unwired Learning

[unwiredlearning.com](<https://unwiredlearning.com/blog/reverse-linked-list-2?utm_source=chatgpt.com>)

Remember these four important lines:

java

```java
next = current.next;

current.next = prev;

prev = current;

current = next;
```

Understand this order carefully. First save the next node, then reverse the link, then move forward.

Finally:

java

```java
return prev;
```

Because `prev` becomes the new head.

## 5. Find Middle Node

Suppose:

text

```text
10 -> 20 -> 30 -> 40 -> 50 -> null
```

Middle node = `30`.

We use two pointers:

- `slow` moves one step.
- `fast` moves two steps.

Java Code:

java

```java
static void findMiddle(Node head) {

    if (head == null) {
        System.out.println("List is Empty");
        return;
    }

    Node slow = head;
    Node fast = head;

    while (fast != null && fast.next != null) {

        slow = slow.next;

        fast = fast.next.next;
    }

    System.out.println("Middle Node: " + slow.data);
}
```

Easy logic:

Fast and slow pointers are a great technique to manipulate linked lists. It comes in very handy in... - Fernando 🇮🇹🇨🇭 | Rattibha

[en.rattibha.com](<https://en.rattibha.com/thread/1613198544889954305?utm_source=chatgpt.com>)

1. Start both pointers at head.
2. Slow moves one node.
3. Fast moves two nodes.
4. When fast reaches the end, slow reaches the middle.

For an even number of nodes, this code returns the second middle node.

# 6. Complete Java Program – All 5 Operations

Practice this complete program.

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

    // Insert at given position (1-based)
    static Node insertAtPosition(Node head, int data, int pos) {

        Node newNode = new Node(data);

        if (pos < 1) {
            System.out.println("Invalid Position");
            return head;
        }

        if (pos == 1) {
            newNode.next = head;
            return newNode;
        }

        Node temp = head;

        for (int i = 1; i < pos - 1 && temp != null; i++) {
            temp = temp.next;
        }

        if (temp == null) {
            System.out.println("Invalid Position");
            return head;
        }

        newNode.next = temp.next;
        temp.next = newNode;

        return head;
    }

    // Delete first node
    static Node deleteFirst(Node head) {

        if (head == null) {
            return null;
        }

        return head.next;
    }

    // Delete last node
    static Node deleteLast(Node head) {

        if (head == null || head.next == null) {
            return null;
        }

        Node temp = head;

        while (temp.next.next != null) {
            temp = temp.next;
        }

        temp.next = null;

        return head;
    }

    // Reverse linked list
    static Node reverse(Node head) {

        Node prev = null;
        Node current = head;

        while (current != null) {

            Node next = current.next;

            current.next = prev;

            prev = current;

            current = next;
        }

        return prev;
    }

    // Find middle node
    static void findMiddle(Node head) {

        if (head == null) {
            System.out.println("List is Empty");
            return;
        }

        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {

            slow = slow.next;
            fast = fast.next.next;
        }

        System.out.println("Middle: " + slow.data);
    }

    // Display linked list
    static void display(Node head) {

        Node temp = head;

        while (temp != null) {

            System.out.print(temp.data + " -> ");

            temp = temp.next;
        }

        System.out.println("null");
    }

    public static void main(String[] args) {

        Node head = new Node(10);
        head.next = new Node(20);
        head.next.next = new Node(30);
        head.next.next.next = new Node(40);
        head.next.next.next.next = new Node(50);

        System.out.println("Original List:");
        display(head);

        head = insertAtPosition(head, 25, 3);

        System.out.println("After Insertion:");
        display(head);

        head = deleteFirst(head);

        System.out.println("After Delete First:");
        display(head);

        head = deleteLast(head);

        System.out.println("After Delete Last:");
        display(head);

        findMiddle(head);

        head = reverse(head);

        System.out.println("After Reverse:");
        display(head);
    }
}
```

Expected Output:

text

```text
Original List:
10 -> 20 -> 30 -> 40 -> 50 -> null

After Insertion:
10 -> 20 -> 25 -> 30 -> 40 -> 50 -> null

After Delete First:
20 -> 25 -> 30 -> 40 -> 50 -> null

After Delete Last:
20 -> 25 -> 30 -> 40 -> null

Middle: 30

After Reverse:
40 -> 30 -> 25 -> 20 -> null
``
