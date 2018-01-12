## Framework 7
[Framework7](http://framework7.io) is a framework for building iOS and Android apps in HTML. This is already installed and integrated into this GitHub repository, so you don't need to install anything locally to start using it. However, it is still a good idea to look through [Framework7's docs](http://framework7.io) to familiarize yourself with their different components and our app's structure. Almost all of our components in the app comes from Framework7, so if you ever wonder what certain things are or how they work you can most likely find information in their docs. 

## Template 7
Tempelte :)))

## Adobe PhoneGap
PhoneGap is what we use to build our apps for iOS and Android. PhoneGap takes our web application (this repo) and builds an actual app out of it that we can submit to the different app stores. We also use PhoneGap to host a local web server on our computer, which we use to "run" our app on. This is how we actually work in the app, but this will be explained further later on. Now, to install this you should follow step 1 [in this guide](http://docs.phonegap.com/getting-started/1-install-phonegap/cli/) and install the PhoneGap CLI (not the desktop application). Be sure to install the requirements stated in the guide ([Node.js](https://nodejs.org/en/) and [Git](https://git-scm.com/)) before you install the actual CLI. Step 2 is installing PhoneGap's mobile app, which is nice to have to test your changes on an actual device, but not required to start working.

## Github
Github is a version control system that makes it possible for a team of developers to work on the same project and edit the same files simultaneously. We do this by having a master version, i.e. the current state of the project, online in a repository or repo on Github's website. Then, everyone downloads or _clones_ the repo and edit their files locally. The changes you make locally will not affect the master version till you actively do so by uploading or _pushing_ your changes and merging them with the master version. Before you make changes though, you need to create a new version of the project or a _branch_ that diverges from the master version. That is, we take the project in its current state (master version) and edit it, but we do not save the changes directly to the master branch and update the current state of the project. Rather, we only update our own version on our own branch. 

When you're finished and happy with your changes you want to apply them to the master version and update the project. You do this by first updating our master branch by _pulling_ the latest version from the repo, in case someone has updated it while we were making our changes. Then, we apply the master branch on our branch or _rebase_ it and see if we have any conflicts with our changes. A conflict appears when the same file is edited in different ways. Github will show us these exact conflicts in the actual files and we can fix them. After that, we push the changes and update the project i.e the master branch. How this is done with commands is explained in
[Git workflow](https://github.com/fsek/web/wiki/Git-Workflow).

## J-toker
J-toker? Lel what a joker.