# Yeelight PHP Class Documentation

## Constructor

> Parameters: (string)$ip, (int)$port = 55443, (int)$timeout = 30, (int)$delay = 100, (bool)$debug = false, (bool)$reuse = false)

> Creates the object and establishes the initial connection

> NOTE: Some of this isn't live yet.

* ip can also be a dns name, as long as it resolves
* port defaults to 55443
* timeout is the network timeout with a default of 30 seconds
* delay is the amount of time  between each command that is sent to the smartbulb, default is 100.  (It is converted into microseconds.)
* debug enables the display of debug messages within the class
* reuse enables the re-use of the connection to the bulb.  If set to false it will disconnect and reconnect between command commits 


## setDelay

> Parameter: (integer)

> This sets the inter-command commit delay, not specifying a value will set it to the default of 100.
> Minimum is 50 and maximum is 99999


## setDebug

> Parameter: (bool)

> Enables/disables the class debug message display


## setReuse

> Parameter: (bool)

> Enables/disables reusing the TCP connection to the smartbulb


## commit

> Parameter: none

> Sends any queued commands to the bulb (establishing a connection if needed)


## disconnect

> Parameter: none

> Disconnects from the bulb


