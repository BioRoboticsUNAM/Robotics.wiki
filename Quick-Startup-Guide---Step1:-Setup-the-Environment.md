

The following tutorial will guide you in the process of creating a new module which will connect to the Blackboard. This procedure shouldn't take longer than 5 minutes.

This tutorial assumes you have the following:
* Basic knowledge of C# coding
* A running copy of the Blackboard or Raspboard
* The Robotics library (Robotics.dll)

## Install system prerequisites

Below you may will find installation instructions for setting up your system.

### Microsoft Windows
If you are running a Windows system you have two options: using the Microsoft .NET Framework 3.5 (recommended, also is the default in Windows 7 and earlier), or using Mono.

#### Installing the .NET Framework and Microsoft Visual Studio
  1. Download and install the Microsoft .NET Framework 3.5 (Only required for Windows XP and Windows Vista) from [here](https://www.microsoft.com/en-us/download/details.aspx?id=21)
  2. Download and install the latest version of Microsoft Visual C# Express Edition or Microsoft Visual Studio Express Edition
    * [Visual C# 2008 Express](http://go.microsoft.com/?linkid=7729278)
    * [Visual Studio 2013 Express](https://www.visualstudio.com/en-us/products/free-developer-offers-vs.aspx)

[Next Step: Create a Solution (Visual Studio)](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-2:-Create-a-Solution#using-microsoft-visual-studio-on-a-windows-computer)

#### Installing Mono and Mono Develop
  1. Download and install the latest release of Mono from [here](http://www.mono-project.com/download/#download-win)
  2. Download and install the latest version of MonoDevelop from [here](http://www.monodevelop.com/download/)

[Next Step: Create a Solution (MonoDevelop)](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-2:-Create-a-Solution#using-monodevelop)

### Ubuntu Linux
If you are running a Ubuntu Linux system you must install Mono. Installing MonoDevelop is optional but highly advised, however, you can always code using your preferred editor and build with your custom building tools.

For installing Mono from a terminal just type:

```bash
sudo apt-get install mono-complete 
```

For installing MonoDevelop from a terminal in Ubuntu 14.04 Trusty type:
```bash
sudo add-apt-repository ppa:keks9n/monodevelop-latest
sudo apt-get update
sudo apt-get install monodevelop-latest
```

You may also visit [MonoDevelop website]http://www.monodevelop.com/download/ for further information and detailed setup explanation

[Next Step: Create a Solution (MonoDevelop)](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-2:-Create-a-Solution#using-monodevelop)