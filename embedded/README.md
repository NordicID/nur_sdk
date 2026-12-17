# Embedded MCU

Resources for using Nordic ID NUR UHF RFID modules from microcontrollers and other small devices.

### NurMicroApi
Lightweight C API for devices with limited resources. Start here if you are writing firmware in C.
- [Source code and examples](https://github.com/NordicID/nur_nurapi_micro)
- [Developer documentation](https://nordicid.github.io/nur_nurapi_micro/): guide and API reference

### NUR protocol
The binary protocol between a host and a NUR module. You need it only if NurMicroApi does not cover
your platform, or to read captured traffic.
- [Protocol documentation](https://nordicid.github.io/nur2_firmware_src/): packet format, commands, notifications and a packet parser

The PDF documents that used to be in this folder are outdated and have been removed. Use the links above instead.
