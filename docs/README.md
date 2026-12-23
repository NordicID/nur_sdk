# NUR documentation

Developer documentation for Nordic ID NUR UHF RFID readers and modules, by language. The pages are online and
can also be downloaded as Markdown for offline reading or for AI coding assistants, except the TDT page, which
is Javadoc only.

### C# .NET
- [NurApi for .NET](https://nordicid.github.io/nurapi-md-docs/): API references for the `NordicID.NurApi.Net` library,
  the USB and serial transports, the Android and iOS packages, and the utilities

### Java
- [NurApi for Java](https://nordicid.github.io/nur_nurapi_java/): guides and API references for the library and its TCP,
  serial (USB and serial ports) and Bluetooth LE (Windows 11 x64) transports
- [NiduLib](https://nordicid.github.io/nur_update_java/): library that updates the firmware of readers and their
  accessories
- [TDT](https://nordicid.github.io/nur_java_tdt/): tag data translation library that converts between the binary EPC on
  a tag and its GS1 forms, such as the EPC Tag URI and the GS1 element string

### TypeScript and JavaScript
- [NurApi for TypeScript](https://nordicid.github.io/nur_nurapi_typescript/): API references for the core library, the
  browser and Node.js transports and the firmware update library, and release notes

### C/C++
- [Native NurApi](../native): libraries for Windows and Linux. The API documentation is a help file in that folder

### Microcontrollers
- [NurMicroApi](https://nordicid.github.io/nur_nurapi_micro/): guide and API reference for the lightweight C API for
  microcontrollers and other small devices

### NUR protocol
- [NUR protocol](https://nordicid.github.io/nur2_firmware_src/): the binary protocol between a host and a NUR2 or NUR3
  module: packet format, commands, notifications and a packet parser. You need it only if none of the libraries above
  covers your platform, or to read captured traffic
