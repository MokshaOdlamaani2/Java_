Stack Applications and Java Stack / ArrayDeque – Easy Notes

Let's learn all 5 important Stack applications in Java with simple explanations, step-by-step logic, code, and expected output.

We will use Stack (LIFO) and Java's ArrayDeque wherever appropriate.

1. First: What is Java Stack / ArrayDeque?

Java provides built-in classes to implement a Stack.

Two commonly used options:

- Stack – Traditional Java Stack class.
- ArrayDeque – Modern and generally preferred for stack operations.

Using Stack class

java

import java.util.Stack;

Stack<Integer> s = new Stack<>();

s.push(10);
s.push(20);
s.push(30);

System.out.println(s.pop());
System.out.println(s.peek());

Output:

text

30
20

Using ArrayDeque

java

import java.util.ArrayDeque;
import java.util.Deque;

Deque<Integer> s = new ArrayDeque<>();

s.push(10);
s.push(20);
s.push(30);

System.out.println(s.pop());
System.out.println(s.peek());

Output:

text

30
20

Remember:

Operation | Java method
Push | push()
Pop | pop()
Peek | peek()
Check empty | isEmpty()
Size | size()

2. Reverse a String Using Stack

Question: Reverse a string using Stack.

Example:

text

Input:  HELLO
Output: OLLEH

Logic

1. Create a Stack.
2. Insert every character into the Stack.
3. Remove characters one by one using pop().
4. The resulting string will be reversed.

Stack Data Structure - Operations, Applications, Implementation

masaischool.com (https://www.masaischool.com/blog/stack-data-structure-explained-with-examples/?utm_source=chatgpt.com)

Java Code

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

        // Pop characters
        String reversed = "";

        while (!s.isEmpty()) {
            reversed += s.pop();
        }

        System.out.println("Reversed String: " + reversed);
    }
}


Output:

text

Reversed String: OLLEH

Remember: Stack reverses the order because it follows LIFO.

3. Check Balanced Parentheses

Question: Check whether parentheses are balanced using Stack.

Examples:

text

Input:  (A+B)
Output: Balanced

Input:  ((A+B)
Output: Not Balanced

Input:  (A+B))
Output: Not Balanced

Logic

1. Create an empty Stack.
2. When you find an opening bracket (, push it.
3. When you find a closing bracket ), pop an opening bracket.
4. If a closing bracket appears when the Stack is empty, it is not balanced.
5. At the end, if Stack is empty, parentheses are balanced.

Complete DSA Series Part 7: Stack - Wasil Zafar

wasilzafar.com (https://www.wasilzafar.com/pages/series/data-structures/dsa-stack-applications.html?utm_source=chatgpt.com)

Java Code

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

Important: This program checks round parentheses only. For (), {}, and [], you need a slightly extended version that checks matching bracket types.

4. Convert Decimal to Binary Using Stack

Question: Convert a decimal number into binary using Stack.

Example:

text

Decimal: 10
Binary:  1010

Logic

To convert decimal to binary:

1. Divide the number by 2.
2. Push the remainder into Stack.
3. Continue dividing until the number becomes 0.
4. Pop all remainders.
5. The popped values give the binary number.

Number Systems: Binary, Octal, Hex | UPSSSC AGTA

agridots.com (https://agridots.com/courses/exam-upsssc-agta/computer-and-it/04-03-number-systems?utm_source=chatgpt.com)

Example: Convert 10 to Binary

Division | Remainder
10 / 2 | 0
5 / 2 | 1
2 / 2 | 0
1 / 2 | 1

Remainders are pushed in this order:

text

0 -> 1 -> 0 -> 1

Pop order:

text

1 -> 0 -> 1 -> 0

Answer = 1010

Java Code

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

Remember: Remainders are pushed and popped in reverse order to obtain the correct binary number.

5. Evaluate a Postfix Expression

Question: Evaluate a postfix expression using Stack.

First understand the difference:

- Infix: 5 + 3
- Postfix: 5 3 +

In postfix expressions, the operator comes after the operands.

Example

text

Postfix: 5 3 +
Answer: 8

Logic

1. Create an empty Stack.
2. Read the expression from left to right.
3. If the character is a number, push it.
4. If it is an operator:
   - Pop the second operand.
   - Pop the first operand.
   - Perform the operation.
   - Push the result.
5. At the end, the Stack contains the answer.

Reverse Polish Notation Mathematics Mathematical Logic Mathematical Notation PNG

favpng.com (https://favpng.com/png_view/mathematics-reverse-polish-notation-mathematics-mathematical-logic-mathematical-notation-png/uSUFgRkV?utm_source=chatgpt.com)

Java Code

This beginner-friendly version supports single-digit non-negative numbers and the four basic operators.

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
                }

                s.push(result);
            }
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

Another example

text

Postfix: 23*5+

Step-by-step:

Step | Operation | Stack
1 | Push 2 | 2
2 | Push 3 | 2, 3
3 | 2 × 3 | 6
4 | Push 5 | 6, 5
5 | 6 + 5 | 11

Final answer = 11.

Important: For subtraction and division, operand order matters:

java

int b = s.pop();
int a = s.pop();

int result = a - b;

Do not reverse a and b.

6. Implement a Queue Using Two Stacks

Question: Implement a Queue using two Stacks.

First understand:

- Stack follows LIFO.
- Queue follows FIFO (First In, First Out).

Example:

text

Queue:

10 -> 20 -> 30

Remove first = 10

We use two Stacks:

- s1 – Used for inserting elements.
- s2 – Used for removing elements.

Queue Using Two Stacks Leetcode - Hướng dẫn chi tiết và phân tích chuyên sâu

xaydungso.vn (https://xaydungso.vn/blog5/queue-using-two-stacks-leetcode-vi-cb.html?utm_source=chatgpt.com)

Logic

Insert (Enqueue):

1. Push the element into Stack 1.

Remove (Dequeue):

1. If Stack 2 is empty, move all elements from Stack 1 to Stack 2.
2. Pop the top element from Stack 2.
3. This gives FIFO order.

Java Code

java


import java.util.ArrayDeque;
import java.util.Deque;

class MyQueue {

    Deque<Integer> s1 = new ArrayDeque<>();
    Deque<Integer> s2 = new ArrayDeque<>();

    // Insert element
    void enqueue(int value) {

        s1.push(value);
    }

    // Remove element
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

    // Display front element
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

Remember: Two Stacks together behave like a Queue.

7. Important Java Stack Methods

Method | Meaning
push(x) | Insert element
pop() | Remove top element
peek() | View top element
isEmpty() | Check whether empty
size() | Number of elements
contains(x) | Check whether element exists

8. Time Complexity

Application | Time Complexity
Reverse String | O(n)
Balanced Parentheses | O(n)
Decimal to Binary | O(log n)
Postfix Evaluation | O(n)
Queue Enqueue | O(1)
Queue Dequeue | Amortized O(1)

9. Final syllabus checklist

Stack Applications

All 5 covered

- [x]Reverse a String using Stack.
- [x]Check balanced parentheses.
- [x]Convert decimal to binary using Stack.
- [x]Evaluate a postfix expression.
- [x]Implement a Queue using two Stacks.
- [x]Java Stack class.
- [x]Java ArrayDeque.
- [x]Push, pop, peek and isEmpty.

My recommendation: Practise these five programs yourself. Give extra attention to balanced parentheses, postfix evaluation, and Queue using two Stacks because they test whether you understand how Stack works in real applications.
