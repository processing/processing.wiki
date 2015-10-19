Processing is designed (and supported) to run on Oracle Java.

### Devices

List of specific instructions and comments relating specific devices that Processing was tested on. Please add & contribute to those entries:

* [Raspberry Pi & Raspberry Pi 2](Raspberry-Pi)

### General limitations

#### FX2D

The experimental FX2D renderer is not supported on ARM, as Oracle dropped support for JavaFX on ARM devices with JDK 8u33. We might want to try using [OpenJFX](http://openjdk.java.net/projects/openjfx/) project in the future, but as of now this is unsupported.