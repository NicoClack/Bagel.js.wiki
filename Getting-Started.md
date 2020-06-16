# Basic JavaScript setup
Ok, so first you'll need the usual stuff: a text editor and a http server for your project folder.
Atom's a good IDE if you don't have a paid one, but notepad or just a plain text editor will also work but might be slower to program in.

Then make a folder for the project somewhere where you can access it.

For the server, if you've got [Python](https://www.python.org/) installed, you can just enter your project directory by typing "cd" into a bash terminal, followed by a space and then dragging the project folder onto the window. This will complete the path. Then press enter. Now that you're in the folder, you can use `python -m SimpleHTTPServer` to start a server. Then just put the URL it outputs into your browser and press enter. (you'll probably get a file browser type thing, but there won't be any files as you haven't made any yet) Note: You can only access this on the computer that's hosting it.

Alternatively, you can use [Node.js](https://nodejs.org/en/) to host a server on your LAN. Put `npm install --global http-server` into a Bash terminal (assuming you've got Node installed first) (not needed if you've already installed http-server). Then type "http-server" followed by a space and then drag the folder onto the terminal window. Press enter and it should be running. Copy and paste (might need to use shift+ctrl+c in the terminal) the URL it outputted into the browser and you should see a file explorer type thing but without any files.

You can stop both of these servers by going back to the terminal and pressing ctrl+c.