The following tutorial will guide you in the process of creating a new module which will connect to the Blackboard. This procedure shouldn't take longer than 5 minutes.

## Prerequisites
This tutorial assumes you have the following:
* A computer running Microsoft Windows XP (or later)
* Microsoft .NET Framework 3.5 installed
* A running copy of Microsoft Visual C# Express or Microsoft Visual Studio 2008 (or later).
* A running copy of the Blackboard or Raspboard
* The Robotics library (Robotics.dll)

## Creating the Solution
This section explains how to **create a new Solution** in Visual Studio. If you are familiar with the environment you may skip this section.
  1. Start a new project by selecting in `New` / `Project` from the `File` menu
  2. Select the **Console Application** template and name it TestModule
  3. Open the **Add Reference** dialog by clicking in the `Add Reference...` item in the `Project` menu
  4. In the `Browse`tab, locate and select the `Robotics.dll` file, in order to add it to the project.

## Coding the Module
At this point, you should be looking a code file with something like this

```C#
using System;
using System.Collections.Generic;
using System.Text;

namespace TestModule
{
	class Program
	{
		static void Main(string[] args)
		{
		}
	}
}
```

### Setup
The first step consist in add a reference to the Robotics Api. For this, add the following line before the `namespace` declaration

```C#
using Robotics.Api;
```

### Creating a module
Once the Api has been added, it is possible to start coding with it. Now you are going to create a Module object which will let you communicate with the Blackboard. In the `Main` method add the following lines:

```C#
Module module = new Module("TEST-MODULE", 2500);
Console.WriteLine("Starting test module");
module.Start();
Console.WriteLine("Module connected to blackboard!");
```

From code lines shown above the first line creates a `Module` object named `TEST-MODULE` and configures it to work on port 2500. The third line starts the `ConnectionManager` and `CommandManager`, waits for the blackboard to connect and, for the shared variables to be loaded. Lines two and four are only informative.

### Querying a cached shared variable
Now, with a single line, you are going to query the Blackboard for the list of connected modules in the system.In the `Main` method add the following lines at the end:

```C#
Console.WriteLine("Connected modules: "+ module.CommandManager.SharedVariables["connected"].GetCachedValue());
```

### Sending a command
Next step consist in send a command to the Blackboard, await for the response and print it. In the `Main` method add the following lines at the end:

```C#
Response rspModules;
Command cmdModules = new Command("modules", String.Empty);
if (!module.SendAndWait(cmdModules, 300, out rspModules))
	Console.WriteLine("No reponse from blackboard");
else
	Console.WriteLine("Modules: " + rspModules.Parameters);
	Console.ReadLine();
```

This is the hard part of the tutorial. Blackboard works by redirecting messages among modules. **Commands** are queries for the execution of a function, while **Responses** contains the execution results. The Blackboard has several built-in commands, one of them is the `modules` command, which queries the Blackboard for the list of modules registered in the system. Code is explained below.

The first line declares a Response reference which will store the response for the command sent.

The second line creates the command object which will be sent to the Blackboard for further execution. A command constructor requires two parameters: the name of the command and the parameters required to execute it. Since this command requires no parameters, an empty string is provided.

The third line request the module to send the command to the Blackboard and wait for a response. For this purpose, three parameters are required: 1) the command to be sent, 2) the maximum amount of time the module will wait for a response, and 3) a reference where the obtained response will be stored. Notice that the `SendAndWait` function is inside an `if` statement, since it will return false when the command is unknown for the blackboard or when the specified time elapses. The rest of the lines just print the output.

### Testing the module.

For testing the module, first you should have the Blackboard running first (you may find an example configuration file below). Once the Blackboard is running select the `Start Debugging` item in the `Debug` menu in Visual Studio or click on the green arrow in the toolbar.

This is the end of the tutorial. Below you can find the full code file and a configuration file 


## Full code files
## TestModule.cs
```C#
/**
* TestModule.cs
*/
using System;
using System.Collections.Generic;
using System.Text;
using Robotics.API;

namespace TestModule
{
	class Program
	{
		static void Main(string[] args)
		{
			Module module = new Module("TEST-MODULE", 2500);
			Console.WriteLine("Starting test module");
			module.Start();
			Console.WriteLine("Module connected to blackboard!");

			Console.WriteLine("Connected modules: " + module.CommandManager.SharedVariables["connected"].GetCachedValue());

			Response rspModules;
			Command cmdModules = new Command("modules", String.Empty);
			if (!module.SendAndWait(cmdModules, 300, out rspModules))
				Console.WriteLine("No reponse from blackboard");
			else
				Console.WriteLine("Modules: " + rspModules.Parameters);
			Console.ReadLine();
		}
	}
}
```

### Blackboard.xml
```XML
<?xml version="1.0" encoding="UTF-8"?>
<blackboard version="1.0">

	<configuration>
		<name>BLACKBOARD</name>
		<port>2300</port>
	</configuration>
	
	<modules>
		<module name="TEST-MODULE">
			<ip>127.0.0.1</ip>
			<port>2500</port>
			<aliveCheck>true</aliveCheck>
			<commands>
				<command name="sum" answer="true" timeout="500" priority="True" />
			</commands>
		</module>
		
		<module name="MVN-PLN">
			<ip>127.0.0.1</ip>
			<port>2011</port>
			<commands>
				<command name="mv" answer="True" timeout="60000" />
				<command name="ic" answer="True" timeout="10000" />
				<command name="stop" answer="True" timeout="500" parameters="false" priority="True" />
			</commands>
		</module>

		<module name="SENSORS">
			<ip>127.0.0.1</ip>
			<port>2015</port>
			<simulate>true</simulate>
			<commands>
				<command name="jc_start" answer="False" timeout="300000" parameters="false" />
				<command name="jc_stop" answer="True" timeout="1000" parameters="false" />
			</commands>
		</module>
	
	</modules>

</blackboard>
```