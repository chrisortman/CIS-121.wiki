## Review

Functions 

Think of them in terms of inputs, transformation, and outputs

You want to avoid having functions that change variables they don't own...you want to avoid having variables that are not owned for that matter (these are called _global_ variables). Otherwise it becomes difficult to know what your program is going to do. When you find yourself asking when / where did this thing change this is probably why.

Often times there is a good chance that if you have a function and you think it needs to modify a global variable you really have a _class_ that you haven't named.

## PIP

Let's here about the pip modules you found