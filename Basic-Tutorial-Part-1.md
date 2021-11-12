# Standard web development setup
***
**More experienced web developers**: Feel free to do this your own way if you've done this before. Just **avoid** using **Safari** due to weird Audio behaviour in Bagel.js when using it. You can probably also skip reading any boxes that say "Basic Important". 
***
<br>

Usually for web development you'll want an IDE and a local server. But for the purpose of this tutorial, just a plain text editor (e.g notepad/notepad++ but **not** Word) is enough (although I'd recommend using an IDE such as VS Code or Atom to make development easier).

Then make a folder for the project somewhere where you can access it. e.g the files might go in Documents/JS/BagelJS_Tutorial (avoid using spaces in the folder and parent folder names as they can create issues when programming)

For this tutorial, I recommend using Chrome* with Firefox in a close second. Safari is potentially an option but has weird audio behaviour so sound won't work properly. And the game won't even run in Internet Explorer 11 because it's 8 years old at this point and it was even behind the standards then.

*Or another Chromium based browser. i.e Edge, Brave or Opera.
<br>
<br>

***
**Key Point**: Safari and particularly IE are bad.
***


If you're using Windows 10, you'll need to enable file extensions. Open file explorer and click on the view tab at the top, on the right there'll be 3 checkboxes, enable the one that says "File name extensions".

# index.html
***
**_Advanced_ Summary**: Create an index.html file with "assets/scripts/bagel.min.js" as an external script followed by your own script, either inline or external.
***
<br>


Next create a file called "index.html" and make sure that the extension is correct. So it's not "index.html **.txt** " or just "index" as these won't be read correctly by the browser.

<br>

***
**Explanation**: As the browser can't open folders as they aren't HTML files, basic website servers will send the index.html file located in that folder instead of the folder itself so the browser can understand it. This doesn't matter for this tutorial as we're opening the file directly but this will make it easier to host it properly if you decide to do that.
***

<br>

You don't need to understand this file too much as it's mostly the same for every Bagel.js game. So open the file and copy and paste this in:
```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Hello World</title>
    </head>
    <body>
        <script src="assets/scripts/bagel.min.js" type="text/javascript"></script>
        <script type="text/javascript">
            // This is where your code will go
        </script>
    </body>
</html>
```

If you double click the HTML file now, it should open in the browser. 

***
**_Basic_ Important**: Make sure it opened in one of the recommended browsers. If it didn't, make sure the browser is installed and opened, then drag the file into the URL bar and press enter.
***

If you look at the tab name, you should see it's called "Hello World". Try changing this by replacing the "Hello World" part in this line:

```html
<title>Hello World</title>
```

e.g replace it with
```html
<title>My Epic Bagel.js Game /s</title>
```

<br>

***
**Explaination**: HTML uses something known as tags, the name of the tag is the first word between the greater than and less than symbols. The next words are options (known as arguments in programming), these are followed by an equals and the value (usually contained within quotes). Most tags can contain things so will end with "</the tag name>", whatever is in between the opening and closing tags also affects the result of the tag, similar to an argument.

e.g

```html
<script src="assets/scripts/bagel.min.js" type="text/javascript"></script>
```

This is a "script" tag with 2 arguments: "src" and "type". src is an abbreviation for source and means a JavaScript file in this case (more on that in a minute) and is set to "assets/scripts/bagel.min.js". The type is technically optional but tells the browser that it's a JavaScript file. It doesn't have any contents and "</script>" is the closing tag.
***

<br>

If you save the file in your text editor and refresh in your browser, you should see the tab title update.

# Downloading Bagel.js

If you right click on the page and choose "Inspect", then click on the "Console" tab of what came up, you should see an error which says something like "Failed to load resource: net::ERR_FILE_NOT_FOUND", this is because the HTML is trying to access Bagel.js without it being downloaded first. So let's fix that...

As of November 2021, the best version to use can be downloaded <a href="https://raw.githubusercontent.com/hedgehog125/Bagel.js/dcdf9d2a44b2a6731004837f8d11511f2533a93e/bagel.min.js">here</a>. It's actually more stable than the main branch due to there being many bug fixes, but some features aren't finished like the WebGL renderer. Otherwise versions can be found in assets -> scripts in the repository.

In your project folder you've made, create a folder called "assets" and another folder in that called "scripts" and save the file here. Do this by clicking the link, then right clicking on a blank area on the new page (so it doesn't highlight) and choosing "Save As...". Make sure it's called "bagel.min.js" and doesn't have a .txt or any other unwanted extensions.

If you refresh the page, you should see the error disappear.

# The JavaScript

Finally, to make something appear on the screen, find an image online (there are some in this repository in "assets/imgs/") and save it in a new folder in "assets" called "imgs". This is where you should store all your images for this project.

You now need to tell Bagel.js to use the file. To do this, you need to make a game. This is done using `Bagel.init();` If you replace the bit of code near the bottom of your index.html file where it says "// This is where your code will go" with that and you save and refresh, you should get an error in the console.

***
**Key point**: The contents of this script tag is the main thing you'll be changing throughout this tutorial.
***

<br>

***
**Key point**: Bagel.js usually gives helpful errors. If you don't want to read a Stack Overflow answ... I mean read the documentation, putting something invalid in will usually provide some help. (not that there are any Stack Overflow answers for Bagel.js)
***

<br>

***
**Key point**: Most of the time when you want to tell Bagel.js to do something, you'll start the code with the prefix "Bagel.", "game." or "<insert sprite object here>."
***

<br>

If you look at the error, you should see the problem: you're supposed to provide an object instead of not providing anything as an argument. If you put "{}" between the brackets and reload, there should be a different error.

***
**_Basic_ Explanation**: the things between the brackets of a function are the arguments, similar to HTML arguments except they are specified in an order rather than by name and they are separated by commas. e.g `console.log("Hello world!");` provides console.log with one argument: the text (known as a string) "Hello world!". This is also useful for debugging as it lets you easily output information from your program to your browser console.
***

<br>

***
**_Basic_ Explanation**: "{}" is an empty object. An object is essentially the same thing as a dictionary, and a real life dictionary is a good way to think of them: a dictionary contains words (known as keys in programming in this context) and each word has some information about it (a value). Objects in JavaScript are defined using something known as JSON but they can also contain JavaScript. For example, a simple object looks like this:
```
{
    foo: 42
}
```

Where the item "foo" of the object is 42. Having newlines and spaces (indentation) outside of quotes is optional but makes your code much clearer. (you can use tabs or spaces, just be consistent) Here's a second example:
```
{
    foo: 42,
    hmm: "hmm"
}
```

Where "hmm" is some text (string) and has the value "hmm".
***

<br>

The error says the game needs an id. This is rarely used so it doesn't matter too much. "Game" will work just fine. If you add that by putting `id: "Game"` within the "{}" then you'll get yet another different error! As Bagel.js says in the error, there are 3 more required arguments: "state", "width" and "height". State is used for dividing the game up into separate states, e.g the menu and the game itself. Width is the width of the coordinate space (to do with how things are positioned) and the same goes for height. If you set the state to "game", the width to 800 (this is a number so it doesn't go in quotes) and the height to 450. Then save and reload and there's nothing. But there's also no error!

**The code**:

```js
Bagel.init({
    id: "Game",
    width: 800,
    height: 450,
    state: "game"
});
```

***
**Key point**: numbers don't go in quotes. Only strings do. There's also a difference between "42" and 42. The first is a string and the second is a number. This can create headaches if you're not careful as JavaScript lets you use them somewhat interchangeably. However, Bagel.js requires you use the correct one for its arguments which will hopefully make it less confusing, if creating more errors.
***

So, to finish up part 1, we need to create a sprite. Sprites are really important in Bagel.js as they're a simple way to display images. They (along with most things) are created in the "game" argument. If you want to be able to see the sprite, it needs an image. Images can be added in Game.game.assets.imgs. So create an object with the key "game". In the object, you can then put another object called "assets" and one more in that object called "imgs". It should be an array, which are made using an opening and closing square bracket, a bit like objects.

***
**Key point**: Arrays can also be called lists (there are some technical differences but they're similar). They contain items in an order. Like the values in objects, these items can be anything, including other arrays. Having arrays within arrays is called nesting. In JavaScript, square brackets are used to make arrays.
***

Your code should look like this:

```js
Bagel.init({
    id: "Game",
    width: 800,
    height: 450,
    game: {
        assets: {
            imgs: []
        }
    },
    state: "game"
});
```

Now we need to make an asset. It's going to be an image so it goes inside the square brackets (in Game.game.assets.imgs). Different assets sometimes take different arguments but every asset needs at least an "id" and a "src". "id" is short for identification, because that's what they do, they let you identify a particular asset so you can use it. They can also be considered a name but each id can only be used once (it has to be unique). The "src" is the same sort of thing as in the HTML earlier but this time it's referring to an image.

Assets are defined using an object again, so put "{}" in between the "[]" after "images: ". Put a new line in between them to keep things tidy. Then give it an id and an src. Set the id to something related to what the image is (you can use spaces here if you like). The src is then the src of the image file that you created earlier. e.g "assets/imgs/bagel.png". Make sure you include the file extension.

Looks something like this, (your id and src may be different though):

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
        }
    },
    state: "game"
});
```

Now you've got an asset, you can create a sprite that uses it. They're created in Game.game.sprites. It's an array so "[]", then put a new line in between them and create an object in the array with "{}". Give it an id and set the "img" argument to the id of the image you just added (in quotes). If you save and reload, it should still just be a blank screen. If you put "let game = " before Bagel.init (on the same line) and save and reload. If you put "game.game.sprites[0]" you should get an object displayed in the console, that means the sprite exists. So what's going on? Why isn't it visible? The answer is game states. If a sprite doesn't have an init script for the current game state, it will hide as it means it's inactive in that state. This can be fixed by creating an init script.

***
**Explanation**: Scripts are primarily used by sprites in Bagel.js. They allow you to run code in specific situations like when that state is switched to an "init" script or every frame with "main". They both contain a "stateToRun" argument and will only ever run when when the game's state matches it.
***

In the sprite, add an object called "scripts" with a property called "init" which is an array. Create an object in that with code being set to "null" (not a string so no quotation marks, it essentially means "nothing"). "stateToRun" should then be set to the initial game state (in Game.state). This means the script will run when the game starts but it won't run any JavaScript because the code is set to null. It will however, show the sprite, which is what we want. Do one last save and reload for part 1 and if you've done everything right, you should see your image in the centre of the screen.

**Completed code**:

```
let game = Bagel.init({
    id: "Game",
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
                    ]
                }
            }
        ]
    },
    state: "game"
});
```

# Summary

There was a lot in this first tutorial. Hopefully it wasn't too much. Don't worry though because a lot of these concepts are reused in later parts. [Part 2](https://github.com/hedgehog125/Bagel.js/wiki/Tutorial-part-2:-rotation) is also much shorter as making the image rotate doesn't take much more code.

***
**_Basic_ tip**: if you're making a bigger project, it's a good idea to put your JavaScript in a separate file to the index.html file to make things clearer. You can do this by making a file with a ".js" ending in "assets/scripts/". "main.js" or "index.js" is a good name. You can then link it in the HTML in the same way as Bagel.js is imported. Just copy that line and change the src to the path of your main file.
***