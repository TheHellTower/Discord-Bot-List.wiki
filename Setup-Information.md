# About
This is an [open-sourced](https://github.com/TheHellTower/Discord-Bot-List) Discord Bot List, written in [NodeJS](https://nodejs.org/en), with an [Express.JS](https://expressjs.com) web server and a [discord.js](https://discord.js.org) bot.<br>
The bots are stored in a self-hosted [MongoDB](https://www.mongodb.com) database.<br>
Cookies are used to store discord's oauth data. If you find any issues or bugs, or have a suggestion, feel free to [open an issue](https://github.com/TheHellTower/Discord-Bot-List/issues/new?assignees=&labels=&template=bug_report.md&title=).<br>
Some of the icons used in this website are from [Icons8](https://icons8.com/).

# Setting Up
- Clone the repo and install the dependencies:
```
git clone https://github.com/TheHellTower/Discord-Bot-List.git
```
- Install the modules
```
npm i
```
- Create a config file with the same structure and variables as the example
```
cd Discord-Bot-List
```
```
Windows:
copy config-example.json config.json

Linux:
cp config-example.json config.json
```

- Fill in the config file. [(Help)](https://github.com/TheHellTower/Discord-Bot-List/wiki/Setup-Information#config)

- In your discord application settings, set the callback URL to `/api/callback` and remove all others. Eg, `http://localhost/api/callback`

- Run the program:
`npm start`

# Config
- The domain variable should includes the protocol and **doesn't end with a** `/`. Eg, `http://localhost:8080`.
- All the roles should be below the role of the bot in charge of the botlist.
- Most of the variables are Discord IDs. [Enable them in settings](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).
- The MongoDB URL can be either a local server or a remote one. [Atlas](https://www.mongodb.com/cloud/atlas) provides a free tier with 500mb.
- The recaptcha details are for Google's reCaptcha v2 ([admin page](https://www.google.com/recaptcha/admin)). Use the checkbox mode.
- The minimum and maximum lengths for bot description and summary are in characters.
