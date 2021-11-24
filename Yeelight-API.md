# Yeelight Methods

| Method  | Description | Parameters |
| ------------- | ------------- |  ------------- |
| set_rgb | Set RGB Color | int(rgb value) [str(effect), int(duration)] |
| toggle | Toggle Power State | none |
| set_bright | Set Brightness (Percentage) | int(brightness) [str(effect), int(duration)] |
| get_prop | Get Current Values |  String array |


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


