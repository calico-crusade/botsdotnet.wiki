# Discord
Below is an example of how to use the Discord BotsDotNet implementation

``` CSharp
using BotsDotNet.Discord;
using System.Threading.Tasks;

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