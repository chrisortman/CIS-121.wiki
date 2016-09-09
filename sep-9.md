## News

* https://www.youtube.com/watch?v=o-50GjySwew&feature=youtu.be&app=desktop

## Review

* Shell Commands
* VIM Commands
  - How do I get out of insert mode?
  - How do I save and quit?
* Python
  - What is the difference between `input` and `raw_input`
  - How do I found out what _type_ someting is?
  - How do I run a python program from the command line?
  - Why do I type `quit()` instead of `quit` in the Python REPL

## Python

### Naming things

* Why do we name things with *underscores* in them? `days_in_year` vs `daysinyear` or `daysInYear`

### Returning 

We know we can pass data in to functions using arguments and parameters. We can also get data out of 
functions by returning it.


## Homework

### Assignment 6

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

### Exercises

* [LPTHW 21 - Functions can return](https://learnpythonthehardway.org/book/ex21.html)

