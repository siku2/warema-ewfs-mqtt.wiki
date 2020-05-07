# Commands

You can publish a JSON payload to the topic `ewfs/command` to send a command.
The payload must contain the key `op` which names the operation to be performed and `shutter` which dictates which shutter the operation is to be performed on.

Note that `shutter` must be a number between 0 and the amount of shutters (exclusive).
Since the amount of shutters is currently hard-coded to 8 the valid range is 0-7.

The following is a list of all supported `op` values:

## shutter_up and shutter_down

Roll a shutter up or down respectively.

### Modes

This command supports multiple modes specified using the optional key `mode`.

The following modes are supported:

#### default

The default mode is used when no other mode is selected.
This mode behaves like pressing the corresponding button on the control would.
That means that when this mode is selected the shutter starts moving in the given direction.
Be aware that unlike with a normal remote you can't use this to stop the shutter.

##### Example
```json
{
  "op": "shutter_up",
  "shutter": 0,
}
```
*Starts rolling the shutter with index 0 up*

#### relative

The relative mode rolls the shutter for a given period of time specified using the additional `time` key.
If no time is specified the default value of 10 seconds is used.
This mode acts like calling "shutter_up" with the default mode and after the given time calling "shutter_stop". 

##### Example
```json
{
  "op": "shutter_down",
  "shutter": 8,
  "mode": "relative",
  "time": 12.0
}
```
*Rolls the shutter with index 8 down for 12 seconds before stopping it*

#### absolute

The absolute mode behaves much like the relative mode but it starts at one of the extreme positions of the shutter.
Specifically it rolls the shutter all the way down or up and then behaves just like the relative mode.

The additional key `total_time` can be specified to give the total time it takes for the shutter to roll up or down.
If the total time isn't specified the default value of 30 seconds is used.

##### Example
```json
{
  "op": "shutter_up",
  "shutter": 5,
  "mode": "absolute",
  "time": 2.0,
  "total_time": 30.0,
}
```
*Rolls the shutter with index 5 all the way down and then rolls it up for 2 seconds before stopping again*

## shutter_stop

Stop a rolling shutter.

### Example
```json
{
  "op": "shutter_stop",
  "shutter": 0
}
```