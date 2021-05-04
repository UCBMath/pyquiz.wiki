"String interpolation" refers to the process of including some text ("strings") inside other text.  Python has a notation called [f-strings](https://docs.python.org/3/reference/lexical_analysis.html#f-strings) for string interpolation.  If a string literal is prefixed with `f`, then all expressions delimited by curly braces will be evaluated, converted to strings if they are not strings already, and then interpolated.

Here is a basic example:
```python
x = 22
print(f"the value of x+1 is {x+1}")
```
This code prints "the value of x+1 is 23".

This feature is very useful for interpolating symbolic expressions to construct LaTeX.  The `pyquiz.expr` library lets you write things like
```python
from pyquiz.expr import *
a = var("a")
x = 2*a+1
print(f"The value of x is {x}.")
```
This prints "`The value of x is 2a + 1.`"

A complication with Python string literals is that backslashes have special significance, which conflicts with backslashes for tokens in LaTeX.  Luckily, Python also has "raw strings," and it's possible to form raw f-strings by putting `rf` at the beginning of the literal.
```python
from pyquiz.expr import *
a = var("a")
x = 2*a+1
print(rf"The value of \(\frac{{a}}{{x}}\) is \({frac(a, x)}\).")
```
This prints "`The value of \(\frac{a}{x}\) is \(\frac{a}{2a + 1}\).`"  The example illustrates a shortcoming of f-strings and LaTeX, which is that curly braces have special significance.  To remedy this, doubling the curly braces turns off string interpolation for the expression.  This is why we wrote `\frac{{a}}{{x}}`.

A useful pattern when writing quizzes is multiline strings.  Multiline strings are delimited with triple quotes --- either `"""` or `'''` (whichever you choose, you just need to make sure they match).  The previous example could be written as
```python
print(rf"""
The value of \(\frac{{a}}{{x}}\) is \({frac(a, x)}\).
""")
```

It's safe to use `rf""" ... """` for all of your string interpolation needs, even if you don't use the multiline feature.