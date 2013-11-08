**To minimize frustration, we highly recommend that you use a Mac. If you must use Windows, please be prepared to spend time troubleshooting issues along the way.**

## Prerequisites
### Git, Ruby 2.0.0+, Rails 3.2.13+ (+ Homebrew on OS X)
**OS X**: Follow this tutorial to [set up a dev environment on OS X with Homebrew, Git, RVM, Ruby, and Rails](http://www.moncefbelyamani.com/how-to-install-xcode-homebrew-git-rvm-ruby-on-mac/)

**Windows**: Try [RailsInstaller](http://railsinstaller.org), along with some of these [tutorials](https://www.google.com/search?q=install+rails+on+windows) if you get stuck.

## Setup
### Sign up for a Heroku account
1. Go to [http://heroku.com](http://heroku.com) and sign up for an account.
2. Click on the link in the email from Heroku to confirm your account.
3. Visit your [Heroku account](https://dashboard.heroku.com/account) page.
4. Scroll all the way down to the Billing section, and click on "Add Credit Card."
A credit card is required to be able to add the necessary add-ons (even the free ones).

### Download and install the Heroku toolbelt for your OS
Instructions for Windows: https://toolbelt.heroku.com/windows

Instructions for Mac: https://toolbelt.heroku.com/osx

### Set up your Heroku account on your local machine

Launch the command line application on your computer.

**Mac**: Launch the application called `Terminal`, which is installed by default on all Macs. You can find it in the `Utilities` folder inside the `Applications` folder ([screenshot](http://www.moncefbelyamani.com/images/utilities-terminal.jpg)). You can also use Spotlight (click on the magnifying glass icon at the top right of your Mac's screen) to search for "Terminal", then press return to launch it. [iTerm2](http://www.iterm2.com/#/section/home) is another popular command line application for Mac.

**Windows**: Launch the `GitBash` application that was installed by the Heroku toolbelt. Depending on how you installed Ruby and Rails, you might have to use `cmd.exe` instead of `GitBash`. To launch `cmd.exe` (or MS-DOS), follow the instructions [here](http://www.computerhope.com/issues/chdos.htm) for the version of Windows you are using.

From now on, you will be copying and pasting (or typing) a lot of commands in your command line app. They will be designated in this tutorial like so:

```
$ some command you will run
```
Whether you're using Terminal on a Mac or GitBash on Windows, the `$` will appear automatically at the end of the [command prompt](http://en.wikipedia.org/wiki/Command-line_interface#Command_prompt) after every command that you run. If you're using `cmd.exe` on Windows instead of GitBash, the prompt will end with the `>` sign. For example, `C:\WINDOWS>`, as seen in this [screenshot](http://workbench.cadenhead.org/book/java2411/jdkhelp2.shtml).

You will not be copying and pasting or typing the `$`, only what comes after it. After entering the command, you will press "return" or "enter" on your keyboard to execute the command.

## Log in to Heroku via the command line
```
$ heroku login
```
Enter your Heroku email and password.

Press `Y` if you see this message about a public key:
```
Could not find an existing public key.
Would you like to generate one? [Yn]
```

## Clone the Ohana API repo to your computer
You can either do this via the command line or via github.com

**GitHub**:

Go to [https://github.com/codeforamerica/ohana-api](https://github.com/codeforamerica/ohana-api) and click on the `Clone in Desktop` button (see screenshot below). If prompted to install the GitHub application, do so.
![clone in desktop button on GitHub](https://www.evernote.com/shard/s4/sh/1f7bff50-7617-4a9d-b828-2accf3a95807/49742a31d0cc34dd98e860801232c63b/deep/0/codeforamerica-ohana-api.png)

**Command Line**:

Go to the directory (or folder) where you want to save the code for the ohana-api repository. I like to save all the projects I'm working on in a folder called "projects." On a Mac, if your "projects" folder is in your "Documents" folder, you would go to it with this command:
```
$ cd ~/Documents/projects
```
On a Mac, the `~` is a shortcut for your user folder.

On Windows, you would use this command:
```
$ cd /c/Documents/projects
```

Clone the app
```git
$ git clone https://github.com/codeforamerica/ohana-api && cd ohana-api
```

## Create an app on Heroku
```
$ heroku create
```

## Install the required add-ons
```
$ heroku addons:add mongolab