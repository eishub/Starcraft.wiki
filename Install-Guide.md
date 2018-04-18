
# Requirements
Required: Windows

A connector release from version 3.5

If you do not have Windows, see [VirtualBox installation](https://github.com/eishub/Starcraft/wiki/VirtualBox-installation) and then follow the entire procedure below in the virtual machine.

# Installation
**WARNING**: virus scanners like Immunet, Windows Defender and Windows SmartScreen may give warnings and even throw away downloaded files; both StarCraft and the connector might be suspected. You may therefore have to disable virus scanners for this installation.

1. Download either the x64 or x86 Starcraft ZIP.
* [StarCraft ZIP file (x64 Java)](https://files.fm/u/mjxzv8sq)  
* [StarCraft ZIP file (x86 Java)](https://files.fm/u/dzygkjmj)
2. Unzip the file to ```C:\``` so you will get a ```Starcraft``` directory there.
3. Download and install a [JDK 7 or higher](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
3. Install [Eclipse](http://www.eclipse.org/downloads) (IDE for Java developers).
3. Install the [GOAL plugin for Eclipse](https://goalapl.atlassian.net/wiki/display/GOAL/Download+and+Install+GOAL).
4. Download the ```ProMAS_Starter_Pack.zip``` from [Connector Releases](https://github.com/eishub/Starcraft/releases) and unzip in your workspace.
6. Start Eclipse and switch to the GOAL perspective.
7. Import an example project as follows:
 * File > Import
 * GOAL Agent Programming > Existing GOAL project
 * Browse to the directory you unpacked the ```ProMAS_Starter_Pack.zip```
 * Select a mas2g file from one of the examples (i.e. one of the different races) and click Open
 * Click Finish
 * Open the example mas2g file in your workspace
10. Enable the checkboxes for the ```BWAPI Injector``` and ```W-mode``` in the Chaoslauncher's Plugin tab, and close it (X). You can also enable the ```Chaosplugin``` for auto-replay functionality (see the manual for more information).
11. Run (or debug) the example mas2g file.
12. The Chaoslauncher will automatically appear now; click on the start button in the Chaoslauncher to begin. Note that you need to close the Chaoslauncher before running a mas2g after you made any change to the init parameters to let them take effect; otherwise you can leave it open and press Start when needed (you do need to have closed StarCraft before starting a new run though). Note that the Chaoslauncher can also be running in your notification area (far right of the taskbar).
13. The first time when you play on a map, it will take a while to load because of map data generation for the AI (this can take up to 5 minutes depending on your system). You may also see an in-game message saying: "Failed to load: AI module = NULL", this can be ignored. You should also uncheck 'Show Tips at Startup' and press OK the very first time you play a game, and you might need to skip some intros the very first time as well by just clicking in the game window.
15. For further reading, the environment manual can be found [here](https://github.com/eishub/Starcraft/blob/master/doc/Resources/StarCraft%20Environment%20Manual.pdf). Don't forget about the various GOAL documentation that is available [here](https://goalapl.atlassian.net/wiki/display/GOAL/Tutorials%2C+Documentation+and+Education) either.

Note: on some specific installations, the data(file) that is generated for a new map cannot be stored for later use if Eclipse is not running as administrator, and thus the game will hang on each start. To resolve this, close the Chaoslauncher (and Eclipse) and run Eclipse as administrator once to let it fully generate and store the data(file) for a map you want to use.