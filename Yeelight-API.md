# Yeelight API

This is a condensed version of the Yeelight API specification.

*NOTE:* The API supports up to 4 simultaneous TCP connections, any further connect attempt will be rejected. 
For each connection, there is a command message quota of 60 per minute.
There is also a total quota of 144 commands per minute (4 × 60 × 60%).


## Methods

| Method  | Description | Parameters |
| ------------- | ------------- |  ------------- |
| set_rgb | Set RGB Color | int(rgb value) [str(effect), int(duration)] |
| toggle | Toggle Power State | none |
| set_bright | Set Brightness (Percentage) | int(brightness) [str(effect), int(duration)] |
| get_prop | Get Current Values |  String array |
| set_power | Set Power / Mode | String (on/off), str(effect), int(duration) [,int(mode)] |


## Properties

| Property | Description | Ranges |
| ------------- | ------------- |  ------------- |
| power | Power State | on/off |
| bright | Brightness | 1 - 100 |
| rgb | Color | DWORD |
| hue | Color Hue | 0 - 100 |
| sat | Color Saturation | 0 - 100 |


## Effects

| Effect | Description | Notes |
| ------------- | ------------- |  ------------- |
| sudden | Instant Change | Ignores Duration if specified |
| smooth | Gradual Shift | Uses duration, lowest value is 30 |

## Modes

| Mode | Description | Notes |
| ------------- | ------------- |  ------------- |
| 0 | Normal | Default |
| 1 | CT Mode | |
| 2 | RGB Mode | |
| 3 | HSV Mode | |
| 4 | CF Mode | Color Flow |
| 5 | Night Light Mode | Ceiling light only |

