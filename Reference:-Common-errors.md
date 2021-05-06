## "SyntaxError: (unicode error) 'unicodeescape' codec can't decode ..."

You likely forgot the `r` at the beginning of a string.  Rather than this,
```python
text("\(\underline{v}\)")
```
you want this
```python
text(r"\(\underline{v}\)")
```

(What is going on?  In Python strings, backslashes are special, and the `r` indicates "raw" strings where they are no longer special.  There are some details at [[Explanation: string interpolation]])