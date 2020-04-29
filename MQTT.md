# Send Commands

You can publish a JSON payload to the topic `ewfs/command` to send a command.
The payload must contain the key `op` which names the operation to be performed and `shutter` which dictates which shutter the operation is to be performed on.

Note that `shutter` must be a number between 0 and the amount of shutters (exclusive).
Since the amount of shutters is currently hard-coded to 8 the valid range is 0-7.

The following is a list of all supported `op` values:

## shutter_up

Roll a shutter up.

### Example
```json
{
  "op": "shutter_up",
  "shutter": 5
}
```

## shutter_down

Roll a shutter down.

### Example
```json
{
  "op": "shutter_down",
  "shutter": 0
}
```