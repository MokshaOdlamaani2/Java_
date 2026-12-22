```markdown
# Data Structures in Java (Copy-Paste Notes)

## 1. Linked List in Java

A **Linked List** stores data in nodes. Each node contains:
- **data** – stores the value.
- **next** – stores the reference (address) of the next node.

### Java Code

```java
class LinkedList {
    Node head;

    class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
            next = null;
        }
    }

    // Insert at end
    void insert(int data) {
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

    // Display
    void display() {
        Node temp = head;

        while (temp != null) {
            System.out.print(temp.data + " -> ");
            temp = temp.next;
        }

        System.out.println("NULL");
    }

    public static void main(String[] args) {
        LinkedList list = new LinkedList();

        list.insert(10);
        list.insert(20);
        list.insert(30);

        list.display();
    }
}

```

### Output

```text
10 -> 20 -> 30 -> NULL

```

> **Remember:** Linked List = Node + Data + Next.

---

## 2. Stack in Java

A **Stack** follows **LIFO** (Last In, First Out).

* **Example:** A stack of plates. The last plate placed is the first one removed.

### Java Code (Using Array)

```java
class Stack {
    int stack[] = new int[5];
    int top = -1;

    // Push
    void push(int value) {
        if (top == 4) {
            System.out.println("Stack Overflow");
        } else {
            top++;
            stack[top] = value;
        }
    }

    // Pop
    void pop() {
        if (top == -1) {
            System.out.println("Stack Underflow");
        } else {
            System.out.println("Deleted: " + stack[top]);
            top--;
        }
    }

    // Display
    void display() {
        for (int i = top; i >= 0; i--) {
            System.out.println(stack[i]);
        }
    }

    public static void main(String[] args) {
        Stack s = new Stack();

        s.push(10);
        s.push(20);
        s.push(30);

        s.display();
        s.pop();
    }
}

```

### Output

```text
30
20
10
Deleted: 30

```

> **Remember these three things:**
> * **Push** = Insert
> * **Pop** = Delete
> * **Peek** = Top element
> 
> 

---

## 3. Queue in Java

A **Queue** follows **FIFO** (First In, First Out).

* **Example:** People standing in a line. The first person entering the line leaves first.

### Java Code (Using Array)

```java
class Queue {
    int queue[] = new int[5];
    int front = 0;
    int rear = -1;

    // Enqueue
    void enqueue(int value) {
        if (rear == 4) {
            System.out.println("Queue is Full");
        } else {
            rear++;
            queue[rear] = value;
        }
    }

    // Dequeue
    void dequeue() {
        if (front > rear) {
            System.out.println("Queue is Empty");
        } else {
            System.out.println("Deleted: " + queue[front]);
            front++;
        }
    }

    // Display
    void display() {
        for (int i = front; i <= rear; i++) {
            System.out.println(queue[i]);
        }
    }

    public static void main(String[] args) {
        Queue q = new Queue();

        q.enqueue(10);
        q.enqueue(20);
        q.enqueue(30);

        q.display();
        q.dequeue();
    }
}

```

### Output

```text
10
20
30
Deleted: 10

```

```

```
