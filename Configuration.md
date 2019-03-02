The settings.json file contains most of the settings for the roadie applications (not connection strings to the database those are in the app.config files).

**SiteName**
The name to display on your instance. Default is "Roadie".

**InboundFolder**
The full path to a folder where you put music to be processed.

**LibraryFolder**
The "storage_root" (or root path) to use for processed files. This is the topmost path for your processed media library.

**DefaultTimeZone**
When a new user is created this is the timezone set for them. Default is "US/Central".
# WIP

**DiagnosticsPassword** 
A debug tool used by NancyFX to enable the diagnostics panel. Defaults to the SiteName value. See [here](https://github.com/NancyFx/Nancy/wiki/Diagnostics)for more details.

**ListenAddress**
Address to bind Roadie to. Default is "http://+:3579" which means all network addresses on port 3579.

**WebsocketAddress**
Address to bind websocket for SignalR. Default is ws://localhost:3579/websocket.

**FileExtensionsToDelete**
A collection of file extensions to delete after processing "inbound" folder. Default is ".cue", ".db", ".gif", ".html", ".ini", ".jpg", ".jpeg", ".log", ".mpg", ".m3u", ".png", ".nfo", ".nzb", ".sfv", ".srr", ".txt", ".url"


