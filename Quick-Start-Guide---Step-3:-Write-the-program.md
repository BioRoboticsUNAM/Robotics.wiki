Quick Start Guide Step 3: Write the program

The following tutorial will guide you in the process of creating a new module which will connect to the Blackboard. This procedure shouldn't take longer than 5 minutes.

## Prerrequisites
This tutorial asumes you have the following:
* The *TestModule* solution created in the previous step, either in Visual Studio 2008 or MonoDevelop (using a plain text editor is also possible) with a reference to the Robotics library (Robotics.dll)
* A running copy of the Blackboard or Raspboard


## Coding the Module
At this point, you should be looking a codefile with somethin like this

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

You may find the complete code file [here](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Example-files)

[Next step: Build & Run](https://github.com/BioRoboticsUNAM/Robotics/wiki/Quick-Start-Guide---Step-4:-Build-&-Run).