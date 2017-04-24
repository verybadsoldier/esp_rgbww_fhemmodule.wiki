Welcome to the esp_rgbww_fhemmodule wiki!

# Defining the FHEM Device
The definition of the device in FHEM now also accepts a port number which is to be used to connect to the physical device to receive notification events from the event server in realtime (requires enabled event server). If no port is given then it will default to port 9090 (which should be fine anyways).

```
define <name> LedController <ip> [<port>]
```

# Controller Firmware Updates
It is possible to update the controller firmware from within FHEM with the `set`command `fw_update`. The command will check the version of the target firmware and will only install it if it differs from the currently installed firmware. Use parameter `force` to skip this check.
The parameter `url` is optional. If it is ommitted then the default URL configured in `ota/url` is used.
The FHEM reading `lastFwUpdate` will contain status information about the firmware update.

**Syntax:**
```
set <device> fw_update [<url>] [<force>]
```

You can use a devspec to update all of your controllers with a single command:
```
set TYPE=LedController fw_update <url>
```

# Event Server
The event server is a service running on the device that can notifiy all connected clients about events in realtime. Events can be color changes, finished animations or clock status. The server is running on TCP port 9090. All events are sent as JSON-RPC messages to all connected clients. The server is enabled by default. If FHEM cannot connect to it please check if it really is enabled. See this for details: [JSON-RPC Server](https://github.com/verybadsoldier/esp_rgbww_firmware/wiki#json-rpc-event-server)

The FHEM will try to establish a connection to the device every 60 seconds. This connection will stay alive permanently to receive notifications which will result in FHEM readings and events.

# Controller Configuration
All controller configuration parameters can be obtained using the command `get <device> config` and will result in FHEM readings. This will happen automatically every time the module establishes a connection to the event server on the device (if the event server is enabled). All config readings will be prefixed by `config-`.

All parameters can also be set using the command `set <device> config <parameter> <value>`.

**Example:**
```
set wz_lightLedTv config config-color-brightness-red 99
```
Some (most?) config parameters will need a reboot to take effect. So if in doubt better restart the device.

# Restarting the Device
The controller can be restarted from FHEM by using the command `restart`.

# Color Commands
Channels that should not be affected by the command can be ommited.

**Examples:**
`set myLed hsv 50,,100`

Sets hue to 50 and brightness to 100. Does not affect saturation.

## Relative Values
Instead of absolute target values it is also possible to use positive or negative relative values. Prepend color values either with `+` or with `-`.

**Examples:**

`set myLed hsv +40,60,60`

Increases hue value by 40 degree. Sets saturation and brightness to 60.


# New Flags

## Queueing Policy
`q` - back queue

`f` - front queue

`e` - front_reset queue

## Requeue flag
`r` Use requeue

## Named Animations
Tag animations with a name and get an FHEM event `transition_finished`. The name has to be appened to the flags using the syntax ":<name>".

**Examples:**

`set myLed hue 80 10 q:setHueAnim`

`set myLed hue 120 10 :setHueAnim`


**Example:**

`set myLed hsv +40,, 30 r`

Issues a 30 seconds fade which increases hue value by 40 degrees. When it finishes it will immediately re-added to the queue resulting in a endless hue loop.

# Channel Commands
`pause`
`continue`
`stop`
`blink`
`skip`

All these commands can be used with a list of comma-separated channel abbreviatons as a parameter. The channels have to be put in parenthesis. `blink` can also be used with a time parameter.

**Examples:**

`set myLed pause`

Pauses all channels.

`set myLed pause (h,s)`

Pauses hue and saturation channel.

# Blink
Use command `blink` to let the controller execute a blink. Default blink period is 500 ms. You can specify a different 
blink period if you want. It is also possible to control on which color channel (hue, saturation etc.) the blink is execute. The syntax for the channel(s) is the same as for the channel commands.
All regular flags as used for the color commands are also supported (queque, requeue etc.).

`set myLed blink 0.7`

Issue a 700 ms blink on hue channel (default channel).

`set myLed blink (v,s) 1.4`

Issue a 1400 ms blink on saturation and brightness channel.

`set myLed blink (h) q`

Queue a blink on the hue channel to the back of the queue.


# Slave Sync
To sync multiple devices it is possible to assign other devices as slave devices. All commands affecting the shown color will be sent to the master and all its slave devices at the (nearly) same time. To activate the slave feature the attribute `slaves` has to be used. Enter a list of device names separated by whitespaces.

**Example:**
```
attr myLed slaves myOtherLed myThirdSlave
```


It is also possible to define offset values to each channel for the slaves. So the slaves will show a different color than the master. Syntax:
```
<slaveName>:<offsetHue>,<offetSat>,<offetVal>
```
**Example:**
```
attr myLed slaves myOtherLed:-40,0,+10 myThirdSlave
```

So the device `myOtherLed` would be a slave of `myLed` but always with a hue value subtracted by `40` and a brightness value plus `10`.

Since the internal clocks of different devices do not run at excatly the same speed, you may experience color differences on long-running fades. To fix is it is recommended to use the clock synchronization feature of the firmare:
[clock synchronization](https://github.com/verybadsoldier/esp_rgbww_firmware/wiki#clock-synchronization)

