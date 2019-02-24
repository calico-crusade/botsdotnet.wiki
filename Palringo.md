# Palringo
Example of how to login using the Palringo BotsDotNet implementation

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