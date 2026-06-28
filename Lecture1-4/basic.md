# Python Basics: Lectures 1-4

> Complete notes from "How to Program: Computer Science Concepts and Python Exercises"
> Professor John Keyser, Texas A&M University

---

## 📚 Table of Contents

1. [Lecture 1: What Is Programming? Why Python?](#lecture-1-what-is-programming-why-python)
2. [Lecture 2: Variables, Operations, and I/O](#lecture-2-variables-operations-and-io)
3. [Lecture 3: Conditionals and Boolean Expressions](#lecture-3-conditionals-and-boolean-expressions)
4. [Lecture 4: Basic Program Development and Testing](#lecture-4-basic-program-development-and-testing)

---

## Lecture 1: What Is Programming? Why Python?

### What is Programming?

Programming is a form of communication:

- **From the programmer to the computer** - giving instructions
- **From the programmer to other people** - making code readable

Just as language helps us organize and describe ideas for people, programming languages help us organize and describe ideas for the computer.

### How Computers Really Work

At its heart, a computer is a machine that can do just a few basic things extremely well:

- It understands only **binary** (ones and zeros)
- Each processor family has its own set of commands
- Commands are given in machine language

### Programming Languages

Higher-level programming languages were developed so people could write code more easily:

| Language | Year | Purpose |
|----------|------|---------|
| Fortran | 1957 | Scientific computing |
| COBOL | 1959 | Business applications |
| BASIC | 1964 | Beginners/education |
| C | 1972 | Systems programming |
| C++ | 1983 | Object-oriented systems |
| Python | 1991 | General purpose |
| Java | 1995 | Cross-platform applications |

### Why Python?

- **General-purpose** - works for many types of problems
- **Easy to learn** - readable syntax
- **Practical** - used in real-world projects
- **Flexible** - supports multiple programming styles

### Your First Python Program

```python
print("Hello, World")
```

**Output:**
```
Hello, World
```

### How Programs Run

1. You write code in a `.py` file
2. The **interpreter** (Python) converts it to machine instructions
3. The computer executes those instructions

### Comments in Python

```python
# This is a comment - it's ignored by the computer
print("Howdy!")  # This prints a greeting
```

**Rules for comments:**
- Start with `#` (pound sign, hashtag, number sign)
- Everything after `#` on that line is ignored
- Comments are for **people reading the code**

### Syntax

- **Syntax** = the exact rules for writing code
- Computers are strict - they only understand exactly what you tell them
- Python's syntax is designed to be easy for people to follow

### Key Vocabulary

| Term | Meaning |
|------|---------|
| **Program** | A set of commands given to a computer |
| **Programming Language** | A language for giving commands to a computer |
| **Interpreter** | Converts code to machine instructions |
| **Syntax** | The rules for writing code correctly |
| **Comment** | Text ignored by computer, meant for humans |

### Practice Exercises

```python
# 1. What will this print?
print(1 + 2 + 3 + 4 + 5)

# 2. What will this print?
print(3**2 + 4**2)

# 3. What will this print? (Notice the #)
# print(100)

# 4. Print "I love Python!"
print("I love Python!")

# 5. Add a comment saying it's your first program
# This is my first program
```

---

## Lecture 2: Variables, Operations, and I/O

### How Computer Memory Works

**Memory Hierarchy:**

| Level | Name | Speed | Persistence |
|-------|------|-------|-------------|
| Closest | Registers | Fastest | Volatile |
| | Cache | Very Fast | Volatile |
| | Main Memory (RAM) | Fast | Volatile |
| | Secondary Storage (HDD/SSD) | Slower | Permanent |
| Farthest | Remote Storage (Cloud) | Slowest | Permanent |

**Key Concept:** Variables live in **main memory (RAM)** - it's temporary memory that disappears when the computer loses power.

### Variables: The Box Analogy

Think of variables as labeled boxes in memory:

```
┌─────┐     ┌─────┐     ┌─────┐
│  x  │     │  y  │     │name │
│  3  │     │ 3.14│     │"Bob"│
└─────┘     └─────┘     └─────┘
```

### Creating Variables (Assignment)

```python
# Assignment uses = (the assignment operator)
x = 3          # integer
y = 3.14       # float (floating-point number)
name = "Alice" # string (text in quotes)
```

**Important:** The `=` sign is **assignment**, not equality!

```
x = 3    # Put 3 into the box labeled x
x == 3   # Check if x equals 3 (comparison)
```

### Variable Naming Rules

**Allowed:**
- Letters (a-z, A-Z)
- Numbers (0-9) - but NOT at the start
- Underscores (`_`)

**Examples:**
```python
# ✅ Good names
my_name = "Alice"
user_age = 25
score_1 = 100
_temp_value = 0

# ❌ Bad names
1st_place = "John"   # Can't start with number
my-name = "Bob"      # No hyphens
print = 5            # Can't use Python keywords
class = "Math"       # 'class' is a keyword
```

### Data Types

```python
# Integer - whole numbers
age = 25

# Float - numbers with decimals
price = 19.99

# String - text (in quotes)
name = "Python"

# Boolean - True or False
is_student = True
```

### Type Conversion

```python
# Convert string to integer
age_str = "25"
age_int = int(age_str)

# Convert string to float
price_str = "19.99"
price_float = float(price_str)

# Convert number to string
number = 42
number_str = str(number)  # "42"
```

### Input from User

```python
# Get input as a string
name = input("Enter your name: ")

# Convert input to a number
age = int(input("Enter your age: "))

# Convert input to a float
height = float(input("Enter your height: "))
```

**Important:** `input()` always returns a **string**!

```python
# ❌ Wrong - adds as strings
a = input("Enter a number: ")  # User types 5
b = input("Enter a number: ")  # User types 3
print(a + b)  # Outputs "53" (concatenation)

# ✅ Correct - converts to numbers first
a = int(input("Enter a number: "))
b = int(input("Enter a number: "))
print(a + b)  # Outputs 8 (addition)
```

### Output with print()

```python
# Print one item
print("Hello")

# Print multiple items (comma adds space)
print("Hello", "World")  # Hello World

# Print variables
name = "Alice"
age = 25
print("Name:", name, "Age:", age)

# Newline character \n
print("Line 1\nLine 2")
# Output:
# Line 1
# Line 2
```

### Operations with Variables

```python
# Arithmetic operations
a = 2 + 5      # 7 (addition)
b = a - 4      # 3 (subtraction)
c = a * b      # 21 (multiplication)
d = 10 / 3     # 3.333... (division - always returns float)
e = 10 // 3    # 3 (integer division - no remainder)
f = 10 % 3     # 1 (modulo - remainder)

# String operations
greeting = "Hello"
name = "World"
message = greeting + " " + name  # "Hello World" (concatenation)

# Repeating strings
echo = "Ha" * 3  # "HaHaHa"
```

### Common Errors

```python
# ❌ TypeError - adding string and number
print("Age: " + 25)  # Error! Can't add string and int

# ✅ Fix - convert number to string
print("Age: " + str(25))

# ❌ Input always returns string
num = input("Enter a number: ")
result = num * 2  # "33" (if user entered 3)

# ✅ Fix - convert before using
num = int(input("Enter a number: "))
result = num * 2  # 6
```

### Practice Exercises

```python
# 1. What's the output?
a = 10
b = 15
a += b
print(a)  # 25

# 2. What's the output?
a = 10
b = 15
a = b
b = 1
print(a)  # 15

# 3. Set price of bread to 2.00
bread_price = 2.00

# 4. Calculate total cost of 2 loaves and 3 cheeses
bread_price = 2.00
cheese_price = 3.50
total = 2 * bread_price + 3 * cheese_price
print(total)  # 14.5

# 5. Get user's age
age = int(input("What is your age? "))
print("You are", age, "years old")
```

---

## Lecture 3: Conditionals and Boolean Expressions

### What are Conditionals?

Conditionals let us make decisions in our programs:

```
if (temperature < 60):
    # It's cold - turn on heater
else:
    # It's warm enough
```

**Another term:** Branching - we choose which branch to follow.

### Boolean Values

A **Boolean** is a value that can be either `True` or `False`:

```python
is_hot = True
is_cold = False
```

**Important:** Capitalization matters!
- `True` ✅ (capital T)
- `true` ❌ (wrong - Python sees this as a variable)

### If Statements

```python
if True:
    print("This will always run")

if False:
    print("This will never run")

# Real example
temperature = 55
if temperature < 60:
    print("Turning on the heater")
```

### Indentation is IMPORTANT

```python
if True:
    print("Indented with 4 spaces")  # Part of if
    print("Still in the if block")   # Still part of if
print("Not indented - outside the if")
```

**Rules:**
- Use 4 spaces (PEP 8 standard)
- Be consistent
- Indentation tells Python what belongs together

### If-Else Statements

```python
if temperature < 60:
    print("Turning on the heater")
else:
    print("Temperature is fine")
```

### If-Elif-Else Statements

```python
score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

### Comparison Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |
| `>` | Greater than | `a > b` |
| `<` | Less than | `a < b` |
| `>=` | Greater than or equal | `a >= b` |
| `<=` | Less than or equal | `a <= b` |

```python
a = 1
b = 2
c = 2

print(a > b)   # False
print(a < b)   # True
print(b == c)  # True
print(b != c)  # False
```

**⚠️ Warning!** Don't confuse `=` (assignment) with `==` (comparison):

```python
# WRONG - assigns 5 to x instead of comparing
if x = 5:
    print("x is 5")

# CORRECT - compares x to 5
if x == 5:
    print("x is 5")
```

### Boolean Operators

```python
# AND - both must be True
if temperature < 60 and time > 8:
    print("Turn on heater (cold AND after 8 AM)")

# OR - at least one must be True
if temperature < 60 or temperature > 80:
    print("Temperature is outside comfort zone")

# NOT - reverses True/False
if not is_sunny:
    print("It's not sunny - take an umbrella")
```

**Truth Tables:**

| A | B | A and B | A or B | not A |
|---|---|---------|--------|-------|
| T | T | T | T | F |
| T | F | F | T | F |
| F | T | F | T | T |
| F | F | F | F | T |

### Nested Conditionals

```python
if temperature < 60:
    print("It's cold")
    if heater_on:
        print("The heater is already on")
    else:
        print("Turning the heater on")
else:
    print("It's warm enough")
```

### Real Example: Thermostat

```python
temperature = 55
time = 9

# Turn on heat if cold AND it's daytime
if temperature < 60:
    if time >= 8 and time <= 22:
        print("Turning on the heater")
    else:
        print("It's cold but keeping heat off at night")
else:
    print("Temperature is comfortable")
```

### Practice Exercises

```python
# Assume:
a = 1
b = 2
c = 2
d = 10
e = 15
f = 10
g = 5

# What are these?
# 1. a > b         → False
# 2. a == b        → False
# 3. a != b        → True
# 4. b == c        → True
# 5. d == f        → True
# 6. e < f         → False
# 7. d < g         → False
# 8. not (a == b)  → True
# 9. b < c or b > c → False

# 10. Leap year checker
year = 2000
if year % 400 == 0:
    print("Leap year")
elif year % 100 == 0:
    print("Not a leap year")
elif year % 4 == 0:
    print("Leap year")
else:
    print("Not a leap year")
```

---

## Lecture 4: Basic Program Development and Testing

### The Development Process

```
1. STOP AND THINK
   ↓
2. Plan the program
   ↓
3. Write comments as outline
   ↓
4. Write code in small sections
   ↓
5. TEST each section
   ↓
6. Fix any errors
   ↓
7. Add more features
   ↓
8. TEST again
   ↓
9. Repeat until done
```

### Example: Savings Goal Program

**The Problem:**
- User has a savings goal
- User saves a fixed amount each period
- Calculate how many payments needed

### Step 1: Plan the Program

**What we need:**
1. Get information from user (goal amount, payment amount)
2. Calculate number of payments
3. Present results to user

### Step 2: Write Comments as Outline

```python
# Get information from user

# Calculate number of payments

# Present information to user
```

### Step 3: Fill in Code Gradually

```python
# Get information from user
balance = float(input("Enter how much you want to save: "))
payment = float(input("Enter how much you will save each period: "))

# Test this section
print("Balance:", balance, "Payment:", payment)

# Calculate number of payments
num_payments = balance / payment

# Present information
print("You need", num_payments, "payments")
```

### Step 4: Testing

**Test Case 1:**
```
Enter how much you want to save: 100
Enter how much you will save each period: 10
You need 10.0 payments
✅ Works correctly
```

**Test Case 2:**
```
Enter how much you want to save: 100
Enter how much you will save each period: 0
❌ Error: Division by zero!
```

### Step 5: Handle Edge Cases

```python
# Handle zero or negative payment
if payment <= 0:
    payment = float(input("Payment must be positive. Enter a positive value: "))

# Handle negative balance (already saved enough)
if balance < 0:
    print("You've already saved enough!")
    balance = 0
    payment = 1  # Dummy value to avoid division error
```

### Step 6: Full Version with Error Handling

```python
# Get information from user
balance = float(input("Enter how much you want to save: "))

if balance < 0:
    print("You've already saved enough!")
    balance = 0
    payment = 1
else:
    payment = float(input("Enter how much you will save each period: "))
    if payment <= 0:
        payment = float(input("Savings must be positive. Enter a positive value: "))

# Calculate number of payments needed
num_payments = balance / payment

# Present information to user
print("You must make", num_payments, "more payments")
```

### Iterative Development

The process of adding features one at a time:

```
Iteration 1: Basic calculation
           ↓ (test)
Iteration 2: Handle zero payment
           ↓ (test)
Iteration 3: Handle negative balance
           ↓ (test)
Iteration 4: Add user's name
           ↓ (test)
Iteration 5: Add what they're saving for
           ↓ (test)
Continue...
```

**Key Rule:** Never move to the next iteration until the current one works!

### Types of Testing

| Test Type | Description | Example |
|-----------|-------------|---------|
| **Happy Path** | Normal, expected input | $100 goal, $10 payment |
| **Edge Cases** | Boundary values | $0, negative numbers |
| **Error Cases** | Invalid input | Non-numeric input |
| **Corner Cases** | Multiple boundary conditions | $100 goal, $0 payment, negative balance |

### Testing Checklist

```python
# ✅ Test happy path
# Input: goal=100, payment=10
# Expected: 10 payments

# ✅ Test zero payment
# Input: goal=100, payment=0
# Expected: Ask for new value

# ✅ Test negative payment
# Input: goal=100, payment=-5
# Expected: Ask for positive value

# ✅ Test negative balance
# Input: goal=-50
# Expected: "Already saved enough"

# ✅ Test balance already met
# Input: goal=50, already_saved=100
# Expected: 0 payments needed
```

### Common Mistakes to Avoid

```python
# ❌ Mistake 1: Forgetting to convert input
balance = input("Enter amount: ")  # This is a string!
payment = 10
num = balance / payment  # Error!

# ✅ Fix: Convert to float
balance = float(input("Enter amount: "))

# ❌ Mistake 2: Using = instead of == in condition
if payment = 0:  # Assignment, not comparison!
    print("Can't save zero")

# ✅ Fix: Use ==
if payment == 0:
    print("Can't save zero")

# ❌ Mistake 3: Not testing edge cases
# Always test: 0, negative numbers, very large numbers
```

### Debugging Tips

1. **Use print statements** to check values
2. **Test incrementally** - don't write huge blocks
3. **Check edge cases** - where problems often hide
4. **Read error messages** - they tell you what's wrong
5. **Comment out code** to isolate problems

```python
# Debugging with print
print("Before calculation - balance:", balance, "payment:", payment)
num_payments = balance / payment
print("After calculation - num_payments:", num_payments)
```

---

## 📝 Summary of Key Concepts

### Lecture 1: Programming Basics
- Programs are instructions for computers
- Python is a high-level, interpreted language
- Comments start with `#` and are for humans
- `print()` displays output

### Lecture 2: Variables and I/O
- Variables are like labeled boxes in memory
- `=` is assignment, `==` is comparison
- `input()` always returns a string
- Convert strings with `int()`, `float()`, `str()`

### Lecture 3: Conditionals
- `if`, `elif`, `else` for decision making
- Boolean values: `True` and `False`
- Comparison operators: `==`, `!=`, `>`, `<`, `>=`, `<=`
- Boolean operators: `and`, `or`, `not`
- Indentation determines code blocks

### Lecture 4: Development and Testing
- Plan before coding
- Test early and often
- Handle edge cases (0, negative, empty)
- Develop iteratively

---

## 🎯 Quick Reference

```python
# Print something
print("Hello")

# Get input
name = input("What's your name? ")

# Variable assignment
x = 5

# Type conversion
age = int(input("Age: "))
price = float(input("Price: "))
text = str(42)

# Conditional
if x > 5:
    print("Greater")
elif x < 5:
    print("Less")
else:
    print("Equal")

# Boolean
is_ready = True
is_done = False

# Check comparisons
if age >= 18:
    print("Adult")
if age < 18 and age >= 13:
    print("Teenager")
if not is_ready:
    print("Not ready")

# Comments
# This is a comment
x = 5  # This is also a comment
```

---

## 📚 Exercises to Practice

```python
# Exercise 1: Greeting Program
# Ask user for name and age, print greeting

# Exercise 2: Temperature Converter
# Ask for temperature in Celsius, convert to Fahrenheit
# Formula: F = C * 9/5 + 32

# Exercise 3: Grade Calculator
# Ask for a score (0-100), print the letter grade

# Exercise 4: Simple Calculator
# Ask for two numbers and an operation (+, -, *, /)
# Perform the operation and show result

# Exercise 5: Even or Odd
# Ask for a number, print if it's even or odd
# Hint: Use modulus operator (%)
```

---

**End of Lectures 1-4 Notes**

> 💡 **Remember:** The best way to learn is to practice. Type every example yourself!
