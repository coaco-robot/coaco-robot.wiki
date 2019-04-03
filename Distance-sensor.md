# Distance sensor

The node reads the HC-SR04 sensor through the Raspberry Pi and publish the distance in `cm` on the ROS network under: `/distance_sensor`. The publish frequency has been set to 5 Hz.

The sensor must be connected to the Pi using a voltage divider to shift the ECHO pin output from 5V to 3.3V.

Pinout:
- RED: GND
- ORANGE: VCC
- GREEN: TRIG (GPIO 23)
- YELLOW: ECHO (GPIO 24)

*The weird colors are the result of being creative with the stuff we found at the lab.*