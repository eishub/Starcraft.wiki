### How to install

Required: Windows **64 bits**

**WARNING**: virus scanners like Immunet, Windows Defender and Windows SmartScreen will give warnings and even throw away downloaded files, both starcraft and the connector apparently are suspected. You may have to disable virus scanners to install this.

1. Download ​[Starcraft zip file](https://surfdrive.surf.nl/files/index.php/s/ljIBYsOqJVO5rU2). 
2. unzip the starcraft zip file to ```C:\Starcraft```
3. Download and install [java version 8 or higher](https://www.java.com/en/download/)
3. Install [Eclipse](http://www.eclipse.org/downloads/) (IDE for java developers) if you do not yet have it.
3. Install the [GOAL Eclipse plugin](http://goalhub.github.io/eclipse/).
4. Download and install the newest version of the connector ([Releases](https://github.com/eishub/Starcraft/releases))
6. Start Eclipse in administrator mode.
7. Navigate to one of the Example projects which can be found in the _(InstallPath)\ExampleBots_ folder. Set the path in the mas2g file to the Starcraft connector jar (you can place the connector in any folder you want as long as the absoluth path is pointing to it in the mas2g).
8. Run the ChaosLauncher (Can be found in _(Starcraft Folder)/ChaosLauncher/_) as administrator.
9. Navigate to Settings > Installpath and set the path of the ChaosLauncher to your starcraft installation folder
10. Enable the checkbox for the BWAPI Injector inside the ChaosLauncher and the checkbox for W-mode.
11. Run the GOAL Project (You can choose any of the ExampleBots for this step).
12. Click on the start button in the ChaosLauncher.
13. The first time the MAS plays on a map, it will take a while to load because of map generation (Note that this can take up to 5 minutes, depending on your system). You will also see a message saying: Failed to load: AI module = NULL, this is correct.
15. The environment manual is located [here](https://github.com/eishub/Starcraft/blob/master/doc/resources/Starcraft%20Environment%20Manual.pdf)
14. Enjoy the fun!