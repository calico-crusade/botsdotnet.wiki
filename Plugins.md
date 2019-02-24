# Plugins
Plugins allow for a logical grouping of Commands

## Basics
A basic plugin requires a wrapping class implementing ```IPlugin``` and a method with an attribute of ```Command``` specified. An example below:
``` CSharp
using BotsDotNet;
using System.Threading.Tasks;

namespace SomePluginLibrary
{
	public class SomePlugin : IPlugin
	{
		[Command("!test")]
		public void TestMethod()
		{
			Console.WriteLine("Plugin !test has been run!");
		}
	}
}
```
The plugin declared above will run any time someone runs the command "!test". The plugin will simply write ```Plugin !test has been run!``` in the console.
