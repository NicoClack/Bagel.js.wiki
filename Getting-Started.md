# Basic JavaScript setup
Ok, so first you'll need the usual stuff: a text editor and a http server for your project folder.
Atom's a good IDE if you don't have a paid one, but notepad or just a plain text editor will also work but might be slower to program in.

Then make a folder for the project somewhere where you can access it.

For the server, if you've got [Python](https://www.python.org/) installed, you can just enter your project directory by typing "cd" into a bash terminal, followed by a space and then dragging the project folder onto the window. This will complete the path. Then press enter. Now that you're in the folder, you can use `python -m SimpleHTTPServer` to start a server. Then just put the URL it outputs into your browser and press enter. (you'll probably get a file browser type thing, but there won't be any files as you haven't made any yet) Note: You can only access this on the computer that's hosting it.

Alternatively, you can use [Node.js](https://nodejs.org/en/) to host a server on your LAN. Put `npm install --global http-server` into a Bash terminal (assuming you've got Node installed first) (not needed if you've already installed http-server). Then type "http-server" followed by a space and then drag the folder onto the terminal window. Press enter and it should be running. Copy and paste (might need to use shift+ctrl+c in the terminal) the URL it outputted into the browser and you should see a file explorer type thing but without any files.

You can stop both of these servers by going back to the terminal and pressing ctrl+c.

The browser you use doesn't really matter, some features might not work in browsers other than chrome (it also runs best in chrome) (or chromium based browsers). Just make sure you're using an up-to-date browser and you're not using Internet Explorer! (argh)

# Downloading Bagel.js

In the root directory of this repository (on GitHub), there are two files: "bagel.js" and "bagel.min.js", min.js is smaller but has the downside of being really hard to understand. Most of the time, you'll probably want this file. You can download it by either by clicking on the file, clicking "Raw" and then right clicking and choosing "Save As...". You can also clone or download the whole repository and do it that way.

The file needs to be within the project folder in order for the website to be able to access it. I suggest making a folder called "assets" in your project folder and then making another in that folder called "scripts" and putting the file in there. Just remember where it is.

# index.html

Next you need the main file: the index.html file. Open the folder in your text editor (if it supports it) and make a file called "index.html" and put it in the root of your project folder. The extension is important as otherwise it won't work properly. Some operating systems hide extensions so it might actually be called "index.html.txt" if it's not working so be careful. It doesn't have to be called index but you won't have to type the file name into the URL if you call it this.

It now needs some HTML but most of the time this will be fine for Bagel.js projects:
```
<!DOCTYPE html>
<html lang="en" dir="ltr">
    <head>
        <meta charset="utf-8">
        <meta name="description" content="
|good practice, a brief description of what this page is. Used in search engines|
        ">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>
|good practice, the text that should display on its browser tab|
        </title>
    </head>
    <body>
        <script src="
|required, the src of the Bagel.js file|
        " type="text/javascript"></script>
        <script type="text/javascript">
            // This is where your code will go
        </script>
    </body>
</html>
```

Each bit with the pipe characters ("|") should be or must be filled in as described by them. If you don't want to fill in an optional one, delete that line, the line before and the line after it. You should also delete the new lines between the line above and below if you're filling it in.

_**Key point**: an src is a relative path. Think of it as which folders you have to click on in order to get to the file and, in the case of the index.html file, starting at the root directory. Most of the time, the code src will be "assets/scripts/bagel.min.js". "../" can also be used to move back a directory but it won't allow you to access a file outside the root directory._

_**Key point**: quotation marks are used both in JavaScript and HTML (also css). You can use either double or single quotes, just make sure to end with the same one as what you started with. Apostrophes are the same character as a single quote so they can sometimes mess up your strings of text. You can also put a backslash "\" before a quotation mark to stop the browser from ending your string. (this is called escaping). Everything you need to fill out in this template is a string and quotation marks are already provided._

If you refresh your page once you've saved the file. It should now be completely blank. Your title will show up on the tab though if you chose to fill it in.

# The JavaScript

Finally, to make something appear on the screen, find an image online (there are some in this repository in "assets/imgs/") and save it in a new folder in "assets" called "imgs". This is where you should store all your images for this project.

You now need to tell Bagel.js to use the file. To do this, you need to make a game. You can have multiple games on the same page if you like. This is done using `Bagel.init();` If you replace the bit of code near the bottom of your index.html file where it says "// This is where your code will go" with that and you save and refresh, still nothing will happen. Open the console however, either by using your browser's shortcut or right clicking on the page, choosing "Inspect" or "Inspect Element" and clicking on "Console" on the window that came up. There should be an error.

_**Key point**: Bagel.js usually gives helpful errors. If you can't be bothered to read the documentation, putting something invalid in will usually provide some help._

_**Key point**: "Bagel" is the prefix for most of Bagel.js' functions. (games also have functions as well as sprites)_

If you look at the error, you should see the problem: you're supposed to provide an object instead of not providing anything as an argument. If you put "{}" between the brackets and reload, there should be a different error.

_**Key point**: the things between the brackets of a function are the arguments, these are separated by commas. e.g `console.log("Hello world!");` provides console.log with one argument: the string "Hello world!". If you run this by putting it in your code or by putting it into the console and pressing enter, you'll see that string in the console. This is useful for debugging (fixing problems in your code)._

_**Key point**: "{}" is an empty object. An object is essentially the same thing as a dictionary (objects are a bit more general apparently), and a dictionary is a good way to think of them. A dictionary contains words (which are known as keys in programming) and each word has some information about it. Objects in JavaScript are defined using JSON but they can also contain JavaScript. For example, a simple object looks like this:_
```
{
    foo: 42
}
```

Where the item "foo" of the object is 42. Having newlines and indentation is optional but makes your code much clearer. Here's a second example:
```
{
    foo: 42,
    hmm: "hmm"
}
```

Anyway, the game needs an id. This allows you to target it, although most of the time the game variable is used. "Game" will work just fine. If you add that by putting 'id: "Game"' within the "{}" then you'll get yet another different error! The "state" argument is the only other required argument but the "game" argument is where most things are in so it's quite important. If you replace your JavaScript with this template (in the same way as before), you should get something onscreen:
```
Bagel.init({
    id: "Game",
    game: {
        assets: {
            imgs: [
                {
                    id: "Bagel",
                    src: "../assets/imgs/bagel.png"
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

_**Note**: if you're making a bigger project, it's a good idea to put your JavaScript in a separate file to the index.html file to make things clearer. You can do this by making a file with a ".js" ending in "assets/scripts/". "main.js" or "index.js" is a good name. You can then link it in the HTML in the same way as Bagel.js is imported. Just copy that line and change the src to the src of your main file._