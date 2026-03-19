Assignment - Week 04, Day 21 (AM + PM)
PG Diploma - AI-ML & Agentic AI Engineering, IIT Gandhinagar
Deadline: 19/Mar/2026, 11:55 PM

--------------------------------------------------------------------
WHAT IS IN THIS FOLDER
--------------------------------------------------------------------

W4_D21_AM_NumPy.ipynb
    AM session notebook - NumPy arrays, broadcasting, vectorisation

W4_D21_PM_RegressionClassification.ipynb
    PM session notebook - Regression, Classification, Bias-Variance

README.txt
    this file


--------------------------------------------------------------------
HOW TO RUN
--------------------------------------------------------------------

Just open either notebook in Google Colab, click Runtime > Run all.
The first cell installs numpy, matplotlib and scikit-learn with pip.
No other setup needed, everything runs from top to bottom.


--------------------------------------------------------------------
AM NOTEBOOK - W4_D21_AM_NumPy.ipynb
--------------------------------------------------------------------

This one took me a while because I kept getting confused about the
difference between indexing a 2D array with [row][col] vs [row, col].
Both work in numpy but [row, col] is the proper way.

PART A breakdown:

A1 - I created 1D (length 8), 2D (3x4) and 3D (2x3x3) arrays and
     practised slicing. For 3D I think of the first index as "which
     sheet", second as "which row", third as "which column". Once I
     thought about it that way it made more sense.

A2 - Element-wise operations and statistics without loops. The key
     thing I learned here is that writing a + b with numpy arrays
     does what a for loop would do but much faster.

A3 - Broadcasting was the hardest part. I had to draw out the shapes
     on paper to understand the rule. The short version is: if shapes
     are (3,) and (3,3), numpy stretches the (3,) to fill each row.
     If shapes are (2,1) and (2,3), it stretches the column across.
     The rule is: compare from the right, one of the sizes must be 1
     for it to work.

A4 - Vectorised operations. The negative-to-zero replacement using
     arr[arr < 0] = 0 is really clean. Much better than a loop.
     Normalisation formula: (x - min) / (max - min).

A5 - np.argwhere() was new to me. It gives both the row and column
     index of values that match a condition, which is quite useful.

PART B - stretch:

Matrix multiplication with np.dot(), solving linear equations with
np.linalg.solve(). The speed comparison was the most satisfying part.
On my test run numpy was about 80x faster than the python loop on
1 million elements. That really made the point.

PART C - interview prep:

The normalize() function and the broadcasting explanation. I tried
to write these in plain language because the textbook definitions
are hard to remember.

PART D - AI task:

The AI used a shopping discount example for broadcasting which was
clearer than my matrix + vector example. The np.where() function was
something the AI introduced that I had not seen in class. It is a
vectorised way to do if-else without writing a loop. I verified both
examples run correctly. One factual error the AI made: it said
broadcasting "copies" the smaller array which is not technically
correct - numpy uses stride tricks to reuse memory.


--------------------------------------------------------------------
PM NOTEBOOK - W4_D21_PM_RegressionClassification.ipynb
--------------------------------------------------------------------

This session connected a lot of things from the past few days -
statistics, distributions, and now actual models.

PART A breakdown:

A1+A2 - I made two datasets:
  Regression: house size -> price (continuous output)
  Classification: study hours + exam score -> pass/fail (binary output)
  Used sklearn LinearRegression and LogisticRegression to fit them
  and plotted both.

A3 - How to tell which type of problem it is. The simple rule I came
     up with: if you can put the output on a ruler it's regression,
     if you put it in a checkbox it's classification.

A4 - I implemented linear regression completely manually (no sklearn)
     using the slope formula. Also drew the orange error lines in the
     plot to show what MSE is actually measuring visually.

A5 - Threshold classification on blood pressure data. Computing
     accuracy manually with a for loop to count correct predictions.

A6 - Side by side comparison of regression vs classification covering
     output type, use cases and which metrics to use for each.

PART B - stretch (bias-variance):

This was the most interesting part of the whole assignment. I fitted
degree 1, 2, 5 and 9 polynomials to the same noisy data and plotted
them side by side. You can clearly see:

  Degree 1  - completely misses the curve (underfit)
  Degree 2  - roughly follows the true pattern (good)
  Degree 5  - getting a bit wiggly
  Degree 9  - goes through almost every training point but would
              completely fail on new data (overfit)

I also plotted training error vs degree and it keeps going down.
That is why you cannot just look at training error to pick a model.
You need a separate test or validation set.

PART C - interview prep:

MSE function, regression vs classification comparison, and the
bias-variance explanation written in plain terms.

PART D - AI task:

The AI's plots were similar to mine and ran correctly. The main thing
I thought was missing from the AI answer was a training vs test error
curve. It showed the three polynomial fits but not how the error
actually changes as complexity goes up. I included that in my Part B.

The AI's explanation of bias-variance tradeoff was quite mathematical
(bias^2 + variance + noise formula). I think for a beginner it is
easier to think about it as: underfitting = too simple, overfitting =
too complicated, and the goal is the middle where training error and
test error are both low.


--------------------------------------------------------------------
WHAT I FOUND HARD
--------------------------------------------------------------------

- Broadcasting rules in NumPy: needed to draw shapes on paper
- Understanding that training error keeps going down with complexity
  but that does NOT mean the model is getting better on new data
- The manual regression formula (slope from scratch) - I looked up
  the formula but typed it myself to understand each part


--------------------------------------------------------------------
SUBMISSION
--------------------------------------------------------------------

Both notebooks are saved with outputs (I ran all cells before saving).

GitHub repository: push both .ipynb files to /week4/day21/ folder
and submit the link on LMS.

--------------------------------------------------------------------
