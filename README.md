# PA03 - Programming Assignment 3
Supervised learning on gene data

## Task
Read a paper, write a summary, write some code to compete with it.

### TASK 0 (background)
Read the pdf publication in this repository (where the data came from).

### TASK 1:
Summarize the paper itself, in at least 300 words in: `uploads/summary.md`.
I do actuall look at these, in this class at least ;)

### TASK 2:
* Implement the class `MyLearner` in python, in `main.py`.
* Write your method of choice from scratch;
  Do NOT use any imports besides standard python, numpy, and pandas (no sklearn).
* It mimics scikit-learn's object structure. 
  Thus, you will learn sklearn better, and learn an ML method better!
* You will train and test on the data files listed in the grader.

Hint: 
See the lecture notes code, which you may steal!
There are numerous code samples of machine learning from scratch.

## Execution
* See `./src/main.py` for an example main.
* See `tests/` for the test of your supervised learning.

## How to run the autograder
First, do NOT assume that the autograder should be the primary way you run your code!
You should run your code manually by executing it directly at the terminal, 
so that you understand how it is executed, and how input and output are handled.
When debugging, you should read the tests themselves, 
and run the tests (or their commands) manually!

Type `make help` to see an overview of the autograder.

Type `make` to run the whole grading pipeline.
If you are programming correctly, this should NOT be your go-to command...

See this link for more details on the autograder itself:

<https://git.mst.edu/make-grade/make-grade>

