# openhab integration
## overview
This article describes how to integrate openhome devices with openhab giving some configuration examples. It assumes that you openhab installation is running and RESTful API is in place.
## levels of integration
### command mode
Easiest integration is to simply run OHcli.py commands from openhab using exec binding. Item configured as exec out can be used to send a command to an openhome device. Item configured as exec in can be used to fetch information from the device by giving an interval. Of course in and out configuration can be combined. Here are some examples from items file:
```
String myDScontrol "DS"	<playing> (myDS) {exec=">[*:OHcli.py@@command@@-n@@myDS@@Playlist@@-c@@%2$s]"}
Rollershutter myDSvolume "Volume [%.0f]" <volume> (myDS) {exec="
    >[UP:OHcli.py@@command@@-n@@myDS@@Volume@@-c@@VolumeInc]
    >[DOWN:OHcli.py@@command@@-n@@myDS@@Volume@@-c@@VolumeDec] 
    >[STOP:OHcli.py@@command@@-n@@myDS@@Volume@@-c@@ToggleMute] 
    >[*:OHcli.py@@command@@-n@@myDS@@Volume@@-c@@SetVolume@@-i@@Value=%2$s]", autoupdate="false"}
``` 
In sitemap the you could define:
```
Switch item=myDScontrol mappings=["Play"="Play", "Pause"="Pause", "Stop"="Stop"]
Switch item=myDSvolume
```
Fetching information from openhome device works the same way:
```
String myDScontrol "DS"	<playing> (myDS) {exec="
    >[*:OHcli.py@@command@@-n@@myDS@@Playlist@@-c@@%2$s]
    <[OHcli.py@@command@@-n@@myDS@@Custom@@-c@@Status:20000:REGEX(*)]
"}
```
## remote mode
If OHsentinel.py is running commands can be send via remote mode. This makes execution faster. Definition of items is quite similar, sitemaps stay the same.
```
Number myDSradio "Radio" <radio> (myDS)	{exec="
    >[*:OHcli.py@@remote@@-r@@command -n myDS Custom -c Radiostation -i Value=%2$s]", 
    autoupdate="false"}
```
Corresponding sitemap could look like this:
```
Switch item=myDSradio mappings=[1="eins", 2="Info", 3="Teddy"]
```
## event mode
Using command mode for fetching information from openhome device polls the device continuously. Better would be to update the item when it changes. Once OHsentinel.py is set up with proper state variables and items OHsentinel updates the items automatically when it changes. You should remove exec in configurations from items file.
## example metadata
Openhome devices return metadata as DIDLite encoded xml. Since xsl transformator in openhab does not support parameters I found it easier to decode this in OHsentinel. It return a (by default) ;; separated list that can be used to update metadata items. Here is an item example:
```
Group myDScurrent	"playing  [%s]"		<myDS>		(myDS, metadataDS)
String myDSmeta	
String myDSartist	"Artist  [%s]"		<playing>		(myDScurrent, metadataDS)
String myDSalbum	"Album  [%s]"		<playing>		(myDScurrent, metadataDS)
String myDStitle	"Title  [%s]"		<playing>		(myDScurrent, metadataDS)
String myDSgenre	"Genre  [%s]"		<playing>		(myDScurrent, metadataDS)
String myDSnumber	"Track  [%s]"		<playing>		(myDScurrent, metadataDS)
```
Corresponding sitemap:
```
Group item=myDScurrent
```
Last but not least there is some rules to update metadata item:
```

rule "myDS meta data"
when
		Item myDSmeta changed
then
		set_ds_meta_data.apply("myDS", myDSmeta.state.toString())
end

```
Here is the function code that is called. It has some specials included. If title starts with track number it's cut off. If multi album tracks have a leading CD## it's cut. At the end also the "current" item is updated with artist and title. Just modify or delete it if you don't like it.
```
val Functions$Function2 set_ds_meta_data = [ String ds, String metadata |
	var String[] parts = metadata.split(";;")
	logInfo("lambda", "Starting metadata update for device " + ds)
	metadataDS.members.findFirst[name.equals(ds + 'artist')].postUpdate(parts.get(0))
	metadataDS.members.findFirst[name.equals(ds + 'album')].postUpdate(parts.get(2))
	metadataDS.members.findFirst[name.equals(ds + 'genre')].postUpdate(parts.get(3))
	metadataDS.members.findFirst[name.equals(ds + 'number')].postUpdate(parts.get(4))
	var String title = parts.get(1)
	if (title.substring(0,2).matches("[0-9]+")) {
		logInfo("rules", title + " starts with 2 Numbers - wrapping")
		title = title.substring(3, title.length)
	}
	if (title.substring(0,2) == "CD") {
		logInfo("rules", title + " starts with CD  - wrapping")
		title = title.substring(8, title.length)
	}
	var String current = ''
	metadataDS.members.findFirst[name.equals(ds + 'title')].postUpdate(title)
	if (parts.get(0) == '-' || parts.get(0) == '') {
		current = title
	}
	else {
		if (title == '-' || title == '') {
			current = parts.get(0)
		} 
		else {
			current = parts.get(0) + ' - ' + title
		}
	}
	if (current.length > 28) metadataDS.members.findFirst[name.equals(ds + 'current')].postUpdate(current.substring(0,28))
	else metadataDS.members.findFirst[name.equals(ds + 'current')].postUpdate(current)
	logInfo("lambda", "Metadata update for device " + ds + " finished")
	true
]
```