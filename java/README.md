###### NurApi Java library

This folder contains the NurApi library for Java, and the libraries that connect it to a reader.
- [Documentation](https://nordicid.github.io/nur_nurapi_java/): guide and API reference
- Generic java samples [NordicID/nur_sample_java](https://github.com/NordicID/nur_sample_java)
- Android samples [NordicID/nur_sample_android](https://github.com/NordicID/nur_sample_android)

### Libraries

| Library | Maven | Jar | Release notes |
| --- | --- | --- | --- |
| NurApi | `com.nordicid:nurapi` | [NurApi.jar](NurApi.jar) | [ReleaseNotes.txt](ReleaseNotes.txt) |
| TCP transport, for network readers | `com.nordicid:nurapi-transport-tcp` | [NurApiTransportTcp.jar](transports/NurApiTransportTcp.jar) | [NurApiTransportTcp-ReleaseNotes.txt](transports/NurApiTransportTcp-ReleaseNotes.txt) |
| Serial transport, for USB and serial ports | `com.nordicid:nurapi-transport-serial` | [NurApiTransportSerial.jar](transports/NurApiTransportSerial.jar) | [NurApiTransportSerial-ReleaseNotes.txt](transports/NurApiTransportSerial-ReleaseNotes.txt) |
| BLE transport, for Bluetooth LE on Windows 11 x64 | `com.nordicid:nurapi-transport-ble` | [NurApiTransportBle.jar](transports/NurApiTransportBle.jar) | [NurApiTransportBle-ReleaseNotes.txt](transports/NurApiTransportBle-ReleaseNotes.txt) |

NurApi needs a transport for the connection to the reader: one of these, or your own.

### Add the libraries to a project

With Gradle, no login is needed:

```groovy
repositories {
    mavenCentral() // the serial transport needs jSerialComm
    maven { url = uri('https://raw.githubusercontent.com/NordicID/nur_sdk/master/java/maven') }
}
dependencies {
    implementation 'com.nordicid:nurapi:1.12.2'
    implementation 'com.nordicid:nurapi-transport-tcp:1.0.0'    // network readers
    implementation 'com.nordicid:nurapi-transport-serial:1.0.0' // USB and serial ports
    implementation 'com.nordicid:nurapi-transport-ble:0.8.0'    // Bluetooth LE on Windows 11 x64
}
```

NurApi is available from version 1.12.0 on. The release notes list the versions of each library.

Without Gradle or Maven, download the jars from the table and add them to the class path. They are
always the latest versions. The serial transport also needs
[jSerialComm](https://repo1.maven.org/maven2/com/fazecast/jSerialComm/). The BLE transport needs nothing
else: its native part for Windows is in the jar. It supports readers that connect without pairing.
