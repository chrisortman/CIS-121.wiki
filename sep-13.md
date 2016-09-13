## News

* How to check assignment 06

## Review

* Shell Commands
* VIM Commands
  - How do I get out of insert mode?
  - How do I save and quit?
* Python
  - How do I found out what _type_ something is?
  - How do I run a python program from the command line?
  - Why do I type `quit()` instead of `quit` in the Python REPL

## Python

Booleans

[Truth Table](https://learnpythonthehardway.org/book/ex27.html)

`if`, `elif`, `else` All let us define boolean checks that branch the code

Conditions can be combined with `and` (all) or `or` (any). In most languages (including python) `or` will short circuit

Use `not` to reverse the condition


```python

def foo(x):
  print "HOMER"
  return x % 2 == 1

def bar():
  print "MARGE"
  return True

x = input("Enter a number")

if x > 5 or foo():
  print "BART" #bart
  if x % 2 == 0:
    print "LISA"
elif not (x < 0 and bar()):
  print "MAGGIE"
else:
  print "SNOWBALL"

```

Assume min and max of -10/10

* What will -6 print?
* How can I print _BART_ and _LISA_
* How can I print _HOMER  _MAGGIE_
* Can I ever print _HOMER_ _MARGE_ _MAGGIE_

We can also do some checks with the `is` operator

```python
x = input("Enter something")
if type(x) is int:
  print "It's a number"
elif type(x) is str:
  print "It's a string"
elif x is None:
  print "None is the empty value and that's what you have"
else:
  print "You have a %s" % type(x)
```

[Truthiness](https://www.udacity.com/wiki/cs258/truthiness-in-python)
## Homework

* [LPTHW 26 - Test](https://learnpythonthehardway.org/book/ex26.html)
* [LPTHW 27](https://learnpythonthehardway.org/book/ex27.html)
* [LPTHW 28](https://learnpythonthehardway.org/book/ex28.html)
* [LPTHW 29](https://learnpythonthehardway.org/book/ex29.html)
* [LPTHW 30](https://learnpythonthehardway.org/book/ex30.html)
* [LPTHW 31](https://learnpythonthehardway.org/book/ex31.html)

