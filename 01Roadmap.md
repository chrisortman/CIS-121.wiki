# Python Programming

* Functions input / processing / output
* How do functions connect and pass data back and forth.
  * Why is this so important?
* Error handling



# Web Development
* Pages
  * HTML
  * CSS
  * Javascript
* How a web server and browser work together
  * Simplest thing is the request contains a path which you turn into a file and send the file back
  * But there's no reason you can't have your program generate the same string you get from reading the file
  * And if your program is generating the string it can get smart about it  (duplicate header & footer )

#### Error Handling

When we run something like `int("not_a_number")` we see an error message like

```
>>> int("not_a_number")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: invalid literal for int() with base 10: 'not_a_number'
```

We can trap this error in our program using `try` / `except`

While Justin was working through one of his programs I told him to write
the function he wishes he had (top-down-design, fake it till you make it)
and that we'd fill it in later. His function needed to tell him if a
string entered by the user could be converted to a number.

We started with this:

```python
def is_number(x):
  return True
```

So now using `try` / `except` we can implement this function


```python
def is_number(x):
  try:
    int(x)
    return True
  except ValueError:
    return False

```


