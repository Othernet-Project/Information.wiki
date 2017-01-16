## How Outernet Works
Outernet provides a unique service that we refer to as filecasting. We send files over Inmarsat satellites, which transmit radio waves in the L-Band frequency range. These waves are received by the radio on the receiver, which turns them back into files, which are then stored on the receiver.  The receiver emits a WiFi hotspot, allowing access to the saved files through a web browser.

### Components
There are 5 components required to build and operate a L-Band receiver:
* L-Band Antenna
* Amplifier
* Software-defined Radio (SDR)
* Skylark software on a single-board computer (C.H.I.P.)
* Power source

All of the required components are included in Outernet’s full DIY Receiver Kit with C.H.I.P. and a battery. For specifications of these Kit components, see Appendix 3. For hobbyists and tinkers, the L-Band hardware can also be used for Inmarsat reception, including SafetyNET, EGC, and AERO.

###  Hardware Specifications For Outernet Reception
**L-Band Air Gap Patch Antenna:** We strongly recommend purchasing from us (included in the kit).
* Center frequency: 1542 MHz
* 8dbi signal transmission
* SMA male connector

**Software Defined Radio (SDR) Tuner Dongle:**
* Ultra-low phase noise 0.5PPM TCXO
* RF-suitable voltage regulator custom heatsink
* SMA female connector
* SDR frequency range of approximately 25MHz-2200MHz
* Must have a bias tee enabled for use with the Outernet Amplifier

**Amplifier:**
* Center frequency: 1542 MHz
* Gain: 34 dB
* Voltage: 3.0V - 5.5V
* Current draw: 25 mA

**C.H.I.P.:** 
* Skylark demodulates and decodes the signal. Read more about Skylark on page 6.
* If purchased with a kit, C.H.I.P. comes with Skylark pre-installed. 

**Power:** The receiver requires 2 Watts of power.

###  How The Components Work Together
**Antenna:**  Tuned specifically for the L-band. <br>
**Amplifier:**  Reduces system noise, boosts gain, and amplifies the signal. The green light indicates the amplifier is receiving power.<br>
**SDR Tuner:**  Tunes into a particular frequency within the amplified signal and passes the signal to the computer running the demodulation software.<br>
**Computer:**  Runs software that demodulates and decodes the signal, and manages the received files.<br>
**Battery:**  An external battery or USB power is required to power the device.	<br>

## Getting Started
### DIY RECEIVER ASSEMBLY
1. Install the Skylark or demodulation software on your chosen computer device, if not already installed (see page 6).
2. Connect the male connector of the Antenna to the female connector of the Amplifier.
3. Connect the male connector of the Amplifier to the female connector of the SDR.
4. Insert the SDR USB into the USB port of C.H.I.P.
5. Connect power to the C.H.I.P. (RAV Battery shown). If the C.H.I.P does not light up, press the C.H.I.P. power button.


###  Install Skylark On Your Device

## Outernet Software: Skylark
### How Skylark Works
###  Install Skylark On Your Device
###  Skylark Virtual Machines
## Getting Started
###  DIY Receiver Assembly
###  Setup the Receiver
###  Librarian Setup Wizard
## Satellite Reception Guide
###  Point the Antenna
###  Tuner Settings
## User Interface
###  Content
###  Settings
###  How To
## Troubleshooting 
## Technical Support
## Appendix 1: Choosing the Satellite
## Appendix 2: Updating Firmware Manually
## Appendix 3: Storage
###  Available Storage
###  Adding External Storage
## Appendix 4: Manually Adding Content
## Appendix 5: Supporting More Connected Devices
## Appendix 6: DIY Kit Component Specifications

