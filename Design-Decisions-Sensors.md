## Photo Transistor Light Sensor

This Photo Transistor Light Sensor is a simple sensor that detects ambient light. It's kind of the opposite of an LED - when light hits the little chip inside, it induces current to flow from the long pin to the short pin.  Basically, connect the long + pin to 3-15VDC or so, and the short - pin through a ~1K-10K series resistor to ground. When its dark, there's almost no current flowing through the sensor or resistor and the analog voltage is near ground. When there's light near the sensor, the current through the resistor will increase, raising the voltage. You can adjust the series resistor to get the voltage range you need, and measure the analog voltage with a microcontroller.

## Digital Temperature Sensor

2 kinds of temperature sensors; analog and digital. Analog is slower and not as accurate but easy to program and cheap. Digital is very fast, accurate and also much smaller than analog. Unfortunately, they are slightly harder to program as they serial protocol and are 3x the price.

- [Analog sensor](https://www.adafruit.com/products/165)
- [Digital sensor](https://www.adafruit.com/products/374)
- [Waterproof digital sensor](https://www.adafruit.com/products/381)