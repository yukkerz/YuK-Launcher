# YuK Launcher: privacy

Last changed: 29 December 2026

YuK Launcher has no ads and no tracking. The friends list is optional. If you don't join it, nothing about you is sent to the launcher's maker.

## What stays on your PC
Your settings, play time, notes and the list of games you installed are saved in `%APPDATA%\YuK Launcher`. The key you enter to open the launcher is saved there too, encrypted for your Windows account. The key itself is never sent anywhere.

On a Mac, the launcher keeps the same things in `Library/Application Support/YuK Launcher` in your home folder, the key in a file only your user account may read, not encrypted. To delete them, delete that folder. The Mac version never used Discord.

## GitHub
The launcher gets its list of games, its updates and the games from GitHub. Like any website, GitHub sees your IP address when it does. [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement) covers that.

## Friends list and chat, only if you join
The launcher has its own friends list, for people who have a key. It is off until you type a name and click **Join**. From then on these are kept with Google Firebase, a service of Google that Yukkerz uses for this:

- the name you typed, whether you are online, away or offline, and when the launcher last said so
- the game you are playing, if you started it in the launcher
- your messages, the groups you are in, and how many unread messages wait for you
- if you open a room in a game that friends can join from the list: that it is open, who asked to join, and after your yes the room's code for that friend. The code is deleted once it has arrived
- a number and a password that the launcher works out from your key, so the service knows you again. Your key can't be worked out from them

**Who can see it:** everyone in the list sees your name, whether you are online, and your game. A chat can be read by the people in it. The Everyone chat can be read by the whole list. Yukkerz runs the service, so they could look at everything stored there, private chats too. Messages are encrypted on their way, but not hidden from the service. Please don't send passwords or anything secret.

**How long:** messages are for 90 days. After that they are deleted the next time somebody opens that chat. On Windows, if you switch off **Show me as online** in Settings, others see you as offline and your game isn’t shown. Your name and status stay until you leave the list or your key is taken back.

Google sees your IP address when the launcher connects. [Firebase's privacy page](https://firebase.google.com/support/privacy) covers what Google does. Nothing is sold or used for ads.

Launchers up to 5.33 used Discord for the friends list. This one doesn't, and it deletes the Discord sign-in that was saved on your PC. You can also remove YuK Launcher in Discord under **User Settings > Authorized Apps**.

## Delete your data
1. In the launcher, click your name at the bottom of the menu on the left (on a Mac, open **Friends** and click your name), then **Leave the list**. Your name and status are deleted from the service right away.
2. To have your messages deleted before the 90 days are over, ask Yukkerz.
3. Delete the folder `%APPDATA%\YuK Launcher`. Your settings, keys and play time are then gone too.

The online games have their own online services, which are named in each game's notice file.

## Questions
Ask on the [Issues page](https://github.com/yukkerz/YuK-Launcher/issues). It is public, so please leave out anything private.
