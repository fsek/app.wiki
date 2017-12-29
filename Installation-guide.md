## Step 1 - Installing Adobe PhoneGap

To get PhoneGap set up we can start with PhoneGap's own [installation guide](http://docs.phonegap.com/getting-started/1-install-phonegap/cli/). Do step 1 in this guide and install the PhoneGap CLI (not the desktop application). Be sure to install the requirements stated in the guide ([Node.js](https://nodejs.org/en/) and [Git](https://git-scm.com/)) before you install the actual CLI. Step 2 of the guide is installing PhoneGap's mobile app. Their app makes it possible for you to test your changes on a real device and it's an easy way to get a decent "emulator" running. This is optional though and not required to start working, but a nice tool to have in your debugging arsenal. How this works ainfwaf

## Step 2 - Cloning the Github repository

A repository or repo is, in other words, a Github project. This is where all of our files lie and where you are right now. When we talk about cloning a repo we mean downloading the project files locally on your computer and linking them with Github. We do this by using the Github command _clone_, which is executed in the Windows Command Prompt on Windows or the Terminal for macOS and Linux based systems. When executing a Github command you always use the prefix _git_ i.e. the syntax would be `git [command] [options]`. Now, when cloning we also need to specify what repo we're going to clone. We can do this by using a special link that you can find on the repo's start page (the code tab), which is [here](https://github.com/fsek/app) for the F-app. On the right, there should be a big green button saying "Clone or download" that will give you the cloning link (see figure below). Make sure it says `Clone with HTTPS` at the top and not `Clone with SSH`.

![Cloning repository](http://i.imgur.com/fNF1NXy.jpg)

The last thing you need to do is to pick what directory you're cloning into i.e. where you want to save the project files. Personally, I have a "Spindel" folder on my desktop with the app and web repo in it. Open the file explorer and copy the path to the folder you chose, which would be `C:\Users\fredr\Desktop\spindel` for me. Now, with all of this in mind, the syntax for the whole clone command is `git clone [repo cloning link] [directory path]`. Open up CMD/Terminal and execute the command and you should see it start downloading files. If you've done everything correctly you should have a new app folder in the directory you chose.

## Step 3 - Creating a custom CMD/Terminal command

When you've successfully cloned the repo you'll have a local folder somewhere on your computer containing all the project files. Every time you start working you need to access that specific directory through the CMD/Terminal and host a web server, which will be explained further in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow). Therefore, it's a good idea to make a custom command that will take you to this directory directly, so you'll avoid navigating there manually every time. How to do this is explained below for different operating systems.

### Windows

First, open the project folder in the file explorer, navigate to the www folder and copy its address from the top. The address should look something like `C:\...\app\www`. Open notepad, paste the address and write `cd`, a CMD/Terminal command that stands for change directory, before it. The file should now be looking something like this `cd C:\...\app\www`. Save the file on your desktop as `apploc.cmd` or with whatever name you see fit. Note that the filename must end with `.cmd` and have the type `All Files` (see figure below).

![Saving custom command file windows](https://i.gyazo.com/d3b97566f1f296c5ab4fb19560c7e5a7.png)

Now, go back to the file explorer and navigate to your `nodejs` folder in `Program Files`. It should have an address close to `C:\Program Files\nodejs`. Move the `apploc.cmd` file into that folder and try executing it in CMD by typing `apploc` and hitting return. If everything works you should see the current directory on the left-hand side change to the project's directory.

### MacOS and Linux

How dis workz? Idk :(

## Step 4 - Installing a text editor

To actually start coding you also need a text editor, much like Eclipse for Java. For this project, I would recommend using [Sumblime Text](https://www.sublimetext.com). Sublime is a solid editor that is very straightforward, easy to set up and is what I use personally. Another editor, that I think is generally better than Sublime, is [Atom](https://www.atom.io). I don't recommend Atom for this specific project though because its color theme bugs out with our special Template7 scripts. However, in other projects, I think Atom is better because it has more customizability and a nice integration with Github. If you don't like any of these editors and have your own preference that's perfectly fine too. Whatever editor you end up using just make sure to set the tab width to two and indent using spaces (soft tabs), it's our standard. In Sublime you do this by going to `Preferences - Settings`, which should open a new sublime window with two columns. In the left column are the default settings and the right your own personal user settings. In the personal column you want to add `"tab_size": 2,` and `"translate_tabs_to_spaces": true`. Note, that you need to put a comma at the end of each line (except the last one) for the settings to apply.

<br>

Next, we'll take a look at how you actually use these systems in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow)