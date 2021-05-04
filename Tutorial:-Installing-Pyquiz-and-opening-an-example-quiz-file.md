For this brisk tutorial, we assume you have Python 3 and pip installed, and possibly git.  If you are working on a pre-existing Pyquiz-based course, you might not need to follow these steps because chances are Pyquiz is already included as a folder in its project.

**Step 1.** Obtain a copy of this repository, either by cloning the repository with git or by downloading a zip file using the green "Code" button at https://github.com/UCBMath/pyquiz

**Step 2.** If you will want to upload quizzes to your university's Canvas installation (for example, bCourses at Berkeley), install the `canvasapi` library.  To install it for just your own use, run `pip3 install --user canvasapi` in a terminal.

**Step 3.** Verify everything works by running the `uploader.py` script (for example, by navigating to the directory you put the Pyquiz repository and running `python3 uploader.py`).  A window should appear like the following:

![Screenshot of uploader](https://raw.githubusercontent.com/UCBMath/pyquiz/main/images/uploader.png)

**Step 4.** Click "Choose quiz" and navigate to the `examples` folder in your copy of the repository and select a quiz file, for example `question_types.qz.py`

**Step 5.** Click "Generate" to create an HTML file containing a representation of the quiz.  Some informational messages will appear in the text area, and if all went well, it should include "Loaded quizzes" along with the title of the quiz that was processed.

**Step 6.** Click "View."  This will open the generated HTML file in your system's default web browser.  If this fails to work, navigate to the `examples` folder and open the HTML file adjacent to the quiz file you chose, for example `question_types.qz.py.html`.


***

The following steps are if you want to experiment with uploading a quiz to Canvas.

**Step 7.** Copy `canvas_config.json.template` to `canvas_config.json`.  Replace `enter_course_ID_number_here` with the Canvas ID number for your course.  For example, if the URL to the home page for the course is `https://bcourses.berkeley.edu/courses/123456`, then the ID number is 123456.

**Step 8.** Get a Canvas API access token (in bCourses: account -> settings -> new access token) and replace `"Enter Canvas API key here"` with your access token. (**Warning:** Keep this access token safe! It grants anyone who has it the ability to do *everything* you can do in all of bCourses!)

**Step 9.** In the Pyquiz uploader tool, you should now be able to click "Upload".  The UI will freeze until the upload process completes with either success or failure.

**Step 10.** Navigate to the quiz area of your Canvas course site, and you should see a new quiz.