For the purposes of the ISR lane, the safe house is intended to consist of affordable devices widely available on the consumer market.

To begin, I will discuss communication protocols used by devices in our system. I will then categorize the safe house devices into two groups: security devices and smart devices. Wrapping up will be some considerations to keep in mind when choosing other devices for the safe house.

# Communication Protocols and Technology
## Wi-fi

![Wi-Fi Alliance Logo](https://www.wi-fi.org/sites/default/files/images/WFA_OnProduct_Flat_Web_LR.gif)

Wi-fi is now a ubiquitous technology, and the most common standard used for IoT devices. Based on the IEEE 802.11 standtards, the technology communicates on either the 2.8GHz ultra high frequency band or the 5.8 GHz super high frequency band of the radio spectrum. It is used to wirelessly communicate on a LAN, and typically has a range of 32 meters.

## Bluetooth

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fc/BluetoothLogo.svg/512px-BluetoothLogo.svg.png)

Bluetooth is another common technology providing wireless communication between devices. Bluetooth is based off the IEEE and branding is handled by the Bluetooth Special Interest Group. It's designed to be a low-powered method of establishing Personal Area Networks over short distances. There are 4 classes of Bluetooth devices:

* Class 1: Class 1 devices have a effective range of up to 100 meters with a power level of 20 dBm. Generally, these are used for industrial applications.

* Class 2: Class 2 devices have a maximum effective range of 10 meters with a 4 dBm power level. Most consumer mobile devices, and all Bluetooth devices in the safe house, are class 2.

* Class 3: Class 3 devices have a range of up to 1 meter, with a power level of roughly 1 dBm.

* Class 4: Class 3 devices have a range of up to half a meter, with a power level of roughly .5 dBm.

Bluetooth uses the  2.4 to 2.485 GHz broadcast range.

## Z-Wave Plus

![](https://z-wavealliance.org/wp-content/uploads/2017/06/Z-Wave_Plus_Badge_RGB_1000x810px_v3.1-150x122.png)

Z-Wave is a low power communication technology that operates on sub-gigahertz radio frequencies (licensed for 908.2MHz in the U.S.) This offers an advantage over similar wi-fi devices because the standard is impervious to the effects of signal crowding by an excess of gadgets using the 2.4GHz radio band. The drawback is that Z-Wave does not support a more sophisticated communication system than an ad-hoc mesh network. This is still perfectly suitable for devices that only need to communicate state or state changes.

# Security Devices
## Vstarcam C7837WIP Wireless IP Camera
![](http://www.eye4.so/FAQ/wp-content/uploads/2016/10/c37a.jpg)

This wireless camera records at 720p and supports ONVIF 2.0 and RTSP streaming protocols. Although the device is plug an play ready for immediate use with Vstarcam's proprietary cloud services, finding the device on your network may be a little tedious, especially if you have several devices connected. I recommend using Vstarcam's device location app. The app has a Windows and MacOS version, but it runs hassle-free on a VM with a Linux host:

* **Windows:** http://download2.eye4.cn/download2/application/app-find-vstarcam.zip
* **MacOS:** http://download2.eye4.cn/download2/application/app-Find-T-Mac.zip

You can use the device's full network address to access it's GUI and video streams.

