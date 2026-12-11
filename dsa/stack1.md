Understood. You want clean Markdown (.md-style) study notes that you can copy directly into a .md file, with proper headings, bold keywords, tables, code blocks, algorithms, and outputs — without unnecessary visual elements.

Stack Applications and Java Stack / ArrayDeque

1. Introduction to Stack

A Stack is a linear data structure that follows the LIFO (Last In, First Out) principle.

This means the element inserted last will be removed first.

Example: A pile of plates. The last plate placed on top is the first plate removed.

Basic Stack Operations

Operation | Description
push() | Inserts an element into the Stack.
pop() | Removes the top element.
peek() | Returns the top element without removing it.
isEmpty() | Checks whether the Stack is empty.
size() | Returns the number of elements.

2. Java Stack and ArrayDeque

Java provides two common ways to implement a Stack.

A. Using Stack Class

Import:

java

import java.util.Stack;

Example:

java

Stack<Integer> s = new Stack<>();

s.push(10);
s.push(20);
s.push(30);

System.out.println(s.pop());
System.out.println(s.peek());
System.out.println(s.isEmpty());

Output:

text

30
20
false

B. Using ArrayDeque

ArrayDeque is generally preferred for Stack operations in modern Java.

Example:

java

import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    public static void main(String[] args) {

        Deque<Integer> s = new ArrayDeque<>();

        s.push(10);
        s.push(20);
        s.push(30);

        System.out.println(s.pop());
        System.out.println(s.peek());
        System.out.println(s.isEmpty());
    }
}

Output:

text

30
20
false

Important Methods:

Method | Meaning
push(x) | Adds an element.
pop() | Removes the top element.
peek() | Displays the top element.
isEmpty() | Checks whether Stack is empty.
size() | Returns the Stack size.

Note: ArrayDeque does not allow null elements. Calling pop() on an empty ArrayDeque throws an exception.

3. Reverse a String Using Stack

Definition

We can reverse a String using Stack because Stack follows the LIFO principle.

The last character inserted will be removed first.

Example:

text

Input:  HELLO
Output: OLLEH

Algorithm

1. Create an empty Stack.
2. Read each character of the String.
3. Push every character into the Stack.
4. Pop characters one by one.
5. Store the popped characters in a new String.
6. Display the reversed String.

Java Program

java

import java.util.ArrayDeque;
import java.util.Deque;

public class Main {

    public static void main(String[] args) {

        String str = "HELLO";

        Deque<Character> s = new ArrayDeque<>();

        // Push characters
        for (int i = 0; i < str.length(); i++) {
            s.push(str.charAt(i));
        }

        // Reverse the String
        StringBuilder reversed = new StringBuilder();

        while (!s.isEmpty()) {
            reversed.append(s.pop());
        }

        System.out.println("Reversed: " + reversed);
    }
}

Output:

text

Reversed: OLLEH

Time Complexity: O(n)

Space Complexity: O(n)

Remember: Push all characters and pop them to get the reversed String.

4. Check Balanced Parentheses Using Stack

Definition

Balanced parentheses means every opening bracket must have a matching closing bracket in the correct order.

Examples:

Expression | Result
(A+B) | Balanced
((A+B)) | Balanced
((A+B) | Not Balanced
(A+B)) | Not Balanced

Algorithm

1. Create an empty Stack.
2. Read the expression character by character.
3. If an opening bracket ( appears, push it into the Stack.
4. If a closing bracket ) appears:
   - Check whether the Stack is empty.
   - If empty, return false.
   - Otherwise, pop the opening bracket.
5. After checking all characters, check whether the Stack is empty.
6. If empty, parentheses are balanced. Otherwise, they are not balanced.

Java Program

java

import java.util.ArrayDeque;
import java.util.Deque;

public class Main {

    static boolean isBalanced(String str) {

        Deque<Character> s = new ArrayDeque<>();

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (ch == '(') {
                s.push(ch);
            }

            else if (ch == ')') {

                if (s.isEmpty()) {
                    return false;
                }

                s.pop();
            }
        }

        return s.isEmpty();
    }

    public static void main(String[] args) {

        String str = "(A+B)";

        if (isBalanced(str)) {
            System.out.println("Balanced");
        } else {
            System.out.println("Not Balanced");
        }
    }
}

Output:

text

Balanced

Time Complexity: O(n)

Space Complexity: O(n)

Remember:

- Opening bracket → push()
- Closing bracket → pop()
- Stack empty at the end → Balanced.

Note: This program checks only round parentheses (). To check (), {}, and [], we must also verify matching bracket types.

5. Convert Decimal to Binary Using Stack

Definition

A decimal number uses base 10, whereas a binary number uses base 2.

We use Stack to store the remainders obtained when dividing a decimal number by 2.

Example:

text

Decimal = 10
Binary  = 1010

Algorithm

1. Create an empty Stack.
2. Divide the decimal number by 2.
3. Push the remainder into the Stack.
4. Update the number using integer division by 2.
5. Repeat until the number becomes 0.
6. Pop all elements from the Stack.
7. The popped elements give the binary number.

Example: Convert 10 into Binary

Number | Division | Remainder
10 | 10 / 2 | 0
5 | 5 / 2 | 1
2 | 2 / 2 | 0
1 | 1 / 2 | 1

Pushed remainders:

text

0, 1, 0, 1

Popped remainders:

text

1, 0, 1, 0

Answer: 1010

Java Program

java

import java.util.ArrayDeque;
import java.util.Deque;

public class Main {

    static void decimalToBinary(int num) {

        if (num == 0) {
            System.out.println("Binary: 0");
            return;
        }

        Deque<Integer> s = new ArrayDeque<>();

        while (num > 0) {

            int remainder = num % 2;

            s.push(remainder);

            num = num / 2;
        }

        System.out.print("Binary: ");

        while (!s.isEmpty()) {
            System.out.print(s.pop());
        }
    }

    public static void main(String[] args) {

        decimalToBinary(10);
    }
}

Output:

text

Binary: 1010

Time Complexity: O(log n)

Space Complexity: O(log n)

Remember: Divide by 2, push remainders, and pop to get the binary number.

6. Evaluate a Postfix Expression Using Stack

Definition

A Postfix Expression is an expression in which the operator comes after the operands.

Types of Expressions

Expression Type | Example
Infix | 5 + 3
Prefix | + 5 3
Postfix | 5 3 +

Example:

text

Postfix: 5 3 +
Answer: 8

Algorithm

1. Create an empty Stack.
2. Read the expression from left to right.
3. If the character is a number, push it into the Stack.
4. If the character is an operator:
   - Pop the second operand into b.
   - Pop the first operand into a.
   - Perform the operation a operator b.
   - Push the result into the Stack.
5. At the end, the Stack contains the final answer.

Java Program

This beginner-friendly program supports single-digit non-negative numbers and four basic operators: +, -, *, /.

java

import java.util.ArrayDeque;
import java.util.Deque;

public class Main {

    static int evaluate(String exp) {

        Deque<Integer> s = new ArrayDeque<>();

        for (int i = 0; i < exp.length(); i++) {

            char ch = exp.charAt(i);

            if (ch == ' ') {
                continue;
            }

            if (Character.isDigit(ch)) {

                s.push(ch - '0');

            } else {

                int b = s.pop();
                int a = s.pop();

                int result = 0;

                switch (ch) {

                    case '+':
                        result = a + b;
                        break;

                    case '-':
                        result = a - b;
                        break;

                    case '*':
                        result = a * b;
                        break;

                    case '/':
                        result = a / b;
                        break;

                    default:
                        throw new IllegalArgumentException(
                            "Invalid operator"
                        );
                }

                s.push(result);
            }
        }

        if (s.size() != 1) {
            throw new IllegalArgumentException(
                "Invalid expression"
            );
        }

        return s.pop();
    }

    public static void main(String[] args) {

        String exp = "53+";

        System.out.println("Answer: " + evaluate(exp));
    }
}

Output:

text

Answer: 8

Another Example

Postfix Expression:

text

23*5+

Step | Operation | Stack
1 | Push 2 | 2
2 | Push 3 | 2, 3
3 | 2 × 3 | 6
4 | Push 5 | 6, 5
5 | 6 + 5 | 11

Final Answer: 11

Important Code

java

int b = s.pop();
int a = s.pop();

int result = a - b;

Important: Always pop b first and a second. Operand order matters for subtraction and division.

Time Complexity: O(n)

Space Complexity: O(n)

7. Implement a Queue Using Two Stacks

Definition

A Queue is a linear data structure that follows the FIFO (First In, First Out) principle.

A Stack follows LIFO, but a Queue follows FIFO.

Example:

text

Queue:

10 -> 20 -> 30

Dequeue = 10

Two Stacks Used

We use two Stacks:

- s1 – Used for inserting elements.
- s2 – Used for removing elements.

Algorithm

Enqueue Operation:

1. Push the new element into Stack 1.

Dequeue Operation:

1. Check whether both Stacks are empty.
2. If both are empty, Queue is empty.
3. If Stack 2 is empty, transfer all elements from Stack 1 to Stack 2.
4. Pop an element from Stack 2.
5. Return the removed element.

Java Program

java

import java.util.ArrayDeque;
import java.util.Deque;

class MyQueue {

    Deque<Integer> s1 = new ArrayDeque<>();
    Deque<Integer> s2 = new ArrayDeque<>();

    // Enqueue operation
    void enqueue(int value) {

        s1.push(value);
    }

    // Dequeue operation
    int dequeue() {

        if (s1.isEmpty() && s2.isEmpty()) {
            System.out.println("Queue is Empty");
            return -1;
        }

        if (s2.isEmpty()) {

            while (!s1.isEmpty()) {
                s2.push(s1.pop());
            }
        }

        return s2.pop();
    }

    // Peek operation
    int peek() {

        if (s1.isEmpty() && s2.isEmpty()) {
            System.out.println("Queue is Empty");
            return -1;
        }

        if (s2.isEmpty()) {

            while (!s1.isEmpty()) {
                s2.push(s1.pop());
            }
        }

        return s2.peek();
    }
}

public class Main {

    public static void main(String[] args) {

        MyQueue q = new MyQueue();

        q.enqueue(10);
        q.enqueue(20);
        q.enqueue(30);

        System.out.println("Removed: " + q.dequeue());

        System.out.println("Front: " + q.peek());

        System.out.println("Removed: " + q.dequeue());
    }
}

Output:

text

Removed: 10
Front: 20
Removed: 20

Time Complexity

Operation | Time Complexity
Enqueue | O(1)
Dequeue | Amortized O(1)
Peek | Amortized O(1)

Remember: Two Stacks together behave like a Queue because transferring elements reverses their order.

8. Time Complexity – Quick Revision

Application | Time Complexity | Space Complexity
Reverse String | O(n) | O(n)
Balanced Parentheses | O(n) | O(n)
Decimal to Binary | O(log n) | O(log n)
Postfix Evaluation | O(n) | O(n)
Queue Enqueue | O(1) | O(1)
Queue Dequeue | Amortized O(1) | O(n)
