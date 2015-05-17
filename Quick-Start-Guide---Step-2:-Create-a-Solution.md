The following tutorial will guide you in the process of creating a new module which will connect to the Blackboard. This procedure shouldn't take longer than 5 minutes.

## Using Microsoft Visual Studio on a Windows computer

### Prerequisites
This tutorial assumes you have the following:
* A computer running Microsoft Windows XP (or later)
* Xamarin Mono / Microsoft .NET Framework 3.5 installed
* A running copy of Microsoft Visual C# Express or Microsoft Visual Studio 2008 (or later).
* A running copy of the Blackboard or Raspboard
* The Robotics library (Robotics.dll)

### Creating the Solution
This section explains how to **create a new Solution** in Visual Studio. If you are familiar with the environment you may skip this section.
  1. Start a new project by selecting in `New` / `Project` from the `File` menu
  2. Select the **Console Application** template and name it TestModule
  3. Open the **Add Reference** dialog by clicking in the `Add Reference...` item in the `Project` menu
  4. In the `Browse` tab, locate and select the `Robotics.dll` file, in order to add it to the project.
  5. Close the dialog by clicking in the `Ok` button.

[Next Step: Write the program](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-3:-Write-the-program)

## Using MonoDevelop

### Prerequisites
This tutorial assumes you have the following:
* Xamarin Mono
* A running copy of MonoDevelop
* A running copy of the Blackboard or Raspboard
* The Robotics library (Robotics.dll)

### Creating the Solution
This section explains how to **create a new Solution** in MonoDevelop. If you are familiar with the environment you may skip this section.
  1. Start a new project by selecting in `New` / `Project` from the `File` menu
  2. Select `C#` in the list of the left panel.
  3. Select the **Console Application** template and name it TestModule
  4. Open the **Edit References** dialog by clicking in the `Edit References...` item in the `Project` menu
  5. In the `.NET Assembly` tab, locate and select the `Robotics.dll` file, in order to add it to the project.
  6. Click on the `Add` button before closing the dialog by clicking in the `Ok` button.

[Next Step: Write the program](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-3:-Write-the-program)

## Using custom editor
It is also possible to use a custom editor to code your project and pass the Robotics.dll library and all the project files directly to the compiler. This procedure is explained in [Quick Start Guide - Step 4: Build & Run](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-4:-Build-&-Run).

[Next Step: Write the program](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-3:-Write-the-program)