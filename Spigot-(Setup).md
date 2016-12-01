#**Spigot setup steps.**

**The first time you select Spigot you will be greeted with only 3 versions as shown below.**
<a href="http://imgur.com/poJ4JCx"><img src="http://i.imgur.com/poJ4JCx.png" title="source: imgur.com" /></a>

**These versions are only available because they are in a file to download them from a site (because Spigot is now build only). To add more versions you will want to add to the download list found under `[/opt/BSCC/Files/spigot.list]`.
You can find more download links at [getspigot.org](http://getspigot.org)**

* Be sure to add the space after the "=" sign or they will fail to be found.


**Once you select your version you will be asked to pick your Min/Max ram settings for the server.**
* The top of the window will display your free memory, Please select something lower then available or your server won't load.
* Also you should remember to select your memory correctly. Example for 512MB of ram.. You would enter 512M, For 1GB you enter 1G. 
* BSCC will default to Minimal ram 128MB and Max to 512MB.
* Currently I'm looking to make a smarter ram checker to make sure users don't select more ram for the Minecraft server then they actually have.

**Your next screen will be the EULA agreement. (assuming all goes well)
If you pick false at this point by mistake you can always return with `BSCC eula`**

**You will have the ability after setup to select start on boot, This will automatically start your server after reboot's or power failures.**

You might be asked for your sudo password once completed, This has to do with cronjobs.(currently a bug until another release)

##To launch BSCC just type `BSCC menu` This is case sensitive. 

## Next step
[Main Menu](https://github.com/kicker22004/BSCC-MC-Edition/wiki/Main-Menu)