In order to use a web interface to display data collected on an end device, we want to use TTN as an interface.
Your end device sends some bytes in a **payload** to TTN, which in turn translate the payload into a json your web server can query.

Here are a few resources to get you working with the 'payload formatter' tool of TTN:
- [Adafruit tutorial](https://learn.adafruit.com/the-things-network-for-feather?view=all#payload-decoding)
- [Short TTN video summarising the process](https://www.youtube.com/watch?v=4tii7MiD-yM)
- [Generic TTN documentation](https://www.thethingsindustries.com/docs/integrations/payload-formatters/)
- [TTN documentation for Javascript Uplink formatter](https://www.thethingsindustries.com/docs/integrations/payload-formatters/javascript/uplink/)