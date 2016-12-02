## Class

A very, very brief intro to javascript [because](http://www.machinegame.com)

## Javascript

In python to declare a variable we say `x = 0`. In javascript we say `var x = 0;`

In python the language uses whitespace to decide which code is part of an if or for loop. In javascript we use parentheses and curly braces.

```
for i in [1,2,3]:
   if i % 2 == 0:
      print "even"

```


```
var nums = [1,2,3];
for ( var i=0; i<nums.length; i++ ) {
    if ( nums[i] % 2 === 0 ) {      console.log("even");   }
}

//or

[1,2,3].forEach(function(i) {
    if ( i % 2 === 0 ) {
       console.log("even");
    }
});
```

```
def say_hi(arg):
    pass

say_hi("Tommy")
```

```
function sayHi(arg) {

}
sayHi("Tommy");
```