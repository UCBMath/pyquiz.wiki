This tutorial assumes you have completed [[Tutorial: Creating a simple quiz]].

***

One of the features of Pyquiz is a simple computer algebra system.  It makes it easier to generate question variations with partially simplified algebraic expressions.

You do not need to create a full quiz to experiment with expressions, and this tutorial will give a few tips for how to do this.

First, create a new file called `expr_test.qz.py` and add the following line to import the expression library:
```python
from pyquiz.expr import *
```
We can introduce a variable `a` and print out the LaTeX representation of a polynomial involving it:
```python
a = var("a")

print(a**2 + 3*a + 1)
```
In Python, the `**` operator is exponentiation.
After choosing this file in the Pyquiz Uploader, when you click "Generate" you should see the following line in the output messages:
```
a^{2} + 3a + 1
```
There is some limited amount of simplification performed automatically.  For example, if we add
```python
print(a**2 + 3*a + a - 2*a)
```
then the output will have an additional line
```
a^{2} + a + 1
```
However, if we add
```python
print((a + 1)**2)
```
we will instead see in the output the line
```
\left(a + 1\right)^{2}
```
If we want to expand this, we can use the `expand` function (see the [`pyquiz.expr` documentation](https://ucbmath.github.io/pyquiz/pyquiz/expr.html)) like so
```python
print(expand((a + 1)**2))
```
which yields the output
```
a^{2} + 2a + 1
```

The value of a variable can be substituted for other expressions.  The most basic substitution function is `replace`, which replaces entire expressions for other expressions.
```python
print(replace((a + 1)**2, [[a, 5]]))
```
This takes all instances of `a` and replaces it with `5`.  The output is `36`.

An important feature of Python is "format strings."  When a string literal is prefixed with `f`, then this activates a feature where text between curly braces is interpreted as a Python expression, with the result of the expression spliced in as a string.  For example, we can splice in the expanded version of `(a + 1)**2` as LaTeX code:
```python
print(rf"\( (a+1)^2 = {expand((a + 1)**2)} \)")
```
The additional `r` prefix makes this be a "raw string" as well, which lets us use backslashes (otherwise we would need to write `\\` for the `\(` and `\)` that indicate inline LaTeX).  The resulting output of this is the inline LaTeX
```
\( (a+1)^2 = a^{2} + 2a + 1 \)
```
An unfortunate aspect of format strings is that curly braces are special, just like in LaTeX, so whenever curly braces are needed for the LaTeX they must be doubled like so:
```python
print(rf"\( \frac{{(a+1)^2}}{{ {expand((a + 1)**2)} }} = 1 \)")
```
which gives the output `\( \frac{(a+1)^2}{ a^{2} + 2a + 1 } = 1 \)`.

We can create a matrix using the `matrix` function:
```python
A = matrix([1, 2, 3],
           [4, 5, 6],
           [7, 8, a])
print(A)
```
which has the output
```
\begin{bmatrix}1&2&3\\4&5&6\\7&8&a\end{bmatrix}
```
Notice that the (3,3) entry is the variable `a`.

In Python, the matrix multiplication operator is `@` (versus `.` in Mathematica).  We can calculate the product of `A` with itself by
```python
print(A @ A)
```
giving
```
\begin{bmatrix}30&36&15 + 3a\\66&81&42 + 6a\\39 + 7a&54 + 8a&69 + a^{2}\end{bmatrix}
```
Of course, we can substitute the value of `a` in this calculation, for example by the value of 9.
```python
print(replace(A @ A, [[a, 9]]))
```
gives
```
\begin{bmatrix}30&36&42\\66&81&96\\102&126&150\end{bmatrix}
```

***

A version of the file created in this tutorial is [here](https://github.com/UCBMath/pyquiz/blob/main/examples/expr_test.qz.py)