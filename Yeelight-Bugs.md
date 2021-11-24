# The Yeelight API interface has some issues.

These document the issues with workarounds.


## Out of Sync Responses

The notifications returned by the API can get out of sync with the commands.   

The only way to work around this is to:
1. Send one command at a time
2. Disconnect and re-connect the TCP connection

If the connection is reused and the commands are sent in groups, this will happen:

Commands Sent:<br/>
`{"id":1001,"method":"set_rgb","params":[255]}`<br/>
`{"id":1002,"method":"set_bright","params":[50]}`<br/>

Response:<br/>
`{"method":"props","params":{"hue":240,"sat":100,"rgb":255}}`<br/>
`{"id":1001,"result":["ok"]}`<br/>

The response for id 1002 (set_bright) was never received.   

When the connection is reused and more commands are sent...<br/>
`{"id":1003,"method":"set_rgb","params":[16760400]}`<br/>
`{"id":1004,"method":"set_bright","params":[20]}`<br/>


Response:<br/>
`{"method":"props","params":{"bright":50}}`<br/>
`{"id":1002,"result":["ok"]}`<br/>


Now we got the response for 1002 but literally nothing for the two commands we just sent.

In either case the bulb will (usually) do what you sent in spite of the responses, but if you send a command that you need a proper response for, say 
`{"id":1005,"method":"get_prop","params":["power","bright","rgb"]}` you'll usually get garbage unless you drop and re-establish the connection.


## Empty Responses

Sometimes the light will not respond at all, the EOF flag is set immediately so all the responses are empty.

## Stuck color/brightness

Sometimes the light will be stuck with a certain color or brightness, if you send it new commands it may even acknowledge them but not actually change.
In this case, you can usually reset it by sending the `toggle` command twice in a row (basically you're power cycling it).   If you do it as a single command block you won't even see the light switch off and on.
