
## 1. First Understand Queue

A Queue follows **FIFO – First In, First Out**.

Think about a line at a ticket counter:
- First person enters first.
- First person gets served first.

Remember just two things:
- `enqueue()` → Insert from **REAR**.
- `dequeue()` → Delete from **FRONT**.

---

## 2. Queue Using Array – Basic Code

First remember these three variables:

```java
int arr[] = new int[5];
int front = -1;
int rear = -1;

```

* `arr[]` → Stores elements.
* `front` → First element.
* `rear` → Last element.

---

## 3. Enqueue – Insert Element

**Easy logic:**

1. Check whether Queue is full.
2. If first element, set `front = 0`.
3. Increase `rear`.
4. Insert element.

```java
void enqueue(int data) {

    if (rear == arr.length - 1) {
        System.out.println("Queue Full");
        return;
    }

    if (front == -1) {
        front = 0;
    }

    rear++;
    arr[rear] = data;
}

```

Remember: `rear++` means move `rear` forward and insert.

---

## 4. Dequeue – Delete Element

**Easy logic:**

1. Check whether Queue is empty.
2. Store front element.
3. Move `front` forward.
4. Return deleted element.

```java
int dequeue() {

    if (front == -1) {
        System.out.println("Queue Empty");
        return -1;
    }

    int deleted = arr[front];

    if (front == rear) {
        front = rear = -1;
    } else {
        front++;
    }

    return deleted;
}

```

Remember: `front++` means delete from the front by moving to the next element.

---

## 5. Peek – Get First Element

No deletion happens here.

```java
int peek() {

    if (front == -1) {
        return -1;
    }

    return arr[front];
}

```

---

## 6. Display – Print Queue Elements

```java
void display() {

    if (front == -1) {
        System.out.println("Empty");
        return;
    }

    for (int i = front; i <= rear; i++) {
        System.out.print(arr[i] + " ");
    }
}

```

---

## 7. Complete Queue Program – Practice This First

This is the most important program. Try writing it without looking.

```java
class Queue {

    int arr[] = new int[5];
    int front = -1;
    int rear = -1;

    // Insert
    void enqueue(int data) {

        if (rear == arr.length - 1) {
            System.out.println("Queue Full");
            return;
        }

        if (front == -1) {
            front = 0;
        }

        rear++;
        arr[rear] = data;
    }

    // Delete
    int dequeue() {

        if (front == -1) {
            System.out.println("Queue Empty");
            return -1;
        }

        int deleted = arr[front];

        if (front == rear) {
            front = rear = -1;
        } else {
            front++;
        }

        return deleted;
    }

    // Front element
    int peek() {

        if (front == -1) {
            return -1;
        }

        return arr[front];
    }

    // Display
    void display() {

        if (front == -1) {
            System.out.println("Empty");
            return;
        }

        for (int i = front; i <= rear; i++) {
            System.out.print(arr[i] + " ");
        }

        System.out.println();
    }
}

public class Main {

    public static void main(String[] args) {

        Queue q = new Queue();

        q.enqueue(10);
        q.enqueue(20);
        q.enqueue(30);

        q.display();

        System.out.println("Deleted: " + q.dequeue());

        System.out.println("Front: " + q.peek());

        q.display();
    }
}

```

**Output:**

```text
10 20 30
Deleted: 10
Front: 20
20 30

```

---

## 8. Circular Queue – Easy Way to Remember

* **Problem with normal Queue:** Empty spaces cannot be reused after deletion.
* **Solution:** Circular Queue.

### Remember Only These 2 Formulas

```java
rear = (rear + 1) % size;

front = (front + 1) % size;

```

### Circular Queue Conditions

```java
// Empty
front == -1

// Full
(rear + 1) % size == front

```

### Why Use `%`?

Suppose `size = 5` and `rear = 4`.

```java
rear = (4 + 1) % 5;

// rear = 0

```

`rear` comes back to index `0`. This is called circular movement.

---

## 9. Reverse Queue Using Stack

Remember:

* Queue = **FIFO**
* Stack = **LIFO**

Stack automatically reverses the elements.

```java
import java.util.*;

class Main {

    public static void main(String[] args) {

        Queue<Integer> q = new LinkedList<>();

        Stack<Integer> s = new Stack<>();

        q.add(10);
        q.add(20);
        q.add(30);
        q.add(40);

        // Queue to Stack
        while (!q.isEmpty()) {
            s.push(q.remove());
        }

        // Stack to Queue
        while (!s.isEmpty()) {
            q.add(s.pop());
        }

        System.out.println(q);
    }
}

```

**Output:**

```text
[40, 30, 20, 10]

```

---

## 10. Important Code to Memorize

| Operation | Code to Remember |
| --- | --- |
| Insert | `rear++` |
| Store | `arr[rear] = data` |
| Delete | `front++` |
| Get first | `arr[front]` |
| Empty | `front == -1` |
| Linear full | `rear == size - 1` |
| Circular full | `(rear + 1) % size == front` |

---
