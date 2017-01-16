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
<br>
![](https://github.com/Outernet-Project/Information/blob/master/Kit%20-%20Copy.png)

###  SET UP THE RECEIVER
After assembly, use a Wi-Fi enabled device to complete the receiver set up:
1. Open the list of WiFi networks on a Wi-Fi enabled device and connect to the wireless access point named Outernet.
2. Open any browser and type http://my.outernet.is in the address bar.
3. Login with the credentials for username and password: “outernet” and “outernet”.

## OUTERNET SOFTWARE: SKYLARK

### How Skylark Works
The files that are filecast by Outernet are encoded, modulated, and sent to several Inmarsat satellites. These satellites transmit the radio waves in the L band frequency range. The waves are received by the radio on the receiver and then passed on to the software demodulator. The demodulator turns the analog signal into bits and then passes them onto the decoder, which extracts the file information from the data and reconstructs the files on local storage.
<br>
The software components involved in this process are:
* the demodulator (sdr100)
* the decoder (ondd)
* file indexer (FSAL)
* web-based UI (Skylark)


###  FLASH SKYLARK ON C.H.I.P.
Users with a C.H.I.P. with preinstalled software purchased from Outernet may skip this section. <br> <br>
**Important:** This method of Flashing the CHIP (FEL Flashing/Clean Flashing) will clear all your old received files stored on the CHIP, and any configuration you have done. Make backups of the files before you start this process if you wish to keep them. <br> <br>
Arrange these first:<br>
Arrange these first:
1. 1.	You need a computer running Windows, Linux or macOS with a free USB port.
1. 2.	The computer must have hardware virtualization support (Intel VT-x or AMD-v).
1. 3.	You will need to download and install:
a)	Oracle Virtualbox
b)	Oracle Virtualbox extension pack
Both of these are available from: https://www.virtualbox.org/wiki/Downloads.  Get the most recent version available.
4.	You will need a piece of wire or a straightened paperclip to be used as a FEL header. The FEL header is used to connect two pins on the CHIP computer that is part of the Outernet DIY kit. The exact connection is as shown in this image:








5.	You will also of course need the CHIP itself. For flashing, it is best to remove the other parts of the DIY kit that are connected to the CHIP and just use it standalone.
6.	You will need a USB cable to connect your CHIP to the computer for flashing. Ensure this is a full “data” cable, not just a “power/charging-only” cable.
7.	Download the latest “.ova” file from https://archive.outernet.is/images/Skylark/

###  Step-by-step Instructions:
1.	Install Oracle Virtualbox and Oracle Virtualbox Extension Pack, if not already done.
2.	Start Oracle Virtualbox, and remove any old “outernet flasher” VMs already there. If asked “remove all files associated with this”, select yes.
3.	In you OS file manager, double click on the “ova” file you downloaded earlier. This should start the import of the Outernet Flasher VM into Virtualbox. If not, there might be something wrong with your Oracle Virtualbox installation. Do not start the VM yet.
4.	Connect the FEL header on your CHIP as shown above.
5.	Connect the CHIP to the PC running Virtualbox using a USB cable.
6.	If your OS asks you for permission to install drivers when you connect the CHIP, ignore those prompts.
7.	In Virtualbox, select the Outernet Flasher VM and start it. 
8.	A new window should open, showing the Outernet Flasher VM booting, and then detecting your CHIP. 

 
9.	It should detect your CHIP and start flashing:

10.	When the process completes you should see something like this:

11.	If it starts all over again with the message “Starting Outernet Flash”, that’s ok. Ignore it.
12.	Once you see the “Please be patient. This can take 5-6 minutes” message, you can shut down the Virtualbox window, but do not disconnect the CHIP.
13.	Once the light on the CHIP starts blinking, the flashing is done. 
14.	Wait till the blinking has stopped and then you can disconnect the CHIP from the computer.
15.	Remember to remove the FEL header from the CHIP!
16.	Reassemble your Outernet receiver with the newly-flashed CHIP.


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
## Appendix 2: Storage
###  Available Storage
###  Adding External Storage
## Appendix 3: DIY Kit Component Specifications

