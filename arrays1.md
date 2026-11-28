-

## 1️⃣ Method to **create an array**

```java
static int[] createArray() {
    int[] arr = {10, 20, 30, 40};
    return arr;
}
```

Usage:

```java
int[] myArray = createArray();
```

---

## 2️⃣ Method to **print an array**

```java
static void printArray(int[] arr) {
    for (int i = 0; i < arr.length; i++) {
        System.out.print(arr[i] + " ");
    }
    System.out.println();
}
```


# Array Basics in Java – Simple Notes

## 1. Array Basics

- Declaration: Creating an array variable.
  java
  ```java
  int[] arr;
  ```
- Initialization: Assigning values to an array.
  java
  ```java
  int[] arr = {1, 2, 3, 4, 5};
  ```
- Indexing: Accessing array elements using index numbers. Index starts from `0`.
  java
  ```java
  System.out.println(arr[0]); // 1
  ```
- Length: Finding the number of elements.
  java
  ```java
  arr.length
  ```
- Traversal: Accessing all elements using a loop.
  java
  ```java
  for(int i=0; i<arr.length; i++) {
      System.out.println(arr[i]);
  }
  ```

## 2. Important Array Programs

### 1. Print all array elements

java

```java
int[] arr = {1,2,3,4,5};

for(int i=0; i<arr.length; i++) {
    System.out.println(arr[i]);
}
```

### 2. Find Sum and Average

java

```java
int sum = 0;

for(int i=0; i<arr.length; i++) {
    sum = sum + arr[i];
}

double avg = (double)sum / arr.length;

System.out.println("Sum: " + sum);
System.out.println("Average: " + avg);
```

### 3. Find Maximum and Minimum

java

```java
int max = arr[0];
int min = arr[0];

for(int i=1; i<arr.length; i++) {
    if(arr[i] > max)
        max = arr[i];

    if(arr[i] < min)
        min = arr[i];
}

System.out.println("Maximum: " + max);
System.out.println("Minimum: " + min);
```

### 4. Count Even and Odd Elements

java

```java
int even = 0, odd = 0;

for(int i=0; i<arr.length; i++) {
    if(arr[i] % 2 == 0)
        even++;
    else
        odd++;
}

System.out.println("Even: " + even);
System.out.println("Odd: " + odd);
```

### 5. Reverse an Array

Your code uses the two-pointer method to reverse an array.

java

```java
int[] arr = {1,2,3,4,5};

int start = 0;
int end = arr.length - 1;

while(start < end) {
    int temp = arr[start];
    arr[start] = arr[end];
    arr[end] = temp;

    start++;
    end--;
}

for(int i=0; i<arr.length; i++) {
    System.out.println(arr[i]);
}
```

Output:

text

```text
5
4
3
2
1


# 1. Insertion (Adding a number)

Meaning: Insertion means adding a new number into an array at a particular position.

Suppose we have:

java

```java
int[] arr = {10, 20, 30, 40, 50};
```

Now we want to insert `25` between `20` and `30`.

Step 1: Before insertion

10

20

30

40

50

Step 2: Move 50, 40 and 30 one position to the right.

Why? Because we need an empty place for 25.

Step 3: Put 25 in index 2.

10

20

25

30

40

50

Java code:

java

```java
int[] arr = new int[6];

arr[0] = 10;
arr[1] = 20;
arr[2] = 30;
arr[3] = 40;
arr[4] = 50;

int position = 2;
int value = 25;

for (int i = 4; i >= position; i--) {
    arr[i + 1] = arr[i];
}

arr[position] = value;
```

Remember: Insertion = Shift right + Add new value.

# 2. Deletion (Removing a number)

Meaning: Deletion means removing a number from an array.

Suppose we have:

java

```java
int[] arr = {10, 20, 30, 40, 50};
```

We want to delete `30`.

Step 1: Before deletion

10

20

30

40

50

Step 2: Remove 30 and move the remaining numbers to the left.

- 40 moves into 30's position.
- 50 moves into 40's position.

Step 3: Result

10

20

40

50

Java code:

java

```java
int[] arr = {10, 20, 30, 40, 50};

int size = 5;
int position = 2;

for (int i = position; i < size - 1; i++) {
    arr[i] = arr[i + 1];
}

size--;
```

Remember: Deletion = Remove value + Shift left.

Note: The actual array still has 5 spaces, but we consider only 4 elements after deletion.

# 3. Updating (Changing a number)

Meaning: Updating means changing an old value into a new value.

Suppose:

java

```java
int[] arr = {10, 20, 30, 40, 50};
```

```java
int[] arr = {10, 20, 30, 40, 50};

arr[2] = 100;
```

That's it\! No loop and no shifting are required.

Remember: Updating = Replace old value with new value.

# 4. Copying (Making a duplicate array)

Meaning: Copying means taking all the values from one array and putting them into another array.



```java
int[] arr1 = {10, 20, 30, 40, 50};

int[] arr2 = new int[arr1.length];

for (int i = 0; i < arr1.length; i++) {
    arr2[i] = arr1[i];
}
```



One simple trick to remember:

- Insertion → Shift right.
- Deletion → Shift left.
- Updating → Replace.
- Copying → Duplicate.

## 6️⃣ Method to **search an element**

```java
static int search(int[] arr, int key) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == key) {
            return i;
        }
    }
    return -1;
}
```

Usage:

```java
int index = search(myArray, 30);
```

---

## 7️⃣ Method to **find sum**

```java
static int sum(int[] arr) {
    int total = 0;
    for (int i = 0; i < arr.length; i++) {
        total += arr[i];
    }
    return total;
}
```

---

## 8️⃣ Method to **find maximum**

```java
static int max(int[] arr) {
    int max = arr[0];
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    return max;
}
```

---

## 9️⃣ Method to **reverse an array**

```java
static void reverse(int[] arr) {
    int start = 0;
    int end = arr.length - 1;

    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;

        start++;
        end--;
    }
}
```

---

## 🔟 Method to **sort an array** (basic)

```java
static void sort(int[] arr) {
    for (int i = 0; i < arr.length - 1; i++) {
        for (int j = i + 1; j < arr.length; j++) {
            if (arr[i] > arr[j]) {
                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }
    }
}
```

---

## 1️⃣1️⃣ Full program example (REAL USE)

```java
public class Main {

    static void printArray(int[] arr) {
        for (int x : arr) {
            System.out.print(x + " ");
        }
        System.out.println();
    }

    public static void main(String[] args) {

        int[] arr = {10, 20, 30};

        printArray(arr);

        arr = insertElement(arr, 40);
        printArray(arr);

        reverse(arr);
        printArray(arr);
    }
}

