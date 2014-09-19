This guide is based on the GOAL Eclipse plugin. The plugin requires 64-bit Java so the 64-bit version of JNI-BWAPI must be used. 

The guide assumes:
- The scbw-mas project has been checked out.
- StarCraft: Brood War with ChaosLauncher has been setup.

### Steps
1. Install GOAL (see http://mmi.tudelft.nl/trac/goal/wiki/Releases)
2. Open [eclipse-folder]/plugins/org.eclipse.gdt_[versionnumber]/lib
3. Copy the following files into the win64-folder
    * [scbw-mas-folder]/StarterPack/JNIBWAPI 1.0/client-bridge-amd64.dll
    * [scbw-mas-folder]/StarterPack/JNIBWAPI 1.0/dll/*.dll
4. Open Eclipse
5. Import the SimpleAgents project from [scbw-mas-folder]/GOAL/SimpleAgents/
6. Run the project.
7. Run SCBW through ChaosLauncher.

Note that GOAL seems to abort execution if it takes too long. This may happen when a map is run for the first time (since map data is generated). If that is the case, use the Jason implementation to generate map data and copy it to [eclipse-folder]/plugins/org.eclipse.gdt_[versionnumber]/lib/mapData (create the folder if it doesn't exist).