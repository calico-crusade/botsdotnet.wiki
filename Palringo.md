# Palringo
Creating your first Palringo bot in BotsDotNet

## Step 1 - Create a console application
Create a console application in visual studio, it can either be .net framework or .net core.

## Step 2 - Installation
Install the [BotsDotNet.Palringo](https://www.nuget.org/packages/BotsDotNet.Palringo/) package from Nuget
```
PM> Install-Package BotsDotNet.Palringo 
```

## Step 3 - Logging the bot in
Modify the Program.cs file to look something like the following;

``` CSharp
using BotsDotNet.Palringo;
using System.Threading.Tasks;

namespace MyAwesomePalringoBot
{
	public class Program
	{
		public static void Main(string[] args)
		{
			string email = "user@example.com",
				   password = "S0mE-SuP3R_$3CR3T-P4$$W0RD";
			
			var loggedIn = PalBot.Create()
				.Login(email, password)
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
Go make some awesome bots!