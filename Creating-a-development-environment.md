# How to create a development environment
First, you should clone the repository using this command:
```bash
$ git clone https://github.com/Euab/jager.git
```
Move into the working directory:
```bash
$ cd jager
```
Then install dependencies using this command:
```bash
$ pip3 install -r requirements.txt
```
Install FFmpeg to allow `voice.py` to function correctly
```bash
$ sudo apt-get install ffmpeg
```
Then make a data folder which will act as a simple JSON database.
```bash
$ mkdir data && cd data && echo '{}' >> guild.json && cd ..
```
Now, you'll need to define some constants to allow the bot to access APIs and have the token stored safely.
Here are the variables you'll need. You'll need to keep the names the same as the bot will search for them.
The `X` represents where you should place the string containing your key/user/token.
```
SENTRY_DSN = X
JAGER_TOKEN = X
IMGUR_ID = X
GOOGLE_API_KEY = X
TWITCH_CLIENT_ID = X
CLEVERBOT_API_USER = X
CLEVERBOT_API_KEY = X
```
There are two ways that you can create these variables, depending on your preference.
> You will have to go to each API's website and create an API key if you don't have one already.
### Secrets file:
Create a `secrets.py` file by running this command in the project root:
```bash
$ vi secrets.py
```
Enter in the variables followed by your own API keys.
### Environment variables
To use environment variables instead run this command, changing the variable name, for each of the constants.
```bash
$ export ENVIRONMENT_VARIABLE="X"
```
Using `export` is important as it ensures that child processes from the terminal can access the variables.

## Running the bot
In the root directory, run this command:
```bash
$ python3 jager.py
```
>Please do not disown the process when starting the bot, as this causes the bot to crash when audio commands are used.
This is an issue with FFmpeg.

Jäger has support for Docker (kind of) if you want to try and run with Docker use this command:
```bash
$ docker build -t [YOUR TAG]
```
# Done!
This should have the bot running in a development environment.