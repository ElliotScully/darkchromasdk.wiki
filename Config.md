This will show you the format and some examples of the config json file.
## General format
```json
{
  "chroma": {
    "author": {
      "name": "Your name here",
      "contact": "can be an email or link"
    },
    "category": "application",
    "device_supported": [
      "keyboard"
    ],
    "description": "description of your app, showed in razer synapse",
    "title": "your app title here"
  },
  "map": {} // this will be filled when you generate the map for your keyboard.
}
```
## Example
```json
{
  "chroma": {
    "author": {
      "name": "DarkEden",
      "contact": "https://github.com/DarkEden-coding"
    },
    "category": "application",
    "device_supported": [
      "keyboard"
    ],
    "description": "Makes your keyboard keys the color of the heatmap corresponding to the keys you pressed.",
    "title": "ScytheHeatmap"
  },
  "map": {}
}
```