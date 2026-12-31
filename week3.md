# Week 3: Data and SQL

## Day 15: NumPy
**Theory:** NumPy arrays usually hold one data type and apply operations to all elements at once (vectorisation), which is faster than Python loops.

```python
import numpy as np
m = np.array([[100, 90], [65, 35]])
print(m.mean(axis=1))   # per row
print(m.max(axis=0))    # per column
m[m < 40] += 5          # filter and update
```

## Day 16: Pandas
**Theory:** A DataFrame is a table; a Series is one column. Inspect data before using it.

```python
import pandas as pd
df = pd.DataFrame({"branch": ["CS", "IT"], "marks": [88, 35]})
df.info()
print(df[df["marks"] > 60])
```

## Day 17: Cleaning data
**Theory:** Bad data gives bad results. Fix text, types, duplicates and missing values, and record every change.

```python
df["branch"] = df["branch"].str.strip().str.upper()
df["marks"] = pd.to_numeric(df["marks"], errors="coerce")
df = df.drop_duplicates()
df["marks"] = df["marks"].fillna(df["marks"].median())
```

## Day 18: Grouping and joining
**Theory:** Grouping splits rows, calculates per group and combines the results. A left join keeps all left rows; an inner join keeps only matches.

```python
df.groupby("branch")["marks"].mean()
hods = pd.DataFrame({"branch": ["CS"], "hod": ["Dr. Rao"]})
df.merge(hods, on="branch", how="left")
```

## Day 19: Charts
**Theory:** Pick the chart by question: bar (compare), line (time), histogram (spread), scatter (relationship).

```python
import matplotlib.pyplot as plt
df.groupby("branch")["marks"].mean().plot(kind="bar")
plt.show()
```

## Day 20: SQL
**Theory:** SQL queries tables in relational databases. `WHERE` filters rows; `HAVING` filters groups.

```sql
SELECT branch, AVG(marks) AS avg_marks
FROM students
WHERE marks > 0
GROUP BY branch
HAVING AVG(marks) > 50
ORDER BY avg_marks DESC;
```

## Day 21: Project (Titanic)
**Theory:** Exploratory data analysis means asking questions, checking quality, plotting and stating findings. A pattern does not prove a cause.

1. Which columns have missing values?
2. How did survival differ by sex and class?
3. What does the age distribution look like?
