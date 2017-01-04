## How Outernet Works
Outernet provides a unique service: filecasting. We send files over Inmarsat satellites, which transmit radio waves in the L-Band frequency range. These waves are received by the radio on the receiver, which turns them back into files, which are then stored on the receiver. In some cases, the receiver emits a WiFi hotspot, allowing access to the saved files through a web browser.

### Components
There are 5 components required to build and operate a L-Band receiver:
•	L-Band Antenna
•	Amplifier
•	Software-defined Radio (SDR)
•	rxOS software on a single-board computer (C.H.I.P., Raspberry Pi 3)
o	Optionally, a laptop running Windows 7/10 or Linux can be used to simply download files
•	Power source

All of the required components are included in Outernet’s full DIY Receiver Kit with C.H.I.P. and a battery. To see the specifications of these Kit components, see Appendix 6 (page 21). We also sell components separately for those who wish to substitute our components with those that meet the proper specifications. 

For hobbyists and tinkers, the L-Band hardware can also be used for Inmarsat reception, including SafetyNET, EGC, and AERO.

###  Hardware Specifications For Outernet Reception
L-Band Air Gap Patch Antenna:
We strongly recommend purchasing from us.
•	Center Frequency: 1542 MHz
•	8dbi
•	SMA Male connector

Software Defined Radio (SDR) Tuner Dongle:
•	Ultra-low phase noise 0.5PPM TCXO
•	RF-suitable voltage regulator custom heatsink
•	SMA female connector
•	SDR frequency range of approximately 25MHz-2200MHz
•	Must have a bias tee enabled for use with the Outernet Amplifier

Amplifier:
•	Center Frequency: 1542 MHz
•	Gain: 34 dB
•	Voltage: 3.0V - 5.5V
•	Current Draw: 25 mA

Single-Board Computer:
rxOS demodulates and decodes the signal. If purchased with a kit, C.H.I.P. comes with rxOS pre-installed. Read more about rxOS on page 6. We have rxOS images that are compatible with:
•	C.H.I.P.
•	Raspberry Pi 3

For users without a Single-Board Computer, our software demodulator and decoder are available for simply tuning into the signal and downloading files on the following platforms:
•	Windows 7 / 10
•	Linux X86

###  How The Components Work Together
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

