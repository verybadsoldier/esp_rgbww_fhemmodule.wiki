# Overview
This is a heavily modified version of the FHEM module `32_LedController`. This version has been renamed to `32_EspLedController` to avoid confusing. The module can be added as an update repository to FHEM using this command:
```
update add https://raw.githubusercontent.com/verybadsoldier/esp_rgbww_fhemmodule/master/controls_espledcontroller.txt
```

Then execute  `update` to download (or update) it.

In some cases the 32_EspLedController.pm is not added to the folder /opt/fhem/FHEM. This can be recognised when a device should be added and the message in FHEM occurs: "Unknown module 32_EspLedController". In this case copy the file by an FTP program of your choice to the folder. (The pi user has by default not the rights to copy this file directly. Copy it to the home directory and than do a "mv 32_EspLedController.pm /opt/fhem/FHEM" in the ssh console.

This module will only work with the alternative controller firmware:

https://github.com/verybadsoldier/esp_rgbww_firmware/wiki

# Modifcations
Besides being compatible with the new firmware there are also new features unique to this version of the FHEM module:
* All device configuration parameters visible as FHEM readings. All parameters can be configured through FHEM commands
* Firmware updates through FHEM commands
* Support for FHEM SetExtensions
* Default colorpicker widget support
* Improved logging
* Added command `toggle`
* more...

# Defining the FHEM Device
The definition of the device in FHEM now also accepts a port number which is to be used to connect to the physical device to receive notification events from the event server in realtime (requires enabled event server). If no port is given then it will default to port 9090 (which should be fine anyways).
**Hostname resolution is not supported, you have to use IPs!**

```
define <name> EspLedController <ip> [<port>]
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
set TYPE=EspLedController fw_update [<url>]
```

**NOTE:** 

If you upgraded from the original firmware then please make sure that `ota/url` is pointing to the URL of the new firmware:
`http://rgbww.dronezone.de/testing/version.json`

You can configure this URL for all your devices with this command:
```
set TYPE=EspLedController config config-ota-url http://rgbww.dronezone.de/testing/version.json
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

# Ramp Speeds
It is possible to issue a color command with a fixed ramp speed instead of the usual ramp time. To issue such a command the time value has to be prefixed by the character `s`. The speed is defined as **percentage points (or hue degrees) per minute**.

**Example:**
```
set wz_lightLedTest hue 120 s0.5
```
This would issue a slow running fade changing the hue value to a target value of `120` with a speed of `0.5` degree per minute. So with a current hue value of `100` the fade would take 40 minutes to execute.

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

Please see the firmware documentation for a description of the different queue policies:
[Queue Policies](https://github.com/verybadsoldier/esp_rgbww_firmware/wiki#queue-policies)

## Requeue flag
`r` - Use requeuing

With the requeue flag it is possible to obtain complex fades that run in an endless loop. For detailed description please refer to the firmware documentation:
[Requeue Flag](https://github.com/verybadsoldier/esp_rgbww_firmware/wiki/Home/_edit#requeue-flag)

**Example 1**

The following example will demonstrate how to setup a color program consisting of different hue and effects that will run in an endless loop.
It will change color to red (hue 0) in 120 seconds then do a hue blink and then change color to blue (hue 240) in 180 seconds, then fade to pink (hue 300) in 30 seconds. At the same time the saturation will shift permanently from 20 to 80 back and forth with a 40 seconds ramp. Both channels (hue and saturation) will do this in a loop.

```
set myLed hsv 0,, 120 r
set myLed blink (h) qr
set myLed hsv 240,, 180 qr
set myLed hsv 300,, 30 qr
set myLed hsv ,80, 40 r
set myLed hsv ,20, 40 qr
```

**Example 2**

This will create an endless hue loop by increasing the hue value by 40 degree with a 30 seconds ramp. As soon as this animation is finished it will be re-added to the queue (and therefore re-executed).

`set myLed hsv +40,, 30 r`

## Named Animations
Animations can be assigned a name. When a named animation finishes then FHEM will generate a reading `transitionFinished` containing the name of the finished animation in realtime.
To issue a named animation the desired name has to be appended to the flags parameter separated by a colon character: `<flags>:<name>`. It also works with an empty flags parameter.

The transitionFinished event has the following format:
`<name>,(requeued|finished)`

Usually the flag `finished` will be used. It means the animation was finished. For animations tagged with the `requeue` the flag can also have the value `requeued`. It means the animation finished once but it has been requeued to the queue and it will run again.

**Examples:**

`set myLed hue 80 10 q:setHueAnim`

`set myLed hue 120 10 :setHueAnim`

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

**Example 1**
```
attr myLed slaves myOtherLed myThirdSlave
```


It is also possible to define offset values to each channel for the slaves. So the slaves will show a different color than the master. Syntax:
```
<slaveName>:<offsetHue>,<offetSat>,<offetVal>
```
**Example 2**
```
attr myLed slaves myOtherLed:-40,0,+10 myThirdSlave
```

So the device `myOtherLed` would be a slave of `myLed` but always with a hue value subtracted by `40` and a brightness value plus `10`.

Since the internal clocks of different devices do not run at excatly the same speed, you may experience color differences on long-running fades. To fix is it is recommended to use the clock synchronization feature of the firmare:
[Clock Synchronization](https://github.com/verybadsoldier/esp_rgbww_firmware/wiki#clock-synchronization)

Please also see the firmware documentation for other methods to synchronize two or more devices using MQTT:
[Device Synchronization / Slave Mode](https://github.com/verybadsoldier/esp_rgbww_firmware/wiki#device-synchronization--slave-mode)

## Color Temperature
Differing from the original FHEM module, the color temperature is no FHEM attribute here. The firmware will internally default to a temperature of `2700` K. With the `set`command `ct` you can set (and animate) the color temperature as desired. All the regular fade parameters are supported.

**Example:**
```
set myLed ct 2943 120
```

## Device Name
By default the FHEM will assign the FHEM device name to the controller. If you don't want this you can use the attribute `deviceName` to assign a custom device name which will be set the next time the connections gets established.

## Secured API
With firmware version `4.1.0` the controller supports securing its HTTP API using HTTP basic authentication (https://tools.ietf.org/html/rfc7617). To enable or disable the secured API use the set command `security`. After enabling the secured API you need to tell FHEM the password so FHEM can still communicate with the controller. Do this by setting the attribute `apiPassword`. **Warning:** The password is stored inside FHEM as plain text and shows up unencrypted as a regular attribute.

`set <devicename> security <1|0> [<password>]`

**Examples:**

Enabling secured API

```
set myLed security 1 secret
```

Disabling

```
set myLed security 0
```

# Function Demonstrations
These are some examples on how to use the new functions. They are not intended to be particular beautiful but are just meant as a technical demonstration.

These commands are meant to run one after the other.

Simply turn on with full brightness on color red:

`set wz_lightLedCouch hsv 0,100,100`

Run a simple cycle on the hue channel using a relative requeuing command (running 5 seconds for 90 degree):

`set wz_lightLedCouch hue +90 r 5`

Fade the saturation up and down without affecting the hue cycle (since we are using two commands we have to use the command queue):

`set wz_lightLedCouch sat 20 10 qr;set wz_lightLedCouch sat 100 10 qr`

Now pause the hue animation (animation on the saturation channel will keep running):

`set wz_lightLedCouch pause (h)`

Later issue a `continue` command to let it run again (no channel parameter will continue all channels):

`set wz_lightLedCouch continue`