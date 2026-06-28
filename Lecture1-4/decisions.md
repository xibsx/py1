
# THE COMPLETE PYTHON DECISION-MAKING HANDBOOK
## Everything You Need to Know About Conditions in Python

---

## TABLE OF CONTENTS
1. Introduction to Decision Making
2. Basic `if` Statements
3. `if-else` Statements
4. `if-elif-else` Statements
5. Nested Conditions
6. Logical Operators (`and`, `or`, `not`)
7. Comparison Operators
8. Ternary Operator
9. Match-Case (Python 3.10+)
10. Advanced Conditions
11. Common Mistakes
12. Practice Problems
13. Cheat Sheet

---

## CHAPTER 1: INTRODUCTION

Decision-making is the ability to execute different code blocks based on conditions. In Python, conditions evaluate to `True` or `False`.

### Truth Values:
```python
# Values that evaluate to False:
False, None, 0, "", [], {}, (), set()

# Everything else evaluates to True:
True, 1, "Hello", [1,2], {"key": "value"}
```

---

CHAPTER 2: BASIC if STATEMENT

Syntax:

```python
if condition:
    # Code to execute if condition is True
    statement
```

Examples:

```python
# Example 1: Simple check
x = 10
if x > 5:
    print("x is greater than 5")

# Example 2: Checking user input
name = input("Enter name: ")
if name == "admin":
    print("Welcome administrator!")

# Example 3: Multiple statements
age = 25
if age >= 18:
    print("You are an adult")
    print("You can vote")
    print("You can drive")
```

---

CHAPTER 3: if-else STATEMENT

Syntax:

```python
if condition:
    # Code if True
    statement
else:
    # Code if False
    statement
```

Examples:

```python
# Example 1: Basic age check
age = 16
if age >= 18:
    print("Adult")
else:
    print("Minor")

# Example 2: Even or odd
num = 7
if num % 2 == 0:
    print(f"{num} is even")
else:
    print(f"{num} is odd")

# Example 3: Password check
password = input("Enter password: ")
if password == "secret123":
    print("Access granted")
else:
    print("Access denied")
```

---

CHAPTER 4: if-elif-else STATEMENT

Syntax:

```python
if condition1:
    # Code if condition1 is True
    statement
elif condition2:
    # Code if condition2 is True
    statement
elif condition3:
    # Code if condition3 is True
    statement
else:
    # Code if all conditions are False
    statement
```

Examples:

```python
# Example 1: Grade calculator
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"
print(f"Grade: {grade}")

# Example 2: Temperature guide
temp = 25
if temp <= 0:
    print("Freezing 🥶")
elif temp <= 15:
    print("Cold 🧊")
elif temp <= 25:
    print("Nice 😊")
elif temp <= 35:
    print("Hot 🥵")
else:
    print("Very hot 🔥")

# Example 3: Traffic light
light = "red"
if light == "green":
    print("Go")
elif light == "yellow":
    print("Slow down")
elif light == "red":
    print("Stop")
else:
    print("Invalid light")
```

---

CHAPTER 5: NESTED CONDITIONS

Syntax:

```python
if outer_condition:
    if inner_condition:
        # Code when both are True
    else:
        # Code when outer True, inner False
else:
    # Code when outer False
```

Examples:

```python
# Example 1: Age and license
age = 20
has_license = True

if age >= 18:
    print("You are old enough")
    if has_license:
        print("You can drive")
    else:
        print("You need a license")
else:
    print("Too young to drive")

# Example 2: Nested with elif
income = 50000
credit_score = 750

if income >= 30000:
    print("Income requirement met")
    if credit_score >= 700:
        print("✅ Loan approved")
    elif credit_score >= 600:
        print("⚠️ Need co-signer")
    else:
        print("❌ Loan rejected")
else:
    print("❌ Income too low")

# Example 3: Deep nesting
is_member = True
is_student = False
is_weekend = True
discount = 0

if is_member:
    if is_student:
        if is_weekend:
            discount = 25
        else:
            discount = 20
    else:
        discount = 10
else:
    discount = 0
print(f"Discount: {discount}%")
```

---

CHAPTER 6: LOGICAL OPERATORS

and Operator (All must be True):

```python
# Syntax: condition1 and condition2

age = 25
has_id = True

if age >= 18 and has_id:
    print("You can enter")

# Multiple conditions:
score = 85
attendance = 90
if score >= 70 and attendance >= 75:
    print("Pass")
else:
    print("Fail")
```

or Operator (Any can be True):

```python
# Syntax: condition1 or condition2

day = "Saturday"
is_holiday = False

if day == "Saturday" or day == "Sunday" or is_holiday:
    print("Weekend!")
else:
    print("Workday")

# Multiple conditions:
user = "admin"
has_permission = False
if user == "admin" or has_permission:
    print("Access granted")
```

not Operator (Reverse condition):

```python
# Syntax: not condition

is_raining = False
if not is_raining:
    print("Sunny day")

# With other operators:
is_locked = True
if not is_locked:
    print("Door is open")
else:
    print("Door is locked")

# Complex example:
age = 20
is_student = True
if not is_student and age >= 18:
    print("Adult, not student")
```

Combining Operators:

```python
# Example 1: Loan approval
age = 25
income = 40000
credit_score = 750
has_document = True

if age >= 18 and income >= 30000 and (credit_score >= 700 or has_document):
    print("✅ Loan approved")
else:
    print("❌ Loan rejected")

# Example 2: Access control
user_role = "editor"
is_owner = True
is_banned = False
has_permission = False

if (user_role == "admin" or user_role == "editor") and not is_banned:
    print("✅ Access granted")
else:
    print("❌ Access denied")

# Example 3: Holiday booking
is_weekend = True
is_peak_season = False
has_vacation_days = True
budget = 2000

if (is_weekend or has_vacation_days) and not is_peak_season and budget >= 1000:
    print("✅ You can book a holiday")
else:
    print("❌ Cannot book")
```

---

CHAPTER 7: COMPARISON OPERATORS

Complete List:

```python
# ==  Equal to
# !=  Not equal
# >   Greater than
# <   Less than
# >=  Greater than or equal
# <=  Less than or equal

# Examples:
x = 10
y = 20

if x == 10:      # True
    print("x is 10")

if x != 5:       # True
    print("x is not 5")

if x < y:        # True
    print("x is less than y")

if x <= 10:      # True
    print("x is 10 or less")

# String comparison:
name1 = "Alice"
name2 = "Bob"

if name1 == "Alice":
    print("Hello Alice")

if name1 != name2:
    print("Different names")

# Case sensitivity:
if "Hello" == "hello":  # False
    print("Same")
else:
    print("Different")
```

Chained Comparisons:

```python
# Python allows chaining!

x = 10

# Normal way:
if x > 5 and x < 15:
    print("Between 5 and 15")

# Chained (Python style):
if 5 < x < 15:
    print("Between 5 and 15")

# More examples:
age = 25
if 18 <= age <= 65:
    print("Working age")

score = 85
if 80 <= score < 90:
    print("B grade")
```

---

CHAPTER 8: TERNARY OPERATOR

Syntax:

```python
value_if_true if condition else value_if_false
```

Basic Examples:

```python
# Example 1: Simple
age = 20
status = "Adult" if age >= 18 else "Minor"
print(status)  # Adult

# Example 2: With calculations
x = 10
y = 20
max_value = x if x > y else y
print(max_value)  # 20

# Example 3: With strings
is_member = True
discount = 0.2 if is_member else 0.05
print(f"Discount: {discount*100}%")

# Example 4: Nested ternary
score = 85
grade = "A" if score >= 90 else "B" if score >= 80 else "C" if score >= 70 else "F"
print(grade)  # B

# Example 5: In print
num = 7
print("Even" if num % 2 == 0 else "Odd")

# Example 6: With function calls
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

result = add(5, 3) if 5 > 3 else subtract(5, 3)
print(result)  # 8
```

---

CHAPTER 9: MATCH-CASE (Python 3.10+)

Basic Syntax:

```python
match expression:
    case pattern1:
        # Code for pattern1
    case pattern2:
        # Code for pattern2
    case _:
        # Default case
```

Examples:

```python
# Example 1: Days of week
day = "Monday"
match day:
    case "Monday":
        print("Start of work week")
    case "Tuesday" | "Wednesday" | "Thursday":
        print("Middle of week")
    case "Friday":
        print("TGIF!")
    case "Saturday" | "Sunday":
        print("Weekend!")
    case _:
        print("Invalid day")

# Example 2: Numbers
num = 5
match num:
    case 0:
        print("Zero")
    case 1:
        print("One")
    case 2:
        print("Two")
    case _ if num > 0:
        print("Positive number")
    case _ if num < 0:
        print("Negative number")
    case _:
        print("Unknown number")

# Example 3: With tuples
point = (0, 5)
match point:
    case (0, 0):
        print("Origin")
    case (0, y):
        print(f"On y-axis at {y}")
    case (x, 0):
        print(f"On x-axis at {x}")
    case (x, y):
        print(f"Point at ({x}, {y})")

# Example 4: With lists
data = [1, 2, 3]
match data:
    case []:
        print("Empty list")
    case [x]:
        print(f"Single item: {x}")
    case [x, y]:
        print(f"Two items: {x}, {y}")
    case [x, y, z]:
        print(f"Three items: {x}, {y}, {z}")
    case _:
        print("Long list")

# Example 5: With classes
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

person = Person("Alice", 25)
match person:
    case Person(name="Alice"):
        print("Hello Alice")
    case Person(age=25):
        print("Person is 25")
    case Person(name="Bob"):
        print("Hello Bob")
    case _:
        print("Unknown person")
```

---

CHAPTER 10: ADVANCED CONDITIONS

Using in Operator:

```python
# With lists:
fruits = ["apple", "banana", "cherry"]

if "apple" in fruits:
    print("🍎 Apple found")

if "grape" not in fruits:
    print("🍇 Grape not found")

# With strings:
text = "Hello World"
if "World" in text:
    print("Found 'World'")

# With dictionaries:
person = {"name": "Alice", "age": 25}
if "name" in person:
    print(f"Name: {person['name']}")

# Checking in multiple values:
x = 5
if x in [1, 2, 3, 4, 5]:
    print("x is in the list")
```

Using is and is not:

```python
# Identity comparison (vs equality)
a = [1, 2, 3]
b = [1, 2, 3]
c = a

if a == b:
    print("Same values")  # True

if a is b:
    print("Same object")  # False

if a is c:
    print("Same object")  # True

# Checking None:
x = None
if x is None:
    print("x is None")
if x is not None:
    print("x has value")  # Doesn't print
```

Using any() and all():

```python
# any() - True if ANY item is True
numbers = [1, 2, 3, 4, 5]

if any(num > 10 for num in numbers):
    print("Some numbers > 10")  # False

if any(num > 3 for num in numbers):
    print("Some numbers > 3")   # True

# all() - True if ALL items are True
if all(num > 0 for num in numbers):
    print("All positive")  # True

if all(num > 3 for num in numbers):
    print("All > 3")  # False

# With boolean list:
conditions = [True, True, True]
if all(conditions):
    print("All true")
if any(conditions):
    print("Some true")
```

Using pass in Conditions:

```python
# pass - Do nothing (placeholder)

x = 5
if x > 10:
    pass  # TODO: Add code later
else:
    print("x is not greater than 10")

# Often used in development:
def some_function():
    if condition:
        pass  # Will implement later
```

---

CHAPTER 11: COMMON MISTAKES

Mistake 1: Missing Colon

```python
# ❌ WRONG
if x == 5
    print("x is 5")

# ✅ CORRECT
if x == 5:
    print("x is 5")
```

Mistake 2: Wrong Indentation

```python
# ❌ WRONG
if x == 5:
print("x is 5")  # Indentation error

# ✅ CORRECT
if x == 5:
    print("x is 5")
```

Mistake 3: Assignment vs Comparison

```python
# ❌ WRONG
if x = 5:  # This is assignment, not comparison!
    print("x is 5")

# ✅ CORRECT
if x == 5:
    print("x is 5")
```

Mistake 4: Using & instead of and

```python
# ❌ WRONG
if x > 5 & x < 10:  # This is bitwise AND
    print("Between")

# ✅ CORRECT
if x > 5 and x < 10:
    print("Between")
```

Mistake 5: Using | instead of or

```python
# ❌ WRONG
if x == 5 | x == 10:  # Bitwise OR
    print("x is 5 or 10")

# ✅ CORRECT
if x == 5 or x == 10:
    print("x is 5 or 10")
```

Mistake 6: Case Sensitivity

```python
# ❌ WRONG
if "Hello" == "hello":
    print("Equal")  # False!

# ✅ CORRECT
if "Hello".lower() == "hello".lower():
    print("Equal")  # True
```

Mistake 7: Comparing Different Types

```python
# ⚠️ Works but may be unexpected
if 1 == "1":
    print("Equal")  # False! Different types

# ✅ Use conversion
if str(1) == "1":
    print("Equal")
```

Mistake 8: Forgetting _ in Match-Case

```python
# ❌ WRONG
match x:
    case 1:
        print("One")
    # No default case - bad practice

# ✅ CORRECT
match x:
    case 1:
        print("One")
    case _:
        print("Other")
```

---

CHAPTER 12: PRACTICE PROBLEMS

Problem 1: Grade Calculator

```python
# Write a program that:
# - Asks for a score (0-100)
# - Prints grade: A(90+), B(80-89), C(70-79), D(60-69), F(<60)
# - Also check if score is valid (0-100)

score = float(input("Enter score (0-100): "))

if score < 0 or score > 100:
    print("Invalid score!")
elif score >= 90:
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

Problem 2: BMI Calculator

```python
# Calculate BMI and give category
# BMI = weight(kg) / height(m)^2
# Underweight: < 18.5
# Normal: 18.5 - 24.9
# Overweight: 25 - 29.9
# Obese: >= 30

weight = float(input("Weight (kg): "))
height = float(input("Height (m): "))

bmi = weight / (height ** 2)
print(f"Your BMI: {bmi:.1f}")

if bmi < 18.5:
    print("Underweight")
elif bmi < 25:
    print("Normal weight")
elif bmi < 30:
    print("Overweight")
else:
    print("Obese")
```

Problem 3: Leap Year Checker

```python
# Leap year rules:
# - Divisible by 4
# - Not divisible by 100, unless divisible by 400

year = int(input("Enter year: "))

if (year % 400 == 0) or (year % 4 == 0 and year % 100 != 0):
    print(f"{year} is a leap year")
else:
    print(f"{year} is not a leap year")
```

Problem 4: Simple Login System

```python
# Create login with:
# - Username and password check
# - 3 attempts
# - Account lockout after 3 failures

correct_user = "admin"
correct_pass = "admin123"
attempts = 3

while attempts > 0:
    username = input("Username: ")
    password = input("Password: ")
    
    if username == correct_user and password == correct_pass:
        print("✅ Login successful")
        break
    else:
        attempts -= 1
        if attempts > 0:
            print(f"❌ Invalid credentials. {attempts} attempts left")
        else:
            print("❌ Account locked")
```

Problem 5: Shopping Discount

```python
# Apply discounts:
# - More than 5 items: 10% off
# - More than 10 items: 20% off
# - Member: extra 5% off
# - Total < $50: $5 flat discount

item_count = int(input("Number of items: "))
total = float(input("Total amount: $"))
is_member = input("Are you a member? (yes/no): ").lower() == "yes"

discount = 0

if item_count > 10:
    discount = 20
elif item_count > 5:
    discount = 10

if is_member:
    discount += 5

final = total * (1 - discount/100)

if final < 50:
    final -= 5

print(f"Original: ${total:.2f}")
print(f"Discount: {discount}%")
print(f"Final: ${final:.2f}")
```

Problem 6: Triangle Validator

```python
# Check if three sides form a valid triangle
# Sum of any two sides must be greater than the third

a = float(input("Side 1: "))
b = float(input("Side 2: "))
c = float(input("Side 3: "))

if a + b > c and a + c > b and b + c > a:
    print("Valid triangle")
    
    # Check triangle type
    if a == b == c:
        print("Equilateral")
    elif a == b or a == c or b == c:
        print("Isosceles")
    else:
        print("Scalene")
else:
    print("Invalid triangle")
```

---

CHAPTER 13: CHEAT SHEET

Quick Reference:

```python
# =============== IF STATEMENTS ===============

# Basic if
if condition:
    code

# if-else
if condition:
    code
else:
    code

# if-elif-else
if condition1:
    code
elif condition2:
    code
else:
    code

# Nested if
if condition1:
    if condition2:
        code
    else:
        code
else:
    code

# =============== TERNARY ===============

value = true_value if condition else false_value

# =============== MATCH-CASE ===============

match value:
    case pattern1:
        code
    case pattern2:
        code
    case _:
        code

# =============== LOGICAL OPERATORS ===============

and  # All must be True
or   # Any can be True
not  # Reverses condition

# =============== COMPARISON OPERATORS ===============

==  # Equal
!=  # Not equal
>   # Greater than
<   # Less than
>=  # Greater or equal
<=  # Less or equal

# =============== CHAINED COMPARISONS ===============

if 5 < x < 10:  # Python style

# =============== SPECIAL OPERATORS ===============

in   # Check membership
not in  # Check non-membership
is   # Check identity
is not  # Check non-identity

# =============== EXAMPLES ===============

# Check multiple conditions
if condition1 and condition2:
    code

# Check any condition
if condition1 or condition2:
    code

# Reverse condition
if not condition:
    code

# Check in list
if item in list:
    code

# Check in dict
if key in dict:
    code

# Check None
if value is None:
    code
```

---

BONUS: Best Practices

1. Keep it Simple

```python
# ❌ Complex
if x > 5 and y < 10 or z == 3 and w != 7:
    code

# ✅ Simpler
if (x > 5 and y < 10) or (z == 3 and w != 7):
    code

# ✅ Best - break into variables
is_valid_x = x > 5 and y < 10
is_valid_z = z == 3 and w != 7
if is_valid_x or is_valid_z:
    code
```

2. Use Positive Conditions

```python
# ❌ Negative (harder to read)
if not disabled:
    code

# ✅ Positive (clearer)
if enabled:
    code
```

3. Avoid Deep Nesting

```python
# ❌ Too nested
if condition1:
    if condition2:
        if condition3:
            code

# ✅ Flatten
if not condition1:
    return
if not condition2:
    return
if condition3:
    code
```

4. Use Descriptive Variable Names

```python
# ❌ Unclear
x = 25
if x > 18:
    code

# ✅ Clear
age = 25
if age >= 18:
    code
```

---

CONCLUSION

You now know ALL decision-making techniques in Python! 🎉

Key Takeaways:

1. if - Basic condition checking
2. if-else - Two-way branching
3. if-elif-else - Multiple options
4. Nested if - Conditions within conditions
5. Logical operators - Combine conditions
6. Ternary - One-line conditions
7. Match-case - Pattern matching (Python 3.10+)

Practice Makes Perfect!

· Start with simple programs
· Gradually add more conditions
· Use real-world problems
· Debug and learn from mistakes

---

END OF HANDBOOK

"The best way to learn is by coding. Keep practicing!" 🚀

