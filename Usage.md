This will go over how to use this chroma SDK package, just to note that this package is very lightweight and has limited functionality.
# Initialization
Creating the SDK object is very simple, all you need to pass is the config file path, see the config page to set up your config.
```py
from darkchromasdk.chroma_sdk import ChromaSDK

sdk_object = ChromaSDK("Path to your config file here")
```
# Setup
To use the SDK you must make a map that binds your keys to positions in the keyboard array (I know, annoying) luckily I made a tool that you can use to make the map, here is how you use it: (you might have to retry a few times as there is no back key yet).
```py
from darkchromasdk.chroma_sdk import ChromaSDK

sdk_object = ChromaSDK("Path to your config file here")

sdk_object.generate_map()
```
you only have to do this once, after one time you can use the other functions.
# Using the backlighting
### Light up keys
lighting up keys is pretty simple, you can pass keys as an array for one color or as a dict for different colors, all colors are in RGB, here is some example code:
```py
from darkchromasdk.chroma_sdk import ChromaSDK

sdk_object = ChromaSDK("Path to your config file here")

# using an array
sdk_object.light_keys([a, b, c, d, ...], (255, 0, 0)) # will light up the keys in a red color

# using a dict
sdk_object.light_keys({'a': (255, 0, 0), ...})
```
If your having trouble go look at the examples in the examples page