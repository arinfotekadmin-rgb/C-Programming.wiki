# 3.1 Expressions

An **expression** is a combination of operands and operators that produces a value or designates an object or function.

Examples:

```c
25
age
a + b
length * breadth
(total + tax) / 2.0
```

An expression can be simple or complex. Expressions are used in assignments, output statements, conditions, calculations, and function arguments.

## 3.1.1 Operand and operator

An **operand** is the data or object on which an operator acts. An **operator** tells C what operation to perform.

Example:

```c
total = price + tax;
```

| Element | Role |
|---|---|
| `total` | Left operand of assignment |
| `price` | First operand of addition |
| `tax` | Second operand of addition |
| `+` | Addition operator |
| `=` | Assignment operator |

The right-hand expression `price + tax` is evaluated, and its result is assigned to `total`.

## 3.1.2 Primary expressions

Primary expressions are the basic building blocks of larger expressions.

### Identifiers

An identifier names a variable, function, or other program element.

```c
age
total
studentMarks
```

When a variable is used in an expression, its stored value is generally read.

```c
int age = 20;
int nextYear = age + 1;
```

Here, `age` contributes the value `20` to the calculation.

### Constants and literals

Examples include:

```c
25
3.14
'A'
"Hello"
```

A literal is written directly in the source code. Its type depends on its form and suffix.

### Parenthesized expressions

Parentheses group an expression:

```c
(a + b)
```

Example:

```c
int a = 10;
int b = 5;
int result = (a + b) * 2;
```

The expression inside parentheses is grouped first. The addition gives `15`, then multiplication gives `30`.

### Function calls as expressions

A function call can be used in an expression when the function returns a value.

```c
int result = abs(-8);
```

This example requires the appropriate declaration from `<stdlib.h>`. Function calls are studied in more detail later.

## 3.1.3 Postfix expressions

A postfix operator appears after its operand. The most familiar postfix operators for beginners are increment (`++`) and decrement (`--`).

### Postfix increment

```c
int count = 5;
int result = count++;
```

The expression `count++` yields the old value of `count`. The increment is a side effect.

After the statement:

```text
result = 5
count  = 6
```

Step-by-step:

1. `count` initially contains `5`.
2. The postfix expression yields the old value, `5`.
3. `5` is assigned to `result`.
4. `count` is incremented to `6`.

### Postfix decrement

```c
int number = 8;
int result = number--;
```

After the statement:

```text
result = 8
number = 7
```

### Other postfix operators

C also has postfix forms for operations such as array subscripting, function calls, and structure-member access. These will become more useful when studying arrays, functions, pointers, and structures.

## 3.1.4 Prefix expressions

A prefix operator appears before its operand.

### Prefix increment

```c
int count = 5;
int result = ++count;
```

The variable is incremented before the new value is used by the expression.

After the statement:

```text
result = 6
count  = 6
```

### Prefix decrement

```c
int number = 8;
int result = --number;
```

After the statement:

```text
result = 7
number = 7
```

### Prefix and postfix comparison

| Expression | Value produced by expression | Final variable value, starting at 5 |
|---|---:|---:|
| `count++` | 5 | 6 |
| `++count` | 6 | 6 |
| `count--` | 5 | 4 |
| `--count` | 4 | 4 |

**Important:** Prefix and postfix produce different expression values. Both change the variable by one.

### Standalone increment

When the expression's value is not needed, use a separate statement:

```c
count++;
```

This is easier to understand than placing increment inside a long calculation.

## 3.1.5 Unary expressions

A unary operator works with one operand.

| Operator | Name | Example | Explanation |
|---|---|---|---|
| `+` | Unary plus | `+number` | Leaves the value positive |
| `-` | Unary minus | `-number` | Produces the negated value |
| `!` | Logical NOT | `!valid` | Reverses logical truth |
| `~` | Bitwise complement | `~mask` | Inverts bits |
| `++` | Increment | `++count` | Adds one |
| `--` | Decrement | `--count` | Subtracts one |
| `&` | Address-of | `&age` | Produces an object's address |
| `*` | Indirection | `*pointer` | Accesses the pointed-to object |

Some operators in this table, especially address-of and indirection, are covered in depth in the pointer chapter.

### Unary plus and minus

```c
int value = 10;

printf("%d\n", +value);  // 10
printf("%d\n", -value);  // -10
```

Unary minus does not change the original variable unless the result is assigned back:

```c
value = -value;
```

### Logical NOT

In C, zero is false and nonzero is true when used as a logical condition.

```c
printf("%d\n", !0);  // 1
printf("%d\n", !5);  // 0
```

### Bitwise complement

`~` operates on the bits of an integer type. Its exact printed value depends on the integer representation and type width. Bitwise operators should be studied with binary representation before relying on their numeric results.

## 3.1.6 Binary expressions

A binary operator works with two operands.

### Arithmetic operators

| Operator | Operation | Example |
|---|---|---|
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Remainder | `a % b` |

Example:

```c
#include <stdio.h>

int main(void)
{
    int a = 17;
    int b = 5;

    printf("Addition       = %d\n", a + b);
    printf("Subtraction    = %d\n", a - b);
    printf("Multiplication = %d\n", a * b);
    printf("Division       = %d\n", a / b);
    printf("Remainder      = %d\n", a % b);

    return 0;
}
```

Output:

```text
Addition       = 22
Subtraction    = 12
Multiplication = 85
Division       = 3
Remainder      = 2
```

### Integer division

When both operands of `/` have integer types, C performs integer division. The fractional part is discarded, with the quotient truncated toward zero.

```c
int result1 = 17 / 5;       // 3
int result2 = -17 / 5;      // -3
double result3 = 17.0 / 5;  // 3.4
```

The remainder operator `%` is defined for integer operands:

```c
int remainder = 17 % 5;  // 2
```

The second operand of `/` and `%` must not be zero. Division by zero has undefined behavior for integer arithmetic.

### Relational operators

Relational operators compare two values.

| Operator | Meaning | Example |
|---|---|---|
| `<` | Less than | `a < b` |
| `>` | Greater than | `a > b` |
| `<=` | Less than or equal | `a <= b` |
| `>=` | Greater than or equal | `a >= b` |
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |

A relational expression produces an `int` value of `1` for true or `0` for false.

```c
int age = 20;

printf("%d\n", age >= 18);  // 1
printf("%d\n", age == 15);  // 0
```

Do not confuse assignment (`=`) with equality comparison (`==`).

### Logical operators

Logical operators combine or reverse conditions.

| Operator | Meaning | Example |
|---|---|---|
| `&&` | Logical AND | `age >= 18 && age <= 60` |
| `||` | Logical OR | `day == 6 || day == 7` |
| `!` | Logical NOT | `!isValid` |

Example:

```c
int age = 22;
int hasID = 1;

int allowed = (age >= 18) && (hasID == 1);

printf("Allowed = %d\n", allowed);
```

Output:

```text
Allowed = 1
```

#### Truth table

| A | B | A && B | A \|\| B |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

Logical NOT:

| A | !A |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

#### Short-circuit evaluation

C uses short-circuit evaluation for `&&` and `||`.

- In `A && B`, if `A` is false, `B` is not evaluated.
- In `A || B`, if `A` is true, `B` is not evaluated.

Example:

```c
if (denominator != 0 && numerator / denominator > 2) {
    printf("Condition satisfied\n");
}
```

The division is evaluated only if `denominator != 0` is true. This is a useful way to protect the division from a zero denominator.

### Assignment operators

Assignment stores a value in an object.

```c
int score;
score = 90;
```

Compound assignment operators combine an operation with assignment.

| Operator | Equivalent form |
|---|---|
| `x += 5` | `x = x + 5` |
| `x -= 5` | `x = x - 5` |
| `x *= 5` | `x = x * 5` |
| `x /= 5` | `x = x / 5` |
| `x %= 5` | `x = x % 5` |

Example:

```c
int total = 10;
total += 5;  // total is now 15
total *= 2;  // total is now 30
```

### Conditional operator

The conditional operator `?:` selects one of two expressions.

Syntax:

```c
condition ? expression_if_true : expression_if_false
```

Example:

```c
int age = 20;
const char *status = (age >= 18) ? "Adult" : "Minor";

printf("%s\n", status);
```

Output:

```text
Adult
```

Use this operator for short, simple choices. Use `if` and `else` when the logic needs several statements or becomes difficult to read.

---

# 3.2 Precedence and Associativity

When an expression contains several operators, C uses **precedence** and **associativity** to determine its grouping.

## 3.2.1 Operator precedence

Precedence determines which operators bind more tightly.

```c
int result = 10 + 4 * 3;
```

Multiplication has higher precedence than addition:

```text
4 * 3 = 12
10 + 12 = 22
```

Therefore, the result is `22`, not `42`.

Parentheses change the grouping:

```c
int result = (10 + 4) * 3;  // 42
```

## Common precedence groups

The table lists common C operators from higher to lower precedence. It is a reference for the operators introduced here, not a substitute for the complete language standard.

| Level | Operators | Description | Associativity |
|---:|---|---|---|
| 1 | `()` `[]` `.` `->` postfix `++` `--` | Postfix and access | Left to right |
| 2 | prefix `++` `--`, unary `+` `-`, `!`, `~`, `*`, `&`, casts | Unary | Right to left |
| 3 | `*` `/` `%` | Multiplicative | Left to right |
| 4 | `+` `-` | Additive | Left to right |
| 5 | `<<` `>>` | Shift | Left to right |
| 6 | `<` `<=` `>` `>=` | Relational | Left to right |
| 7 | `==` `!=` | Equality | Left to right |
| 8 | `&` | Bitwise AND | Left to right |
| 9 | `^` | Bitwise XOR | Left to right |
| 10 | `\|` | Bitwise OR | Left to right |
| 11 | `&&` | Logical AND | Left to right |
| 12 | `\|\|` | Logical OR | Left to right |
| 13 | `?:` | Conditional | Right to left |
| 14 | `=` `+=` `-=` `*=` `/=` `%=` and other assignments | Assignment | Right to left |
| 15 | `,` | Comma operator | Left to right |

The comma used to separate function arguments or declarations is not necessarily the comma operator.

## 3.2.2 Associativity

Associativity determines grouping when operators of the same precedence appear together.

### Left-to-right associativity

Subtraction is left-associative:

```c
int result = 20 - 5 - 3;
```

Grouping:

```text
(20 - 5) - 3
15 - 3
12
```

### Right-to-left associativity

Assignment is right-associative:

```c
int a, b, c;
a = b = c = 10;
```

Grouping:

```c
a = (b = (c = 10));
```

All three variables receive `10`.

### Precedence is not evaluation order

Precedence and associativity determine how an expression is grouped. They do not generally specify the order in which every operand is evaluated.

For example, in:

```c
result = functionA() + functionB();
```

Do not assume that `functionA()` must execute before `functionB()`. If function calls modify shared state, design the code so the result does not depend on an unspecified evaluation order.

### How to solve precedence questions

1. Write the original expression.
2. Add parentheses to show the grouping implied by precedence and associativity.
3. Evaluate the innermost parentheses.
4. Perform operations according to the grouped expression.
5. Check the data type at each stage.

---

# 3.3 Side Effects

A **side effect** is a change to program state caused by evaluating an expression. Updating a variable is a common side effect.

```c
count++;
total = total + 5;
```

The first expression changes `count`; the second changes `total`.

## Increment side effect

```c
int x = 10;

x++;
printf("%d\n", x);  // 11
```

## Assignment side effect

```c
int balance = 100;
balance = balance - 20;
```

After the assignment, `balance` is `80`.

## Avoid unsequenced modifications

Do not modify the same scalar object more than once in an expression when the modifications are unsequenced.

Problematic:

```c
int i = 5;
int result = i++ + ++i;  // Undefined behavior
```

Do not try to predict a result. The behavior is undefined in C.

Use separate statements:

```c
int i = 5;

i++;
int firstValue = i;

i++;
int secondValue = i;

int result = firstValue + secondValue;
```

The operations now occur in a clear sequence.

## Side effects and function calls

A function can also change program state. For example, a function may update a global variable or write to a file. When expressions contain multiple function calls that change shared state, avoid relying on an assumed call order.

**Good practice:** Keep expressions focused on one calculation. Put state changes in separate statements where the order is obvious.

---

# 3.4 Evaluating Expressions

Use a systematic method to evaluate an expression.

1. Identify all operands and operators.
2. Resolve parentheses.
3. Apply precedence.
4. Apply associativity for operators at the same level.
5. Check the types of operands.
6. Perform the arithmetic or logical operation.
7. Record any side effects separately.

## Worked example 1: Arithmetic precedence

```c
int result = 8 + 6 * 2;
```

First multiplication:

```text
6 * 2 = 12
```

Then addition:

```text
8 + 12 = 20
```

Result: `20`.

## Worked example 2: Parentheses

```c
int result = (8 + 6) * 2;
```

First:

```text
8 + 6 = 14
```

Then:

```text
14 * 2 = 28
```

Result: `28`.

## Worked example 3: Integer division and remainder

```c
int a = 23;
int b = 4;

int quotient = a / b;
int remainder = a % b;
```

Results:

```text
quotient = 5
remainder = 3
```

## Worked example 4: Mixed arithmetic

```c
int a = 5;
double b = 2.0;

double result = a / b + 1;
```

The integer operand is converted to `double` for the division:

```text
5.0 / 2.0 = 2.5
2.5 + 1.0 = 3.5
```

Result: `3.5`.

## Worked example 5: Trace variable values

```c
int x = 4;
int y = 3;

x = x + y;
y = x - y;
x = x - y;
```

| Statement | `x` | `y` |
|---|---:|---:|
| Initial values | 4 | 3 |
| `x = x + y` | 7 | 3 |
| `y = x - y` | 7 | 4 |
| `x = x - y` | 3 | 4 |

Final values: `x = 3`, `y = 4`.

This sequence swaps the values, although using a temporary variable is generally clearer:

```c
int temp = x;
x = y;
y = temp;
```

## Worked example 6: Relational and logical evaluation

```c
int age = 20;
int hasID = 1;

int eligible = (age >= 18) && (hasID == 1);
```

Evaluate:

```text
age >= 18  ->  20 >= 18  ->  1
hasID == 1 ->  1 == 1   ->  1
1 && 1     ->  1
```

Therefore, `eligible` receives `1`.

## Worked example 7: Assignment and compound assignment

```c
int total = 10;
total += 5;
total *= 2;
total -= 4;
```

Trace:

| Statement | `total` |
|---|---:|
| Initial | 10 |
| `total += 5` | 15 |
| `total *= 2` | 30 |
| `total -= 4` | 26 |

Final value: `26`.

---

# 3.5 Type Conversion

A type conversion changes a value from one type to another. C performs some conversions automatically and allows the programmer to request others explicitly.

## 3.5.1 Implicit type conversion

An **implicit conversion** is performed automatically according to C's conversion rules.

### Integer to floating-point

```c
int count = 5;
double value = count;
```

The integer `5` is converted to the floating-point value `5.0`.

### Mixed arithmetic

```c
int number = 5;
double result = number + 2.5;
```

The integer operand is converted to `double`:

```text
5.0 + 2.5 = 7.5
```

### Integer division remains integer division

```c
int a = 5;
int b = 2;
double result = a / b;
```

Both operands are integers, so division produces `2`. That result is then converted to `2.0` for storage.

To obtain `2.5`, convert an operand before division:

```c
double result = (double)a / b;
```

or:

```c
double result = 5.0 / 2;
```

### Floating-point to integer

Converting a floating-point value to an integer discards the fractional part, truncating toward zero:

```c
double value = 9.8;
int number = value;
```

`number` becomes `9`.

This is not the same as rounding to the nearest integer.

### Type conversion and data loss

A conversion can lose information:

- A floating-point value converted to an integer loses its fractional part.
- A value converted to a type with a smaller range may not be representable.
- Floating-point calculations may contain small rounding differences.

Do not assume that a conversion is always safe.

## 3.5.2 Explicit type conversion (cast)

An **explicit conversion**, commonly called a cast, is requested by the programmer.

Syntax:

```c
(type) expression
```

Example:

```c
int a = 5;
int b = 2;

double result = (double)a / b;

printf("%.2f\n", result);
```

Output:

```text
2.50
```

The cast converts `a` to `double` before division. The usual arithmetic conversions then convert `b` to `double` as well.

### Average calculation: incorrect approach

```c
int total = 250;
int count = 3;

double average = total / count;
```

Both operands are integers. The division produces `83`, then stores it as `83.0`.

### Average calculation: correct approach

```c
int total = 250;
int count = 3;

double average = (double)total / count;

printf("Average = %.2f\n", average);
```

Output:

```text
Average = 83.33
```

### Cast placement matters

Incorrect:

```c
double result = (double)(a / b);
```

If `a` and `b` are integers, integer division occurs inside the parentheses first. The cast is applied only after the fractional part has already been discarded.

Correct:

```c
double result = (double)a / b;
```

### Implicit versus explicit conversion

| Feature | Implicit conversion | Explicit conversion |
|---|---|---|
| Requested by | Language rules | Programmer |
| Syntax | No cast written | `(type) expression` |
| Example | `double x = 5;` | `double x = (double)5;` |
| Main concern | Conversion may be less obvious | Cast makes intent visible |
| Safety | Can still lose information | A cast does not guarantee safety |

A cast changes the type used for an expression. It does not change the declared type of the original variable.

---

# 3.6 Statements

A **statement** is a complete instruction that tells the program to perform an action.

```c
total = price + tax;
```

`price + tax` is an expression. The complete assignment is a statement.

## 3.6.1 Statement types

### Declaration statements

Introduce variables:

```c
int age;
double average;
```

### Expression statements

An expression followed by a semicolon:

```c
age = 20;
count++;
total = price + tax;
```

### Compound statements

A group of statements enclosed in braces:

```c
{
    int a = 10;
    int b = 20;
    int sum = a + b;

    printf("%d\n", sum);
}
```

A compound statement is also called a block.

### Selection statements

Selection statements choose between alternatives. Examples include `if` and `switch`.

```c
if (age >= 18) {
    printf("Adult\n");
} else {
    printf("Minor\n");
}
```

### Iteration statements

Iteration statements repeat instructions. Examples include `while`, `do`, and `for`.

```c
int i;

for (i = 1; i <= 3; i++) {
    printf("%d\n", i);
}
```

### Jump statements

Jump statements transfer control. Examples include `break`, `continue`, `goto`, and `return`.

```c
return 0;
```

These categories are introduced here and explored in depth in later chapters.

## 3.6.2 The role of the semicolon

A semicolon terminates many C statements and declarations.

Correct:

```c
int age = 20;
printf("%d\n", age);
```

Incorrect:

```c
int age = 20
printf("%d\n", age)
```

A compound statement ends with `}` and does not need a semicolon after the closing brace when it is simply a block.

```c
{
    int value = 10;
    printf("%d\n", value);
}
```

A function definition also does not end with a semicolon after its closing brace:

```c
int main(void)
{
    return 0;
}
```

### Empty statement

A semicolon by itself is an empty statement:

```c
;
```

It performs no action.

An accidental semicolon after an `if` changes the meaning:

```c
if (age >= 18); {
    printf("This block is not controlled by the if.\n");
}
```

The semicolon ends the `if` statement. The block executes independently.

Correct:

```c
if (age >= 18) {
    printf("Adult\n");
}
```

## 3.6.3 Statements and defined constants

Named constants make programs easier to understand and maintain.

Using a macro:

```c
#include <stdio.h>

#define PASS_MARK 40

int main(void)
{
    int mark = 65;

    if (mark >= PASS_MARK) {
        printf("Pass\n");
    } else {
        printf("Fail\n");
    }

    return 0;
}
```

`PASS_MARK` is a preprocessor macro. The preprocessor replaces occurrences of the macro name before compilation.

A typed constant can also be used:

```c
const int PASS_MARK = 40;
```

Prefer meaningful names over unexplained values repeated throughout a program.

---

# Software Engineering: Programming Technique and Style

Readable code is easier to test, debug, review, and maintain. Names, structure, formatting, and messages should communicate the program's purpose.

## 1. KISS: Keep It Simple

KISS means **Keep It Simple**.

Practical rules:

- Use the simplest expression that clearly solves the problem.
- Avoid unnecessary variables and complicated calculations.
- Break difficult calculations into smaller steps.
- Do not combine multiple side effects in one expression.
- Prefer readable code over clever shortcuts.

Compact form:

```c
average = (a + b + c) / 3.0;
```

Step-by-step form:

```c
total = a + b + c;
average = total / 3.0;
```

Both are valid. Choose the form that makes the program easiest to understand.

## 2. Use parentheses

Parentheses can make the intended order of calculation clear.

```c
result = a + (b * c);
```

For a more complex calculation:

```c
average = (mark1 + mark2 + mark3) / 3.0;
```

Use parentheses when they improve clarity or change the required grouping. Avoid excessive parentheses that make an expression harder to read.

## 3. Communicate with the user

A program should tell users what information it needs and report results clearly.

Poor prompt:

```c
scanf("%d", &age);
```

Better:

```c
printf("Enter your age in years: ");

if (scanf("%d", &age) != 1) {
    fprintf(stderr, "Please enter a valid whole number.\n");
    return 1;
}
```

Good user communication includes:

- Clear prompts before input
- Units where relevant, such as centimetres or kilograms
- Meaningful output labels
- Useful error messages
- Consistent output formatting

## 4. Consistent formatting

Readable:

```c
if (mark >= 40) {
    printf("Pass\n");
} else {
    printf("Fail\n");
}
```

Harder to read:

```c
if(mark>=40){printf("Pass\n");}else{printf("Fail\n");}
```

Both may compile, but consistent indentation makes the first easier to review and maintain.

## 5. Meaningful names

Prefer:

```c
double totalMarks;
double averageMarks;
```

Avoid unclear names when a more descriptive name is practical:

```c
double x;
double y;
```

Short names can be appropriate for small mathematical examples, but descriptive names are better in larger programs.

---

# Complete Worked Program

## Problem: Student marks and average report

### Requirements

Write a program that:

1. Reads a student's roll number.
2. Reads marks for three subjects.
3. Calculates total and average.
4. Displays whether the student has reached the overall pass mark of 40.
5. Uses meaningful variables and clear messages.

### Program

```c
#include <stdio.h>

#define PASS_MARK 40.0

int main(void)
{
    int rollNumber;
    double mark1, mark2, mark3;
    double total, average;

    printf("Enter roll number: ");
    if (scanf("%d", &rollNumber) != 1) {
        fprintf(stderr, "Invalid roll number.\n");
        return 1;
    }

    printf("Enter marks for three subjects: ");
    if (scanf("%lf %lf %lf", &mark1, &mark2, &mark3) != 3) {
        fprintf(stderr, "Enter three valid numeric marks.\n");
        return 1;
    }

    total = mark1 + mark2 + mark3;
    average = total / 3.0;

    printf("\n--- Student Report ---\n");
    printf("Roll number: %d\n", rollNumber);
    printf("Total marks: %.2f\n", total);
    printf("Average: %.2f\n", average);

    if (average >= PASS_MARK) {
        printf("Result: Meets the average pass mark\n");
    } else {
        printf("Result: Below the average pass mark\n");
    }

    return 0;
}
```

### Sample run

```text
Enter roll number: 12
Enter marks for three subjects: 65 72 81

--- Student Report ---
Roll number: 12
Total marks: 218.00
Average: 72.67
Result: Meets the average pass mark
```

**Note:** This is a practice program. A real school grading system may require a separate pass condition for each subject, validation of marks from 0 to 100, and official grading rules.

---

# Common Errors and Corrections

## Error 1: Confusing assignment and equality

Incorrect:

```c
if (age = 18) {
    printf("Age is 18\n");
}
```

This assigns `18` to `age`; it does not compare the value.

Correct:

```c
if (age == 18) {
    printf("Age is 18\n");
}
```

## Error 2: Assuming integer division gives a fraction

Incorrect:

```c
double average = 5 / 2;
```

The division produces integer value `2`, then stores it as `2.0`.

Correct:

```c
double average = 5.0 / 2;
```

## Error 3: Misunderstanding precedence

```c
int result = 4 + 3 * 2;       // 10
int another = (4 + 3) * 2;    // 14
```

Multiplication has higher precedence than addition.

## Error 4: Confusing prefix and postfix

```c
int x = 5;
int a = x++;
```

After this statement, `a` is `5` and `x` is `6`.

```c
int y = 5;
int b = ++y;
```

After this statement, `b` is `6` and `y` is `6`.

## Error 5: Unsequenced modification

Avoid:

```c
int i = 2;
int result = i++ + i++;
```

The modifications are unsequenced, so the behavior is undefined. Use separate statements.

## Error 6: Incorrect cast placement

Incorrect:

```c
double result = (double)(a / b);
```

If `a` and `b` are integers, division happens before the cast.

Correct:

```c
double result = (double)a / b;
```

## Error 7: Accidental empty statement

Incorrect:

```c
if (number > 0);
{
    printf("Positive\n");
}
```

Correct:

```c
if (number > 0) {
    printf("Positive\n");
}
```

## Error 8: Division by zero

Incorrect:

```c
int quotient = numerator / denominator;
```

If `denominator` is zero, integer division has undefined behavior.

Safer:

```c
if (denominator != 0) {
    int quotient = numerator / denominator;
    printf("Quotient = %d\n", quotient);
} else {
    printf("Cannot divide by zero.\n");
}
```

## Error 9: Using an unclear expression

Harder to maintain:

```c
total = x + y * z - p / q;
```

Clearer:

```c
int product = y * z;
int quotient = p / q;
int total = x + product - quotient;
```

Check that the types are suitable and `q` is not zero.

---

# Chapter Summary

In this chapter, you learned how expressions are formed and evaluated in C. You studied operands, operators, primary expressions, prefix and postfix operators, unary and binary operators, and common arithmetic and logical operations. You learned how precedence and associativity determine expression grouping, why side effects require care, and how to trace expressions step by step.

You also studied implicit and explicit type conversion, including why integer division can produce unexpected results when the result is stored in a floating-point variable. Finally, you examined statement categories, semicolon usage, named constants, and programming style practices such as KISS, clear parentheses, meaningful names, and helpful user messages.

# Key Terms

| Term | Meaning |
|---|---|
| Expression | Combination of operands and operators that produces a value or designates an object/function |
| Operand | Value or object used by an operator |
| Operator | Symbol or token that specifies an operation |
| Primary expression | Basic expression such as an identifier, constant, or parenthesized expression |
| Unary operator | Operator that works with one operand |
| Binary operator | Operator that works with two operands |
| Prefix | Operator placed before its operand |
| Postfix | Operator placed after its operand |
| Precedence | Rule that determines how tightly operators bind |
| Associativity | Rule that determines grouping among operators of equal precedence |
| Side effect | Change to program state caused by evaluating an expression |
| Type conversion | Conversion of a value from one type to another |
| Implicit conversion | Conversion performed automatically by C rules |
| Explicit conversion | Conversion requested using a cast |
| Cast | Syntax such as `(double)value` that requests a type conversion |
| Statement | Complete program instruction |
| Compound statement | Group of statements enclosed in braces |
| Empty statement | A statement consisting only of a semicolon |
| KISS | Keep It Simple |

---

# Review Questions

Answer in your own words.

1. What is an expression in C?
2. Differentiate between an operand and an operator.
3. What is a primary expression? Give three examples.
4. Explain the difference between prefix and postfix increment.
5. What is a unary operator? Give four examples.
6. What is a binary operator? Give four examples.
7. Explain integer division with an example.
8. What is the purpose of the remainder operator?
9. What is operator precedence?
10. What is associativity?
11. Explain the difference between precedence and associativity.
12. Evaluate `10 + 4 * 3`.
13. Evaluate `(10 + 4) * 3`.
14. What is a side effect?
15. Why should multiple modifications of the same variable be avoided in one unsequenced expression?
16. What is short-circuit evaluation?
17. What is implicit type conversion?
18. What is explicit type conversion?
19. Why does `5 / 2` produce `2` in integer arithmetic?
20. How can you calculate `2.5` from integer operands `5` and `2`?
21. What is a statement?
22. Name five categories of C statements.
23. Explain the role of a semicolon.
24. What is an empty statement?
25. Why are named constants useful?
26. Explain KISS.
27. How can parentheses improve readability?
28. What makes an input prompt useful?

# Expression Evaluation Practice

Work out each answer before compiling code.

| No. | Expression | Your answer |
|---:|---|---|
| 1 | `5 + 3 * 2` | |
| 2 | `(5 + 3) * 2` | |
| 3 | `20 / 3` using integer operands | |
| 4 | `20 % 3` | |
| 5 | `18 - 6 - 2` | |
| 6 | `2 + 12 / 4 * 2` | |
| 7 | `5 > 3` | |
| 8 | `(5 > 3) && (2 == 2)` | |
| 9 | `!(4 < 2)` | |
| 10 | `(double)5 / 2` | |
| 11 | `10 - 3 * 2 + 4` | |
| 12 | `(10 - 3) * (2 + 4)` | |
| 13 | `25 / 4` using integer operands | |
| 14 | `25 % 4` | |
| 15 | `5.0 / 2` | |

## Answer key

1. `11`
2. `16`
3. `6`
4. `2`
5. `10`
6. `8`
7. `1`
8. `1`
9. `1`
10. `2.5`
11. `8`
12. `42`
13. `6`
14. `1`
15. `2.5`

---

# Laboratory Exercises

Create a separate `.c` file for each exercise. Compile and run every program. Record the input and output for at least two test cases.

## Exercise 1: Arithmetic calculator

Read two integers and display their sum, difference, product, quotient, and remainder. Check that the second integer is not zero before division or remainder operations.

## Exercise 2: Precedence demonstration

Display the results of:

```c
a + b * c
(a + b) * c
a - b - c
a - (b - c)
```

Use `a = 10`, `b = 4`, and `c = 2`. Explain why the results differ.

## Exercise 3: Prefix and postfix

Demonstrate `++x`, `x++`, `--x`, and `x--`. Display the expression result and variable value after each operation. Use separate statements so the evaluation order is clear.

## Exercise 4: Average with type conversion

Read three integer marks. Calculate the average as a floating-point value. Use an explicit cast to avoid integer division.

## Exercise 5: Temperature conversion

Read a Celsius temperature and convert it to Fahrenheit:

\[
F = \frac{9}{5}C + 32
\]

Ensure the calculation uses floating-point arithmetic.

## Exercise 6: Distance and speed

Read distance in kilometres and time in hours. Calculate average speed:

\[
\text{Speed} = \frac{\text{Distance}}{\text{Time}}
\]

Check that time is greater than zero. Display speed in kilometres per hour.

## Exercise 7: Expression tracing

Given:

```c
int a = 6;
int b = 4;
int c = 2;

int result1 = a + b * c;
int result2 = (a + b) * c;
int result3 = a * b / c;
```

Predict all three results, then compile the program and verify your answers.

## Exercise 8: Marks and pass condition

Read marks for three subjects. Calculate the total and average. Use a named constant for the pass mark and display whether the average reaches that mark.

## Exercise 9: Debugging

Find and correct the errors:

```c
#include <stdio.h>

int main(void)
{
    int total = 5
    int count = 2;

    double average = total / count;

    if (average = 2.5) {
        printf("Correct average\n");
    }

    return 0;
}
```

Explain:
- The syntax error
- The integer division issue
- The assignment-versus-comparison issue

## Exercise 10: Expression design

Write a program that reads the length, breadth, and height of a rectangular box. Calculate:

- Volume = length × breadth × height
- Total edge length = 4 × (length + breadth + height)

Use floating-point variables and display both results to two decimal places.

