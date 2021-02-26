# Communications
## Overview
The network topology of the vehicle detection and signaling system is a point-to-point connection between a master device (vehicle detector) and a slave device (on-ramp signal). The distance between the proposed locations of the devices is about 1000ft (305m). Direct line-of-sight between the devices is not possible since the area inside the test track is elevated and heavily wooded. This issue could be mitigated by using a repeater half-way along the curve or by using a wired connection. During typical operation, communications will consist of short, intermittent controls sent between the master and slave devices. Because of this, high-speed data transfer and low overhead are not required. Also, security is not a major design concern for this project.

## Bluetooth
Bluetooth Low Energy (BLE) has a somewhat complicated setup, but Bluetooth libraries exist that provide an interface for sending and receiving packets. Typical BLE range is about 100 meters, however the newest version (BLE 5.0) offers a long-range mode that can reach up to 1km @ 125 Kbps with ideal outdoor conditions and direct line-of-sight. Some testing would need to be done up-front to verify this claim.
Bluetooth is a protocol with its own unique protocol stack. This means we won’t have to worry about error detection or peer detection/negotiation. The protocol includes a lot of features we won’t need and so it has a bit more overhead than is absolutely necessary. As with all of our wireless options, the ability of the two devices to communicate is severely hampered by our line-of-sight restriction. BLE operates at the standard 2.4 GHz, which means it will have difficulty attenuating through the hill. I believe this option would work best with a repeater. I recommend we purchase two nRF52840 Evaluation Kits (~$22 each) to test long-range capability. https://www.waveshare.com/nrf52840-eval-kit.htm

### Additional Links:
* https://www.novelbits.io/long-range-bluetooth-coded-phy/
* https://www.youtube.com/watch?v=w4PbxVwg83M&feature=emb_title
## LoRa
LoRa is a long-range, low power wireless modulation technique. It has a very low data transfer rate ranging from 300 bps to 37.5 kbps and is typically used to transmit small amounts of data such as sensor readings. LoRa is typically used to connect IoT devices to the cloud through gateways (called LoRaWAN). However, it can also be used for simple point-to-point communication. LoRa provides long distance connection (up to 10km). However, LoRa operates in the 915 MHz frequency band and will have difficulty attenuating through the hill so this option may require a repeater. Setup for LoRa is relatively simple and modules are inexpensive. I recommend we purchase two LoRa modules for testing. https://www.robotshop.com/en/lora-gps-long-range-transceiver-hat-915-mhz-north-america.html

## RS-485
RS-485 is an asynchronous serial communication standard for long-distance, half-duplex communication. This is simply a standard, so we would have to roll our own protocol stack if we want nice features like error detection and reliable transport  (something I have experience in). Overhead costs would be lowest with this solution, although that’s not a design concern on this project.. There are many inexpensive modules on the market for supporting RS-485 so getting started with testing would be easy.
With the length of the wire necessary to connect the devices, we could reasonably expect a baudrate of 115 Kbps on a 5V power supply. A standard cable such as CAT5 would be sufficient for carrying the signal. If we bury the cable, we would need to shield it with a protective conduit and cover it with a metal conduit where it comes out of the ground to prevent it from accidentally being cut. CAT5 has a typical lifespan of 7-10 years when buried properly, at which point it would need to be replaced. This solution would require us to get permission from NCAT to dig along the test track.
Although it’s not as elegant as some of the wireless solutions, this would be the easiest to implement in firmware since it’s something I have experience in. However, the hassle and potential cost of burying the cable makes this solution unattractive. Future maintainability and replacement would be difficult and expensive for NCAT.

## Other Options Not Considered
* Wifi
* 3G Cellular
* Unlicensed RF Band
