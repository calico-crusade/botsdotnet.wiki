# BotsDotNet
This library provides the ability to write plugins for bots targeting a few different platforms. Currently Palringo, Discord, and WebEx Teams (Spark) are supported. Write one set of plugins, have them run on any platform!

## Terminology
* ```Platform``` represents the application you're writing plugins for (Palringo, Discord, WebEx Teams, ect)
* ```Bot``` represents the account that is auto-responding to messages on a platform
* ```Plugin``` represents a ```Bot```'s ability to respond to a specific command with an action
* ```User``` represents another user on the platform
* ```Group``` represents a collection of users (2+) chatting, in Discord these are channels, in Palringo they are groups and in WebEx Teams they are spaces or rooms.
* ```Output Library``` represents one of the libraries used to customize BotsDotNet for a platform (BotsDotNet.Discord, BotsDotNet.Palringo, ect)
* ```Common Library``` represents the common functionality used across each platform (BotsDotNet)

## Common Interfaces / Implementations
BotsDotNet has a few default interfaces that are implemented regardless of the platform, these help generalize plugins across the platforms:
* ```IBot``` represents a single connection to a specific platform. It supports message sending and profile parsing.
* ```IUser``` represents a single user's profile, currently it only exposes Id, Nickname and Status.
* ```IGroup``` represents a single group's profile, currently it only exposes the name and id of the group
* ```IMessage``` represents a message being sent or received on the platform.

## General use
Each platform has it's own login method, so that part isn't abstracted into the common library. More information on logging into each platform can be found in the platform's documentation.

### Plugin Creation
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

For more advanced plugin usage, check out the Plugin documentation!
