# BotsDotNet
This library provides the ability to write plugins for bots targeting a few different platforms. Currently Palringo, Discord, and WebEx Teams (Spark) are supported. Write one set of plugins, have them run on any platform!

## Terminology
* ```Platform``` represents the application you're writing plugins for (Palringo, Discord, WebEx Teams, ect)
* ```Bot``` represents the account that is auto-responding to messages on a platform
* ```Command``` represents an action the ```Bot``` takes when a specific key phrase is said
* ```Plugin``` represents a logical grouping of ```Command```'s.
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

## Platforms
The platforms that BotsDotNet support currently are as follows; Palringo, Discord, and WebEx Teams (spark).
BotsDotNet is not officially supported by any of the platforms it connects to. Please refer to the individual platform's terms and conditions for usage information and "dos and don'ts"

### Discord 
The discord implementation of BotsDotNet wraps the [Discord.Net](https://github.com/discord-net/Discord.Net) unofficial API for discord. It does not directly implement the same structure of modules that Discord.Net uses. 

You can install the Discord version of BotsDotNet via the following:
```
PM> Install-Package BotsDotNet.Discord
```
For more information and usage visit the [Discord](https://github.com/calico-crusade/botsdotnet/wiki/Discord) section of the wiki.

### Palringo
The palringo implementation of BotsDotNet wraps my own [Palringo Api](https://github.com/calico-crusade/palringo-api-std). It does not support any of the Plugin mechanics from the old API and the format of plugins is similar but breaking.

You can install the Palringo version of BotsDotNet via the following:
```
PM> Install-Package BotsDotNet.Palringo
```
For more information and usage visit the [Palringo](https://github.com/calico-crusade/botsdotnet/wiki/Palringo) section of the wiki.

### WebEx Teams (Spark)
The WebEx Teams implementation of BotsDotNet wraps a custom implementation of the [SparkDotNet](https://github.com/darrenparkinson/SparkDotNet) unofficial API. Some of the components have been re-written to better suit my purposes (I know, selfish, right?).

You can install the WebEx Teams version of BotsDotNet via the following:
```
PM> Install-Package BotsDotNet.WebExTeams
```
For more information and usage visit the [WebEx Teams](https://github.com/calico-crusade/botsdotnet/wiki/WebExTeams) section of the wiki.
