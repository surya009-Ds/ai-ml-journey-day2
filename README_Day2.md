# Day 2 — Operators & Control Flow 🐍

> **100 Days of AI & ML** | Phase 1: Python Basics

---

## 📌 Topics Covered

### 1. Arithmetic Operators
| Operator | Symbol | Example | Result |
|----------|--------|---------|--------|
| Addition | `+` | `10 + 3` | `13` |
| Subtraction | `-` | `10 - 3` | `7` |
| Multiplication | `*` | `10 * 3` | `30` |
| Division | `/` | `10 / 3` | `3.33` |
| Floor Division | `//` | `10 // 3` | `3` |
| Modulo | `%` | `10 % 3` | `1` |
| Exponent | `**` | `10 ** 3` | `1000` |

**Augmented assignment operators** — `+=`, `-=`, `*=`, `/=` update variables in place.  
Works on strings and lists too!

---

### 2. Comparison Operators
Always return `True` or `False`.

```python
x = 10
print(x == 10)   # True
print(x != 5)    # True
print(x > 20)    # False
print(x < 20)    # True
print(x >= 10)   # True
print(x <= 60)   # True
```

> ⚠️ Common mistake: `=` assigns, `==` compares. Never use `=` inside an `if` condition.

---

### 3. Logical Operators

```python
age = 20
has_id = True
is_member = False

print(age >= 18 and has_id)          # True
print(has_id or is_member)           # True
print(not is_member)                 # True
print(age >= 18 and not is_member)   # True
```

- `and` — both conditions must be True  
- `or` — at least one condition must be True  
- `not` — flips True → False and False → True

---

### 4. if / elif / else — Control Flow

```python
# Basic if
if temperature > 37.5:
    print("You have a fever!")

# if-else
if marks >= 50:
    print("Pass")
else:
    print("Fail")

# if-elif-else (grade calculator)
if marks >= 90:
    grade = "A"
elif marks >= 75:
    grade = "B"
elif marks >= 60:
    grade = "C"
elif marks >= 50:
    grade = "D"
else:
    grade = "F"
```

**Nested conditions** — `if` inside `if`. Keep nesting ≤ 2–3 levels; use `and`/`or` when possible.

---

## 💻 Practice Program

Day 2 ends with a combined mini-app covering all four concepts:

- Arithmetic calculator with division-by-zero guard
- Even / Odd checker using modulo
- Grade calculator with `if / elif / else`
- Login checker using `and` / `elif`

📓 Notebook → [`Day_2___Phase_1___Operators___Control_Flow.ipynb`](./Day_2___Phase_1___Operators___Control_Flow.ipynb)

---

## 📅 Progress

| Day | Topic | Notebook |
|-----|-------|----------|
| 01 | Variables, Data Types, print(), input(), Comments | [Day 1](./Day_1___Phase_1___Python_basics.ipynb) |
| 02 | Operators & Control Flow | [Day 2](./Day_2___Phase_1___Operators___Control_Flow.ipynb) |

---

## 🛠 Tools
Python 3.x · Jupyter Notebook · VS Code

---

*Part of my [100 Days of AI & ML](../README.md) journey — learning in public, one day at a time.*
