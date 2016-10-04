## News

* Please review comments on pull requests
* Internship opportunities are available. Summer portal opens in February, applications are due March 31st. 45 - 90 hours; CCA and Solon 60 hours www.workplace-learning.org. Rochelle Sowers
* [Beating cancer](http://www.telegraph.co.uk/science/2016/09/20/microsoft-will-solve-cancer-within-10-years-by-reprogramming-dis/)

## Quiz

```
cd <your k folder>
wget https://github.com/chrisortman/CIS-121/wiki/quiz1.py
```

## Python


### Files

Let's learn to read and write file

* Use `open` to open a file. Absolute and relative paths.
* . (dot) syntax to ask file to do things
  * close
  * read
  * readline
  * readlines
  * truncate
  * write('stuff')
* exists - Check if file exists
* len - length of file in bytes

See Also [LPTHW 15-17](https://learnpythonthehardway.org/book/ex15.html)

Why this is relevant / important is because, think about all the work you would
have to do if every time you wanted to read some piece of data from the
system you had to manually locate it on disk, examine the first few bytes and
decide if you can handle the format then read in that data and format it.

But we don't have to do those things because there are libraries that give us
the functionality.

The ability to build libraries that expose a lower level function _up_ to higher
level code is what lets us make powerful programs

Example game.

Things to ask yourself.

* What would I have to do to add a new Class/Archetype?
* What sort of mistakes could I make?
* What will I do when I have to add something else that asks the user a quesion?