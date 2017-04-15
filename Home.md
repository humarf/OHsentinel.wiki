# OHsentinel
## introduction
OHsentinel consists of two parts. A command line interface to openhome devices (OHcli.py) and a server script (OHsentinel.py). It is programmed in python. All xml related transformations are done in xsl using lxml library.

OHcli.py can be used stand alone without the server script. Any OH compatible command can be issued to an openhome device. When using OHcli stand alone upnp initialization must be performed every time. To make this faster OHcli can also send commands to OHsentinel. For openhab integration look [here](https://github.com/humarf/OHsentinel/wiki/openhab).

Especially for smooth openhab integration OHsentinel can also register to openhome devices and forward status variables to configured openhab items. 

Both python programs read configuration from [OHsentinel.conf](https://github.com/humarf/OHsentinel/wiki/OHsentinel.conf).
## installation
OHsentinel comes without an installation script. Files need to be copied manually. You could also run it directly from cloned git repository - in this case just `OHsentinel.conf` that can be located in `/etc` or directly in cloned directory `OHsentinel` needs to be created.

Copy `OHcli.py` and `OHsentinel.py` to `/usr/local/bin` or `/usr/bin`. Create `/etc/OHsentinel.conf`. `OHsentinel-dist.conf` can be used as template. Copy `OHcommons.py`, `OHcustoms.py`, `OHserver.py` and `OHssdp.py` to `/usr/local/share/OHsentinel` or `/usr/share/OHsentinel`. Location of xml and xsl files can be defined in `OHsentinel.conf`. I recommend to copy the folders `xml` and `xsl` either to `/usr/local/share/OHsentinel` or `/usr/share/OHsentinel`.

Following python packages are required:
- tabulate
- lxml
- logging
- pyCurl
## OHcli
[OHcli](https://github.com/humarf/OHsentinel/wiki/OHcli#ohcli) is a python program that offers several operating modes:

**command**: sends a command to a specified openhome device. It may send arguments and fetch openhome responses to gather required status information from the device. There are some "custom" commands defines to make interaction with openhome devices easier.

**search**: OHcli can search your network for openhome products, openhome senders and any other UPNP device. Results are listed is a tabulated list including IPadresses, uuids and links to description xmls.

**explore**: browses your openhome device and fetches all device and service information including input and ouput parameters and related state variables. A good way to get a quick overview of the capabilities of your openhome device. 

**remote**: receives command strings (same syntax as in command mode) and forwards the string to OHsentinel. This makes execution of the command much faster because initial search and UPNP device dialog is already done by OHsentinel. 
## OHsentinel
[OHsentinel](https://github.com/humarf/OHsentinel/wiki/OHsentinel) is a multi threaded python script that searches for predefined openhome devices. It can register to the UPNP event mechanism of these devices. If a state variable changes this can be forwarded to an openhab item using openhabs RESTful API. This provides a smooth and gapless integration of openhome devices to openhab.

OHsentinel is also able to receive commands from OHcli and forward them to a configured openhome device. This speeds up command execution.

From point of view of an openhab user one can use exec binding to issue commands to an openhome device. Responses will be send back to openhab automatically via RESTful API if appropriate items are configured.
