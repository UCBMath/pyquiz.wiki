## "SyntaxError: (unicode error) 'unicodeescape' codec can't decode ..."

You likely forgot the `r` at the beginning of a string.  Rather than this,
```python
text("\(\underline{v}\)")
```
you want this
```python
text(r"\(\underline{v}\)")
```

What is going on?  In Python strings, backslashes are special, and the `r` indicates "raw" strings where they are no longer special.  There are some details at [[Explanation: string interpolation]].

## A string with an error like "NameError: name 'c' is not defined"

This might be because you have some LaTeX code without doubled curly braces.  Rather than this,
```python
print(rf"Consider \(a=\frac{c}{d}\).")
```
you want this
```python
print(rf"Consider \(a=\frac{{c}}{{d}}\).")
```
Format strings are great for interpolating values into a string, but unfortunately their syntax conflicts with LaTeX's curly braces.  You need to double every pair of curly braces when they should be literal curly braces.  See [[[[Explanation: string interpolation]].