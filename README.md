# Software based function generator

For the software that runs on this hardware see this [link](https://github.com/moonseongmu/sig_gen)

PDF schematics are available [here](sig_gen_schematic.pdf). Design notes and component selection rationalisations are [here](design_notes.md).



todo: 
- place gnd test pads futher away
- i2c and spi test points
- replace power input gate zener resistor with 2k2 resistor
- add 100nf decoupling to dac60501 power and vref out
- add pin 1 marker to oscillator
- add pin number silkscreen to led and user switch
- lengthen usb c pads
- replace resistor values for led to 0.5 - 1mA
- set UVLO resistor divider for bucks
- include i2c pull up resistors