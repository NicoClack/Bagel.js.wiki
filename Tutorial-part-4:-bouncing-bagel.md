Let's make the movement of the bagel more interesting. At the moment, the bagel just goes offscreen once its y value gets high enough. Having it bounce though would be more interesting. So let's add that...

# Detecting a collision

In order to make it bounce, two things need to happen every frame: the sprite needs to check if it's touched anything and then change direction if it has. The first part is done with some if statements, the sprite needs to check its position against the position of the edges of the canvas.

Firstly, the x position. Starting with the left side of the screen, the left side of the sprite will touch the side first. That means the x position of the left side should be used in the detection. That can be calculated using `Sprite.x - (Sprite.width / 2)` where "Sprite" is the sprite object. The left side of the game has an x position of 0, so if that left side x position is less than or equal to 0 then there was a collision. So the code for that looks like this: `Sprite.x - (Sprite.width / 2) <= 0`. The "<=" means smaller than or equal to, the first character is the smaller than symbol and the second is the equal to. <br>
_**Key point**: These are the main comparisons in JavaScript:_
* "==" -> Is equal to. Not to be confused with a single equals which is used for variables (covered later)
* ">" -> Greater than. Has to actually be greater than, being equal to it will return false.
* "<" -> Less than. Similar to the above.
* ">=" -> Greater than or equal to.
* "<=" -> Less than or equal to.

Repeat this for the right side, the top and bottom and you get these tests:
* `Sprite.x - (Sprite.width / 2) <= 0`
* `Sprite.x + (Sprite.width / 2) >= Game.width`
* `Sprite.y - (Sprite.height / 2) <= 0`
* `Sprite.y + (Sprite.height / 2) >= Game.height`

The sprite only needs to touch one of the sides in order for there to be a collision, this means the conditions should be chained together using the "OR" operation. Note that in programming, an "or" operation will still return true if both of the inputs are true. The English OR is known as "XOR" in programming, which means exclusive OR: OR but NOT AND.
<br>
_**Key point**: These are the JavaScript boolean (a boolean can be either true or false) operators:_
* "||" -> OR. Only returns false if both inputs are false.
* "&&" -> AND. Only returns true if both inputs are true.
* "!" -> NOT. Returns the opposite of the boolean. True becomes false and false becomes true. Can also be followed by an equals without a space to make the not equal comparison.

So, the collision test becomes "Sprite.x - (Sprite.width / 2) <= 0 || Sprite.x + (Sprite.width / 2) >= Game.width || Sprite.y - (Sprite.height / 2) <= 0 || Sprite.y + (Sprite.height / 2) >= Game.height", using the OR operator "||" to chain them. It's a bit long, but fortunately it can be shortened a bit using variables...

# Variables

Variables are really useful in programming, they let you temporarily save a value but they also allow you to change it later (hence the "vari" bit). In JavaScript, you create them by using an optional token, followed by a space, then its name, then an equals and then its value. There are two tokens you use: "let" and "const" (yes, I'm excluding var because it's ES5 syntax so its outdated). "let" creates a normal variable that you can change while "const" creates a constant which can make things easier to debug as it can't be changed.

Once you've created your variable, you don't use a token when you change it later. (doing so will give an error). Variables get a bit more complicated once if statements, loops etc. get involved. As a general rule of thumb, if some code is in curly brackets (excluding objects), any variables it defined using a token will be deleted after it's run. (Loops will also delete variables between iterations). Not using a token to first create a variable will create what's known as a "global" variable (sometimes abbreviated to global). In Bagel.js, creating globals should be avoided as Bagel.js offers a different way to store data between script runs...

# Bagel.js variables

As we covered in the previous parts of this tutorial, sprites have properties that can be changed in their scripts as well as in their JSON. Well, there's a property for sprite called "vars". This is an object that lets you store data between script runs. It works in the same way as variables but you don't need a token. You set it like this: `Sprite.vars.foo = 42;` and you can then get it like this: `Sprite.vars.foo`. If you want something equivalent to a global, the game object has a "vars" property that works in exactly the same way.

# Detecting a collision (still) (but nearly done)

So, a "local" variable will probably work best for this case as it'll be shorter to access and won't last until the next time the script runs as the sprite dimensions might have changed by then.

`Sprite.width / 2` and `Sprite.height / 2` are both used twice in the collision check, so they can be abbreviated to make the code a little clearer (even if it makes the code slightly longer). You can use either "let" or "const" for this, but "const" would probably make more sense as the sprite width and height won't be changing in this script anyway. So the variable code looks like this:
<br>
```
let hWidth = Sprite.width / 2;
let hHeight = Sprite.height / 2;
```
The "h" bit means half, this is just to save a few characters but you could rename them to say half if you like (just make sure you change all of the instances in the detection code) <br>
Then the detection code looks like this:
```
Sprite.x - hWidth <= 0 || Sprite.x + hWidth >= Game.width || Sprite.y - hHeight <= 0 || Sprite.y + hHeight >= Game.height
```

Now this code can go into an "if" statement. Their syntax looks like this: `if (<condition>) {<code to run if the condition's true>}` (it can also be followed by `else {<code>}` to run some code when the condition is false). The last thing needed for this code to work in a script is just to check that the code matches the argument names of the script. For the game, you can either add the game argument to the script (e.g by setting the function to `(me, game) => {<leave your code in here>}` or you can access the global game object. (this tutorial's called it "game").

In my case, it looks like this:
```
let hWidth = me.width / 2;
let hHeight = me.height / 2;
if (me.x - hWidth <= 0 || me.x + hWidth >= game.width || me.y - hHeight <= 0 || me.y + hHeight >= game.height) {
    
}
```
Then just put your code in the main script for the sprite after the moving and rotating logic.

# Collision logic

We now know when the sprite's touched the edge of the screen but we need something to happen when it touches it: it should change direction. To do that, we first need to change how the sprite moves. Change the "me.y++;" line to "me.move(1);", where "1" is the speed in in-game pixels. This will make the sprite move forwards in the direction it's facing. If you try running this, you'll notice it sort of orbits at the top of the page, that's not what we want. So remove the "me.angle++;" line as well as the "y: 0," line in the sprite JSON so it starts in the centre. The reason why it was doing this was because the direction it was moving was changing every frame because it was moving in the direction it was facing.

If you save and reload again, you'll notice it moves to the left slowly but still just goes off the edge of the screen. The first part can be fixed by changing the "1" in the "me.move" line to a larger number, e.g 10. The second problem's also quite easy to fix, just add "me.angle += 90;" into the if statement. Like this:
```
if (...) {
    // Goes here
}
```

**Note**: A double forwards slash is how you write a comment in JavaScript. They're useful for testing as you can disable code without deleting it entirely. Comments are ignored by the browser when it runs the code. They can also help you and others understand your code as you can explain what bits of it do. If you want to comment multiple lines, use "/*" to start the comment and "*/" to close it (I always get them the wrong way round :/)

You can also make the bouncing more interesting by setting the angle to a random number. You can either pick one now and put it in the JSON or you can make the program generate one each time. I think the second option's more interesting, to do it, use the code "Math.random() * 360" and set the "angle" property to it in the JSON. What this code does is generate a random number between 0 and 1 (can't be 1 but can be 0.9999999...) and then multiplies it by 360 (the number of whole number degrees values).

If you save and reload, you should have a bouncing bagel! If you look closely though, you might notice a problem, when it hits the border, it can be a bit glitchy and go outside the border. This is because it's moving more than one pixel at a time. This issue can be fixed with a loop which makes it move the same number of pixels each frame but it only moves 1 pixel per iteration.

# Loops

Loops let you run the same code multiple times, this has an obvious advantage: it means you don't have to write the code multiple times to get it to run multiple times. JavaScript has a few ways of doing this but probably the easiest in this case is the "while" loop. A while loop runs its code "while" the condition provided is still true. First, we need to create a (local) variable (non-constant) with a value starting at 0. Tradition says it should be called "i" (no idea where this comes from but if you can't think of a name, it's a good name). (if you want a loop within a loop, it needs a different iterator variable, usually called "c", after that there's no tradition as far as I know so I just tend to do letters of the alphabet). Anyway, the condition for the while loop is `<iterator> < <max iterations>`. Lastly, after the code that gets run by the loop, we need to increase the iterator by 1 so that it eventually stops. That's `i++;`. <br>
**Warning**: don't forget to increment the iterator variable! If you forget or provide a condition that will never be false, the loop will run forever and lag out the tab. This won't cause your computer to explode but the browser will probably ask if you want to close the tab. You sometimes might be able to stop it by using the `debugger` command or by clicking the pause button but if there's any console logging, it will usually make it impossible to stop. Just close the tab, fix the code (or put a debugger statement in it if you need to test something) and then reopen it. Browsers (maybe just Chrome, not sure) usually won't let you reload the page otherwise and if they do, it usually takes longer than doing this.

# Fixing the glitch

Ok, this is the last bit, I promise. Change the "me.move" line to only move the sprite 1 pixel. Then make a loop around main script code you've written so far. And that's it for this part of the tutorial, you might have noticed the direction it bounces is a little off but that's covered in the [next part](https://github.com/hedgehog125/Bagel.js/wiki/Tutorial-part-5:-velocity-and-a-proper-bounce).

Code:
```
let game = Bagel.init({
    id: "Game",
    width: 800,
    height: 450,
    game: {
        assets: {
            imgs: [
                {
                    id: "Bagel",
                    src: "assets/imgs/bagel.png"
                }
            ]
        },
        sprites: [
            {
                id: "Bagel",
                img: "Bagel",
                angle: Math.random() * 360,
                scripts: {
                    init: [
                        {
                            code: null,
                            stateToRun: "game"
                        }
                    ],
                    main: [
                        {
                            code: me => {
                                let i = 0;
                                while (i < 10) {
                                    me.move(1);
                                    let hWidth = me.width / 2;
                                    let hHeight = me.height / 2;
                                    if (me.x - hWidth <= 0 || me.x + hWidth >= game.width || me.y - hHeight <= 0 || me.y + hHeight >= game.height) {
                                        me.angle += 90;
                                    }
                                    i++;
                                }
                            },
                            stateToRun: "game"
                        }
                    ]
                }
            }
        ]
    },
    state: "game"
});
```