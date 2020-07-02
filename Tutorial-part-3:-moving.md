As we covered in the last tutorial, sprites have a "angle" property which allows you to rotate it. Sprites also have (among other properties) an "x and a "y" property. These define its position on the canvas. The Bagel.js coordinate space looks like this: <br>
![Coordinate diagram](https://miro.medium.com/max/1668/1*o1I8eC5nQdyuAABzJYg3iQ.png)
<br>
[Credit](https://medium.com/over-engineering/getting-started-with-drawing-on-the-android-canvas-621cf512f4c7)
<br>
0,0 is the top left corner. The y value increases as you go down and the x increases as you go right.

The x and y coordinates use the centre of the image so the centre of the image will always be on that coordinate. They both default to "centred" which means they'll be set to half of their corresponding dimension. e.g the x coordinate is set to half of Game.width and the y is set to half of Game.height. You can also set it to a function in a similar way to the script in part 2 but you can't use scripts. It's called once Bagel.js is ready with the sprite object followed by the game as its arguments.

Anyway, if you set the "x" and "y" property of the sprite to "centred", either by setting it in the JSON or typing "game.game.sprites[0].x = "centred";" into the console, where "game" is your game object and the 0 means the first sprite created. You should notice nothing happens, that's because when you don't specify an optional argument in Bagel.js, it defaults to a value. In this case, it defaults to "centred". You might have noticed though how if you type "game.game.sprites[0].x;" into the console, it doesn't return "centred", it returns a number, specifically half of its corresponding game dimension. Some sprite properties do this in Bagel.js, but don't worry, it'll always be a number when you try to access it.

So, try setting the x and y values to different numbers and watch the sprite move around the screen. You can also change the values in the script to create some animation. Try leaving the x alone, setting the y to 0 and then putting "me.y++;" in your "main" sprite script, where "me" is the first argument provided again.

[Part 4](https://github.com/hedgehog125/Bagel.js/wiki/Tutorial-part-4:-bouncing-bagel)

Code:
```
Bagel.init({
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