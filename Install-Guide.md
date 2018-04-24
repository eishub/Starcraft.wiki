
# Requirements
Required: Windows (XP or up)

If you do not have Windows, see [VirtualBox installation](https://github.com/eishub/Starcraft/wiki/VirtualBox-installation) and then follow the entire procedure below in the virtual machine.

# Installation
**WARNING**: virus scanners like Immunet, Windows Defender and Windows SmartScreen may give warnings and even throw away downloaded files; both StarCraft and the connector might be suspected. You may therefore have to disable virus scanners for this installation.

1. Download and install a [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
2. Install [Eclipse](http://www.eclipse.org/downloads) (IDE for Java developers)
3. Install the [GOAL plugin for Eclipse](https://goalapl.atlassian.net/wiki/display/GOAL/Download+and+Install+GOAL)
4. Download either the x64 or x86 Starcraft ZIP (note: this depends on your Java installation only, so not on your Windows architecture)
* [StarCraft ZIP file (x64 Java)](https://surfdrive.surf.nl/files/index.php/s/LrLAWlcxRywWol3)  
* [StarCraft ZIP file (x86 Java)](https://surfdrive.surf.nl/files/index.php/s/a95V7IkUVyBd5Ak)
5. Unzip the file to ```C:\``` so you will get a ```Starcraft``` directory there.
6. Download the ```ProMAS_Starter_Pack.zip``` from the latest [Connector Release](https://github.com/eishub/Starcraft/releases) and unzip this somewhere.
7. Start Eclipse and switch to the GOAL perspective.
8. Import an example project as follows:
 * File > Import
 * GOAL Agent Programming > Existing GOAL project
 * Browse to the directory where you unpacked the ```ProMAS_Starter_Pack.zip```
 * Select a mas2g file from one of the examples (i.e. one of the different races) and click Open
 * Click Finish
 * Open the example mas2g file in your workspace
9. Run (or debug) the example mas2g file.
10. The Chaoslauncher will automatically appear now; Enable the checkboxes for the ```BWAPI Injector``` and ```W-mode``` in the Chaoslauncher's Plugins tab. You can also enable the ```Chaosplugin``` for auto-replay functionality (see the manual for more information). Click on the start button in the Chaoslauncher to begin; you can automate this in the Settings tab (```Run Starcraft on Statup'''). Note that you need to close the Chaoslauncher before running a mas2g after you made any change to the init parameters to let them take effect; otherwise you can leave it open and press Start when needed (you do need to have closed StarCraft before starting a new run though). Note that the Chaoslauncher can also be running in your notification area (far right of the taskbar).
11. You may see an in-game message saying: "Failed to load: AI module = NULL", this can be ignored. You should also uncheck 'Show Tips at Startup' and press OK the very first time you play a game, and you might need to skip some intros the very first time as well by just clicking in the game window.
12. For further reading, the environment manual can be found in the starter pack or [here](https://github.com/eishub/Starcraft/blob/master/doc/Resources/StarCraft%20Environment%20Manual.pdf). Don't forget about the various GOAL documentation that is available [here](https://goalapl.atlassian.net/wiki/display/GOAL/Tutorials%2C+Documentation+and+Education) either.

**TIP**: if StarCraft hangs on showing the tip box, stop your agent-system in Eclipse, uncheck 'Show Tips at Startup', and cleanly shutdown StarCraft (and the Chaoslauncher afterwards). Now re-run, and everything should be fine!