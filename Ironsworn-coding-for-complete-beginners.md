So you'd like to change something about this system, but you don't know where to start?
Here's what to do.

## Install some tools

You'll need to install three programs on your computer before getting started.

1. [Visual Studio Code](https://code.visualstudio.com/) is a text editor, which you'll use to modify the system's code.
2. [GitHub Desktop](https://desktop.github.com/) is a tool we'll use to track changes, and send them back to GitHub.
3. [Node JS](https://nodejs.org/en/) is what we'll use to run a development server.
4. A chromium browser, like [Google Chrome](https://www.google.com/chrome/) or [Edge](https://www.microsoft.com/en-us/edge?form=MA13FJ).

## Get the code

Load up https://github.com/ben/foundry-ironsworn, and click the green "Code" button near the top.
In that menu, find and click "Open with GitHub Desktop," and follow the prompts to make a local copy of the repository.

Next you'll want to launch Visual Studio Code, and go to File > Open Folder.
Find the directory you just made with GitHub Desktop.

## Start Foundry

When doing development, it's best to keep a separate Foundry world.
Start up Foundry, make sure you've got the latest Ironsworn system, and create/open a fresh Ironsworn world to work in.
Then make sure you "log out" from the Foundry app; we'll be using a web browser for the rest.

## Launch the development server

In VS Code, open up the terminal (View > Terminal, or ctrl-backtick).
Type this command and hit enter:

```
npm install
```

This will download all of the libraries the system needs to create a build of itself.
Next, type this command:

```
npm start
```

This starts the development server, which sits in between your browser and Foundry, and provides some nice features for us to work with.

Now open up a browser window, and visit http://localhost:8080. You should see the familiar Foundry login window, so go ahead and log in as the gamemaster.

## Make a change

(TODO)