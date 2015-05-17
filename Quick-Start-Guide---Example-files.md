## Code files
The code shown below is the program of the Quick Start Guide.
### Program.cs
```C#
/**
* Program.cs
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
The code shown below is an example Xml configuration the blackboard will use to setup the modules of the quick start guide
```XML
<!--
    blk.xml
//-->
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