# OHsentinel
## summary
OHsentinel.py is a multi threaded python script that implements following facilities:
- device handler: searches and parses new devices and adds them to available devices. If a device is not available anymore it is deleted from that list.
- subscription handler: creates, renewes and deletes event subscriptions that are defined in `OHsentinel.conf`.
- event handler: listens to callback port for UPNP event notifications. If in configuration file a state variable is linked to an openhab device status change is forwarded to this openhab item via RESTful API.
- command handler: listens to a command port for command strings send via post request from OHcli.py. Could also invoked directly via curl command.

OHsentinel deals with devices defined in `OHsentinel.conf` only. If you want to send a command to device that is not in configuration file use [OHcli.py](https://github.com/humarf/OHsentinel/wiki/OHcli).
## general parameters
OHsentinel comes with a customizable logging facility. This is done by specifying parameters `-l`, `--log` and `--loglevel`.

`log` defaults to `screen` for OHsentinel.py. Possible values are:
- `screen` - log to screen,
- `file` - log to a file specified in config option logfile,
- `syslog` - log to local syslog (if syslog-ng or compatible is used)
- `systemd` - log to systemd

Default loglevel is `info` for OHsentinel.py. Can be modified by specifing `--loglevel`. Possible values are `debug`, `info`, `warning`, `error` and `critical`. 
## command
Synopsis is as follows:
```
OHsentinel.py [-h] [-l {file,screen,syslog,systemd}]
     [--loglevel {debug,info,warning,error,critical}]
     server
```
## configuration
OHsentinel.py is configured in `OHsentinel.conf`. To work properly OHsentinel needs to know how to reach openhab, callbackURL and port to listen to for event subscription and remoteURL and port to listen to for command send via post request. Here is a configuration example:
```
[resources]
openhab: http://localhost:8080
callback: http://192.168.1.100
port: 8890
remote: http://192.168.1.100
cmdport: 8891
```
For every device that is given in section `OHproduct` a section called `<devicename>` can be defined. This section defines state variables OHsentinel should register to. OHsentinel needs to know the [unit](https://github.com/humarf/OHsentinel/wiki/OHcli#unit) and the openhab item where status changes are forwarded to. Syntax is as follows: `id: <statevar>, <unit>, <openhab item>`. 

If state variable Metadata is given a special treatment is applied. Returned DIDLite xml is parsed for `standardtags` defined in `OHsentinel.conf` separated by `xmltagdelimiter`. This string is forwarded to openhab. This makes parsing in openhab easier since openhab xsl transformation allows no parameters.

If state variable TransportState is given returned status is transformed Playing -> Play, Paused -> Pause, <other> -> Stop. This makes status updates for predefined control buttons in openhab easier.

Here is an example: 
```
[myDS]
statevar1: Metadata, Info, myDSmeta
statevar2: SourceIndex, Product, myDSsource
```