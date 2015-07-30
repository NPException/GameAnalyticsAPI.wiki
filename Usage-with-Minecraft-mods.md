_Everytime I write **GA** in this wiki, I am talking about the free game analytics service [GameAnalytics.com](http://www.gameanalytics.com/)._

# How are events collected and sent?

All events are collected in RAM over the period of 10 seconds and then sent in batches per game-key & secret-key pair to **GA**. That batch sending is to keep the impact on the users bandwith as low as possible.

The sending of events is done by a background thread, so that it does not keep the game from ticking. Critical error events are an exception to the batch sending; they are sent imidiately by a seperate background thread.

# What is tracked by default?

By default, only a user activity event is logged every 10 seconds for every registered MCSimpleAnalytics instance.

Since there is no way (with **GA**'s REST API v1) to keep track of user data that might interst us as modders, I am abusing some fields from the user event, that were intended for collecting ad statistics instead. Here is which data is sent and which **GA** "dimensions" are filled with that data:

Data | GA dimension | Description
-----|--------------|------------
language | Acquisition Site | The currently chosen language of the user in Minecraft, or `server` if the event is sent from a server.
architecture | Acquisition Ad Group | The architecture the user's system has. For example `amd64` or `x86`
operating system | Acquisition Ad | The general operating system name that the game is running on, `Windows 10` or `Linux` for example.
os version | Acquisition Campaign | The version of the used operating system.
java version | Acquisition Publisher | The Java version that is used by this user
server or client | Acquisition Keyword | Whether the game is running on a dedicated MC server or not.

_(If you want to check it yourself, you can take a look at the [ActivityReportTickEventHandler](https://github.com/NPException42/GameAnalyticsAPI/blob/master/src/main/java/de/npe/gameanalytics/minecraft/ActivityReportTickEventHandler.java))_