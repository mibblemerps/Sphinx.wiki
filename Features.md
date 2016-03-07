# Sphinx Features

Eventually, we're aiming to have Sphinx support everything Minecraft Realms does, here's what we got so far...

### Sphinx Server
* [x] See own Realms and Realms you're invited to.
* [x] See invite count and view invite list.
* [x] Accept and reject invites.
* [x] Invite new players to own Realms.
* [x] Leave Realms you're invited to.
* [x] Remove other players from your own Realms (also kicks player is they're in-game).
* [x] Connect to Realms.
* [x] Op/deop players.
* [x] Can view Realm subscription page.
* [x] Realms creation via web panel (with authentication).
* [x] Realms statistics and status via web panel (also with authentication).
* [ ] World options (changing Realm name and description).
* [ ] World switching.
* [ ] Minigames.
* [ ] World backups and world download.
* [ ] Trials.
* [ ] Subscriptions (basically just a Realm that expires, selling Realms is a grey area under the [Mojang EULA](https://account.mojang.com/terms))

### Sphinx Node
* [x] Can fetch server data from Sphinx Server.
* [x] Can provision servers (automatic EULA agreement, automatic `server.properties` generation, etc..).
* [x] Can start and run multiple servers at one time, with dynamically allocated ports.
* [x] On the fly op/deop, whitelist/dewhitelist. Works whether the server is running or not.
* [x] Staged start mode (servers start one after the other, to prevent maxing CPU by starting all servers at once)
* [x] On-demand Realms (Realms are only started when someone joins them and are shutdown after an amount of inactivity).

### Sphinx Patch
* [x] Redirects Realm requests to `http://sphinx.mitchfizz05.net/` (without SSL).
* [x] Create Windows Installer.
* [x] Create Linux Installer _(experimental)_!
* [ ] Allow connecting to whatever Realms server the user wants with a prompt box.
* [ ] Save the selected Realms server so it doesn't need to be asked for each run.

