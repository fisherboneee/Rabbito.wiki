# dev-guide for Rabbito Bot

**1. Initialize the package.json**

> `$ npm init`

**2. Install the dependencies**

> `$ npm i discord.js`

* `discord.js` - Powerful Node.js module that allows you to interact easily with Discord API

> `$ npm i @discordjs/builders @discordjs/rest discord-api-types`

* `@discordjs/builders` - Slash Commands Builder
* `@discordjs/rest` - The REST API module for Discord.js _(to be use with discord-api-types)_
* `discord-api-types` - Simple type definitions for the Discord API

> `$ npm i discord-player @discordjs/voice @discordjs/opus`

* `discord-player` - Complete framework to simplify the implementation of music commands using discord.js
* `@discordjs/voice` - An implementation of the Discord Voice API for Node.js (to be able to send audio in voice channel)
* `@discordjs/opus` - Native Opus Audio Codec bindings for Node.js (to be use with discord-player)

_Hint: You actually can install all the dependencies on a single-line commands!_

> `$ npm i discord.js @discordjs/builders @discordjs/rest discord-api-types discord-player @discordjs/voice @discordjs/opus`

***
## additional dev-guide for Linux

* You need to install build-essential for software compiling _(required for `npm install` for certain packages / dependencies to build and compile)_
> `$ sudo apt install build-essential`