

## 1. Find the Second-Largest Element

### Question
Write a Java program to find the second-largest distinct element in an array.

### Input
```java
int[] arr = {1, 2, 3, 5, 7, 8, 3, 22, 4, 0, 76};
```

### Expected Output
```text
Second largest = 22
```

### Logic
1. Create two variables: `first` and `second`.
2. Initialize both with `Integer.MIN_VALUE`.
3. Traverse the array.
4. If the current element is greater than `first`, move `first` into `second`.
5. Update `first` with the current element.
6. Otherwise, if the current element is greater than `second` but smaller than `first`, update `second`.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 5, 7, 8, 3, 22, 4, 0, 76};

        int first = Integer.MIN_VALUE;
        int second = Integer.MIN_VALUE;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] > first) {
                second = first;
                first = arr[i];
            }
            else if (arr[i] > second && arr[i] < first) {
                second = arr[i];
            }
        }

        if (second == Integer.MIN_VALUE) {
            System.out.println("Second largest does not exist");
        } else {
            System.out.println("Second largest = " + second);
        }
    }
}
```

### ⭐ One Major Important Point
Use two variables to track the largest and second-largest distinct values. Initialize them with `Integer.MIN_VALUE` to handle negative numbers.

---

## 2. Find Duplicate Elements

### Question
Write a Java program to find duplicate elements in an array.

### Input
```java
int[] arr = {1, 2, 3, 5, 7, 2, 3, 22, 4, 0, 76};
```

### Expected Output
```text
Duplicate: 2
Duplicate: 3
```

### Logic
1. Use the outer loop to select an element.
2. Use the inner loop to compare it with the remaining elements.
3. If both elements are equal, a duplicate is found.
4. Use `break` to avoid printing the same duplicate again.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 5, 7, 2, 3, 22, 4, 0, 76};

        for (int i = 0; i < arr.length; i++) {

            for (int j = i + 1; j < arr.length; j++) {

                if (arr[i] == arr[j]) {
                    System.out.println("Duplicate: " + arr[i]);
                    break;
                }
            }
        }
    }
}
```

### ⭐ One Major Important Point
Use `j = i + 1` to compare the current element only with the elements that come after it. This avoids unnecessary comparisons.

---

## 3. Count Frequency of Each Element

### Question
Write a Java program to count how many times each element appears in an array.

### Input
```java
int[] arr = {1, 2, 3, 2, 3, 2, 5};
```

### Expected Output
```text
1 = 1
2 = 3
3 = 2
5 = 1
```

### Logic
1. Select an element using the outer loop.
2. Check whether the element was already counted using `visited`.
3. If already counted, skip it using `continue`.
4. Otherwise, initialize `count = 0`.
5. Traverse the complete array.
6. Whenever a matching element is found, increment `count`.
7. Print the element and its frequency.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 2, 3, 2, 5};

        for (int i = 0; i < arr.length; i++) {

            boolean visited = false;

            for (int k = 0; k < i; k++) {
                if (arr[i] == arr[k]) {
                    visited = true;
                    break;
                }
            }

            if (visited) {
                continue;
            }

            int count = 0;

            for (int j = 0; j < arr.length; j++) {

                if (arr[i] == arr[j]) {
                    count++;
                }
            }

            System.out.println(arr[i] + " = " + count);
        }
    }
}
```

### ⭐ One Major Important Point
`count++` increases frequency, while `visited` prevents printing the frequency of the same element multiple times.

---

## 4. Find Missing Number from 1 to N

### Question
Write a Java program to find the missing number from a sequence of numbers between 1 and N.

### Input
```java
int[] arr = {1, 2, 3, 5, 6};
int n = 6;
```

### Expected Output
```text
Missing number = 4
```

### Logic
1. Calculate the expected sum using the formula N * (N + 1) / 2.
2. Calculate the actual sum of the array elements.
3. Subtract actual sum from expected sum.
4. The result is the missing number.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 5, 6};

        int n = 6;

        int expectedSum = n * (n + 1) / 2;

        int actualSum = 0;

        for (int i = 0; i < arr.length; i++) {
            actualSum = actualSum + arr[i];
        }

        int missing = expectedSum - actualSum;

        System.out.println("Missing number = " + missing);
    }
}
```

### ⭐ One Major Important Point
Expected Sum - Actual Sum = Missing Number.

This method assumes exactly one missing number, no duplicates, and all other numbers belong to the range 1 to N.

---

## 5. Move All Zeros to the End

### Question
Write a Java program to move all zeros to the end of an array without changing the order of non-zero elements.

### Input
```java
int[] arr = {0, 1, 0, 3, 12};
```

### Expected Output
```text
1 3 12 0 0
```

### Logic
1. Create an `index` variable initialized to 0.
2. Traverse the array.
3. If an element is not zero, place it at `arr[index]`.
4. Increment index.
5. After moving all non-zero elements, fill the remaining positions with zeros.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {0, 1, 0, 3, 12};

        int index = 0;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] != 0) {
                arr[index] = arr[i];
                index++;
            }
        }

        while (index < arr.length) {
            arr[index] = 0;
            index++;
        }

        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

### ⭐ One Major Important Point
The `index` variable tracks where the next non-zero element should be placed.

---

## 6. Search an Element – Linear Search

### Question
Write a Java program to search for a particular element in an array.

### Input
```java
int[] arr = {10, 20, 30, 40, 50};
int key = 30;
```

### Expected Output
```text
Element found at index 2
```

### Logic
1. Store the element to be searched in `key`.
2. Traverse the array using a loop.
3. Compare each element with `key`.
4. If they match, print the index.
5. Set `found = true` and stop the loop.
6. If no match is found, print element not found.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int key = 30;

        boolean found = false;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] == key) {

                System.out.println("Element found at index " + i);

                found = true;
                break;
            }
        }

        if (!found) {
            System.out.println("Element not found");
        }
    }
}
```

### ⭐ One Major Important Point
Linear Search checks elements one by one. Its time complexity is O(n).

---

## 7. Reverse an Array

### Question
Write a Java program to reverse an array without creating another array.

### Input
```java
int[] arr = {10, 20, 30, 40, 50};
```

### Expected Output
```text
50 40 30 20 10
```

### Logic
1. Create two variables: `start` and `end`.
2. Initialize `start = 0`.
3. Initialize `end = arr.length - 1`.
4. Swap the elements at start and end.
5. Increment start and decrement end.
6. Repeat until start becomes greater than or equal to end.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int start = 0;
        int end = arr.length - 1;

        while (start < end) {

            int temp = arr[start];

            arr[start] = arr[end];

            arr[end] = temp;

            start++;
            end--;
        }

        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

### ⭐ One Major Important Point
Use two pointers and a temporary variable to swap elements. This technique is called the Two Pointer Approach.

---

## 8. Count Even and Odd Numbers

### Question
Write a Java program to count the number of even and odd elements in an array.

### Input
```java
int[] arr = {1, 2, 3, 4, 5, 6, 8};
```

### Expected Output
```text
Even count = 4
Odd count = 3
```

### Logic
1. Initialize `even = 0` and `odd = 0`.
2. Traverse the array.
3. If the element divided by 2 gives remainder 0, increment even.
4. Otherwise, increment odd.
5. Print both counts.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5, 6, 8};

        int even = 0;
        int odd = 0;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] % 2 == 0) {
                even++;
            }
            else {
                odd++;
            }
        }

        System.out.println("Even count = " + even);
        System.out.println("Odd count = " + odd);
    }
}
```

### ⭐ One Major Important Point
The modulus operator `%` returns the remainder. If `number % 2 == 0`, the number is even.

---

## 9. Check Whether an Array Is Sorted

### Question
Write a Java program to check whether an array is sorted in ascending order.

### Input
```java
int[] arr = {10, 20, 30, 40, 50};
```

### Expected Output
```text
Array is sorted
```

### Logic
1. Initialize `sorted = true`.
2. Traverse the array until the second-last element.
3. Compare the current element with the next element.
4. If the current element is greater than the next element, set sorted to false.
5. Stop checking using `break`.
6. Print the result.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        boolean sorted = true;

        for (int i = 0; i < arr.length - 1; i++) {

            if (arr[i] > arr[i + 1]) {

                sorted = false;
                break;
            }
        }

        if (sorted) {
            System.out.println("Array is sorted");
        }
        else {
            System.out.println("Array is not sorted");
        }
    }
}
```

### ⭐ One Major Important Point
Use `arr[i] > arr[i + 1]` to detect whether ascending order is violated. Use `arr.length - 1` because you access the next element.

---

## 10. Find Pairs Whose Sum Equals a Target

### Question
Write a Java program to find all pairs of elements whose sum equals a given target.

### Input
```java
int[] arr = {2, 7, 11, 15, 3, 6};
int target = 9;
```

### Expected Output
```text
2 + 7 = 9
3 + 6 = 9
```

### Logic
1. Use an outer loop to select the first element.
2. Use an inner loop to select the second element.
3. Add both elements.
4. Check whether their sum equals the target.
5. If the condition is true, print the pair.

### Java Code
```java
class Main {
    public static void main(String[] args) {

        int[] arr = {2, 7, 11, 15, 3, 6};

        int target = 9;

        for (int i = 0; i < arr.length; i++) {

            for (int j = i + 1; j < arr.length; j++) {

                if (arr[i] + arr[j] == target) {

                    System.out.println(
                        arr[i] + " + " + arr[j] + " = " + target
                    );
                }
            }
        }
    }
}
```

### ⭐ One Major Important Point
Nested loops are used to compare two different elements. `j = i + 1` prevents comparing the same element with itself and avoids checking pairs twice.

---
