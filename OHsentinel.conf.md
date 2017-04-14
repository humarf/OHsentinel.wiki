# OHsentinel.conf
## overview
Configuration for OHcli.py and OHsentinel.py is defined in the same file `OHsentinel.conf`. All details are explained along an configuration example.
## configuration
```
[resources]
xmlpath: /usr/local/share/OHsentinel/xml
xslpath: /usr/local/share/OHsentinel/xsl
```
Section resources defines where xml and xsl resources are located. Default value is `/usr/local/share/OHsentinel/<xml|xsl>`.
```
openhab: http://localhost:8080
```
Tells OHsentinel how to send information openhabs RESTful API.
```
callback: http://192.168.0.98
port: 8890
```
OHsentinel listens to specified URL and port for UPNP event updates. This parameter is also used in subscription handler of OHsentinel.py.
```
remote: http://192.168.0.98
cmdport: 8891
```
OHsentinel.py listens to command issued as post request to this URL and port.
``` 
logfile: /var/log/OHsentinel.log
```
Location of logfile. Only needed if logging facility is switched to file.
```
[OHproduct]
myDS: uuid:9f1d6780-e10d-c626-a977-b827eb00d9a8
```
Define all required openhome devices and uuids here.
```
[OHsender]
kitchends-sender: uuid:urn:uuid:32ed2fcd-469e-59e8-b935-1831de63ac5a
```
Define all required openhome senders and uuids here.
```
[OHradio]
stations: 1,2,3
```
Custom unit command NextRadiostation rotates channel ids along in section OHradio defined comma separated list.
```
[fakeradio]
1: radioeins
2: inforadio
3: radioteddy
```
Custom unit command Fakeradio defines ids and filenames. To filename .xml is added and used as command template. Git repository includes examples for Fakeradio interface. For further explanation please refer to [Fakeradio](https://github.com/humarf/OHsentinel/wiki/Custom-unit#fakeradio)
```
[misc]
xmltagdelimiter: ;;
standardtags: artist,title,album,genre,tracknumber
```
Config section misc includes default handling for DIDLite parsed audio tags. Returned list is separated by xmltagdeliminiter. If no tag is given standardtag list is used.
``` 
maxcolumnwidth: 35
```
This is used for search and explore modes of OHcli.py to deliver proper tabulation.
```
[myDS]
statevar1: Volume, Volume, myDSvolume
statevar2: Metadata, Info, myDSmeta
statevar3: TransportState, Radio, myDScontrol
statevar4: SourceIndex, Product, myDSsource
statevar5: Id, Radio, myDSradio
```
Create a config section for every device in OHdevices you would like OHsentinel.py to subscribe to. Defined state variable changes are forwarded and openhab item.