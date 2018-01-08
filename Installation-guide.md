## Step 1 - Installing Adobe PhoneGap

To get PhoneGap set up we can start with PhoneGap's own [installation guide](http://docs.phonegap.com/getting-started/1-install-phonegap/cli/). Do step 1 in this guide and install the PhoneGap CLI (Command Line Interface) and not the desktop application. Be sure to install the requirements stated in the guide ([Node.js](https://nodejs.org/en/) and [Git](https://git-scm.com/)) before you install the actual CLI. The reason why we don't use the desktop app is that of its limitations. The CLI is also more practical to use because we're going to work with Github's CLI anyway.  It's important to note that it takes a while to get used to these CLI:s, Github especially, because they do not have an intuitive interface. Rather, they have a lot of different commands that take some time to learn but are better in the long run. With that in mind don't be afraid to ask for help if things ever become confusing. Step 2 of the guide is installing PhoneGap's mobile app, which is a way for you to test your changes on your own device. We haven't tested it to a large extent yet, but it's basically the equivalent of a simple emulator that is also very easy to set up. Most of our testing is done in web browsers, but sometimes we need to emulate a real device to test or debug certain things. An emulator is not required to start working, but a very handy tool to have. Therefore, I would highly recommend setting one up and the PhoneGap app is an easy solution for this. How to use their app is described further in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow#step-2---starting-the-web-server) later on. 

## Step 2 - Cloning the Github repository

A repository or repo is, in other words, a Github project where all of our files are stored. When we talk about cloning a repo we mean downloading the project files to your computer and linking them with Github. We do this by using the Github command _clone_ that is executed in the Windows Command Prompt on Windows or the Terminal for macOS and Linux based systems. When executing a Github command you always use the prefix _git_ i.e. the syntax would be `git [command]`. Now, when cloning we also need to specify what repo we're going to clone. We can do this by using a special link that you can find on the repo's start page (the code tab), which is [here](https://github.com/fsek/app) for the F-app. On the right, there should be a big green button saying "Clone or download" that will give you the cloning link (see figure below). Make sure it says `Clone with HTTPS` at the top and not `Clone with SSH`.

![Cloning repository](http://i.imgur.com/fNF1NXy.jpg)

The last thing you need to do is to pick what directory you're cloning into i.e. where you want to save the project files. Personally, I have a folder on my desktop with both the app and web repo in it called "Spindel". Open the file explorer and copy the path to the folder you chose, which would be `C:\Users\fredr\Desktop\spindel\apptk` for me. Now, with all of this in mind, the syntax for the whole clone command is 

`git clone [repo cloning link] [directory path]`

Open up CMD/Terminal and execute the command and you should see it start downloading files. Feel free to start with the next step while you're downloading the files. If you've done everything correctly you should have a new app folder in the directory you chose.

## Step 3 - Creating a custom CMD/Terminal command

When you've successfully cloned the repo you'll have a local folder somewhere on your computer containing all the project files. Every time you start working you need to access that specific directory through the CMD/Terminal to host a web server (this will be explained further in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow)). Therefore, it's a good idea to make a custom command that will take you to this directory directly, so you'll avoid navigating there manually every time. How to do this is explained below for different operating systems.

### Windows

First, open the project folder in the file explorer, navigate to the www folder and copy its address from the top. The address should look something like `C:\...\app\www`. Open notepad, type `cd` (a CMD/Terminal command that changes directory) and paste the address. The file should now be looking something like this `cd C:\...\app\www`. Save the file on your desktop as `apploc.cmd` or with whatever name you see fit. Note that the filename must end with `.cmd` and have the type `All Files` (see figure below).

![Saving custom command file windows](https://i.gyazo.com/d3b97566f1f296c5ab4fb19560c7e5a7.png)

Now, go back to the file explorer and navigate to your `nodejs` folder in `Program Files`. It should have an address close to `C:\Program Files\nodejs`. Move the `apploc.cmd` file into that folder and try executing it in CMD by typing `apploc` and hitting return. If everything works you should see the current directory on the left-hand side change to the project's `www` folder.

### MacOS and Linux

How dis workz? Idk :(

## Step 4 - Installing a text editor

To actually start coding you also need a text editor, much like Eclipse for Java. For this project, I would recommend using [Sublime Text](https://www.sublimetext.com). Sublime is a solid editor that is very straightforward, easy to set up and is what I use personally. Another editor, that I think is generally better than Sublime, is [Atom](https://www.atom.io). I don't recommend Atom for this specific project though because its color theme bugs out with our special Template7 scripts. However, in other projects, I think Atom is better because it has more customizability and a nice integration with Github. If you have another editor that you prefer, that's perfectly fine too. Whatever editor you end up using just make sure to use our standard and set the tab width to two and indent using spaces (soft tabs). In Sublime you do this by going to `Preferences - Settings`, which should open a new sublime window with two columns. In the left column, there are the default settings and in the right your own personal settings. In the personal column you want to add 

`"tab_size": 2,`

`"translate_tabs_to_spaces": true`

Note, that you need to put a comma at the end of each line (except the last one) for the settings to apply.

<br>

Next, we'll take a look at how you actually use these systems in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow)