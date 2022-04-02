The Lights API is the API for controlling the color, brightness, hue, on/off state and many more properties of a light!

# List all Lights
* Method: `get_all_lights()`
* Description: Lists all available lights that are accessible from the Hue Bridge
* Example Response:
`{<br />
    "id": int(dev),<br />
    "type": devs[dev]["type"],<br />
    "manufacturer": devs[dev]["manufacturername"],<br />
    "productName": devs[dev]["productname"],<br />
    "modelId": devs[dev]["modelid"],<br />
    "name": devs[dev]["name"],<br />
}`
