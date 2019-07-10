The appsettings.json file settings for the roadie applications.

## General Settings

**SiteName**
* The name to display on your instance. 
* Default is "Roadie".

**InboundFolder**
* The full path to a folder where you put music to be processed.
* Default is "M:\inbound"

**LibraryFolder**
* The "storage_root" (or root path) to use for processed files. This is the topmost path for your processed media library.
* Default is "M:\library"

**DefaultTimeZone**
* When a new user is created this is the timezone set for them. Default is "US/Central".
* Default is ""US/Central"

**DontDoMetaDataProvidersSearchArtists**
* When adding new music for these artists don't do metadata providers query.
* Default is "Various Artists" and "Sound Tracks" (see "Special Artists")

**RecordNoResultSearches**
* When a search is performed and no artist results are found then log the query.
* Default is true (enabled)

**ArtistNameReplace**
* When an artist is added to the database replace any found string with a replacement string.
* Default is ```"AC/DC": [ "AC; DC", "AC;DC", "AC/ DC", "AC DC" ], "Love/Hate": [ "Love; Hate", "Love;Hate", "Love/ Hate", "Love Hate" ]```

**FileExtensionsToDelete**
* A collection of file extensions to delete after processing "inbound" folder. 
* Default is ```".accurip", ".cue", ".dat", ".db", ".exe", ".html", ".ini", ".log", ".jpg", ".jpeg", ".par", ".par2", ".pdf", ".png", ".md5", ".mht", ".mpg", ".m3u", ".nfo", ".nzb", ".pls", ".sfv", ".srr", ".txt", ".url"```

**CORSOrigins**
* URI collection to setup for CORS allow domains, seperated by a pipe "|" character
* No Default

## Database

**ConnectionStrings:RoadieDatabaseConnection**
* EF Core connection string to the Roadie API database.
* No default

## Imaging

**ThumbnailImageSize**
* Size of thumbnail images to serve on "thumbnail" requests.
* Default is 80x80

**MediumImageSize**
* Size of image to serve on a "medium" request.
* Default is 160x160

**LargeImageSize**
* Size of image to serve on a "medium" request.
* Default is 320x320

## Email Configuration

**SmtpFromAddress**
* Emails will be sent from this address.
* Default is "noreply@roadie.rocks"

**SmtpPort**
* Email server port for sending emails.
* Default is 587

**SmtpUsername**
* Email server username to send SMTP emails.
* Default is "roadie"

**SmtpHost**
* Email server to send SMTP emails.
* Default is "smtp.roadie.rocks"

**SmtpUseSSl**
* Use SSL when creating a connection to the SMTP server.
* Default is true (enabled)

## Integrations (meta data and search provider integrations)

**ITunesProviderEnabled**
* Use iTunes as a metadata provider.
* Default is true (enabled)

**SpotifyProviderEnabled**
* Use Spotify as a metadata provider.
* Default is true (enabled)

**MusicBrainzProviderEnabled**
* Use MusicBrainz as a metadata provider (requires API Key).
* Default is true (enabled)

**LastFmProviderEnabled**
* Use LastFM as a metadata provider (requires API Key).
* Default is true (enabled)

**Integrations:ApiKeys**
* A object that has the ApiName and the Key value to use for the Api.
* Example is ```{ "ApiName": "BingImageSearch", "Key": "bing_api_key" }```



