# OHcli
## summary
OHcli.py provides a command line interface to openhome devices. It has four operating modes described in detail in the following chapters:
- [command](https://github.com/humarf/OHsentinel/wiki/OHcli#command)
- [search](https://github.com/humarf/OHsentinel/wiki/OHcli#search)
- [explore](https://github.com/humarf/OHsentinel/wiki/OHcli#explore)
- [remote](https://github.com/humarf/OHsentinel/wiki/OHcli#remote)
## general parameters
OHsentinel comes with a customizable logging facility. This is done by specifying parameters `-l`, `--log` and `--loglevel`.

`log` defaults to `screen` for OHcli.py. Possible values are:
- `screen` - log to screen,
- `file` - log to a file specified in config option logfile,
- `syslog` - log to local syslog (if syslog-ng or compatible is used)
- `systemd` - log to systemd

Default loglevel is `warning` for OHcli.py. Can be modified by specifing `--loglevel`. Possible values are `debug`, `info`, `warning`, `error` and `critical`. 
## command
### synopsis
Command mode allows to issue a command to an openhome device. Synopsis is as follows:

```
OHcli.py [-h] [-l {file,screen,syslog,systemd}] 
    [--loglevel {debug,info,warning,error,critical}]
    command (-u UUID | -n NAME) [-t {product,sender}]
    {Info,Playlist,Product,Radio,Receiver,Time,Volume,Sender,Custom}
    -c COMMAND [-i [INPUT [INPUT ...]]] [-o [OUTPUT [OUTPUT ...]]]
```
### name or uuid
openhome device can be specified by either giving a name or uuid. If name is given OHcli first searches `OHsentinel.conf` if it can resolve uuid from config file (faster). If this fails devices is searched via UPNP M-SEARCH.
### unit
Unit is a shortcut of the UPNP service the command is send to. They are derived from openhome documentation. Service name are as follows: `urn:av-openhome-org:service:Unit:{Version}`.
Please note special unit [Custom](https://github.com/humarf/OHsentinel/wiki/Custom-unit). Here are some useful commands predefined in OHcli that require several commands send to openhome device. Especially there is a facility included to parse DIDL-Lite reponses of metadata received from openhome device.
### command
Any command openhome device supports can be send. If unsure what commands your device support use explore mode of OHcli to find out.
### input and output
Some commands require arguments. Must be specified as `Argumentname=Value`. If command returns information relevant parameter can be picked up by specifying output.
### examples
- `OHcli.py -l syslog command -n myDS Playlist -c Play` sends command Play to device myDS sending logging data to syslog.
- `OHcli.py command -n myDS Volume -c Volume -i Value=50` sets Volume to 50 for device myDS
- `OHcli.py command -n myDS Product -c Product -o Room` return Value of node Room from response of command Product
## search
Search mode searches your network for UPNP devices. Search can be restricted to openhome products, openhome senders or all devices. If a name or uuid is specified it searches for this device only. Output is given using tabulate. If it does not fit your screen change option maxcolumnwidth in `OHsentinel.conf`. Following information is given:
- uuid
- friendly name
- location of description.xml
- baseURL
- device type

Synopsis for search mode is as follows:
```
OHcli.py [-h] search {product,sender,all} [-u UUID | -n NAME]
```

Here are some examples:

- search for open product my DS: `OHcli.py search product -n myDS`
- search for all openhome senders: `OHcli.py search sender`
- search for all UPNP devices: `OHcli.py search all`
## explore
Explore browses an openhome device. It may also work on other UPNP devices (not tested). It fetches all attributes of the device. After that it parses all available services and lists provided actions and required parameters and related state variables. Last block lists all available state variables.

Here is synopsis for mode explore:
```
OHcli.py [-h] browse (-u UUID | -n NAME) [-t {product,sender,all}]
```
Output again uses tabulate. If it does not fit your screen change option maxcolumnwidth in `OHsentinel.conf`.
## remote
Mode remote is for passing a command string to a running OHsentinel.py instance. Synopsis is as follows:
```
OHcli.py [-h] remote -r REMOTECMD
```
REMOTECMD is a command string as in section [command](https://github.com/humarf/OHsentinel/wiki/OHcli#command) starting with mode command. Here is an example:
```
OHcli.py remote -r "command -n officeds Volume -c VolumeInc"
```