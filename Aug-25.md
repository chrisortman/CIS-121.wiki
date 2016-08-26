## Common Shell Commands

Shell commands are like `command -switch argument`

* `pwd` - What directory am I in
* `cd <path>` - Change to the directory at path
* `ls <path>` - List the contents of a directory. `-alh` switches show all, more info and human readable file size
* `man <command>` - Display the manual (help) for the given command. Use j, k, h, l to move around. /,n,N to search and q to quit
* `touch <path> - create a file
* `rm <path>`  - remove a file
* `mv <src_path> <dest_path>` - Move a file from src to dest
* `cp <src_path> <dest_path>` - Copy a file from src to dest

Commands that take *path* arguments sometimes have path evaluated by the shell.

Path arguments can be absolute meaning no matter what directory you are in, it will refer to the same file or relative meaning where it refers is based on your current directory.

Absolute paths start with `/` relative start with '.'

`.` is your current directory

`..` is the directory *up* one level higher

If you don't say one or the other `./` is assumed.

## Python

* How to print text back to the terminal [LPTHW 1](https://learnpythonthehardway.org/book/ex1.html)
* How to add comments to code [LPTHW 2](https://learnpythonthehardway.org/book/ex2.html)

