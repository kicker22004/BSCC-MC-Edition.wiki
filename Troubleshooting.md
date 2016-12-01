#**BSCC Troubleshooting**
________________________________________________________________________________

**Stuck at "Attempting to start the server 60%"**<br>
This is the most common issue you might run into when first setting up your server. This is just saying for some reason the server is taking too long to start. This will timeout after 140 seconds so just wait.<br>

**Things to check**<br>
Turn on debug and see where it's failing. `BSCC debug`<br>
It's usually a java issue or a Ram setting problem.<br>
1. Download a jar file and attempt to run it the old way.<br>
  `java -Xmx512M -Xms128M -jar Minecraftfilehere.jar`<br>
2. Check that java is installed `java -version`<br>
3. If this doesn't help please let me know on youtube and a pastebin of your debug log. The log is located in `/opt/BSCC/Files/debug_log`
________________________________________________________________________________