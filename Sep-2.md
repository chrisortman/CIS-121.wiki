## News

* Curse of the gifted 

> you lean on your ability
> so much that you've never learned to value certain kinds of coding
> self-discipline and design craftsmanship

[email](http://old.lwn.net/2000/0824/a/esr-sharing.php3) || 
[complete thread](https://lkml.org/lkml/2000/8/25/171)

* [Lots of things you could go learn about](http://blog.cleancoder.com/uncle-bob/2016/09/01/TheLurn.html)

## Review

* Shell Commands
* VIM Commands (what are my modes, how do I switch. What do I do when stuck?)
* GIT Commands
* Python
  * How do I display something to the user? How do I make some of the message _variable_
  * How do I ask the user for input
  * What's the difference between `input` and `raw_input`

## Python

* (program) arguments

`touch newfile.txt`

_newfile.txt_ is an argument being passed to the *touch* program

`git add .`

_add_ and _._ are arguments being passed to the *git* program

`python ex13.py first 2nd 3rd`

_ex13.py_ _first_ _2nd_ and _3rd_ are arguments being passed to the *python* program

* imports & modules; `import this`
* _the_ argument variable _argv_
* unpacking and restructuring
* _argv_ is only strings. Use `type()` to see it. You can convert a string to an int with `int("4")` or to float with `float("4.0")`

## Homework

Comment out your _input_ statements in your program and instead get those values
from `argv`

This might be easier if you can move some of the lines around so that you are
getting all your input in one spot. 

Add some comments above each line explaining what it does.


* [LPTHW 11 - Input](https://learnpythonthehardway.org/book/ex11.html)
* [LPTHW 12 - Input w Args](https://learnpythonthehardway.org/book/ex12.html)
* [LPTHW 13 - ARGV](https://learnpythonthehardway.org/book/ex13.html)
* [LPTHW 14 - Prompting and Passing](https://learnpythonthehardway.org/book/ex14.html)