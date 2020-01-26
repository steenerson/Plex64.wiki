
# Frequently Asked Questions

- [Why are all the pins reading random results?](#why-are-all-the-pins-reading-random-results)
- [I need more than 64 inputs, how do I stack multiple shields?](#how-do-i-stack-multiple-shields)
- [How do I set the voltage divider jumpers?](#how-do-i-set-the-voltage-divider-jumpers?)

## Why are all the pins reading random results?

Unused inputs or inputs that are connected to a high impedance source such as a floating digital pins will give random results when read. Often they will read similar to adjacent inputs on the same channel because the OP amp inputs have high enough input impedance to pick up the MUX leakage current, which is in the nanoamp range. Connect unused ports to ground or VDD, or simply don't read them.

## I need more than 64 inputs, how do I stack multiple shields?

This shield is not designed to stack directly, because there's not enough room to wire 4 rows of headers with standard stacking headers. Instead, run wires for SDA, SCL, GND, and VIN/5V/3.3V as appropriate. Then run the 4 analog inputs - E, F, G, and H to available analog pins. 

Common boards such as Arduino Uno only have 6 analog inputs and 2 are used for the I2C lines, so only one shield can be used directly. Other Arduino shield compatible boards such as STM32 Nucleo boards have up to 16 analog inputs and should directly support up to 4 shields. It should also be possible to chain together multiple shields but this functionality is not built into the library.

## How do I set the voltage divider jumpers?
Each channel has a configurable voltage divider, set with jumpers DIVE, DIVF, DIVG, and DIVH. With no jumper, there is no attenuation (1:1). You can connect the jumpers to just one pin so you don't lose them. The other 3 settings set 2:1, 4:1 and 8:1 dividers, there is an index on the board silkscreen.

The outputs of the dividers are clamped to the board VDD with diodes to protect against overvoltage damage to the Arduino inputs. But please still choose the divider wisely!