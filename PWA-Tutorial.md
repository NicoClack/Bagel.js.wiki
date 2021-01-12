# Introduction
PWAs are a relatively new web technology. They make websites into apps. To do this, they use a service worker to download resources to use and a manifest to determine how the app looks and behaves. This is normally a bit complicated to do, at least with the service worker. Fortunately, Bagel.js makes it really easy to generate one for your game.

Before you start, you should make sure that your game can at least initialise without any critical errors. Otherwise users may get stuck on a broken update and have to manually clear the site data.

# Bagel.pwa.init
If you try typing `Bagel.pwa.init();` into the console, you should get a whole bunch of warnings. That's because all the arguments are optional so you can test the game as you add the required things.

# Service worker
The first warning is because there's no service worker. This is probably the best place to start. You can generate one using `Bagel.pwa.generate.worker` as the warning says. If you run that function, it should give you all the arguments you need to provide: "game", "icons" and "extraFiles". The first argument is your game object, you've probably called it "game". The next is the src of the folder that will contain your icons so probably something like "assets/imgs/icons/", note that the slash at the end is optional. 
<br>
Finally, the extraFiles is an array of srcs for things like your your JavaScript files and your Bagel.js file. The index file, as well as any assets and plugins specified in your game are automatically added to the list of resources to cache, but Bagel.js doesn't know about the other files so you have to tell it. The code should look something like this:
```
Bagel.pwa.generate.worker(game, "assets/imgs/icons/", [
    "assets/scripts/main.js",
    "assets/scripts/bagel.js"
]);
```

One thing to note is that the srcs should be correct for how it'll be on proper website but not on your test server. However, service workers are disabled in debug mode anyway. More on that later.

If you follow the instructions given after running it, making sure to save the code you wrote for future use, you should end up with some code like this:
```
Bagel.pwa.init({
    worker: "worker.js",
    cacheStorageName: "Mincecraft cache"
});
```

Put that in your code, just after Bagel.init, and you should get...

# Icons
One less warning! Progress :P

The next step is to generate the icons for the PWA, like the warning says. So run `Bagel.pwa.generate.icons` and you should find it takes two arguments: "src" and "pixelArt". The src argument is just the src of the icon and the pixelArt argument is whether the icon is pixel art or not. If it is pixel art, Bagel.js won't use antialiasing on it so it won't come out blurry. It also won't complain about the resolution being too low as that's the point.

Run the code with the correct arguments, looking something like this:
```
Bagel.pwa.generate.icons("assets/imgs/mincecraft.png", true);
```

Once you enable automatic downloads, you should get a whole bunch of .png files. These are the icon scaled to different resolutions. Put these in a subfolder in your project folder and make sure none of the files have any extra numbers on the end. e.g: "144x144 (2).png" needs to be renamed to "144x144.png". Then set the "icons" argument in ```Bagel.pwa.init(...);``` to true.

# Manifest
Next is the manifest. `Bagel.pwa.generate.manifest` takes 4 required arguments. But there's also a bunch of others which are good for customisation. They mostly work the same way as how they normally work in manifests but the names are slightly tweaked so they use camel casing. The first argument is the src of the folder containing the icons, next is the name for the PWA, then a shortened version of it and then the starting URL for it. This is the src of what will be your index file. e.g:
```
Bagel.pwa.generate.manifest({
    icons: "assets/imgs/icons",
    name: "Mincecraft - A Minecraft ripoff",
    shortName: "Mincecraft",
    startURL: "https://hedgehog125.github.io/Mincecraft-PWA/",

    backgroundColour: "#202020",
    themeColour: "#202020",
    description: "A Minecraft ripoff",
    display: "fullscreen",
    orientation: "any"
});
```

It should download two different JSON files. The debug manifest is a slightly different version of the manifest with different srcs to make testing easier. Follow the instructions, save and reload and there should be less warnings yet again.

Some HTML will also be displayed for you to put in your index file (in the head tag). This sets the favicon to the same image as your PWA icon and sets the apple-touch-icons (because Safari still doesn't support the manifest for some reason). 

# Version
Next a version needs to be generated. Versions are important because they let you update your game. They're generated with `Bagel.pwa.generate.version` which takes the version name and an array of files that have changed. So you probably want to call it "1.0" (as a string) and no files have changed in this update as it's the first so it's just an empty array: "[]". Something like this: `Bagel.pwa.generate.version("1.0", []);`

Follow the instructions from it and you should be pretty much done.

# Multi tab storage name
Save and reload and you should see the top warning is about the multi tab storage name. This just allows Bagel.js to detect when there are multiple tabs of your game open and give a warning. It needs to be unique to this game as it's shared on the website you're using. You probably want to call it something like "<game name> multitab".

# Minify
The next warning is about minifying your code. This is good practice as it reduces the file size without really any downsides. You should make sure to keep a copy of your original non-minified code though as it's difficult to work with once it's minified. You can minify your code with an online tool. They all work pretty much the same, just search "javascript minifier" and paste your code into it, then copy and paste the output into the file. You might also want to do this with your HTML, although it probably won't reduce the size as much. Search something like "HTML minify". Once you're done, make sure you're using a minified version of Bagel.js (not really any reason not to in the first place anyway) and set "minified" to true.

# Disable debug mode
Finally, you can disable debug mode by setting "debug" to false. Debug mode should be enabled for development as it stops the service worker from caching resources which would make development annoying. However, it should be off when you release your game otherwise the PWA won't work offline.


# A few things to note
And that's it. You'll need to generate a new service worker (unless you haven't added any new files) and update every time you update your game. Do this in the same way but set the 3rd argument to the contents of the versions file and make sure the version name is unique to that version. If you did it properly, the version number will increase by 1 each time (you'll need to set it to what Bagel.js says to set it to though). Use this to make sure you provided the correct arguments by checking if the version number Bagel.js provided is the same as your current version number plus 1.

Hopefully that wasn't too complicated, it should be much easier next time when you know what you're doing. Enjoy your shiny new PWA!