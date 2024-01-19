This will go over how to use this chroma SDK package, just to note that this package is very lightweight and has limited functionality.
## Initialization
Creating the SDK object is very simple, all you need to pass is the config file path, see the config page to set up your config.
```py
from darkchromasdk.chroma_sdk import ChromaSDK

sdk_object = ChromaSDK("Path to your config file here")
```