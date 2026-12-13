###### NurApi Java library

This folder contains NurApi for Java library.
- [Documentation](https://nordicid.github.io/nur_nurapi_java/): guide and API reference
- Generic java samples [NordicID/nur_sample_java](https://github.com/NordicID/nur_sample_java)
- Android samples [NordicID/nur_sample_android](https://github.com/NordicID/nur_sample_android)
- AR series smart readers samples [NordicID/ar8x_samples/javasample](https://github.com/NordicID/ar8x_samples/tree/master/javasample)

### Add the library to a project

With Gradle, no login is needed:

```groovy
repositories {
    maven { url = uri('https://raw.githubusercontent.com/NordicID/nur_sdk/master/java/maven') }
}
dependencies {
    implementation 'com.nordicid:nurapi:1.12.0'
}
```

Versions from 1.12.0 on are available. [ReleaseNotes.txt](ReleaseNotes.txt) lists them.

Without Gradle or Maven, download [NurApi.jar](NurApi.jar) and add it to the class path. It is
always the latest version.
