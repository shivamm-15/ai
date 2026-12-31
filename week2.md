# Week 2: Python Basics

## Day 8: Variables, types, input and output
Types: `int`, `float`, `str`, `bool`. `input()` always returns a string.

```python
age = int(input("Age: "))
print(f"Next year: {age + 1}")
print("10" * 3)        # 101010 (string repeats)
print(f"{1000/3:.2f}") # 333.33
```

## Day 9: Conditions and loops
```python
for i in range(1, 6):   # 1 to 5
    if i == 3:
        continue        # skip
    elif i == 5:
        break           # stop
    print(i)            # 1 2 4
```
Never name a variable `input`, `list`, `sum` or `max`; it hides the built-in.

## Day 10: Lists, dictionaries, sets
```python
skills = ["Python", "Git"]
skills.append("SQL")

count = {}
for w in "ai is fun ai".split():
    count[w] = count.get(w, 0) + 1

required = {"Python", "SQL"}
print(required - {"Python"})   # {'SQL'}
```

## Day 11: Functions and modules
`return` sends a value back; `print` only shows it. A function without `return` gives `None`.

```python
def build_prompt(task, context, fmt="5 bullets"):
    return f"Task: {task}\nContext: {context}\nFormat: {fmt}"
```

## Day 12: Files, JSON, errors
```python
import json

try:
    with open("prompts.json") as f:
        data = json.load(f)
except FileNotFoundError:
    data = {}

data["explain"] = "Explain {topic} simply."
with open("prompts.json", "w") as f:
    json.dump(data, f, indent=2)
```

## Day 13: Classes and packages
```python
class PromptLibrary:
    def __init__(self):
        self.prompts = {}

    def add(self, name, text):
        self.prompts[name] = text

    def delete(self, name):
        self.prompts.pop(name, None)

    def list_names(self):
        return list(self.prompts)
```
Install packages with `pip install name`. A virtual environment (`python -m venv venv`) keeps each project's packages separate.

## Day 14: Mini project
Command-line expense tracker: add, show, total by category, save to JSON, reject invalid amounts.
