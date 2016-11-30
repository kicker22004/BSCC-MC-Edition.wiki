#**BSCC Main Menu**

**This is where you will find all of your commands and be able to change settings of your server.**

## Below you will see the Main menu of version 1.8, We will go over each section in this guide.
<a href="http://imgur.com/LYMGpxc"><img src="http://i.imgur.com/LYMGpxc.png" title="source: imgur.com" /></a>

## Admins only
* This is where you will do most functions that envolve OP's or direct server changes.

(Placeholder for Admin link)

## Start
* Starts the server.
* If the server is already running it will ask if you wish to kill the server.

## Stop
* Saves the server and stops it.

## Inventory
* This is a new feature that works in two ways. If you have `openblocks` installed it will use the mod to assist you in restoring a players inventory.(Placeholder for openblocks)
* If you are running a vanilla server you will now (Version 1.7+) be able to use this with limitations.(See Placeholder)

## Chat
* A fast chat box that will send messages to users on the server. **(This will not allow commands to the server!)**

## Info
* An easy to use way of seeing how the server is doing.
* See below for a detail view of the menu.
* If `IP:` is blank (as mine is below) and you see an error for ifconfig, You are probably on Debian and will need to see Troubleshooting to fix this.
* You will also have `Remote IP:` (I whited mine out below) This is the number you will give to your friends to allow them to connect to you after you have opened the ports needed. This isn't a number you give out to everyone, If you want others to join you then you really should use something like [Noip.com](noip.com).
<a href="http://imgur.com/Ca9dX7k"><img src="http://i.imgur.com/Ca9dX7k.png?1" title="source: imgur.com" /></a>

## Storage Info
* This is a new addition to BSCC and allows for fast information as to where your storage is at and what might be taking too much space.
      * **Minecraft server size:** Is the home directory for Minecraft. It's location is `/opt/BSCC/minecraft_server`.
      * **World size:** Is the actual size of your world located in: `/opt/BSCC/minecraft_server/"Yourworldnamehere"`
      * **Backup size:** This will usually just be the size of your Minecraft server as it is a Rsync of the home directory.                 It can be found in `/opt/BSCC/rsync_backup` 
      * **Archive size:** This will change based on how often you make archives, Archives are the best way to backup and restore your Minecraft world in BSCC. It can be used for moving your server to new and more powerful hardware with ease. It's location is: `/opt/BSCC/archive`
      * **Map size:** This is new to BSCC (beta), It will be the size of your world's map. It uses `Overviewer` to build an online map that you can view at `localhost or ip` in your browser or from another machine. It's location is: `/opt/BSCC/mcmaps`
      * **Total BSCC size:** This is how much space BSCC is taking as a whole. It's located at: `/opt/BSCC/`
      * **Total HDD storage free:** This will just show you how much free space is left on your server.

## Update BSCC
* This will check the github for a stable update and update your BSCC.
* A few things to note here, You will have to enter your `sudo password` then re-select update BSCC. After the update is done you will have to exit BSCC and re-launch it for the version to update correctly.

## Next step
[Admin Menu](https://github.com/kicker22004/BSCC-MC-Edition/wiki/Admin-Menu)