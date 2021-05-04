Beyond giving a numerical grade, Canvas has a feature to give customized automatic feedback to students after they submit their quiz.  The feedback can be given based on whether they got the question correct or not, and it can also be given per response (depending on the type of question).

The following is a short-answer question where the student is supposed to type "after me" into a text box.
```python
begin_short_answer_question()
text(rf"""
Repeat "after me".
""")
short_answer("after me")
answer_comment("Exactly.")
comment_general("This is a quiz version of a common joke.")
comment_correct("You got it!")
comment_incorrect("The idea is to take the text between the quotes as the answer.")
end_question()
```

For questions with answers, after each answer you may decide to add an `answer_comment` line to attach some text to that answer.  In the above example, if a student does type "after me", then in their graded quiz they will see the text "Exactly."  For the matching question type, the `answer_comment` instead shows up if they get the match incorrect.

`comment_general` is for comments that appear for the question no matter the student's answer.  This is augmented with `comment_correct` or `comment_incorrect` depending on whether the student answered the question correctly.

It seems that canvas shows the `answer_comment` first, the `comment_correct` or `comment_incorrect` second, and the `comment_general` last.  Here is the above question answered correctly:

![](https://raw.githubusercontent.com/UCBMath/pyquiz/main/images/question_answer_comments.png)

All of these comments support HTML.  If a comment goes on for multiple paragraphs, you can use `<p>` tags.  It also doesn't hurt to use raw multiline strings:
```python
comment_general(r"""
<p>Paragraph 1</p>
<p>Paragraph 2</p>
""")
```

See also the [pyquiz.builder](https://ucbmath.github.io/pyquiz/pyquiz/builder.html) API documentation.