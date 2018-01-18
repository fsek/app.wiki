## Step 1 - Installing Adobe PhoneGap

To get PhoneGap set up we can start with PhoneGap's own [installation guide](http://docs.phonegap.com/getting-started/1-install-phonegap/cli/). Do step 1 in this guide and install the PhoneGap CLI (Command Line Interface) and not the desktop application. Be sure to install the requirements stated in the guide ([Node.js](https://nodejs.org/en/) and [Git](https://git-scm.com/)) before you install the actual CLI. The reason why we don't use the desktop app due to its limitations and the same goes for Github's desktop application. It's important to note that it takes a while to get used to these CLI:s, Github especially, because they do not have an intuitive interface. Rather, they have a lot of different commands that take some time to learn but are better in the long run. With that in mind don't be afraid to ask for help if things ever become confusing. Step 2 of the guide is installing PhoneGap's mobile app, which is a way for you to test your changes on your own device. We haven't tested it to a large extent yet, but it's basically the equivalent of a simple emulator that is very easy to set up. For now, this will do perfectly fine though and I would recommend downloading it. How to use their app is described later on in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow#step-2---starting-the-web-server). 

## Step 2 - Cloning the Github repository

A repository or repo is, in other words, a Github project where all of our files are stored. When we talk about cloning a repo we mean downloading the project files to your computer and linking them with Github. We do this by using the Github command _clone_ that is executed in CMD on Windows or the Terminal for macOS and Linux based systems. When executing a Github command you always use the prefix _git_ i.e. the syntax would be `git [command]`. Now, when cloning we also need to specify what repo we're going to clone. We can do this by using a special link that you can find on the repo's start page (the code tab), which is [here](https://github.com/fsek/app) for the F-app. On the right, there should be a big green button saying "Clone or download" that will give you the cloning link (see figure below). Make sure it says `Clone with HTTPS` at the top and not `Clone with SSH`.

![Cloning repository](http://i.imgur.com/fNF1NXy.jpg)

The last thing you need to do is to pick what directory you're cloning into i.e. where you want to save the project files. Personally, I have a folder in documents with both the app and web repo in it called "Spindel". Open the CMD/Terminal and navigate to the directory of your choice. The commands that will be used to demonstrate this are `dir`, `ls`, `cd` and `mkdir`. On the left-hand side of the CMD/Terminal the current directory is displayed. The commands `dir`(Windows) and `ls` (Mac/Linux) does the same thing for different OS and shows the current directory's content. `cd` is a command that changes the current directory with the syntax `cd [directory]`. For example, if your current directory is `C:\Users\fredrik` then `dir` would show a list of all files and folders in your fredrik user folder, one of which would be `Documents`. If you want to enter `Documents`, i.e. change your current directory to `Documents`, you would execute

```
cd Documents
```

and the left-hand side would change to `C:\Users\fredr\Documents`. You can always go up one level in the directory tree with `cd ..` and, in this case, return to `C:\Users\fredr`. While in `Documents` you can execute 

```
mkdir Spindel
``` 

and create a new folder (make a directory) called "Spindel" in `Documents`. `dir` should now also show `Spindel` and `cd Spindel` will change the current directory to `C:\Users\fredr\Documents\Spindel`. Note that this will look a bit different for Mac and Linux and `C:\Users\fredr\` will be replaced with `~`. Now, when you've navigated to the directory you want to clone into, execute

```
git clone [repo cloning link]
```

and you should see it start downloading files. Note, that you should not keep the parentheses and replace `[repo cloning link]` with the link. Feel free to start with the next step while you're downloading the files. If you've done everything correctly you should have a new `app` folder in the directory you chose.

## Step 3 - Creating a custom CMD/Terminal command

When you've successfully cloned the repo you'll have a local `app` folder somewhere on your computer containing all the project files. Every time you start working you need to access that specific directory through the CMD/Terminal to host a web server (this will be explained further in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow)). Therefore, it's a good idea to make a custom command that will take you to this directory directly, so you'll avoid navigating there manually every time. How to do this is explained below for different operating systems.

### Windows

First, open the project folder in the file explorer, navigate to the `www` folder and copy its address from the top. The address should look something like `C:\...\app\www`. Open notepad, type `cd` and paste the address. The file should now be looking something like

```
cd C:\...\app\www
```

Save the file on your desktop as `apploc.cmd` or with whatever name you see fit. Note that the filename must end with `.cmd` and have the type `All Files` (see figure below).

![Saving custom command file windows](https://i.gyazo.com/d3b97566f1f296c5ab4fb19560c7e5a7.png)

Now, go back to the file explorer and navigate to your `nodejs` folder in `Program`/`Program Files`. It should have an address close to `C:\Program Files\nodejs`. Move the `apploc.cmd` file into that folder and try executing it in CMD by typing `apploc` and hitting return. If everything works you should see the current directory on the left-hand side change to the project's `www` folder.

### Linux

In Linux you'll do everything through the terminal, so open that up and make sure you're in your home directory. `~` is the notation for the home directory and should be shown before the dollar sign on the command prompt as `user@computer:~$`. Normally you're already in your home directory when you start the terminal, but if not execute the following to go there.

```
cd ~
```

Then, use `ls -a` to list all the files in the home directory. Adding the flag `-a` will show all the files, even the hidden ones which are marked with a dot prefix. After you've run `ls` you should see a file called `.bashrc`. If you don't see it you need to create it. You do this with the command `touch` as shown below. 

```
touch .bashrc
```

Before we continue with `.bashrc` you need to find the `www` folder in the `app` folder you've just cloned and copy its directory path. The easiest way to do this is to find it in `Files`, enter the `www` folder, right-click any file or folder inside it, go to `Properties` and copy the location string. It should look something like `/home/fredrik/Documents/Spindel/app/www`. Now, to create a new command you need to define it in the `.bashrc` file. The best way to do this is by a terminal text editor, like Nano. You open the file with Nano by entering

```
nano .bashrc
```

Now, navigate to the bottom of the file (it might be empty) with your arrow keys and add 

```
alias apploc='cd [www folder path]'
```

where `[www folder path]` is the location string you've just copied. Also, you paste into the terminal by hitting `Ctrl-Shift-V` on Linux and not `Ctrl-V`. To save the file you first exit by pressing `Ctrl-X` on your keyboard. It will then ask you if you want to save where you press your `y-key` for yes. Lastly, it will ask you what you want to save it as, which should be `.bashrc` and already filled in. Then, press `enter` to save the file. Restart the terminal and try executing `apploc`. If you've done everything correctly your current directory should now be the `www` folder. 

### Mac

Mac is a little bit different because here you have two alternatives. The first alternative is to do almost the exact same thing as for Linux. The only big differences is that the bash file is now called `.bash_profile` instead of `.bashrc` and that the `www` folder path might be a little bit different than the example. Another, smaller detail is that while in the home directory the command prompt would show `computer:~ user$` instead of `user@computer:~$` at the command prompt. The other alternative is running a command every time you open the terminal that you can add in the Terminal settings. First, open finder and navigate to the `www` folder in your recently cloned `app` folder and copy its path. The easiest way to do this is to enter the `www` folder, right-click any file or folder inside it, go to `Properties` and copy the location string. Now, go to `Terminal > Preferences`, click `Profiles` and then the `Shell` (or "Kommandtolk") tab. Under `Start`, check `Run command` and add 

```
cd [www folder path]
```

where `[www folder path]` is the location string you've just copied. Reopen the terminal and it should change your current directory to the `www` folder when it starts. Both these alternative are perfectly fine, but I would recommend the first one. The second one is probably a lot easier to do but has the downfall of only being executable once, at the start. Most of the time that is all you need though, so it doesn't really matter that much. Nothing stops you from doing both of them either and being a little bit cooler than everyone else.

## Step 4 - Installing a text editor

To actually start coding you also need a text editor, much like Eclipse for Java. For this project, I would recommend using [Sublime Text](https://www.sublimetext.com). Sublime is a solid editor that is very straightforward, easy to set up and is what I use personally. Another editor, that I think is generally better than Sublime, is [Atom](https://www.atom.io). I don't recommend Atom for this specific project though because its color theme bugs out with our special Template7 scripts. However, in other projects, I think Atom is better because it has more customizability and a nice integration with Github. If you have another editor that you prefer, that's perfectly fine too. Whatever editor you end up using just make sure to use our standard and set the tab width to two and indent using spaces (soft tabs). In Sublime you do this by going to `Preferences > Settings`, which should open a new sublime window with two columns. In the left column, there are the default settings and in the right your own personal settings. In the personal column, you want to add 

``` 
"tab_size": 2,
"translate_tabs_to_spaces": true
```

Note, that you need to put a comma at the end of each line (except the last one) for the settings to apply.

<br>

You have now installed everything that you need to get started. However, before you can continue you also need to be able to write some actual code. The F-app is built with HTML, CSS, and Javascript and if you're not familiar with these languages I would recommend going through some guides/tutorials [here](https://github.com/fsek/app/wiki/Get-started#recommended-learning-resources-and-code-references). Otherwise, we'll take a look at the [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow).