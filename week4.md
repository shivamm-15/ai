# Week 4: Maths for AI

## Day 22: Vectors and matrices
**Theory:** A vector is a list of numbers, such as one student's features. A matrix is a table of numbers, such as a whole dataset. To multiply, columns of the first must equal rows of the second.

`[[1,2],[3,4]] × [5,6] = [17, 39]`

## Day 23: Dot product and similarity
**Theory:** Multiply matching values and add. Cosine similarity compares direction and ranges from -1 to 1. Embedding search uses this idea.

`cos = (a · b) / (|a| × |b|)`

## Day 24: Probability and Bayes
**Theory:** Bayes updates a belief after new evidence.

`P(A|B) = P(B|A) × P(A) / P(B)`

## Day 25: Mean, variance, distributions
**Theory:** Mean is the centre, variance is the average squared distance from it, and standard deviation is its square root. The median resists outliers. A normal distribution is bell-shaped.

## Day 26: Derivatives and chain rule
**Theory:** A derivative is the rate of change. The chain rule handles a function inside a function, which backpropagation relies on.

`d/dx x² = 2x`, `d/dx (3x+1)² = 6(3x+1)`

## Day 27: Gradient descent
**Theory:** Move a parameter against the gradient to reduce error. The learning rate sets the step size.

```python
w, lr = 0.0, 0.1
for _ in range(50):
    grad = 2 * (w - 3)
    w -= lr * grad
print(round(w, 3))   # 3.0
```

## Day 28: Revision
Redo one example from each day without looking.
