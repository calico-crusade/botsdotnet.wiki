# Discord
Creating your first Discord bot in BotsDotNet

## Step 1 - Create a console application
Create a console application in visual studio, it can either be .net framework or .net core.

## Step 2 - Installation
Install the [BotsDotNet.Discord](https://www.nuget.org/packages/BotsDotNet.Discord/) package from Nuget
```
PM> Install-Package BotsDotNet.Discord
```

## Step 3 - Logging the bot in
Modify the Program.cs file to look something like the following;
``` CSharp
using BotsDotNet.Discord;
using System;

namespace MyAwesomeDiscordBot
{
	public class Program
	{
		public static void Main(string[] args)
		{
			var token = "some discord bot token";
			
			var loggedIn = DiscordBot.Create()
				.Start(token)
				.GetAwaiter()
				.GetResult();
									 
			if (!loggedIn)
			{
				Console.WriteLine("Login failed...");
				return;
			}
			
			while(Console.ReadKey().Key != ConsoleKey.E)
				Console.WriteLine("Hit \"E\" to exit");
		}		
	}
}
```

## Step 4 - $$
Go create some awesome bots!