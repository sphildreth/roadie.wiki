## DLNA 

Both UPnP and DLNA are implemented in Roadie via a fork of the [SimpleDLNA](https://github.com/nmaier/simpleDLNA) library.

## DLNA Configuration options

**IsEnabled**
* Enable and start the UPnP client discovery service and the DLNA server.
* Default is Enabled.

**Port**
* Port to bind the service to, if not provided a random port is selected.
* Default is random.

**FriendlyName**
* Name of DLNA service to display to DLNA clients.
* Default is "Roadie Music Server".




## Tested devices
* Pioneer Receiver
* Roku Ultra

## Tested software
* Foobar2000 (with [plugin](https://www.foobar2000.org/components/view/foo_upnp))
* [VLC](https://www.videolan.org/vlc/)