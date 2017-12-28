## Step 1 - Installing Adobe PhoneGap

To get PhoneGap set up we can start with PhoneGap's own <a href="http://docs.phonegap.com/getting-started/1-install-phonegap/cli/" target="_blank">installation guide</a>. Do step 1 in this guide and install the PhoneGap CLI (not the desktop application). Be sure to install the requirements stated in the guide ([Node.js](https://nodejs.org/en/) and [Git](https://git-scm.com/)) before you install the actual CLI. Step 2 of the guide is installing PhoneGap's mobile app. Their app makes it possible for you to test your changes on a real device. It is basically the equivalent of an emulator, but a bit easier to set up. This is an easy way to get a decent emulator running and . This is optional though and not required to start working, but a nice tool to have in your debugging arsenal.

## Step 2 - Cloning a Github repository

A repository or repo is, in other words, a Github project. This is where all of our files lie and where you are right now. When we talk about cloning a repo we mean downloading the project files locally on your computer and linking them with Github. We do this by using the Github command _clone_, which is executed in the Windows Command Prompt on Windows or the Terminal for MacOS and Linux based systems. When executing a Github command you always use the prefix _git_ i.e. the syntax would be _git [command] [options]_ (Explained more in the github page???). Now, when cloning we also need to specify what repo we're going to clone. If you ever unsure what a git command does you can always write _git [command] -h_ to get its description or just Google it. To specify what repo we want to clone we use a special link that you can find on the repo's start page (the code tab), which is <a href="https://github.com/fsek/app" target="_blank">here</a> for the F-app. On the right, there should be a big green button saying "Clone or download", which will give you the cloning link (see figure below). The last thing you need to do is to choose where to what directory. Open up CMD/Terminal and you should see 

![Cloning repository](http://i.imgur.com/fNF1NXy.jpg)

## Step 3 - Installing a text editor

To actually start coding you also need a text editor, much like Eclipse for Java. I would recommend using [Sumblime Text](https://www.sublimetext.com/) or [Atom](https://www.atom.io). They're both perfectly fine and it doesn't really matter which one you end up using, but personally, I prefer Sublime Text for this project. The reason is that the color theme bugs out for the Template7 scripts in the index.html file in Atom because of Template7 scripts as HTML. In other projects I prefer Atom because it has a nice integration with Github. Whatever text editor you pick make sure you set the tab width to two and indent using spaces (soft tabs). 

## Step 4 - Creating custom CMD/Terminal command

### Windows


### MacOS and Linux




Next, we'll take a look at how you actually use these systems in [Standard workflow](https://github.com/fsek/app/wiki/Standard-workflow)