This tutorial assumes you have completed [[Tutorial: Creating a simple quiz]].

***

One of the features of Pyquiz is a simple computer algebra system.  It makes it easier to generate question variations with partially simplified algebraic expressions.

You do not need to create a quiz to experiment with expressions, and this tutorial will give a few tips for how to do this.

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
After choosing this file in the Pyquiz Uploader, when you click "Generate" you should see the following line in the output:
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


***

A version of the file created in this tutorial is [here](https://github.com/UCBMath/pyquiz/blob/main/examples/simple_quiz.qz.py)