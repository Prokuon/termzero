# TermZero: Modular Display and Peripheral Expansion System for CardputerZero

[简体中文](README_zh.md)

TermZero is a modular display and peripheral expansion system for CardputerZero. Its base display module connects to CardputerZero through a 2x7P header and integrates a magnetic Pogo Pin interface for attaching interchangeable expansion modules. Building on the design language of TERM512, it extends CardputerZero with a modular display and expansion platform

![](assets/20261220140443_185_232.jpg)

## Modules

### TermZero

TermZero is the base display module of the system. It connects to CardputerZero through a 2x7P header, provides a 2.8-inch ILI9341 display, and integrates a Pogo Pin interface for magnetic expansion modules. The module consists of three parts:

- Display expansion: inherits the visual language of TERM512 and opens to a maximum angle of 135 degrees
- Protective base: attaches using the LEGO-compatible holes on the bottom of CardputerZero while leaving the top expansion area available for official Cap LoRa and Cap CC1101 modules
- Adjustable damped stand: mounts to the other two LEGO-compatible holes and uses bolts to adjust hinge friction

![](assets/20261220140438_183_232.jpg)

![](assets/20261220141740_186_232.jpg)

![](assets/20261220140436_182_232.jpg)

![](assets/20261220140423_176_232.jpg)

![](assets/20261220150204_187_232.jpg)

Optional logo styles

![](assets/20261220140421_175_232.jpg)

Pinout

![](assets/2026-12-20_14-28-26.jpg)

### Teensy Expansion

Teensy Expansion is a compute expansion module for Teensy 4.1. It connects to TermZero through the Pogo Pin interface: CardputerZero runs [M8CZ](https://github.com/Prokuon/m8c-cardputerzero), Teensy 4.1 runs M8 Headless

![](assets/20261220140406_168_232.jpg)

![](assets/20261220140411_170_232.jpg)

![](assets/20261220140408_169_232.jpg)

### I2C Hub

I2C Hub is an I2C bus expansion module. It connects to TermZero through the Pogo Pin interface and provides four 4-pin Grove ports for I2C peripherals

![](assets/20261220140430_179_232.jpg)

![](assets/20261220140434_181_232.jpg)

![](assets/20261220140432_180_232.jpg)

### Battery Pack

Battery Pack is a power expansion module. It connects to TermZero through the Pogo Pin interface and integrates a 14500 lithium-ion battery with a USB Type-C charge and discharge module for standalone system power. Single-click to turn it on and double-click to turn it off

![](assets/20261220140425_177_232.jpg)

![](assets/20261220140427_178_232.jpg)

## Software

- [M8CZ](https://github.com/Prokuon/m8c-cardputerzero) is the CardputerZero client for M8 Headless on Teensy Expansion
- [TermZero Display Mirror](https://github.com/Prokuon/termzero-display-mirror) is a persistent user service that mirrors the CardputerZero display to the TermZero screen. It pauses automatically while M8CZ is running and resumes after exit

## Assembly

- TermZero: [`hardware/termzero/assembly.md`](hardware/termzero/assembly.md)
- Teensy Expansion: [`hardware/teensy_expansion/assembly.md`](hardware/teensy_expansion/assembly.md)
- I2C Hub: [`hardware/i2c_hub/assembly.md`](hardware/i2c_hub/assembly.md)
- Battery Pack: [`hardware/battery_pack/assembly.md`](hardware/battery_pack/assembly.md)

## License

This project is licensed under [CC BY-NC-SA 4.0](LICENSE)
