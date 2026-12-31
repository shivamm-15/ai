
# Week 2: Python Basics

## Day 8: Variables, types, input and output
**Theory:** A variable is a name for a value. The value's type decides what you can do with it. `input()` always returns a string.

```python
age = int(input("Age: "))
print(f"Next year: {age + 1}")
print("10" * 3)   # 101010
```

## Day 9: Conditions and loops
**Theory:** Conditions make decisions; loops repeat work. Use `for` over a sequence and `while` until a condition changes.

```python
for i in range(1, 6):
    if i == 3:
        continue
    if i == 5:
        break
    print(i)      # 1 2 4
```

## Day 10: Lists, dictionaries, sets
**Theory:** Choose by need: list for order, dictionary for lookup by key, set for unique items.

```python
count = {}
for w in "ai is fun ai".split():
    count[w] = count.get(w, 0) + 1
print({"Python", "SQL"} - {"Python"})   # {'SQL'}
```

## Day 11: Functions and modules
**Theory:** Functions avoid repeated code and are easier to test. `return` sends a value back; `print` only shows it.

```python
def build_prompt(task, context, fmt="5 bullets"):
    return f"Task: {task}\nContext: {context}\nFormat: {fmt}"
```

## Day 12: Files, JSON, errors
**Theory:** Files keep data after a program ends. JSON is a text format used widely by APIs. Exceptions let you handle failures without crashing.

```python
import json
try:
    with open("prompts.json") as f:
        data = json.load(f)
except FileNotFoundError:
    data = {}
```

## Day 13: Classes and packages
**Theory:** A class is a blueprint and an object is one instance of it. Virtual environments keep each project's packages separate.

```python
class PromptLibrary:
    def __init__(self):
        self.prompts = {}
    def add(self, name, text):
        self.prompts[name] = text
    def delete(self, name):
        self.prompts.pop(name, None)
```

## Day 14: Mini project
**Theory:** Build and test one function at a time.

Expense tracker: add, show, total by category, save to JSON, reject invalid amounts.
