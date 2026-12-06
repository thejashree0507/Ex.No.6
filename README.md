# Ex.No.6 AI-Assisted Programming and Debugging
# Date : 06-12-26
# Register no: 212224240175
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

# AI Tools Required:
ChatGPT,
Google Gemini,
Python Interpreter,
C Compiler,
Java Compiler.

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.

# 1. Python Programming

### Prompt

```text
Write a Python program to calculate the average of numbers in a list.
The program should take a list of numbers as input, calculate the total and average,
and display the result clearly. Use simple and efficient code.
```

### AI-Generated Code

```python
numbers = [10, 20, 30, 40, 50]

total = sum(numbers)
average = total / len(numbers)

print("Total:", total)
print("Average:", average)
```

### Output

```text
Total: 150
Average: 30.0
```

### Complexity Analysis

* Time Complexity: `O(n)`
* Space Complexity: `O(1)`

The list is processed to calculate the sum, so the time complexity is `O(n)`.

---

# 2. C Programming

### Prompt

```text
Write a C program to find the factorial of a given number.
The program should accept a positive integer from the user and calculate
its factorial using a loop. Display the final result clearly.
```

### AI-Generated Code

```c
#include <stdio.h>

int main()
{
    int n, i;
    long fact = 1;

    printf("Enter a number: ");
    scanf("%d", &n);

    for(i = 1; i <= n; i++)
        fact = fact * i;

    printf("Factorial: %ld", fact);

    return 0;
}
```

### Output

```text
Enter a number: 5
Factorial: 120
```

### Optimization

The program uses a single loop and does not require recursion or additional arrays.

### Complexity Analysis

* Time Complexity: `O(n)`
* Space Complexity: `O(1)`

---

# 3. Java Programming

### Prompt

```text
Write a Java program to calculate the sum of even numbers in an array.
The program should traverse the array, identify even numbers,
calculate their sum, and display the result.
```

### AI-Generated Code

```java
public class EvenSum {

    public static void main(String[] args) {

        int[] numbers = {2, 5, 8, 10, 13, 20};
        int sum = 0;

        for(int n : numbers) {
            if(n % 2 == 0)
                sum += n;
        }

        System.out.println("Sum of even numbers: " + sum);
    }
}
```

### Output

```text
Sum of even numbers: 40
```

### Complexity Analysis

* Time Complexity: `O(n)`
* Space Complexity: `O(1)`

The array is traversed once and only one variable is used for storing the sum.

---

# 4. Bug Identification and Debugging

### Prompt

```text
Find the error in the following Python code.
Explain why the error occurs and provide a corrected version
that produces the expected output.
```

### Buggy Code

```python
numbers = [10, 20, 30]

for i in range(4):
    print(numbers[i])
```

### AI-Generated Analysis

The loop runs four times, but the list contains only three elements. Therefore, the program tries to access an invalid index.

### Corrected Code

```python
numbers = [10, 20, 30]

for i in range(len(numbers)):
    print(numbers[i])
```

### Output

```text
10
20
30
```

### Result

The index error was successfully identified and corrected using AI assistance.

---

# 5. Code Optimization

### Original Code

```python
numbers = [2, 4, 6, 8]

for i in range(len(numbers)):
    print(numbers[i])
```

### Prompt

```text
Optimize the following Python code to make it shorter and more readable.
Maintain the same output and avoid unnecessary operations.
```

### AI-Optimized Code

```python
numbers = [2, 4, 6, 8]

for number in numbers:
    print(number)
```

### Output

```text
2
4
6
8
```

### Analysis

The optimized version directly iterates through the list instead of using indexes. This improves readability while maintaining the same time and space complexity.

* Time Complexity: `O(n)`
* Space Complexity: `O(1)`

---

# 6. Unit Test Generation

### Prompt

```text
Generate simple unit tests for a Python function that checks whether
a number is positive, negative, or zero. Include normal and boundary cases.
```

### AI-Generated Unit Tests

```python
def check_number(n):
    if n > 0:
        return "Positive"
    elif n < 0:
        return "Negative"
    return "Zero"


assert check_number(10) == "Positive"
assert check_number(-5) == "Negative"
assert check_number(0) == "Zero"

print("All tests passed")
```

### Test Cases

| Test Case       | Input | Expected Output |
| --------------- | ----: | --------------- |
| Positive number |  `10` | Positive        |
| Negative number |  `-5` | Negative        |
| Zero            |   `0` | Zero            |

### Output

```text
All tests passed
```

### Result

The generated unit tests successfully verified positive, negative, and zero inputs.

---

# 7. Manual Coding vs AI-Assisted Coding

| Criteria            | Manual Coding | AI-Assisted Coding |
| ------------------- | ------------- | ------------------ |
| Development Time    | More          | Less               |
| Code Generation     | Manual        | AI assisted        |
| Bug Identification  | Manual        | Faster             |
| Optimization        | Manual        | AI suggestions     |
| Testing             | Manual        | Easily generated   |
| Complexity Analysis | Manual        | AI assisted        |
| Productivity        | Moderate      | High               |

AI-assisted programming helps programmers generate code faster and provides support for debugging, optimization, complexity analysis, and testing. The generated code should still be tested and verified by the programmer.

# Result

The Python, C, and Java programs were successfully generated using AI assistance. Bugs were identified and corrected, code was optimized, complexity was analyzed, and unit tests were generated successfully.

# Conclusion

The experiment demonstrates that AI tools can effectively assist programmers in code generation, debugging, optimization, and testing. AI-assisted programming reduces development time and improves productivity while human verification remains important for code correctness.



# Result: The corresponding Prompt is executed successfully.
