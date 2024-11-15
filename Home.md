GM-DiscordCard allows you to create Discord Invitation cards in your game/app. The example in the extension is very simple.
***
# Platform Support
All platforms are supported as long as they support HTTP calls.

# Setup
No setup required. You'll need to obtain your Discord Server's Guild ID. **You can find your server's Guild ID > Open Discord > Go to Settings > Advanced > Enable Developer Mode. Then, right click on your server title and select "Copy ID".**

# Functions
### GMDiscordCard(guildId, callback);
Requests a Guild Information from Discord. This information includes: Server ID and Name, Invitation Link and Online Presence. The callback function is loaded with a struct that has the requested data. 
```
GMDiscordCard("PUT_YOUR_GUILD_ID_HERE", function(status, data) {
	// If the case is DiscordCardStatus.Ready > Then the data struct will have the following properties
        // ServerID(string), ServerName(string), ServerInstantInvite(String/URL), ServerPresenceMemberCount(real)

        // If the case is DiscordCardStatus.Error > Then the data struct will have the following properties
        // Error(String)


	switch(status) {
		
		case DiscordCardStatus.Loading:
		// It's loading
		
		break;
		
		case DiscordCardStatus.Ready:
		// It's ready
		
		// Here, you can parse the data..
		// BEWARE! Some of the data here may not be available. In this case, you'll receive "" or -1 (for strings or ints)
		// BEWARE 2 - Make sure that you put the correct GuildID, otherwise you'll g
		
		
		var serverId = data.ServerID;
		var serverName = data.ServerName;
		
		var serverInstantInvite = data.ServerInstantInvite;
		var serverPresenceMemberCount = data.ServerPresenceMemberCount;
		
		// Now you can draw a cool Discord Invitation Card with that!
		show_debug_message(serverId);
		show_debug_message(serverName);
		show_debug_message(serverInstantInvite);
		show_debug_message(serverPresenceMemberCount);
		
		break;
		
		case DiscordCardStatus.Failed:
		show_debug_message("HTTP Call error. Check your internet connection?");
		break;
		
		case DiscordCardStatus.Error:
		show_debug_message("ERROR!");
		show_debug_message(data.Error);
		// Doesn't work, sorry.
		break;
		
		
	}
	
	
}); 
```

### GMDiscordCardHTTPAsyncEvent();
_Must be placed in a HTTP Async Event!_