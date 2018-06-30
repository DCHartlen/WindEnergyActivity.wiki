The requirements for electronics is very open-ended and can be easily adapted for what one has at hand. What follows in the electronics which the creator selected. These choices were made to ensure the final product could fit into a small enclosure and had a readout that could be used without relying on serial communications to a computer.

Note that any major deviation from the parts listed here will necessitate requirements to the Arduino source code provided in the repository. While changing the type of microcontroller used does not necessarily make the source code invalid, changing communication protocol to the LCD screen does. 

## Parts List

* An Arduino-type microcontroller (Creator used an Adafruit Itsy Bitsy 32u4 3.3V, but any Arduino should also work, such as the Uno)
* An 16x2 segment LCD screen (Creator relies on I2C communication with the screen)
* Wires
* Enclosure (optional)

## Assembly

Refer to the source code for exact pinouts. However, the voltage from the DC motor is read in by one of the microcontroller's analog input. The screen interfaces to the microcontroller using I2C. Refer to your microcontroller's pinouts to determine which pins are used for I2C communications. A set of pull-up resistors may be needed for the I2C clock and data lines if your controller or LCD screen does not already have them. 

The creator recommends leaving having at least 2' of wire leading from the DC motor. This is to ensure that the electronics are placed safely away from the spinning parts of the turbine, which can pose a pinch hazard. 

Please note that the analog-to-digital converters on the vast majority of microcontrollers only work on positive voltages. The polarity of the voltage created by a DC motor depends on what direction motor turns. As such, the Arduino will only read voltage when the DC motor and turbine blades spin in a particular direction. If this occurs, one could simply flip the turbine blade assembly so the motor spins the other direction. A more complex solution to this problem is to use an instrument amplifier (such as a Texas Instrument INA128, or similar). This amplifier would be set up to provide no amplification of the motor's signal but could be used to shift the zero reference from 0 V to 1.5cV. This would mean that when the motor creates a positive voltage, the output of the instrument amplifier increases above 1.5 V and when the polarity is negative, the output drops below 1.5 V. Modification of Arduino's source code would then allow for the recognition of positive and negative voltages. 