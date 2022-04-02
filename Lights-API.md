The Lights API is the API for controlling the color, brightness, hue, on/off state and many more properties of a light!

# List all Lights
* Method: `get_all_lights()`
* Description: Lists all available lights that are accessible from the Hue Bridge
* Example Response:
`{          
    "id": int(dev),          
    "type": devs[dev]["type"],          
    "manufacturer": devs[dev]["manufacturername"],          
    "productName": devs[dev]["productname"],          
    "modelId": devs[dev]["modelid"],          
    "name": devs[dev]["name"],          
}`
