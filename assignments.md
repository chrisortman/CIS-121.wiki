#### Assignment 01

In your "k" folder create a file assignment02.py

Use what you've learned to write some python that calculates **something**

#### Assignment 02

Modify your program to use variables instead of hard coded values

#### Assignment 03

Modify your program to ask the user for your variables

#### Assignment 04

Modify your program to get input from CLI and add comments

#### Assignment 05

Wrap your existing program in a function.

#### Assignment 06

Make a new file in your k folder called _assignment06.py_

In this file define a function called _prancercise_

The function should take 2 arguments (you can assume they are strings),
One argument is a string to transform, the other is a surround character. 

The function needs to transform the string by changing underscores to spaces and
converting all the letters to uppercase and surrounding it with surround 10 times.

For example

```python
transformed = prancercise("say_hi_to","-")
print transformed
>>> ----------SAY HI TO----------
```

I want to be able to run this program from the command line. So I should be able to type

```
python assignment06.py say_hi_to "-"
```

And have it print the correct output

We haven't talked at all yet about how you (and the string object) have all the tools
you need to do this. **hint pydoc string**

#### Assignment 07

Extract your prancercise function into a separate file. `prancercise.py`

Make a new file called assignment07.py. 

Import your function into both assignment06.py and assignment07.py

assignment07.py must check if the user has supplied the _text_ and _surround_ on the command line and use them if available or _else_ prompt the user to enter them.

#### Mid-term assignment **Due Oct 14**

[LPTHW 45](https://learnpythonthehardway.org/book/ex45.html)

You can start with the example from [LPTHW 43](https://learnpythonthehardway.org/book/ex43.html)

Must be turned in (pull request opened) by Oct 14th to receive credit. Note the extreme close proximity to mid-term which is not a coincidence.
