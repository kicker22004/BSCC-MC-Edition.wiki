#**Feed The Beast setup steps.**

After the download you will be left with the many different servers from FTB.
<a href="http://imgur.com/XTFNccg"><img src="http://i.imgur.com/XTFNccg.png" title="source: imgur.com" /></a> 

After selecting the server you want you will be able to select the Server version. (In case you want an earlier version)
<a href="http://imgur.com/p42ycjk"><img src="http://i.imgur.com/p42ycjk.png" title="source: imgur.com" /></a>

**Once you select your version you will be asked to pick your Min/Max ram settings for the server.**
* The top of the window will display your free memory, Please select something lower then available or your server won't load.
* Also you should remember to select your memory correctly. Example for 512MB of ram.. You would enter 512M, For 1GB you enter 1G. 
* BSCC will default to Minimal ram 128MB and Max to 512MB.
* Currently I'm looking to make a smarter ram checker to make sure users don't select more ram for the Minecraft server then they actually have.
* Because this is FTB you will probably want to select more ram for the server.

**FTB installer has a few differences because of older versions, Because of this currently there is a few extra steps and will display an error as below.**
<a href="http://imgur.com/jI9wzvB"><img src="http://i.imgur.com/jI9wzvB.png" title="source: imgur.com" /></a>

This is not a big issue and will list .jar's that are in the server directory, Please select the universal jar and everything will move forward.
<a href="http://imgur.com/OFyLqlu"><img src="http://i.imgur.com/OFyLqlu.png" title="source: imgur.com" /></a>

**Your next screen will be the EULA agreement. (assuming all goes well)
If you pick false at this point by mistake you can always return with `BSCC eula`**


**You will have the ability after setup to select start on boot, This will automatically start your server after reboot's or power failures.**

You might be asked for your sudo password once completed, This has to do with cronjobs.(currently a bug until another release)

##To launch BSCC just type `BSCC menu` This is case sensitive. 

## Next step
[Main Menu](https://github.com/kicker22004/BSCC-MC-Edition/wiki/Main-Menu)