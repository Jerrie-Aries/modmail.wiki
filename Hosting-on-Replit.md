<div align="center">
  <a href="https://replit.com/@JerrieAries/Modmail/">
    <img src="https://img.shields.io/badge/Modmail-Replit-black.svg?style=popout&logo=replit&logoColor=white">
  </a>
<p align="center">
  <a href="https://www.python.org/downloads/">
    <img src="https://img.shields.io/badge/Made%20With-Python%203.8%20|%203.9%20|%203.10-blue.svg?style=popout&logo=Python&logoColor=yellow" alt="Made with Python 3.8 | 3.9">
  </a>
  <a href="https://github.com/ambv/black">
    <img src="https://img.shields.io/badge/Code%20Style-Black-black?style=popout">
  </a>
</p>
</div>


## Intro
This is a guide on how to Deploy your Modmail bot to Replit.

It is assumed that you already know how to create and have a Discord bot account and all the required keys (`TOKEN`, `CONNECTION_URI`, etc).

Otherwise, please read the Modmail installation's [wiki](https://github.com/kyb3r/modmail/wiki/Installation#2-discord-bot-account) first.

## 1. Account
You need an account on [Replit](https://replit.com/~). If you still don't have one, click [here](https://replit.com/signup) to create a new account.


## 2. Fork and Sync
Fork my [Modmail](https://replit.com/@JerrieAries/Modmail) Repl (recommended) as it's already pre-configured with `git` local repository, virtual environment settings for `pipenv`, etc.

Open this [link](https://replit.com/@JerrieAries/Modmail), and click the `Fork` button.

After forking it, optionally if you want to update or sync the files to latest version, run the following command in `Shell`:
```
git fetch --all
```
and
```
git pull origin master
```


## 3. Environment variables
Set the environment config variables in the `Secret` tab (`TOKEN`, `CONNECTION_URI`, `LOG_URL`, `GUILD_ID`, `OWNERS`, etc). If you do not know how to obtain those, please read the installation [wiki](https://github.com/kyb3r/modmail/wiki/Installation) first.

See picture of how to go to project `Secrets`, on mobile:
![secrets_mobile](https://user-images.githubusercontent.com/70805800/173236249-b4ec2106-f4ac-4828-96cf-1a4edb040c46.jpg)
on desktop:
![secrets_desktop](https://user-images.githubusercontent.com/70805800/173236259-43bef5b5-a263-4fd9-813c-638e1ee13469.jpg)

**Important:** Add the `DISABLE_AUTOUPDATES` environment variable and set it to `True` in the `Secrets`. This is due to Modmail's autoupdate feature is not supported on Replit.


## 4. Install dependencies
Run the following command in the `Shell` command line to install dependencies:
```
pipenv install
```
*Do not use `Console` to run that command because by default Repl would try to run the project if it detects any changes in the files (I have no idea how to disable it). That would interrupt the installation process.*

Wait until it's finished...

Now all dependencies are installed and you are done setting up your Modmail on Replit.


## 5. Run the bot
Copy this script:
```haskell
#!/bin/sh

pipenv run python3 bot.py
```
and paste (replace the scripts) in `modmail.sh` file.
*Basically it's just removing the `#` in front of the `pipenv ...` command as I had to comment it out to make sure Repl does not run the project before everything is set.*

Run the bot (hit the `Run` button/symbol).


## Logviewer
On Replit, you can just use a plugin for logviewer. Read the logviewer plugin [wiki](https://github.com/Jerrie-Aries/modmail-plugins/wiki/Log-Viewer-plugin) for more info on how to set it up.
