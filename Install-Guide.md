### How to install

Required: Windows **64 bits**

**WARNING**: virus scanners like Immunet, Windows Defender and Windows SmartScreen will give warnings and even throw away downloaded files, both starcraft and the connector apparently are suspected. You may have to disable virus scanners to install this.

1. Download ​[Starcraft zip file](https://surfdrive.surf.nl/files/index.php/s/ljIBYsOqJVO5rU2). 
2. unzip the starcraft zip file to ```C:\Starcraft```
3. Download and install [JDK 7 or higher](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
3. Install [Eclipse](http://www.eclipse.org/downloads/) (IDE for Java developers).
3. Install the [GOAL Eclipse plugin](http://goalhub.github.io/eclipse/).
4. Download and install the newest version of the connector ([Releases](https://github.com/eishub/Starcraft/releases)). We assume here you install in ```C:\Program Files\StarCraft connector\```
6. Start Eclipse (in administrator mode).
7. Import an example project in Eclipse as follows:
 * File/Import menu
 * GOAL Agent Programming / Existing GOAL project
 * Enable "copy into workspace"
 * Browse to ```C:\Program Files\StarCraft connector\ExampleBots```
 * select a mas2g file from one of the examples and click Open
 * Finish
 * Copy the ```C:\Program Files\StarCraft connector\StarCraft connector.jar``` into your project in the Eclipse workspace 
 * Edit the example mas2g file in your workspace, and change the text ```"../../StarCraft connector.jar"``` in ```"StarCraft connector.jar"``` 
8. Run ```C:\Starcraft\ChaosLauncher\Chaoslauncher``` as administrator. You will get a warning about an incorrect path, click ok.
9. Navigate to Settings > Installpath and set the Starcraft Install path to ```C:\Starcraft``` and restart the launcher at the prompt.
10. Enable the checkbox for the BWAPI Injector inside the ChaosLauncher and the checkbox for W-mode.
11. Run the GOAL Project (you can choose any of the ExampleBots for this step).
12. Click on the start button in the ChaosLauncher.
13. The first time the MAS plays on a map, it will take a while to load because of map generation (note that this can take up to 5 minutes depending on your system). You will also see a message saying: `Failed to load: AI module = NULL', this is correct.
15. The environment manual is located [here](https://github.com/eishub/Starcraft/blob/master/doc/resources/Starcraft%20Environment%20Manual.pdf)
14. Enjoy the fun!