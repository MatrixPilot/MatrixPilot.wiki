# Barometer Connections

For the UDB4 and UDB5, configure the barometer for 3.3 volts, and connect the ground, VCC, SCL, and SDA lines on the magnetometer to the GND, 3.3, SCL, and SDA pins on the UDB4 or UDB5.

For the Auav3, you're done! The Auav3 has a BMP180 barometer ready to go.

To enable the barometer in the code, modify options.h like this:

// Define USE_BAROMETER_ALTITUDE to be 1 to use barometer for altitude correction.
// Otherwise, if set to 0 only the GPS will be used.

 #define USE_BAROMETER_ALTITUDE              1
