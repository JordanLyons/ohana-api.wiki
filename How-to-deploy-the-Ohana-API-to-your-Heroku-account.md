If you're just looking to deploy the app to try it out, you're in the right place.

# Fast track
If you've successfully deployed apps to Heroku on the computer you're using now, simply run these commands from the directory of your choice:

Copy the app to your computer:
```bash
$ git clone https://github.com/codeforamerica/ohana-api && cd ohana-api
```
Create your app on Heroku:
```bash
$ heroku apps:create your_app_name
```
If you're deploying with your own dataset, follow the instructions in [Populating the Postgres database from a JSON file](https://github.com/codeforamerica/ohana-api/wiki/Populating-the-Postgres-database-from-a-JSON-file), then put your JSON file in the [data](https://github.com/codeforamerica/ohana-api/tree/master/data) directory, then replace `sample_data.json` in [setup_db.rake](https://github.com/codeforamerica/ohana-api/blob/master/lib/tasks/setup_db.rake#L13) with the name of your own JSON file.

Now run this command:
```
$ script/setup_heroku your_app_name
```
This [script](https://github.com/codeforamerica/ohana-api/blob/master/script/setup_heroku) should take between 4 and 5 minutes to complete. When it's done, [launch the app](https://github.com/codeforamerica/ohana-api/wiki/How-to-deploy-the-Ohana-API-to-your-Heroku-account#launch-the-app).

Note that the script uses the free plan of the "SearchBox ElasticSearch" add-on, which might raise an error if the size of your Elasticsearch index is too big. The error in the Heroku logs might look something like this:
```
[ERROR] 400 > {"status":"error", "message":"You have reached your maximum storage size, 
upgrade your plan for more storage"}, retrying (1)...
```
The solution for now is to upgrade to a paid plan, but keep in mind that we are working on replacing MongoDB and Elasticsearch with Postgres. This migration should hopefully be done by mid-April 2014.

# Beginners
Don't be daunted by the length of this tutorial. I'm very thorough and I explain things along the way so you're not just blindly running commands.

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

**Windows**: Launch the `Git Bash` application that was installed by the Heroku toolbelt. There should be a shortcut to the `Git Bash` app on your Desktop ([screenshot of the icon](http://d.pr/i/X9gP)). If the commands in the sections below don't work in Git Bash, you might have to use `cmd.exe`. To launch `cmd.exe` (or MS-DOS), follow the instructions [here](http://www.computerhope.com/issues/chdos.htm) for the version of Windows you are using.

From now on, you will be copying and pasting (or typing) a lot of commands in your command line app. They will be designated in this tutorial like so:

```
$ some command you will run
```
Whether you're using Terminal on a Mac or Git Bash on Windows, the `$` will appear automatically at the end of the [command prompt](http://en.wikipedia.org/wiki/Command-line_interface#Command_prompt) after every command that you run. If you're using `cmd.exe` on Windows instead of Git Bash, the prompt will end with the `>` sign. For example, `C:\WINDOWS>`, as seen in this [screenshot](http://workbench.cadenhead.org/book/java2411/jdkhelp2.shtml).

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
You can either do this via the command line or via github.com. If you don't already have a GitHub account or the GitHub application for Mac or Windows, then the command line will probably be faster.

**Command Line**:

Go to the directory (or folder) where you want to save the code for the ohana-api repository. I like to save all the projects I'm working on in a folder called "projects." Whether you're using Terminal on a Mac, or Git Bash on Windows, if your "projects" folder is in your "Documents" folder, you would go to it with this command:
```
$ cd ~/Documents/projects
```
`cd` stands for "change directory", and the tilde `~` is a Unix shortcut for your user's [home directory](http://en.wikipedia.org/wiki/Home_directory).

If you don't already have a folder called "projects," you can create it with this command:
```
$ mkdir projects
```
If you're not already in the "Documents" folder, you can go to the "Documents" folder and create the "projects" folder in it with one command by using the handy `&&` in Unix, which lets you combine commands like so:

```
$ cd ~/Documents && mkdir projects
```
To see which folder you're in at any given time, use this command:
```
$ pwd
```
`pwd` stands for "print working directory."

To view the contents of a directory:
```
$ ls
```

Now that we've covered a few Unix basics, you can clone the app:
```git
$ git clone https://github.com/codeforamerica/ohana-api && cd ohana-api
```
You can skip to the [create an app on Heroku](https://github.com/codeforamerica/ohana-api/wiki/How-to-deploy-the-Ohana-API-to-your-Heroku-account#create-an-app-on-heroku) section now.

**GitHub**:

If you don't already have a GitHub account, [sign up](https://github.com) for one, then sign in.

Go to [https://github.com/codeforamerica/ohana-api](https://github.com/codeforamerica/ohana-api) and click on the `Clone in Desktop` button (see screenshot below). If prompted to download "GitHub for Mac" or "GitHub for Windows," do so and install the app.
![clone in desktop button on GitHub](https://www.evernote.com/shard/s4/sh/1f7bff50-7617-4a9d-b828-2accf3a95807/49742a31d0cc34dd98e860801232c63b/deep/0/codeforamerica-ohana-api.png)

Once GitHub is installed and running, log in with your GitHub credentials.

If GitHub for Mac or Windows doesn't automatically start cloning ohana-api, go back to [https://github.com/codeforamerica/ohana-api](https://github.com/codeforamerica/ohana-api) and click on the `Clone in Desktop` button. On Windows, if you get a prompt asking you if you want to allow the website to open a program, click `Allow`. On Windows, the GitHub app should now start cloning ohana-api. When it's done, you will have an `ohana-api` folder under `/Documents/GitHub` in your user's home directory. On a Mac, GitHub lets you choose the destination folder. 

On Windows, go to the "ohana-api" folder by entering this command in Git Bash:
```
$ cd ~/Documents/GitHub/ohana-api
```
On a Mac, if you chose a different destination, `cd` to it in Terminal.

## Create an app on Heroku
```
$ heroku create
```
Make a note of your app name, as you will need it in the next step.

From now on, all the heroku commands you will run will assume that you only have one app in your Heroku account. If you have multiple apps in your Heroku account, you will need to append the app name to the end of the command, like this:
```
$ heroku command --app app-name
```

## Set the required environment variables on Heroku
Environment variables allow you to keep sensitive and confidential information such as passwords, API keys, and secret tokens out of your public GitHub repository. They also allow you to define parameters that could change depending on the environment. For example, since the Ohana API is an open-source project that can be deployed by different people on different domain names, we wouldn't want to hardcode the URL for the API. So, in the [production.rb](https://github.com/codeforamerica/ohana-api/blob/master/config/environments/production.rb#L79) file, instead of setting `config.api_base_host` to `ohanapi.herokuapp.com/api` (which is the URL of the original Ohana API), we set it to `ENV["API_BASE_HOST"]` and let people like you, who want to deploy their own version of the API, to set the `API_BASE_HOST` environment variable to their own domain name. Read more about this recommended practice in the [Config section of The Twelve-Factor App](http://12factor.net/config).

Now that we understand why, let's set our first environment variable, `API_BASE_HOST`:

```
$ heroku config:set API_BASE_HOST=your_heroku_app_name.herokuapp.com/api
```
`your_heroku_app_name` is the name of the Heroku app you created in the previous step. It's usually made up of two words and a number separated by dashes, like `buffalo-springs-1234`. If you will be using a custom domain name for your deployment of the API, then replace `your_heroku_app_name.herokuapp.com` with your domain name. For example, if your domain name is `www.example.com`, then you would set the API_BASE_HOST like this:
```
$ heroku config:set API_BASE_HOST=www.example.com/api
```
The next variable is very similar, but instead of copying and pasting the command below and having to enter your Heroku app name all over again, you can use the very handy Unix shortcut to go back to your previous command with the `up` arrow key. Terminal on Mac and Git Bash on Windows keep track of your commands, so you can navigate between them with the `up` and `down` arrow keys. To place the cursor inside the command, you can use the `left` and `right` arrow keys. To move the cursor back or forward one word at a time, you can use `Alt-B` and `Alt-F` on Windows, or the very awkward `Esc-B` and `Esc-F` in Terminal on a Mac. While you can keep holding down the `Alt` key on Windows and pressing `B` or `F` to navigate, on a Mac you have to release and press `Esc` each time. Luckily, there is a way to configure a different keyboard shortcut that won't result in carpal tunnel syndrome, but that's for another tutorial.
```
$ heroku config:set API_BASE_URL=http://your_heroku_app_name.herokuapp.com/api/
```
And another similar one:
```
$ heroku config:set MAILER_URL=your_heroku_app_name.herokuapp.com
```
The next two variables require that you generate a random 128-character string. There are many ways to [generate a random string from the command line](http://www.howtogeek.com/howto/30184/). Here is one of them that should work on both Mac and Windows:
```
$ cat /dev/random | LC_CTYPE=C tr -dc "[:alnum:]" | head -c 128 && echo
```
If that doesn't work, you can generate a random string on the [Random String Generator](http://thelostsite.net/tools/random-string-generator/) website. Type in "128" in the "String Length" field, uncheck the "Uppercase Letters (A-Z)" checkbox, then click the "Generate" button, as seen in the screenshot below. 

Whether you generated the string from the command line or the website, copy the string, then paste it after the `=` in the command below:

```
$ heroku config:set DEVISE_SECRET_KEY=your_random_string
```
Generate another random string, then paste it in this command:
```
$ heroku config:set SECRET_TOKEN=your_other_random_string
```

![random string generator](https://www.evernote.com/shard/s4/sh/91fb76cd-3eed-4bf0-a40e-fa1d13cd3bb8/b37aba6edfc5990850308bad0df1a739/deep/0/Random-String-Generator---The-Lost-Site.png)

## Install the required add-ons
Heroku add-ons provide a very convenient and easy way to use various development tools. [Mongolab](https://addons.heroku.com/mongolab) allows you to store the data in a MongoDB database. [Redis To Go](https://addons.heroku.com/redistogo) is a key-value store that the app uses to keep track of rate limits and for caching geocoding requests. [Mandrill by MailChimp](https://addons.heroku.com/mandrill) is used to send emails to developers when they sign up for an API account.
```
$ heroku addons:add mongolab
$ heroku addons:add redistogo
$ heroku addons:add mandrill
```
## Set the environment variable for the Elasticsearch add-on
Heroku has several [search add-ons](https://addons.heroku.com/#search) you can choose from. Two of the Elasticsearch add-ons have free plans, which lets you test your deployment at no cost. To use [SearchBox](https://addons.heroku.com/searchbox), run this command:
```
$ heroku addons:add searchbox
```
To use [Bonsai](https://addons.heroku.com/bonsai), run this command:
```
$ heroku addons:add bonsai
```
In production, we are using [Found Elasticsearch](https://addons.heroku.com/foundelasticsearch). Out of the three options, it is the one that has performed the best for us, but it starts at $50/month.

Note that the free Elasticsearch plans will only work for relatively small datasets. Once you go over a certain size, you will need to upgrade to a paid plan. Otherwise, you will get an error like this one on Heroku:

```
[ERROR] 400 > {"status":"error", "message":"You have reached your maximum storage size, 
upgrade your plan for more storage"}, retrying (1)...
```

Once you've installed one of the Elasticsearch add-ons, take a look at all the variables that are currently set by running this command:
```
$ heroku config
```
If you installed SearchBox, look for `SEARCHBOX_URL`. For Bonsai, look for `BONSAI_URL`, and for Found, look for `FOUNDELASTICSEARCH_URL`. Now copy the value next to the variable and paste it in this command:
```
$ heroku config:set ELASTICSEARCH_URL=the_value_of_your_elasticsearch_addon
```
Heroku also provides a way to get the value of any variable directly, like so:
```
$ heroku config:get SEARCHBOX_URL
```

## Using your own dataset
To deploy with your own dataset, put your JSON file in the [data](https://github.com/codeforamerica/ohana-api/tree/master/data) directory, then replace `sample_data.json` in [setup_db.rake](https://github.com/codeforamerica/ohana-api/blob/master/lib/tasks/setup_db.rake#L13) with the name of your own JSON file.

## Push the code to Heroku
You are now finally ready to push to Heroku:
```
$ git push heroku master
```
If you get a message that the authenticity of the host `heroku.com` can't be established, type `yes`.

If it starts pushing, you can skip to the [next step](https://github.com/codeforamerica/ohana-api/wiki/_preview#run-the-setup-script).

If instead, you get `Permission denied (publickey)`, it means Heroku can't find your SSH key. Generate a new key by running this command:
```
$ ssh-keygen -t rsa -C "your_email@example.com"
```
Press `enter` when you see this prompt:
```
Enter file in which to save the key:
```
Enter a passphrase when prompted, and then enter it again to confirm. Your passphrase can, and should, include spaces to make it harder to crack. See this GitHub article on [working with SSH key passphrases](https://help.github.com/articles/working-with-ssh-key-passphrases). 

Add your SSH key to your Heroku account:
```
$ heroku keys:add ~/.ssh/id_rsa.pub
```
Then try to push again. Press the `up` arrow key until you get to `git push heroku master`, then press `return`.

### A note on passphrases
On a Mac, follow the aforementioned GitHub article to avoid having to enter the passphrase every time you want to push to Heroku or GitHub. 

On Windows, it doesn't seem to be as user-friendly (for development in general, OS X is recommended over Windows). Once you've launched Git Bash, you can set your passphrase once, and it will remember it as long as you keep Git Bash running. Once you quit and relaunch Git Bash, you will need to enter your passphrase again. If you know a way around this, please feel free to edit this Wiki page.

Tell Git Bash to remember your passphrase for the session:
```
$ eval $(ssh-agent)
$ ssh-add
```

## Run the setup script
```
$ heroku run script/setup_db
```
You can take a break now, as this will take several minutes.

## Launch the app
Once the setup is done, launch the app:
```
$ heroku open
```
If all went well, you should see a web page like this:
![Ohana API Developer Portal](https://www.evernote.com/shard/s4/sh/65e6f7d5-f79c-4e8e-99f7-b70ff179c6ab/1b58b1ec806934812bdc501bd665f1ec/deep/0/Ohana-API.png)

Congrats!