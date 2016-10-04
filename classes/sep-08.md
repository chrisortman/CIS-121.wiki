## News

* New iPhone 7
* 

## Review

* Shell Commands
* VIM Commands
  - How do I get out of insert mode?
  - How do I save and quit?
* GIT Commands


## Python

pydoc

### Functions

Allow us to _name_ a piece of code and call it multiple times with varying input

This allows us to break larger problems down into more solvable problems

We have already seen some functions. `print`, `type`, `int`, `round`

If variables are boxes, then functions are fences.

The code isn't _run_ and the fence isn't built until the function is _called_

We _call_ a function by saying it's name and giving it arguments

_set is different from read_

```python
# declare a variable named <name> that holds the string value "Chris"
name = "Chris"

#declare a variable named day that holds the int value 8
day = 8

# call the function print with the string argument "Hello World"
print "Hello World"

# define a new function named say_hi that takes no arguments
# and prints the value in the <name> 
def say_hi():
    print "HI %s" % name

# define a new function named say_hi_to that takes one
# argument named <name> and prints the value in <name>
def say_hi_to(name):
    print "Hello there %s" % name

say_hi()
say_hi_to("BOB")
```
### Files

* Use `open` to open a file. Absolute and relative paths.
* . (dot) syntax to ask file to do things
  * close
  * read
  * readline
  * truncate
  * write('stuff')
* exists - Check if file exists
* len - length of file in bytes

## Homework

Wrap your existing program in a function.

If your program was calculating the birth year, after you had gotten birth year from argv I want you to pass that in to a function to do the work for you similar to

```python
def calc_age(birth_year):
    print "You are %d years old" % (2016 - birth_year)
```

* [LPTHW 18 - Functions](https://learnpythonthehardway.org/book/ex18.html)
* [LPTHW 19 - Functions and Variables](https://learnpythonthehardway.org/book/ex19.html)