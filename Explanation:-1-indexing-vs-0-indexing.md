There is an old argument in computer science about whether programming languages should, by default, have their numerical sequences (arrays and lists) be indexed by 1,2,3,... or by 0,1,2,...  These two options of course have equivalent functionality, but depending on the application, the ergonomics can vary.  (Aside: If you want, you can think of 1,2,3,... as sort of an affine space where the indexes are names of points, and 0,1,2,... is a monoid acting on the space; 0-indexing is about acting on the first entry's index.)

Anyway, Python is a language whose lists are 0-indexed.  This is somewhat inconvenient for writing quiz questions, however, since at least in textbooks vectors and matrices are 1-indexed.  As an unstable compromise, Pyquiz uses Python's native 0-indexing for its native `list` type, but the `Expr` type is 1-indexed.  This way, if `A` is a matrix (as an `Expr`), then its (1,2) entry may be referred to using `A[1,2]` rather than `A[0,1]`.

As a convenience, Pyquiz provides a function `irange` for producing lists of indices compatible with 1-indexing (versus the built-in `range` for 0-indexing).  For example, `irange(1,5)` is the list `[1,2,3,4,5]`.  This is meant to be used in looping constructs to more easily index `Expr`s.  For example, the following code is equivalent to `print(A[1, 1] + A[2, 2] + A[3, 3] + A[4, 4] + A[5, 5])`:
```python
t = 0
for i in irange(1, 5):
  t = t + A[i, i]
print(t)
```