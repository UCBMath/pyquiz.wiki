In this tutorial, we will create a simple quiz with a multiple choice question and a true/false question.  We assume you have already set up Pyquiz in some capacity and have clicked the "Generate" button in the Pyquiz Uploader (`uploader.py`) at least once.

*Note:* A completed version of the quiz you will create is available in the repository as [examples/simple_quiz.qz.py](https://github.com/UCBMath/pyquiz/blob/main/examples/simple_quiz.qz.py).

***

Start by creating a file called `simple_quiz.qz.py` somewhere.  The extension `.py` refers to the fact that a quiz file is actually a Python file, and the `.qz` in there helps your colleagues know that the file is meant to be interpreted as a quiz.  If you have little experience with editing Python files, you might consider installing [Visual Studio Code](https://code.visualstudio.com/), but really any text editor will do.

The first thing to add to the file is to add
```python
from pyquiz import *
```
which makes available all the basic quiz-making functions (for example the functions in [pyquiz.builder](https://ucbmath.github.io/pyquiz/pyquiz/builder.html)).

Open the quiz in the Pyquiz Uploader and click "Generate".  It should output something like
```
HTML quiz builder writing to /home/kmill/simple_quiz.qz.py.html
Executing quiz file /home/kmill/simple_quiz.qz.py
Loaded quizzes with titles: 
Click 'View' to open generated HTML file
```
It loaded no quizzes, which is consistent with the fact that `simple_quiz.qz.py` contains no quiz definitions yet.  Keep the uploader open -- every time you make a change, you can click "Generate" again.

Next let's add a declaration that begins a quiz:
```python
begin_quiz(
    title="Tutorial: simple quiz",
    description=r"""
    <p>This is a simple quiz.</p>

    <p>It has just two questions.</p>
    """
)
```
For `begin_quiz`, you supply a `title` and a `description`.  The `title` is a string, used to identify the quiz in the Canvas interface.  The `description` is a string that is shown to a student before they take the quiz.  The description can contain HTML, which in this case we used to write two paragraphs.  In Python, if you want to have multi-line strings, you can put them in triple quotes as we did here.  The `r` in front of the triple quotes makes it easier to use backslashes, for example if you want to use LaTeX (via MathJax).

Try clicking "Generate."  You should get a popup error message saying it is missing an `end_quiz()`.  Add that to the end of the file, giving this basic skeleton for a quiz file:
```python
from pyquiz import *

begin_quiz(
    title="Tutorial: simple quiz",
    description=r"""
    <p>This is a simple quiz.</p>

    <p>It has just two questions.</p>
    """
)

end_quiz()
```
If you click "Generate" again, it should prompt you to click "View" to open the generated HTML preview file.  If you do so, the uploader will open `simple_quiz.qz.py.html` in your browser automatically and you can see the title and description for the quiz.

Let's add our first question.  Before the `end_quiz()` directive, add
```python
begin_multiple_choice_question()
text(r"""
What is \(6\cdot 9\)?
""")
end_question()
```
This introduces a multiple choice question with `begin_multiple_choice_question()`, attaches some text with `text(...)`, and then ends the question with `end_question()`.  Every question has a body text, and every `text(...)` directive appends some text to this.  At least in the bCourses version of Canvas, you can use inline LaTeX using `\(` and `\)` delimiters.

If you click "Generate", if you still have the preview file open in your browser you can simple click refresh to see the changes.  There should now be an entry for the multiple choice question, though it has no answers.  Let's add some between the `text(...)` and the `end_question()`:
```python
begin_multiple_choice_question()
text(r"""
What is \(6\cdot 9\)?
""")
multiple_choice_answer(False, "40")
multiple_choice_answer(False, "42")
multiple_choice_answer(False, "47")
multiple_choice_answer(True, "54")
end_question()
```
Click Generate and go to the preview HTML file to see the answers added to the question.  A `True` indicates that the given answer is considered correct, and a `False` indicates the given answer is considered incorrect.  (Multiple choice questions are allowed to have more than one true answer, by the way.)

Try deleting the `end_question()` line and clicking "Generate".  A pop-up should appear with an error (an "exception") that on the `end_quiz()` is premature.  Every question must end with `end_question()` before the quiz (or question group) is ended.

Let's add another question, a true/false question:
```python
begin_true_false_question()
text(r"""
Every barber who shaves everyone shaves themself.
""")
true_false_answer(True)
end_question()
```
True/false questions are essentially multiple choice questions with exactly two options.  They are introduced using `begin_true_false_question()`, and their answer is specified using `true_false_answer` (either `True` or `False`).

Click "Generate" to see that everything works.

An option you can pass to a question is how many points it is worth.  Let's elevate the second question to be worth two points instead:
```python
begin_true_false_question(points=2)
```
Clicking on "Generate," you can see the number of points reflected in the HTML preview.

***

Complete listing of the quiz:
```python
from pyquiz import *

begin_quiz(
    title="Tutorial: simple quiz",
    description=r"""
    <p>This is a simple quiz.</p>

    <p>It has just two questions.</p>
    """
)

begin_multiple_choice_question()
text(r"""
What is \(6\cdot 9\)?
""")
multiple_choice_answer(False, "40")
multiple_choice_answer(False, "42")
multiple_choice_answer(False, "47")
multiple_choice_answer(True, "54")
end_question()

begin_true_false_question(points=2)
text(r"""
Every barber who shaves everyone shaves themself.
""")
true_false_answer(True)
end_question()

end_quiz()
```