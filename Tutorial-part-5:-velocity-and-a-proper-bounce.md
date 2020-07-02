Ok, change of plan from the last part: it needs rewriting, but this code is somewhat similar. Hopefully you also learnt something from the last part.

So, start by deleting your code in the sprite main script. (or comment it out, you might want to make a copy of this code somewhere)

# Gravity
Let's start by setting the "gravity" constant. (it has to be a whole number) I'm setting mine to 1. You also might as well create the "bounce" constant, so that looks like this:
```
const gravity = 5;
const bounce = -0.9;
```
Note that bounce is negative because the velocities get multiplied by it when they bounce. It being negative means it inverts the velocity.

The gravity logic actually is part of the velocity processing so that less velocity is given when the sprite is near the ground as it can cause it to continuously vibrate. So let's add that...

# Velocity
This works in a similar way to how it did in the previous part: the sprite only moves one pixel at a time. The difference this time is that the amount it moves in total varies based on its velocity.

Four sprite variables are needed: "xVel", "yVel", "detectX" and "detectY". The "vel" variables are the two different velocities: x and y. And the detect variables help keep the code organised by splitting the collision into the x and y tests. It's important later that the program knows if it touched the top or bottom, or, the left or the right. So they all go in the sprite "vars" property. You probably want to set one of the velocities to something so the sprite moves. You also might be able to figure out how to split the collision logic up, just provide the sprite object ("me") and use the "return" statement to return the boolean. If not, they look like this:
```
detectX: me => {
    let hWidth = me.width / 2;
    return me.x - hWidth <= 0 || me.x + hWidth >= game.width;
},
detectY: me => {
    let hHeight = me.height / 2;
    return me.y - hHeight <= 0 || me.y + hHeight >= game.height;
}
```
The code that defines the "hWidth" and "hHeight" variables has to be moved inside the function so it can access it. It also makes it tidier by grouping up the collision detection logic. The return statement means that when you run the function, it will output the value of the boolean. So you could do something like this: `if (me.vars.detectY(me)) {<code>};`

Three variables are needed for this: "xMove", "yMove" and "i". The move variables are how much the sprite is going to move each frame, so they're both set to their corresponding velocity variable. That's:
```
let xMove = me.vars.xVel;
let yMove = me.vars.yVel;
```

"i" is going to be used to keep track of how much of the gravity's been processed so far. So it should start at 0 because none of it's been processed yet. That's: `let i = 0;`.

Next we need a while loop, the xMove and yMove variables are going to be reduced as the movement is processed so the loop should stop once both of them. So that's:
```
while (xMove != 0 || yMove != 0) {

}
```

First, it needs to process the gravity. The sprite will move a pixel downwards each iteration, as long as it's not touching the ground. It will also stop going downwards once it's gone down enough (determined by the gravity variable). So that looks like this:
```
if (i < gravity) {
    if (! me.vars.detectY(me)) {
        i++;
        yMove++;
        me.vars.yVel++;
    }
}
```

Next, the amount for the sprite to move needs to be calculated. So make a variable called "move" but don't assign a value as if it was created in the if statement, it wouldn't be accessible. If the xMove variable is positive, move is calculated using `Math.min(xMove, 1)` otherwise it's `Math.max(xMove, -1)`. So that becomes:
```
let oldX = me.x;
let move;
if (xMove > 0) move = Math.min(xMove, 1);
else move = Math.max(xMove, -1);
```
Because the code is only one line in the if statements, it doesn't need the curly brackets or a return. You can use them if you like though. Also, note that the variable "oldX" is created, this is so the position can be reverted back later depending on some conditions.

Now the sprite can be moved based on the "move" variable. So that's:
```
me.x += move;
xMove -= move;
```
The second line reduces the xMove variable so the loop eventually ends.

This is then repeated for the y, creating similar code:
```
let oldY = me.y;
if (yMove > 0) move = Math.min(yMove, 1);
else move = Math.max(yMove, -1);
me.y += move;
yMove -= move;
```

# Bouncing
Ok, so I thought the bouncing was a bit off in the tutorial so I looked up how to make it and I apparently got it wrong. Credit to MDN's tutorial for this btw ([Found here](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript/Bounce_off_the_walls)). It's actually simpler than I thought: when the sprite hits the edge of the screen, you just invert the velocity of the axis it collided on. So it it hit the top or the bottom, the y velocity gets inverted.

So that can be implemented using two if statements in the while loop, one for the x and one for the y. That's done using the function we made earlier, "detectX". So that's `if (me.vars.detectX(me)) {}`. If that's true, it needs to invert the amount left to move (`xMove`), the x velocity and reset the x position (so it doesn't sink into the ground or the walls). That's:
```
xMove *= bounce;
me.vars.xVel *= bounce;
me.x = oldX;
```

Then an optional bit of code that cancels the bounce so it doesn't vibrate:
```
if (Math.abs(me.vars.xVel) < 0.2) {
    me.vars.xVel = 0;
}
```
You can try playing with the "0.2" value, higher numbers will mean the bounce cancels quicker. The "Math.abs" bit means that the result of it is always positive, so -1 becomes positive 1 etc.

Finally, copy and paste this code and rename it for the y axis. Your loop should look like this:
```
while (xMove != 0 || yMove != 0) {
    if (i < gravity) {
        if (! me.vars.detectY(me)) {
            i++;
            yMove++;
            me.vars.yVel++;
        }
    }
    let oldX = me.x;
    let move;
    if (xMove > 0) move = Math.min(xMove, 1);
    else move = Math.max(xMove, -1);

    me.x += move;
    xMove -= move;
    if (me.vars.detectX(me)) {
        xMove *= bounce;
        me.vars.xVel *= bounce;
        me.x = oldX;
        if (Math.abs(me.vars.xVel) < 0.2) {
            me.vars.xVel = 0;
        }
    }

    let oldY = me.y;
    if (yMove > 0) move = Math.min(yMove, 1);
    else move = Math.max(yMove, -1);
    me.y += move;
    yMove -= move;
    if (me.vars.detectY(me)) {
        yMove *= bounce;
        me.vars.yVel *= bounce;
        me.y = oldY;
        if (Math.abs(me.vars.yVel) < 0.2) {
            me.vars.yVel = 0;
        }
    }
    i++;
}
```

# Slowing down
Lastly, both velocities need to be reduced so that the sprite eventually stops. "*=" can be used to set something to its current value multiplied by the following number. I'm choosing "0.95", larger numbers will mean it takes longer to slow down. 1 means bouncing is the only way it'll slow down. Setting it above 1 will mean infinite momentum and might result in the game freezing (try it if you want). That's:
```
me.vars.xVel *= 0.95;
me.vars.yVel *= 0.95;
```
This goes after the while loop.

If you've done everything correctly, it should bounce off the sides of the screen. But it stops fairly quickly. In the [next part](https://github.com/hedgehog125/Bagel.js/wiki/Tutorial-part-6) we'll add some input so you can drag it. It's less complicated than this part, I promise!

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
                                const gravity = 1;
                                const bounce = -0.9;
                                const bounceCancel = 0.2;
                                
                                let xMove = me.vars.xVel;
                                let yMove = me.vars.yVel;
                                let i = 0; // Used for gravity
                                while (xMove != 0 || yMove != 0) {
                                    if (i < gravity) {
                                        if (! me.vars.detectY(me)) {
                                            i++;
                                            yMove++;
                                            me.vars.yVel++;
                                        }
                                    }
                                    let oldX = me.x;
                                    let move;
                                    if (xMove > 0) move = Math.min(xMove, 1);
                                    else move = Math.max(xMove, -1);

                                    me.x += move;
                                    xMove -= move;
                                    if (me.vars.detectX(me)) {
                                        xMove *= bounce;
                                        me.vars.xVel *= bounce;
                                        me.x = oldX;
                                        if (Math.abs(me.vars.xVel) < bounceCancel) {
                                            me.vars.xVel = 0;
                                        }
                                    }

                                    let oldY = me.y;
                                    if (yMove > 0) move = Math.min(yMove, 1);
                                    else move = Math.max(yMove, -1);
                                    me.y += move;
                                    yMove -= move;
                                    if (me.vars.detectY(me)) {
                                        yMove *= bounce;
                                        me.vars.yVel *= bounce;
                                        me.y = oldY;
                                        if (Math.abs(me.vars.yVel) < bounceCancel) {
                                            me.vars.yVel = 0;
                                        }
                                    }
                                    i++;
                                }

                                me.vars.xVel *= 0.95;
                                me.vars.yVel *= 0.95;
                            },
                            stateToRun: "game"
                        }
                    ]
                },
                vars: {
                    xVel: 60,
                    yVel: 0,
                    detectX: me => {
                        let hWidth = me.width / 2;
                        return me.x - hWidth <= 0 || me.x + hWidth >= game.width;
                    },
                    detectY: me => {
                        let hHeight = me.height / 2;
                        return me.y - hHeight <= 0 || me.y + hHeight >= game.height;
                    }
                }
            }
        ]
    },
    state: "game"
});
```
(I also added in a few more constants to tidy up the code)