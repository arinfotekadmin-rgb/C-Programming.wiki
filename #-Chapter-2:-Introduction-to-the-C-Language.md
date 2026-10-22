
# 2.1 Background

## What is C?

C is a general-purpose procedural programming language developed by Dennis Ritchie at Bell Laboratories in the early 1970s. It remains useful in areas where performance, hardware access, and control over program behavior matter.

Common uses include:

- Operating-system components and system utilities
- Embedded systems and microcontrollers
- Device drivers
- Compilers and interpreters
- Networking tools and performance-sensitive software

C is commonly used as a compiled language. You write source code, compile it, link required components, and run the resulting executable.

## From source code to execution

1. **Edit:** Write source code in a file such as `hello.c`.
2. **Compile:** Translate the source code and report syntax or type-related errors.
3. **Link:** Combine object code with required libraries and other program components.
4. **Execute:** Run the executable through the operating system.

Toolchains may combine compilation and linking into a single command.

---

# 2.2 C Programs

## 2.2.1 Structure of a C program

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, C programming!\n");
    return 0;
}
```

### Explanation

| Code | Purpose |
|---|---|
| `#include <stdio.h>` | Makes declarations for standard input/output functions available. |
| `int main(void)` | Defines the entry-point function in a hosted C program. `int` is the return type; `void` indicates no parameters. |
| `{` | Begins the function body. |
| `printf(...)` | Writes formatted text to standard output. |
| `\n` | Represents a newline character inside the string. |
| `return 0;` | Indicates successful completion to the host environment. |
| `}` | Ends the function body. |

### Basic syntax rules

- C is case-sensitive: `main`, `Main`, and `MAIN` are different names.
- Most simple statements end with a semicolon (`;`).
- Braces `{}` group statements into a block.
- String literals use double quotation marks.
- Character constants such as `'A'` use single quotation marks.
- The compiler checks syntax and other language rules during the build process.

### Header files

`#include <stdio.h>` is a preprocessor directive. The standard header `stdio.h` declares standard input/output facilities such as `printf()` and `scanf()`. The directive does not mean the entire library implementation is pasted into the source file.

## 2.2.2 Your first program

Save this program as `hello.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Welcome to C.\n");
    printf("This is my first program.\n");

    return 0;
}
```

Expected output:

```text
Welcome to C.
This is my first program.
```

Each `printf()` call displays a line because its string contains `\n`.

### Compile and run with GCC

In VS Code, open the folder containing `hello.c`, then select **Terminal → New Terminal**.

**Windows:**

```powershell
gcc hello.c -o hello.exe
.\hello.exe
```

**Linux or macOS:**

```bash
gcc hello.c -o hello
./hello
```

If `gcc` is not recognized, verify that GCC is installed and its `bin` directory is on the system `PATH`. Installing the C/C++ extension in VS Code does not install a compiler by itself.

## 2.2.3 Comments

Comments explain code to people reading it. They are not executed as program instructions.

Single-line comment:

```c
// Display a greeting
printf("Hello!\n");
```

Multi-line comment:

```c
/*
Program: Greeting
Purpose: Display a welcome message
*/
```

Use comments to explain purpose, assumptions, or non-obvious decisions. Avoid comments that simply repeat every line.

## 2.2.4 Greeting program

```c
#include <stdio.h>

/* Display a greeting to the user. */
int main(void)
{
    printf("Welcome, student!\n");
    printf("Start practising C every day.\n");

    return 0;
}
```

**Practice:** Change the greeting to include your course and department. Compile and run the program again.

---

# 2.3 Identifiers

An **identifier** is a name used for a program element, such as a variable or function.

Examples:

```c
studentAge
total_marks
number1
main
```

## Naming rules

1. An identifier can contain letters, digits, and underscores.
2. It cannot begin with a digit.
3. Spaces and punctuation such as `-` are not allowed within an identifier.
4. C is case-sensitive: `totalMarks` and `TotalMarks` are different.
5. A reserved keyword cannot be used as an identifier.
6. Prefer meaningful names that describe the data.

| Identifier | Valid? | Reason |
|---|---|---|
| `age` | Yes | Begins with a letter. |
| `student_age` | Yes | Underscore is allowed. |
| `mark2` | Yes | A digit can appear after the first character. |
| `2mark` | No | Begins with a digit. |
| `student age` | No | Contains a space. |
| `float` | No | `float` is a keyword. |
| `total-marks` | No | Hyphen is not permitted. |

## Keywords and identifiers

A **keyword** has a predefined meaning in C. Examples include `int`, `char`, `return`, `if`, and `while`. An identifier is a name selected by the programmer.

In this declaration:

```c
int studentAge = 18;
```

- `int` is a keyword that specifies the type.
- `studentAge` is an identifier.
- `18` is an integer constant.
- `=` is the assignment operator.
- `;` terminates the declaration.

---

# 2.4 Types

A type determines the category of values an object can hold and which operations are appropriate for it. This chapter introduces `void`, integral types, and floating-point types.

## 2.4.1 Void type

`void` represents the absence of a value or, in a function parameter list, the absence of parameters.

```c
int main(void)
{
    return 0;
}
```

Here, `void` indicates that `main` takes no arguments.

Another example:

```c
void displayMessage(void)
{
    printf("Learning C\n");
}
```

This function does not return a value. It displays a message when called. Function design is studied in more detail later.

## 2.4.2 Integral types

Integral types represent whole-number values and character values. Common types include `char`, `short`, `int`, `long`, and `long long`, with signed and unsigned variants where permitted.

```c
char grade = 'A';
int students = 35;
unsigned int count = 100U;
long population = 120000L;
```

Important points:

- `char` stores a character-sized value. Whether plain `char` behaves as signed or unsigned is implementation-defined.
- `int` is commonly used for ordinary integer calculations.
- Unsigned integer types represent non-negative values.
- Exact widths and ranges depend on the implementation. `<limits.h>` can be used to inspect integer limits.

## 2.4.3 Floating-point types

Floating-point types represent values that may have a fractional part.

| Type | Example |
|---|---|
| `float` | `12.5f` |
| `double` | `12.56789` |
| `long double` | `12.56789L` |

```c
float temperature = 36.5f;
double distance = 1234.56789;
```

Use floating-point types for measurements and calculations involving fractions. Floating-point arithmetic can introduce small rounding differences; not every decimal fraction can be represented exactly.

## Type summary

| Type family | Example | Typical use |
|---|---|---|
| Character | `char initial = 'R';` | Character values |
| Integer | `int quantity = 12;` | Whole-number quantities |
| Floating-point | `double price = 125.75;` | Fractional values |
| No value | `void displayMessage(void)` | Function that returns no value |

The exact size of a type is not guaranteed solely by its name. It depends on the C implementation and target system.

---

# 2.5 Variables

A **variable** is a named object whose stored value may change while a program runs.

## 2.5.1 Variable declaration

A declaration gives a variable a name and type.

```c
int age;
float average;
char grade;
```

Several variables of the same type can be declared together:

```c
int first, second, sum;
```

Choose names that communicate what the variables represent. For example, `studentCount` is clearer than `x` when counting students.

## 2.5.2 Variable initialization

Initialization gives an object its initial value as part of its definition.

```c
int age = 18;
float average = 85.5f;
char grade = 'A';
```

A variable can be assigned a new value later:

```c
int age = 18;
age = 19;
```

After the assignment, `age` holds `19`.

### Declaration versus initialization

```c
int score;       // Declared, but not initialized here
int marks = 90;  // Declared and initialized
```

An uninitialized automatic local variable must not be read before a valid value has been assigned. Doing so can produce undefined behavior.

## Example: update a variable

```c
#include <stdio.h>

int main(void)
{
    int score = 70;

    printf("Initial score = %d\n", score);

    score = 85;

    printf("Updated score = %d\n", score);

    return 0;
}
```

Expected output:

```text
Initial score = 70
Updated score = 85
```

---

# 2.6 Constants

A **constant** is a value intended to remain fixed in a calculation or program operation. C supports literal constants and named objects declared with `const`.

## 2.6.1 Constant representation

### Integer constants

```c
10
-25
0
1000
```

Integer constants can also be written in hexadecimal:

```c
int decimalValue = 26;
int hexadecimalValue = 0x1A;
```

Both variables receive the value twenty-six.

### Floating-point constants

```c
3.14
0.5
2.0
6.02e23
```

Scientific notation `6.02e23` means \(6.02 \times 10^{23}\).

Suffixes can indicate the type of a floating-point constant:

```c
float rate = 2.5f;
long double preciseValue = 2.5L;
```

A floating-point constant without an `f` or `F` suffix has type `double` by default.

### Character constants

Character constants use single quotation marks:

```c
'A'
'7'
'\n'
```

`'\n'` represents a newline character. `'A'` is a character constant, whereas `"A"` is a string literal containing a character and a terminating null character.

### String literals

Strings use double quotation marks:

```c
"Hello"
"Student"
"Enter a number: "
```

String literals are used to display text or initialize character arrays.

## 2.6.2 Coding constants

Use `const` for an object whose value should not be modified through that identifier:

```c
const double PI = 3.141592653589793;
double radius = 5.0;
double area = PI * radius * radius;
```

A preprocessor macro is another option:

```c
#define MAX_STUDENTS 60
```

A macro is processed by the preprocessor and does not behave exactly like a typed `const` object. For beginner programs, use `const` when you need a named, typed value.

---

# 2.7 Input/Output

Input and output allow a program to receive information and communicate results. The standard C input/output facilities are declared in `stdio.h`.

## 2.7.1 Streams

A **stream** is an abstraction for reading or writing a sequence of characters or bytes.

| Stream | Purpose | Common default |
|---|---|---|
| `stdin` | Standard input | Keyboard or redirected input |
| `stdout` | Standard output | Terminal or redirected output |
| `stderr` | Standard error | Terminal or redirected error messages |

The environment can redirect these streams. For example, output can be written to a file instead of displayed in a terminal.

## 2.7.2 Formatted output with `printf()`

`printf()` writes formatted output to standard output.

```c
int age = 18;
printf("Age = %d\n", age);
```

The format string contains ordinary text and conversion specifications. Each specification controls how the corresponding argument is displayed.

### Common `printf()` conversion specifications

| Specifier | Typical use |
|---|---|
| `%d` | Signed decimal integer |
| `%u` | Unsigned decimal integer |
| `%c` | Character |
| `%s` | Null-terminated string |
| `%f` | Floating-point value (`double` argument after default promotions) |
| `%e` | Floating-point value in exponential notation |
| `%g` | Compact floating-point representation |
| `%p` | Pointer value |
| `%%` | Literal percent sign |

Example:

```c
#include <stdio.h>

int main(void)
{
    int count = 12;
    char grade = 'A';
    double average = 87.456;

    printf("Count: %d\n", count);
    printf("Grade: %c\n", grade);
    printf("Average: %.2f\n", average);
    printf("Completion: 100%%\n");

    return 0;
}
```

Expected output:

```text
Count: 12
Grade: A
Average: 87.46
Completion: 100%
```

`%.2f` displays two digits after the decimal point. It changes the display format, not the stored precision of the variable.

### Width and precision

```c
printf("%8d\n", 42);
printf("%.3f\n", 3.14159);
printf("%8.2f\n", 12.5);
```

- `%8d` uses a minimum field width of eight characters.
- `%.3f` displays three digits after the decimal point.
- `%8.2f` uses a minimum field width of eight and two digits after the decimal point.

Field width is a minimum, not a maximum. A longer value can occupy more characters.

## 2.7.3 Formatted input with `scanf()`

`scanf()` reads formatted data from standard input and stores values at the supplied addresses.

```c
#include <stdio.h>

int main(void)
{
    int age;

    printf("Enter your age: ");

    if (scanf("%d", &age) != 1) {
        fprintf(stderr, "Invalid age input.\n");
        return 1;
    }

    printf("Your age is %d\n", age);
    return 0;
}
```

### Why use `&age`?

`scanf()` needs to know where the entered value should be stored. `&age` supplies the address of the variable.

```c
scanf("%d", &age);
```

Passing `age` instead of `&age` is incorrect because this conversion expects a pointer to an integer.

### Common `scanf()` format specifiers

| Input specifier | Expected argument |
|---|---|
| `%d` | Pointer to `int` |
| `%u` | Pointer to `unsigned int` |
| `%c` | Pointer to `char` |
| `%f` | Pointer to `float` |
| `%lf` | Pointer to `double` |
| `%s` | Character array with enough space |

**Important distinction:** For `printf()`, `%f` is used for a `double` argument. For `scanf()`, `%f` expects `float *`, while `%lf` expects `double *`.

### Read two integers

```c
#include <stdio.h>

int main(void)
{
    int first, second;

    printf("Enter two integers: ");

    if (scanf("%d %d", &first, &second) != 2) {
        fprintf(stderr, "Please enter two valid integers.\n");
        return 1;
    }

    printf("First = %d\n", first);
    printf("Second = %d\n", second);

    return 0;
}
```

`scanf()` returns the number of input items successfully assigned. Checking this return value helps detect malformed input.

### Read a character

```c
char initial;

printf("Enter your initial: ");

if (scanf(" %c", &initial) != 1) {
    fprintf(stderr, "Could not read initial.\n");
    return 1;
}

printf("Initial = %c\n", initial);
```

The space before `%c` skips leading whitespace, such as a newline left in the input stream.

### Read a word

```c
char name[30];

printf("Enter your first name: ");

if (scanf("%29s", name) != 1) {
    fprintf(stderr, "Could not read name.\n");
    return 1;
}

printf("Name = %s\n", name);
```

The width `29` limits the input to 29 characters, leaving space for the terminating null character in the 30-character array. `%s` reads one word and stops at whitespace, so it is not suitable for a full name containing spaces.

## Programming example: student information

### Problem

Read a student's first name, roll number and marks, then display the information.

### Algorithm

1. Declare variables for the name, roll number and marks.
2. Prompt the user to enter each value.
3. Read the values and check for successful input.
4. Display the information in a readable format.
5. End the program.

### Program

```c
#include <stdio.h>

int main(void)
{
    char name[40];
    int rollNumber;
    float marks;

    printf("Enter first name: ");
    if (scanf("%39s", name) != 1) {
        fprintf(stderr, "Invalid name input.\n");
        return 1;
    }

    printf("Enter roll number: ");
    if (scanf("%d", &rollNumber) != 1) {
        fprintf(stderr, "Invalid roll number.\n");
        return 1;
    }

    printf("Enter marks: ");
    if (scanf("%f", &marks) != 1) {
        fprintf(stderr, "Invalid marks input.\n");
        return 1;
    }

    printf("\n--- Student Details ---\n");
    printf("Name: %s\n", name);
    printf("Roll number: %d\n", rollNumber);
    printf("Marks: %.2f\n", marks);

    return 0;
}
```

Sample run:

```text
Enter first name: Kavya
Enter roll number: 24
Enter marks: 91.5

--- Student Details ---
Name: Kavya
Roll number: 24
Marks: 91.50
```

This example reads a single-word name. Reading a full name with spaces requires a line-reading approach such as `fgets()`.

---

# Software Engineering: Program Documentation

Good programs should be understandable to someone other than the original author. Documentation explains what a program does, how to use it, and what assumptions it makes.

## Program documentation

Program documentation describes a particular program. Useful details include:

- Program title and purpose
- Author or team, where required
- Version or date, where relevant
- Input expected by the program
- Output produced by the program
- Important assumptions and limitations
- Compilation and execution instructions

Example header comment:

```c
/*
Program: Student Marks
Purpose: Read and display a student's marks
Input: Student name, roll number, marks
Output: Student details
*/
```

## General documentation

General documentation supports a project or group of programs. It may include:

- A README file
- Installation instructions
- Required compiler and tools
- Build and run commands
- Input format and example output
- Known limitations
- Testing instructions

Documentation should remain accurate. A comment that describes behavior the program no longer has can mislead readers.

## Naming and formatting practices

- Use descriptive identifiers such as `totalMarks`.
- Indent statements consistently.
- Keep related declarations together.
- Separate logical sections with blank lines.
- Comment important assumptions.
- Avoid unexplained abbreviations.
- Test the program before documenting expected output.

---

# Tips and Common Programming Errors

## 1. Missing semicolon

Incorrect:

```c
int age = 18
```

Correct:

```c
int age = 18;
```

## 2. Mismatched quotation marks

Incorrect:

```c
printf("Hello);
```

Correct:

```c
printf("Hello");
```

## 3. Wrong format specifier

Incorrect:

```c
float average = 86.5f;
printf("%d\n", average);
```

Correct:

```c
printf("%f\n", average);
```

A mismatch between a format specifier and the corresponding argument can cause undefined behavior.

## 4. Missing address operator in `scanf()`

Incorrect:

```c
int age;
scanf("%d", age);
```

Correct:

```c
scanf("%d", &age);
```

## 5. Reading an uninitialized variable

Incorrect:

```c
int total;
printf("%d\n", total);
```

Correct:

```c
int total = 0;
printf("%d\n", total);
```

Alternatively, assign a valid value before reading the variable.

## 6. Assuming `scanf()` always succeeds

Safer approach:

```c
int number;

if (scanf("%d", &number) == 1) {
    printf("Number = %d\n", number);
} else {
    printf("Invalid input.\n");
}
```

## 7. Confusing character and string literals

```c
char grade = 'A';
printf("%c\n", grade);
printf("%s\n", "A");
```

`'A'` is a character constant. `"A"` is a string literal.

## 8. Compiler not found

If the terminal reports that `gcc` is not recognized:

1. Confirm GCC is installed.
2. Find the compiler's `bin` directory.
3. Add that directory to `PATH` if necessary.
4. Restart the VS Code terminal.
5. Run `gcc --version` to verify the setup.

---

# Chapter Summary

You studied the background of C and its role as a procedural programming language. You examined a C program's structure, comments, identifier rules, basic data types, variables, and constants. You learned about standard input/output streams, formatted output with `printf()`, and formatted input with `scanf()`. You also practised program documentation and learned to identify common errors.

## Key terms

| Term | Meaning |
|---|---|
| Source code | Human-readable program text |
| Compiler | Tool that translates source code and reports errors |
| Linker | Tool that combines object code and required components |
| Identifier | Name of a program element |
| Keyword | Reserved word with a predefined meaning in C |
| Data type | Defines a category of values and applicable operations |
| Variable | Named object that stores a value |
| Constant | Fixed value or value intended not to be modified |
| Header file | File containing declarations and other information included by source code |
| Stream | Abstraction for reading or writing data |
| `stdin` | Standard input stream |
| `stdout` | Standard output stream |
| `stderr` | Standard error stream |
| Format specifier | Pattern that controls conversion in formatted input/output |
| Documentation | Information that explains a program or project |

---

# Review Questions

Answer in your own words.

1. What is C, and who developed it?
2. List four areas in which C is used.
3. Describe the stages from source code to an executable program.
4. Explain the purpose of `#include <stdio.h>`.
5. What is the role of `main()` in a hosted C program?
6. Why are braces used in a C program?
7. What is the purpose of comments?
8. Define an identifier and list its naming rules.
9. What is the difference between a keyword and an identifier?
10. Explain the purpose of `void`.
11. Give examples of integral and floating-point types.
12. What is the difference between declaring and initializing a variable?
13. What can happen if an uninitialized local variable is read?
14. Give examples of integer, floating-point, character, and string constants.
15. What is the purpose of `const`?
16. What are `stdin`, `stdout`, and `stderr`?
17. Explain the role of `printf()`.
18. Explain the role of `scanf()`.
19. Why is `&age` used in `scanf("%d", &age)`?
20. Explain the difference between `%f` in `printf()` and `%f` in `scanf()`.
21. Why should a program check the return value of `scanf()`?
22. What is the difference between `'A'` and `"A"`?
23. What information should program documentation contain?
24. Identify and correct three common errors in C programs.

# Laboratory Exercises

Complete each program in a separate `.c` file. Compile and run each one, then record at least one successful test case.

## Exercise 1: Welcome message

Display your name, course, and department on separate lines.

## Exercise 2: Student information

Read a first name, roll number, and marks. Display them in a formatted report.

## Exercise 3: Arithmetic on two integers

Read two integers and display their sum, difference, and product.

## Exercise 4: Rectangle calculations

Read length and breadth as floating-point values. Calculate area and perimeter.

- Area = length × breadth
- Perimeter = 2 × (length + breadth)

## Exercise 5: Average of three marks

Read three subject marks and calculate the total and average. Display the average to two decimal places.

## Exercise 6: Temperature conversion

Read a temperature in Celsius and convert it to Fahrenheit:

\[
F = \frac{9}{5}C + 32
\]

## Exercise 7: Constants

Declare a suitable constant for pi and calculate the area of a circle using a radius entered by the user:

\[
A = \pi r^2
\]

## Exercise 8: Debugging

Find and correct the errors:

```c
#include <stdio.h>

int main(void)
{
    int age = 18
    float marks = 90.5f;

    printf("Age: %f\n", age);
    printf("Marks: %d\n", marks);

    return 0;
}
```

Write down each error and explain the correction.

---

# Practical Submission Checklist

- [ ] Saved each program with the `.c` extension.
- [ ] Used suitable data types and valid identifiers.
- [ ] Included required header files.
- [ ] Checked semicolons, braces, and quotation marks.
- [ ] Used correct format specifiers.
- [ ] Checked input-reading return values.
- [ ] Compiled and executed each program.
- [ ] Tested each program with sample input.
- [ ] Compared output with the expected result.
- [ ] Added a short comment describing each program's purpose.

## Suggested self-assessment

Rate each skill from 1 to 5, where 1 means “need more practice” and 5 means “can do independently.”

| Skill | Rating (1–5) |
|---|---|
| Explain a basic C program | |
| Choose valid identifiers | |
| Select basic data types | |
| Declare and initialize variables | |
| Use constants | |
| Format output with `printf()` | |
| Read input with `scanf()` | |
| Compile and run code using GCC | |
| Find and correct simple errors | |
| Document a program | |

**Ready for the next chapter?** You should be able to write a short C program from a simple problem statement, explain its declarations and output statements, compile it, test it, and correct basic errors without copying a complete solution.
