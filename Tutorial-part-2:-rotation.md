Don't worry, this part's much simpler.

So, as you might remember from part one, the sprite has a script which makes it active. We can then use a different type of script in the same syntax to make the sprite do something each frame. These are called "main" scripts. So add an array called "main" into the sprite's scripts property and create a script in the same syntax as before. The state should be the same but the "code" needs to be different. The code argument is a function, Bagel.js calls it every frame which allows your sprite to do stuff. Functions (in the new ES6 syntax at least) are created by having the arguments in brackets separated by commas followed by "=>" (called an arrow) then an opening and closing burly bracket ("{}"). Bagel.js calls the function with 3 arguments: the sprite, the game and the step function (useful for organising code). For this part, only the first argument (sprite) is needed. Because of this, the brackets around the arguments can be dropped. So it becomes "me => {}". You can call each argument whatever you want, just remember you'll probably need to refer to it in the function. "me" is a good name because it's short and you'll probably want to refer to it a lot.

_**Key point**: Functions are used a lot in Bagel.js. Make sure you know how to use them._

The actual code itself is really simple. It's just "me.angle++;", where "me" is the first argument provided in the function. What this code does is rotate the sprite by changing its angle each frame. Its angle is accessed by "me.angle" and the "++" bit is a shortcut for increasing it by 1. This code is then equivalent to "me.angle = me.angle + 1;". If you put the shorter version in the curly brackets of the function, save and reload and you should see it slowly rotates.

_**Key point**: Semicolons go on the end of most lines. They help the browser understand the code a bit. How often you use them sometimes varies from person to person but my rule is put a semicolon there if when you remove the new line in between that line and the next line and it doesn't run, it needs a semicolon._

_**Tip**: You can also increase variables by using this template: "<variableName> += <amount>;"_

And, that's it. Simple right? [Part 3](https://github.com/hedgehog125/Bagel.js/wiki/Tutorial-part-3:-moving)'s also quite easy.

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
                y: 0,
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
                                me.angle++;
                                me.y++;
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