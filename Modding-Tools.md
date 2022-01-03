After installing CFW, you can start using modding tools from your PC or Android. Mobile Spawner is also supported for MacOS.

**Note**: For most of these tools, the `sys-botbase` and `ldn_mitm` files need to be installed on your Switch. The download links can be found here: [Download CFW files](https://github.com/mapnerd-crossing/acnh/wiki/Installing-Custom-Firmware#download-cfw-files). Follow [step 10](https://github.com/mapnerd-crossing/acnh/wiki/Installing-Custom-Firmware#preparing-your-sd-card) to put these files on your SD card. You must restart your Switch after.

## Poker
## Mobile Spawner
## NHSE
## Sysbot/Orderbot
An ACNH Sysbot is a bot used to automate orders and manage Dodo codes. This Wiki will also create a bot in Discord.

### Create a bot in Discord
1. Sign into your Discord account on your PC
2. Open the [Discord Developer Portal](https://discord.com/developers/applications)
3. On the top right, click `New Application`
4. Give your bot a name and click "Create"

### Build-A-Bot
1. In the Discord Developer Portal, click the `Bot` page on the left
2. To the right of the `Build-A-Bot` option, click `Add Bot` > `Yes, let's do it`
3. Optional: You can change the bot's picture and name in this view
4. Turn `Public bot` OFF, this will keep strangers from accessing your bot
5. Under `Privileged Gateway Intents`, turn `PRESENCE INTENT` and `SERVER MEMBERS INTENT` ON
6. Save your changes
7. Generate a token for your server by clicking "Copy" under `TOKEN`. Paste this value somewhere on your computer. This is a unique ID for your bot. Do not share your token with others.

### Download ACNH.Sysbot and create config files
1. Download the most recent release by clicking the button on their landing page: [sys-bot](https://berichan.github.io/GetNHSE/?SysBot)
2. Unzip the downloaded folder
3. In the unzipped folder, run the `CrossBot.ConsoleApp.exe`. This will create a config file for you.
4. Follow the prompts, press any key to exit
5. In the unzipped folder, there will be two .json files: `config.json` and `discord.json`.

### Modifying config files
1. Double-click on the `config.json` file. It should open in your default Text Document viewer (usually Notepad)
**Note**: A full description of parameters can be found on the [sys-bot wiki](https://github.com/kwsch/SysBot.AnimalCrossing/wiki/Discord-Integration#configjson-fields)
2. Most of the settings can stay as-is. Scroll to the bottom of the file and change the `IP` value to your Switch's IP address. [How do I find my Switch's IP address?](https://github.com/mapnerd-crossing/acnh/wiki/FAQ#how-do-i-find-my-switchs-ip-address)
3. Save and close this file
4. Double-click the `discord.json` file.
5. Enter a name for the bot. This is _not_ the name for the bot in your Developer Portal. This is the message that shows under the bot in the server.
6. Change the `Token` value to the token string you copied after saving your changes in `Build-A-Bot`. This will tell your Switch which bot you're running.
7. Within the brackets `[ ]` for `Channels`, paste the channel ID where members will send commands like $lookup, $drop, and $order.
8. Save and close the file

### Invite your bot to your server
**Note**: You will need admin permissions to invite a bot to your server
1. Go to the Discord Developer Portal and go to the `OAuth2` page on the left
2. Under `SCOPES`, check on the `bot` option
3. Under `BOT PERMISSIONS`, check on the `Send Messages`, `Manage Messages, `Embed Links`, `Attach Files`, and `Read Message History` options.
4. Under `SCOPES`, click the `Copy` button to copy the Discord URL
5. Paste that URL into a web browser
6. Follow the prompt when it appears, selecting a server and clicking "Okay"

### Re-run the Console app to make sure the bot was configured correctly
1. Repeat [step 3](https://github.com/mapnerd-crossing/acnh/wiki/Modding-Tools#download-acnhsysbot-and-create-config-files). This time, check that the program can connect to your Switch successfully