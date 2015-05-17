Quick Start Guide Step 4: Build & Run

## Starting the Blackboard
For testing the module, first you should have the Blackboard running first. To achieve this:
  1. Create a new *Blackboard configuration file* named `blk.xml` at the same location the blackboard binary files are (you may find an example configuration [here](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Example-files)).
  2. Open the Blackboard
    * By double-clicking the Blackboard icon (Windows)
    * By executing the following line in a terminal at the same location the blackboard binary files are
    `mono Blackboard.exe blk.xml`
  3. Check the `Autostart` checkbox and click on the `Load Blackboard` button, or
  4. Click on the `Load Blackboard` button and then click on the `Start Blackboard` button

## Running your module
Once the Blackboard is up and running with the provided configuration file you may proceed to test your module.

### Visual Studio instructions
Select the `Start Debugging` item in the `Debug` menu in Visual Studio (or hit `F5`) or click on the green arrow in the toolbar. After afew seconds you will see a console window showing an output like the following.

### MonoDevelop instructions
Select the `Start Debugging` item in the `Run` menu in MonoDevelop (or hit `F5`) or click on the circled `Play` button in the toolbar. After afew seconds you will see a console window showing an output like the following.

### Terminal instructions
// TODO

This is the end of the tutorial.