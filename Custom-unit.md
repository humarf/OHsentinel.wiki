# Custom unit
## overview
Custom unit implements some useful openhome commands that would require several commands to complete. It is helpful for easy implementation in scripted environments.
## commands
Following commands implements Custom unit:
- TogglePlay
- ToggleMute
- TrackParse
- Radiostation
- NextRadiostation
- SourceText
- SetSender
- Status
- Fakeradio
## command description
### TogglePlay
Playlist service can send commands Play, Pause or Stop to an openhome device. If you want a Play/Pause one button control TogglePlay is suitable. It reads Play status from device and then toggles it. No additional parameter needed.
### ToggleMute
Volume service can send command SetMute with parameter 0 or 1. ToggleMute reads current status and toggles it. No additional parameter needed.
### TrackParse
This command reads Track information from service Info. Device returns metadata as DIDLite encoded xml. If in `OHsentinel.conf` standardtags is defined it extracts these tags from xml and returns it separated by xmltagdelimiter defined in the same config section.
Alternatively you can specify tags to return by specifying output parameter (-o). Following tags are supported:
- artist
- album
- title
- tracknumber
- genre
- creator
- description
- date
- albumart
- duration
- channels
- frequency
- Uri

Example: `OHcli.py command -n myDS Custom -c TrackParse -o artist title`
### Radiostation
Command changes to Radio input if not already selected. It selects station number specified then sends a Play command.

Example: `OHcli.py command -n myDS Custom -c Radiostation -i Value=1`
### NextRadiostation
Implements a 1-button control for radio interface of an openhome device. In `OHsentinel.conf` in section `OHradio` define `stations` as comma separated list of favorite station numbers the script shall iterate.
If an input source other than Radio is selected it changes to Radio. It iterates to next radio station only if input source radio is selected and the device is playing. Otherwise last radio station is selected. No additional parameter needed.
### SourceText
Return description of selected input source. No additional parameter needed.
### SetSender
Enables songcast playback. If a sender is defined in `OHsender` section of `OHsentinel.conf` it can be specified by name or by uuid. Command reads metadata from sender, sets the sender as audio source, changes to input source Receiver and sets receiver to Play.

Example: `OHcli.py command -n myDS Custom -c SetSender -i name=mySender`
### Status
Returns a modified TransportState for easier openhome integration. Imagine buttons Play, Pause and Stop are defined that send commands to an openhome device. Transport state returns strings Playing, Paused, Buffering or Stopped. This command transforms the strings to Play, Pause or Stop. Of course this could also be done by a transformation in openhab. No additional parameter needed.
### Fakeradio
Openhome devices that have Playlist service only can emulate radio buttons to have a comparable interface in openhab. To work properly it needs a xml file called `<name>.xml`. This file includes Play command, stream URL and Metadata for playback. See folder xml that includes some examples. In section `fakeradio` in `OHsentinel.conf` define `id: <name>`.

Example: `OHcli.py command -n myDS Custom -c Fakeradio -i Value=1`