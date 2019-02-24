# WebEx Teams (Spark)
WebEx teams bots are more complicated than the other platforms. WebEx Teams only supports URL callbacks for retrieving messages without polling (which is no fun). We will need a website with a publicly available URL that WebEx Teams can call to!

## Step 1 - Create an asp.net core web API project
Create a asp.net core WebAPI Project in Visual Studios;
1. Right click on the solution, hover over "Add" and click "New Project"
2. Click on ```.NET Core``` under ```Visual C#``` on the left side
3. Click on ```ASP.NET Core Web Application``` in the project list.
4. Name the project some fancy name at the bottom and hit "OK"
5. Choose the "API" template. (Only have "Configure HTTPS" at the bottom checked if you have an SSL cert)
6. Hit OK and let Visual Studio create the asp.net core web API

## Step 2 - Installation
Install the [BotsDotNet.WebExTeams](https://www.nuget.org/packages/BotsDotNet.WebExTeams/) package from Nuget
```
PM> Install-Package BotsDotNet.WebExTeams
```

## Step 3 - Adding StructureMap support
Navigate to the ```Program.cs``` file and add the following using statement:
``` CSharp
using StructureMap.AspNetCore;
```

Below that you should see ```WebHost.CreateDefaultBuilder(args).UseStartup<Startup>()``` change that line to look like this:
``` CSharp
WebHost.CreateDefaultBuilder(args)
       .UseStructureMap()
       .UseStartup<Startup>();
```

## Step 4 - Changing the DI pattern .net core uses.
Navigate to ```Startup.cs``` and add the following using statements:
``` CSharp
using BotsDotNet;
using BotsDotNet.WebExTeams;
```

Change the ```ConfigureServices``` method to look like the following:
``` CSharp
public IServiceProvider ConfigureServices(IServiceCollection services)
{
     services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2);
     return services.ConfigureSparkBot();
}
```

Then change the ```Configure``` method to look like the following:
``` CSharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env, IBot bot)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.StartSparkBot(bot);
    app.UseMvc();
}
```

## Step 5 - Changing the config
Navigate to the ```appsettings.json``` file. 

Right click on the ```appsettings.json``` file in your solution explorer, click on "Properties" and then change "Copy to Output Directory" to ```Copy if newer``` or ```Copy always```

Change it to match the following:
``` json
{
		"SparkConfig": {
				"CallbackApi": "spark/",
				"WebhookPart": "",
				"ConfigPart": "",
				"HookName": "MessageHook",
				"BotName": "Test",
				"ApiKey": "ApiKey Here",
				"BaseUri": "Callback URL here"
		}
}
```
Couple things you'll need to customize here:
* Change ```ApiKey``` to the API Key from your spark developer panel
* Change ```BaseUri``` to the URI that your bot will be hosted off of with a / at the end. Example: bot.somesite.com/
* Change ```BotName``` to a fancy name of a your bot (make one up)
* Change ```HookName``` to whatever you want to, provided it's not blank.

Do not change the following:
* ```CallbackApi``` - This should be set to "spark/"
* ```WebhookPart``` - Leave this as blank (experimental)
* ```ConfigPart``` - Leave this as blank (experimental)

## Step 6 - $$
Go make some cool bots!

***

# Tips & Tricks
Unfortunately, with the way the web-hooks system is setup, running the application off of ```localhost``` will not work. The bot needs a fully qualified domain name to function. The site will also need public external access as WebEx Teams will actually be calling a web-service to notify us of a message or a change in status.

## Checking your bot works
You can check if the bot is running correctly by navigating to /spark from your BaseUri. Example:
```
http://bot.somesite.com/spark
```
This will return a JSON result with information regarding your account and the bot.

## Clearing cached web-hooks
Whenever you publish the application, you should clear the web-hooks that are currently active. You can do this by navigating to /spark/clear from your BaseUri. Example:
```
http://bot.somesite.com/spark/clear
```

## Web application failed to start in IIS
If the web application fails, this is normally an indication that the setup was not done correctly or you have an incorrect API key in your configuration.