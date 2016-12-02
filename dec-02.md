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

```
function play(state){

   // Your code here
   //
   // 'state' contains the objects that you currently see:
   // state.bots - array of your bots
   // state.wrenches - array of wrenches on the ground
   // state.castles - castles that you can occupy (there are 3 total)
   // state.others - bots from other players
   //
   // You can do:
   // var bot = state.bots[0]; // get your first bot
   // bot.moveTo(state.wrenches[0]); // move 1 towards something (diagonal OK)
   // bot.collect(); // collect a wrench on the ground (maximum 5 wrenches per bot)
   // bot.build(); // spend 2 wrenches to build another bot (maximum 256 bots)
   // bot.attack(other); // remove 1 wrench from another bot (so wrenches are really your health points)
   // only one action at a time;
   //
   // Your goal is to occupy as many castles as possible,
   // you occupy a castle when you have at least 1 bot in it
   // you cannot enter a castle where there are other players bot in
   // the computer is playing against you in solo mode
   //
   // There is a more complete documentation at the top of the page
   // Happy coding!
  var bot = state.bots[0];
  var wrench = closestWrench(bot, state.wrenches);
  if(wrench){
    // we check if we are on the wrench
    if(bot.x === wrench.x && bot.y === wrench.y){
      bot.collect();
    }
    else{
      bot.moveTo(wrench);
    }
  }
  else{
    console.log("No visible wrench");
  }
}

function computeDistance(point1, point2) {
    var diffX = Math.abs(point1.x - point2.x);
    var diffY = Math.abs(point1.y - point2.y);
	
	return {x: diffX, y: diffY};
}

function pickShortestDistance(distanceXY1, distanceXY2) {
	var sumDistance1 = distanceXY1.x + distanceXY1.y;
	var sumDistance2 = distanceXY2.x + distanceXY2.y;
	
	return Math.min(sumDistance1, sumDistance2);
	
	
}

function closestWrench(bot, wrenches) {
    var i = 0, 
        closest = null, 
        distance = null,
        currentWrench = null;
    for(i=0; i<wrenches.length; i++) {
        currentWrench = wrenches[i];
        distance = computeDistance(bot, currentWrench)
        
        closest = pickShortestDistance(distance, closest);
    }
	
	return closest;
}
```
