
# Requirements
Required: Windows **64 bits**

A connector release before version 3.2 (we still need to update these instructions for that release!)

If you do not have Windows 64 bit, see [VirtualBox installation](https://github.com/eishub/Starcraft/wiki/VirtualBox-installation) and then follow the entire procedure below in the virtual machine.

# Installation
**WARNING**: virus scanners like Immunet, Windows Defender and Windows SmartScreen may give warnings and even throw away downloaded files; both StarCraft and the connector might be suspected. You may therefore have to disable virus scanners for this installation.

1. Download the ​[StarCraft ZIP file](https://surfdrive.surf.nl/files/index.php/s/ljIBYsOqJVO5rU2) (v1.6.1 with BWAPI/Chaoslauncher included)
2. Unzip the file to ```C:\``` so you will get a ```Starcraft``` directory there.
3. Download and install a 64-bits [JDK 7 or higher](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
3. Install [Eclipse](http://www.eclipse.org/downloads) (64-bits installer, IDE for Java developers).
3. Install the [GOAL plugin for Eclipse](https://goalapl.atlassian.net/wiki/display/GOAL/Download+and+Install+GOAL).
4. Download and install the [StarCraft Connector](https://github.com/eishub/Starcraft/releases). We assume here you install in ```C:\Program Files\StarCraft Connector``` (the default).
6. Start Eclipse and switch to the GOAL perspective.
7. Import an example project as follows:
 * File > Import
 * GOAL Agent Programming > Existing GOAL project
 * Enable "copy into workspace"
 * Browse to ```C:\Program Files\StarCraft Connector\Simple Bots```
 * Select a mas2g file from one of the examples (i.e. one of the different races) and click Open
 * Click Finish
 * Copy ```C:\Program Files\StarCraft Connector\StarCraft Connector.jar``` (and optionally the PDF guide) into your project in Eclipse 
 * Open the example mas2g file in your workspace and change ```"../../StarCraft connector.jar"``` to ```"StarCraft connector.jar"```
8. Run ```C:\Starcraft\Chaoslauncher\Chaoslauncher.exe``` as administrator (right click on the file and select 'run as administrator'). You will get a warning about an incorrect path, click OK.
9. Navigate to Settings and set the StarCraft "Installpath" to ```C:\Starcraft``` and disable the "Warn about missing adminprivileges checkbox". Then press OK and restart the launcher at the prompt.
10. Enable the checkboxes for the ```BWAPI Injector``` and ```W-mode``` in the Chaoslauncher's Plugin tab, and close it (X). You can also enable the ```Chaosplugin``` for auto-replay functionality (see the manual for more information).
11. Run (or debug) the example mas2g file you just copied into your Eclipse workspace.
12. The Chaoslauncher will automatically appear now; click on the start button in the Chaoslauncher to begin. Note that you need to close the Chaoslauncher before running a mas2g after you made any change to the init parameters to let them take effect; otherwise you can leave it open and press Start when needed (you do need to have closed StarCraft before starting a new run though). Note that the Chaoslauncher can also be running in your notification area (far right of the taskbar).
13. The first time when you play on a map, it will take a while to load because of map data generation for the AI (this can take up to 5 minutes depending on your system). You may also see an in-game message saying: "Failed to load: AI module = NULL", this can be ignored. You should also uncheck 'Show Tips at Startup' and press OK the very first time you play a game, and you might need to skip some intros the very first time as well by just clicking in the game window.
15. For further reading, the environment manual can be found [here](https://github.com/eishub/Starcraft/blob/master/doc/Resources/StarCraft%20Environment%20Manual.pdf). Don't forget about the various GOAL documentation that is available [here](https://goalapl.atlassian.net/wiki/display/GOAL/Tutorials%2C+Documentation+and+Education) either.

Note: on some specific installations, the data(file) that is generated for a new map cannot be stored for later use if Eclipse is not running as administrator, and thus the game will hang on each start. To resolve this, close the Chaoslauncher (and Eclipse) and run Eclipse as administrator once to let it fully generate and store the data(file) for a map you want to use.