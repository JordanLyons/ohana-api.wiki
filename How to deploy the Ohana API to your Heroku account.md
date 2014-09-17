# Fast track
If you've successfully deployed apps to Heroku on the computer you're using now, simply run these commands from the directory of your choice:

## Install the app on your computer
Follow these [installation](https://github.com/codeforamerica/ohana-api/blob/master/INSTALL.md) instructions.

## Additional customization (optional)

### Geocoding configuration
By default, the app uses the [geocoder](https://github.com/alexreisner/geocoder) gem for geocoding, and uses Google's service for lookups. If you'd like to use a different [lookup service supported by the geocoder gem](https://github.com/alexreisner/geocoder#street-address-services), set it on line 2 of [geocoder.rb](https://github.com/codeforamerica/ohana-api/blob/master/config/initializers/geocoder.rb#L2).

If you'd like to cache geocoding requests to improve your app's performance, read the [Caching](https://github.com/alexreisner/geocoder#caching) section of the geocoder gem's README. Here's how you would set it up with [Redis](http://redis.io/):

* Add `gem 'redis'` to the [Gemfile](https://github.com/codeforamerica/ohana-api/blob/master/Gemfile)
* Run `bundle install` from the command line
* Replace the contents of [geocoder.rb](https://github.com/codeforamerica/ohana-api/blob/master/config/initializers/geocoder.rb) with this:
```ruby
require 'redis'

REDIS = Redis.connect(url: ENV['REDISTOGO_URL'])

Geocoder.configure(
  lookup: :google,
  cache: REDIS,
  always_raise: [
    Geocoder::OverQueryLimitError,
    Geocoder::RequestDenied,
    Geocoder::InvalidRequest,
    Geocoder::InvalidApiKey
  ]
)
```
* Install the [Redis To Go](https://addons.heroku.com/redistogo) add-on on Heroku: `heroku addons:add redistogo`

If you want to test that the Redis cache is properly working in development:

1. [Install Redis](https://github.com/codeforamerica/ohana-api/wiki/Installing-Redis) on your machine (or use our [Virtual Machine](https://github.com/codeforamerica/ohana-api-dev-box))

2. Add the entry below to your config/application.yml, then stop and restart the server.

```yaml
REDISTOGO_URL: redis://127.0.0.1:6379/0
```

To test that the cache is being populated, make a few location-based searches, such as [http://localhost:8080/api/search?location=94403](http://localhost:8080/api/search?location=94403), then go to the Rails console and check the contents of the Redis store:
```bash
$ rails c
> REDIS.keys
```
You should get an array of geocoder entries that look like this:
```
["geocoder:http://maps.googleapis.com/maps/api/geocode/json?address=94403&language=en&sensor=false"]
```

## Push your code to your fork on GitHub
```bash
$ git push origin master
```

## Create your app on Heroku
```bash
$ heroku apps:create your_app_name
```

##  Deploy the app
```bash
$ script/setup_heroku your_app_name
```
It's always a good idea to read the [script](https://github.com/codeforamerica/ohana-api/blob/master/script/setup_heroku) so you know what it will install.

## Change pagination settings if desired
By default, the Heroku deployment script sets `DEFAULT_PER_PAGE` to `30` and `MAX_PER_PAGE` to `50`.
You can change those settings if you want by running a command like the one below:
```
$ heroku config:set DEFAULT_PER_PAGE=15 -a your_heroku_app_name
``` 

Read more about all the environment variables you can configure in [application.example.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/application.example.yml).

## Populate the Heroku DB
If you haven't already, export your database to the data directory:
```bash
$ script/export
```
This will create a filed called `ohana_api_development.dump` in the data folder.
Upload this file somewhere secure online, such as on Amazon S3, which allows you to create
a temporary URL for the file that expires after a configurable amount of time. Read more about [importing to Heroku](https://devcenter.heroku.com/articles/heroku-postgres-import-export#import).

Run this command to get your Heroku database name:
```bash
$ heroku config -a your_app_name
```
In the output of that command, look for a key that starts with `HEROKU_POSTGRESQL`. It will be followed by `_SOMECOLOR_URL`. For example, `HEROKU_POSTGRESQL_TEAL_URL`.

Run the command below to import your database to Heroku, filling in your Heroku database name and the HTTP URL for your file:
```bash
$ heroku pgbackups:restore YOUR_HEROKU_DB_URL 'https://the-url-to-your-dump-file' -a your_app_name
```
When it's done, [launch the app](https://github.com/codeforamerica/ohana-api/wiki/How-to-deploy-the-Ohana-API-to-your-Heroku-account#launch-the-app) and [verify that your data is available](https://github.com/codeforamerica/ohana-api/wiki/How-to-deploy-the-Ohana-API-to-your-Heroku-account#verify-that-you-can-see-your-data).

### Note on DB size limit for free Heroku plans
Heroku's free Postgres plans are limited to 10,000 total rows. This means the sum of all rows across all tables. If your dataset exceeds this limit, you'll get a warning email from Heroku. After 7 days, you'll no longer be able to add new entries to the database, but you'll still be able to read and update it. If you plan on hosting your data on a production site, it's probably a good idea to upgrade to at least the Standard Tier. Read more about the [available plans](https://devcenter.heroku.com/articles/heroku-postgres-plans).

## Using subdomains
As mentioned in [application.example.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/application.example.yml), you can serve the API and/or admin interface on subdomains.

If you want to use subdomains while on the default Heroku setup (http://app-name.herokuapp.com),
make sure to set the `TLD_LENGTH` config var to `2`. If you deployed the app to Heroku using the `setup_heroku` script, then this was already done for you.

Once you're ready to deploy to production, you will most likely want to set up a custom domain name, like "smc-connect.org". Once you do that, you will need to set `TLD_LENGTH` to the number
of dots in your top-level domain name, which will most likely be `1`, but
if you are using `.co.uk` for example, then you should set it to `2`.

## Using a custom domain name and SSL configuration
Once you've deployed your app to Heroku and verified that it works, you'll most likely want to use a custom domain name to make your site look more official. Because the app is configured to use SSL by default, you'll need to obtain and configure an SSL certificate first. This is highly recommended to encrypt the passwords entered by the users of the admin and developer portals.

If you need to temporarily turn off SSL on Heroku, you can set the `ENABLE_HTTPS` environment variable to a value other than `yes`. For example:
```
heroku config:set ENABLE_HTTPS=no -a your_heroku_app_name
```
Whenever you turn HTTPS on or off, make sure to update the `OHANA_API_ENDPOINT` in your [Ohana Web Search](https://github.com/codeforamerica/ohana-web-search) instance to point to the correct version of the API. In other words, if you had already deployed a non-HTTPS version of the API, and later set `ENABLE_HTTPS=yes`, then you will need to update the `http` part of your `OHANA_API_ENDPOINT` (in Ohana Web Search) to `https`.

Note that SSL support is provided by default for *.herokuapp.com domains and is free. Obtaining an SSL certificate is only required if you want to use a custom domain name. If you use DNSimple (easiest and recommended by Heroku), the cost of an SSL certificate is $20 per year per subdomain, or $100 per year for unlimited subdomains. In addition to the cost of the certificate, enabling SSL on Heroku for a custom domain costs $20 per month.

Read more about using SSL on Heroku here:
https://devcenter.heroku.com/articles/ssl-endpoint
http://robots.thoughtbot.com/ssl-for-rails-with-heroku-and-dnsimple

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
Environment variables allow you to keep sensitive and confidential information such as passwords, API keys, and secret tokens out of your public GitHub repository. Another advantage is that you can make changes in a production environment (such as Heroku) by simply changing the value of the environment variable, as opposed to
making code changes and having to push them to apply the new setting. Read more about this recommended practice in the [Config section of The Twelve-Factor App](http://12factor.net/config).

To learn about all the environment variables you can configure, read the comments in [application.example.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/application.example.yml).

Setting an environment variable on Heroku is very easy, and always follows the same pattern:

```
$ heroku config:set ENV_VAR=value
```
For example, to set the `API_PATH` environment variable to `api`, run the following commmand:
```
$ heroku config:set API_PATH=api
```
Repeat this for any environment variable you want to set.

In addition to the variables listed in `application.example.yml`, you'll need to set three additional ones.

The first is for sending emails when people sign up on the developer and admin portals:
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
Heroku add-ons provide a very convenient and easy way to use various development tools. [heroku-postgresql](https://addons.heroku.com/heroku-postgresql) allows you to store the data in a PostgreSQL database. [Mandrill by MailChimp](https://addons.heroku.com/mandrill) is used to send emails to developers when they sign up for an API account.
```
$ heroku addons:add heroku-postgresql
$ heroku addons:add mandrill
```

## Using your own dataset
Follow the instructions in [INSTALL.md](https://github.com/codeforamerica/ohana-api/blob/master/INSTALL.md#uploading-and-validating-your-own-data).

## Customize the app
Open [settings.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/settings.yml) and read the instructions for more details.

## Commit your changes
```
$ git add .
$ git commit -m "Update values in settings.yml"
```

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

### Verify that you can see your data
Go to `/api/locations` on your site.

Verify that search works by going to `/api/search?keyword=food` (assuming your data contains the word 'food').

Congrats!