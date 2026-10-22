## Learning Outcomes

By the end of this chapter, you should be able to:

- Explain what C is and where it is used.
- Describe the stages involved in building and running a C program.
- Identify the main parts of a C program.
- Use comments, identifiers, variables, constants and basic data types.
- Display output using `printf()`.
- Read simple input using `scanf()`.
- Compile, run and correct basic C programs in VS Code.

## 1. Introduction to C

C is a general-purpose, procedural programming language developed by Dennis Ritchie at Bell Labs in the early 1970s.

C is commonly used to develop:

- Operating-system components and system utilities
- Embedded software and microcontroller programs
- Device drivers
- Compilers and interpreters
- Performance-sensitive applications

### 1.1 How a C program runs

A C program normally passes through these stages:

1. **Write source code:** Create a file such as `hello.c`.
2. **Compile:** The compiler checks and translates the source code.
3. **Link:** The linker combines the object code with required libraries and other program components.
4. **Execute:** The operating system runs the resulting executable.

### 1.2 Compile and run with GCC

Save your program as `hello.c`.

On Windows, in a VS Code terminal:

```powershell
gcc hello.c -o hello.exe
.\hello.exe
```

On Linux or macOS:

```bash
gcc hello.c -o hello
./hello
```

If the compiler reports an error, read the message and check the relevant line of code. The reported line is a useful starting point, although the actual mistake may be on an earlier line.

## 2. Structure of a C Program

Study this program:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

### 2.1 Explanation

| Program element | Purpose |
|---|---|
| `#include <stdio.h>` | Provides declarations for standard input/output functions such as `printf()` and `scanf()`. |
| `int main(void)` | Defines the program's entry-point function in a hosted C program. |
| `{` | Begins the function body. |
| `printf()` | Writes formatted output to the standard output stream. |
| `\n` | Adds a newline to the output. |
| `return 0;` | Indicates successful completion to the host environment. |
| `}` | Ends the function body. |

### 2.2 Statements and semicolons

Most simple C statements end with a semicolon (`;`).

Correct:

```c
printf("Welcome to C");
```

Incorrect:

```c
printf("Welcome to C")
```

The second example is missing a semicolon.

### 2.3 Comments

Comments explain the program to people reading the code. They are not executed as instructions.

**Single-line comment:**

```c
// Display a welcome message
```

**Multi-line comment:**

```c
/*
Program: Student details
Purpose: Display basic student information
*/
```

## 3. Identifiers, Keywords, Variables and Constants

### 3.1 Identifiers

An identifier is a name given to a program element, such as a variable or function.

Valid identifiers:

```c
studentAge
total_marks
number1
```

Invalid identifiers:

```c
2number       // Starts with a digit
total marks   // Contains a space
float         // Reserved keyword
```

Identifier rules:

1. An identifier cannot begin with a digit.
2. It can contain letters, digits and underscores.
3. It cannot contain spaces.
4. C is case-sensitive: `total` and `Total` are different names.
5. A reserved keyword such as `int` cannot be used as an identifier.

### 3.2 Keywords

Keywords have predefined meanings in C. Examples include:

```c
int
char
float
double
if
else
return
while
for
```

Do not use these words as variable names.

### 3.3 Variables

A variable is a named object used to store a value.

**Declaration:**

```c
int age;
```

**Initialization:**

```c
int age = 18;
```

**Updating a value:**

```c
age = 19;
```

Example program:

```c
#include <stdio.h>

int main(void)
{
    int age = 18;

    printf("Age: %d\n", age);

    age = 19;

    printf("Updated age: %d\n", age);

    return 0;
}
```

Expected output:

```text
Age: 18
Updated age: 19
```

### 3.4 Constants

A constant is a value that the program is intended not to change. You can use `const` to make an object non-modifiable through that identifier.

```c
const float PI = 3.14159f;
float radius = 5.0f;
float area = PI * radius * radius;
```

The program can use `PI` in calculations, but it should not assign a new value to it.

## 4. Basic Data Types

| Data type | Typical purpose | Example |
|---|---|---|
| `char` | Stores a character value | `'A'` |
| `int` | Stores an integer value | `25` |
| `float` | Stores a floating-point value | `85.5f` |
| `double` | Stores a floating-point value with greater precision than `float` | `85.5678` |
| `void` | Represents no value or no parameters in certain declarations | `int main(void)` |

The exact sizes and ranges of data types depend on the compiler and target platform.

### 4.1 Example using different data types

```c
#include <stdio.h>

int main(void)
{
    int marks = 95;
    float average = 87.5f;
    char grade = 'A';
    double measurement = 123.4567;

    printf("Marks: %d\n", marks);
    printf("Average: %.1f\n", average);
    printf("Grade: %c\n", grade);
    printf("Measurement: %.4f\n", measurement);

    return 0;
}
```

Expected output:

```text
Marks: 95
Average: 87.5
Grade: A
Measurement: 123.4567
```

## 5. Input and Output

### 5.1 The `printf()` function

Use `printf()` to display text and values.

```c
int age = 18;
printf("Age = %d\n", age);
```

The format specifier `%d` tells `printf()` to display an integer value.

### 5.2 Common format specifiers

| Format specifier | Common use with `printf()` | Matching `scanf()` input type |
|---|---|---|
| `%d` | `int` | `int *` |
| `%c` | Character | `char *` |
| `%f` | Floating-point value | `float *` |
| `%f` or `%lf` | `double` | Use `%lf` for `double *` |
| `%s` | Null-terminated character string | Character array, with a width limit recommended |

For `printf()`, a `float` argument is promoted to `double`, so `%f` is used to print both `float` and `double` values. In `scanf()`, `%f` expects a pointer to `float`, while `%lf` expects a pointer to `double`.

### 5.3 The `scanf()` function

Use `scanf()` to read formatted input. For most ordinary variables, pass their addresses using the `&` operator.

```c
#include <stdio.h>

int main(void)
{
    int age;

    printf("Enter your age: ");
    if (scanf("%d", &age) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("Your age is %d\n", age);

    return 0;
}
```

The expression `&age` supplies the address where `scanf()` should store the entered integer. Checking the return value helps detect input that could not be read as expected.

## 6. Practical Programs

### Program 1: Display personal details

**Task:** Display your name, course and college.

```c
#include <stdio.h>

int main(void)
{
    printf("Name: Arun\n");
    printf("Course: B.Sc. Computer Science\n");
    printf("College: ABC College\n");

    return 0;
}
```

Replace the sample details with your own information.

### Program 2: Add two integers

**Task:** Read two integers and display their sum.

```c
#include <stdio.h>

int main(void)
{
    int first, second, sum;

    printf("Enter two integers: ");
    if (scanf("%d %d", &first, &second) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    sum = first + second;

    printf("Sum = %d\n", sum);

    return 0;
}
```

Sample run:

```text
Enter two integers: 15 25
Sum = 40
```

### Program 3: Calculate rectangle area and perimeter

**Formulae:**

- Area = length × breadth
- Perimeter = 2 × (length + breadth)

```c
#include <stdio.h>

int main(void)
{
    float length, breadth, area, perimeter;

    printf("Enter length and breadth: ");
    if (scanf("%f %f", &length, &breadth) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    area = length * breadth;
    perimeter = 2 * (length + breadth);

    printf("Area = %.2f\n", area);
    printf("Perimeter = %.2f\n", perimeter);

    return 0;
}
```

### Program 4: Calculate total and average marks

**Task:** Read marks for three subjects and display the total and average.

```c
#include <stdio.h>

int main(void)
{
    float mark1, mark2, mark3;
    float total, average;

    printf("Enter marks for three subjects: ");
    if (scanf("%f %f %f", &mark1, &mark2, &mark3) != 3) {
        printf("Invalid input.\n");
        return 1;
    }

    total = mark1 + mark2 + mark3;
    average = total / 3.0f;

    printf("Total = %.2f\n", total);
    printf("Average = %.2f\n", average);

    return 0;
}
```

## 7. Common Errors and How to Correct Them

| Error | Example | Correction |
|---|---|---|
| Missing semicolon | `int age = 18` | Add `;` at the end. |
| Missing quotation mark | `printf("Hello);` | Close the string with `"`. |
| Wrong format specifier | `printf("%d", average);` when `average` is a `float` | Use `%f` for a floating-point argument. |
| Missing address operator | `scanf("%d", age);` | Use `scanf("%d", &age);`. |
| Incorrect capitalization | `Printf("Hello");` | Use `printf()` with lowercase letters. |
| Missing header | Using `printf()` without including its declaration | Add `#include <stdio.h>`. |
| Compiler not found | Terminal reports that `gcc` is not recognized | Install/configure GCC and ensure its `bin` directory is on `PATH`. |

## 8. Student Lab Exercises

Complete each task in a separate `.c` file. Compile and run every program.

### Exercise 1: Greeting
Write a program that displays your name, department and college.

### Exercise 2: Personal details
Read a student's age and character initial, then display both values.

### Exercise 3: Rectangle
Read the length and breadth of a rectangle. Calculate its area and perimeter.

### Exercise 4: Marks
Read marks for three subjects. Calculate and display the total and average.

### Exercise 5: Simple interest
Read principal, annual rate of interest and time in years. Calculate simple interest using:

\[
\text{Simple Interest} = \frac{P \times R \times T}{100}
\]

Use `float` or `double` variables for the calculation.

### Exercise 6: Debugging
Correct the errors in this program:

```c
#include <stdio.h>

int main(void)
{
    int age = 18
    printf("Age = %f\n", age);
    return 0;
}
```

Write down each error and explain the correction.

## 9. Chapter Review Questions

Answer these questions without referring to the notes.

1. Who developed the C programming language?
2. What is source code?
3. What is the purpose of a compiler?
4. What is the role of a linker?
5. What is the purpose of `#include <stdio.h>`?
6. What is the role of the `main()` function?
7. Why do many C statements end with a semicolon?
8. What is an identifier? State three rules for naming identifiers.
9. Differentiate between a variable and a constant.
10. Name four basic C data types.
11. What is the purpose of `printf()`?
12. What is the purpose of `scanf()`?
13. Explain the use of `%d`, `%c` and `%f`.
14. Why is `&age` used in `scanf("%d", &age)`?
15. Write a program to read two numbers and display their sum.

## 10. Quick Knowledge Check

Select one answer for each question.

1. **Who developed C?**
   - A. Bjarne Stroustrup
   - B. Dennis Ritchie
   - C. James Gosling
   - D. Guido van Rossum

2. **Which function is the entry point of a standard hosted C program?**
   - A. `start()`
   - B. `printf()`
   - C. `main()`
   - D. `run()`

3. **Which data type is commonly used for integer values?**
   - A. `float`
   - B. `char`
   - C. `int`
   - D. `void`

4. **Which format specifier is commonly used to print an `int`?**
   - A. `%c`
   - B. `%d`
   - C. `%s`
   - D. `%p`

5. **Why is `&age` used in `scanf("%d", &age)`?**
   - A. To print the age
   - B. To pass the address of `age`
   - C. To declare the variable
   - D. To convert the value to a string

### Answer key

1. B. Dennis Ritchie
2. C. `main()`
3. C. `int`
4. B. `%d`
5. B. To pass the address of `age`

## 11. Practical Submission Checklist

Before submitting your work, confirm that you have:

- [ ] Created a separate `.c` file for each exercise.
- [ ] Included the required header files.
- [ ] Used valid identifiers and suitable data types.
- [ ] Used semicolons and matching braces correctly.
- [ ] Compiled each program successfully.
- [ ] Tested each program with sample input.
- [ ] Checked the displayed output.
- [ ] Corrected any compiler warnings or errors.
- [ ] Added comments where they help explain the program.

## 12. Chapter Summary

In this chapter, you learned the foundations of C programming. You examined the stages of compiling and running a program, the structure of a C program, identifiers, keywords, variables, constants, data types, and formatted input/output. You also practised writing, compiling, running and debugging simple programs.

**Next step:** Complete all lab exercises independently. You should be able to write a small program from a problem statement, compile it, test it with different inputs and explain how it works.
