# Plugins
Plugins allow for a logical grouping of Commands

## Basics
A plugin requires at least 2 things to function correctly:
* A wrapper class that is marked with the interface ```IPlugin```
* A ```Command``` attribute above a method that represents a command.

Example:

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

## Break down
```IPlugin``` allows for the application to find the specific "plugins" with ease. These classes are instantiated using an IoC dependency injection pattern (StructureMap). So feel free to litter the constructor with any interfaces you want, provided the interfaces have concrete implementations behind them. (More on this in the [IoC](https://github.com/calico-crusade/botsdotnet/wiki/IoC) section)

```Command``` attribute tells the system to look for a specific phrase coming at the beginning of any message. Once the command has been triggered, the method below it will be executed. The ```Command``` attribute has a couple of restrictive properties that allow you to control who/what has access to the specific plugin;
* ```Comparitor``` is the phrase the bot will look for
* ```MessageType``` lets you restrict the command to either Group messages or Private messages.
* ```Restriction``` lets you specific 1 or more [Restriction](https://github.com/calico-crusade/botsdotnet/wiki/Restriction) against the plugin.
* ```Platform``` lets you specify if you want the plugin to just work for a specific platform.
* ```Description``` lets you describe the plugin in a short phrase, this can be used to build dynamic help messages.

The arguments passed into the command's method are also provided with a DI pattern, with a few exceptions. Any of the arguments specified will be resolved by type. The following list of types are replaced within the context of the message:
* ```IBot``` would be the bot instance that received the message
* ```IMessage``` would be the contents of the message received.
* ```string``` would be replaced with the contents of the message except the phrase that was given.
* ```IUser``` would be the user that sent the message
* ```IGroup``` would be the group the message was sent in or null if the message was sent in private.
* ```IPlugin``` the instance of the class used to trigger the plugin (useful if using static methods)
* ```ICommand``` the interface implementation of the ```Command`` attribute at the top of the method

Out side of the data types listed above, any type specified will be resolved using a DI pattern, otherwise they will be null if no implementation can be found.

## More complex example
The following example of a plugin shows the true extent of the plugin system.
``` CSharp
using BotsDotNet;
using System.Threading.Tasks;

namespace SomePluginLibrary
{
	public class SomePlugin : IPlugin
	{
		[Command("$hello", Platform = "Discord,Palringo", Description = "Specialized greeting")]
		[Command("hello", Platform = "Spark", Description = "Specialized greeting")]
		public async Task TestMethod(IMessage msg, IUser user, IBot bot, IGroup group)
		{
			//Reply to the user in the current chat
			await msg.Reply($"Hello there {user.Nickname}. How are you doing today?");
			//Gets the next message posted by the same user in the same chat.
			var answer = await msg.NextMessage();			
			await msg.Reply($"I'm glad you're {answer.Content}");
			//Send a private message directly to the user
			await bot.PrivateMessage(user.Id, "Hello!");
			//Same can be done in group messages, but you need to be careful of the context.
			if (msg.MessageType == MessageType.Group)
				await bot.GroupMessage(group.Id, $"Hello there {group.Name}");
		}

		[Command("$discord", Platform = "Discord", Description = "Discord specific test message")]
		public async Task DiscordTest(IMessage msg)
		{
			await msg.Reply("Hello Discord!");
		}

		[Command("$palringo", Platform = "Palringo", Description = "Palringo specific test message")]
		public async Task PalringoTest(IMessage msg)
		{
			await msg.Reply("Hello Palringo!");
		}

		[Command("webex", Platform = "WebExTeams", Description = "WebExTeams specific test message")]
		public async Task WebExTeamsTest(IMessage msg)
		{
			await msg.Reply("Hello WebEx teams! Formally Spark!");
		}
	}
}
```