### Introduction

The BeagleBone Black is a single-board computer designed by the [BeagleBoard.org foundation](http://beagleboard.org/), which includes several employees of the semiconductor manufacturer Texas Instruments interested in "creating powerful, open, and embedded devices". The board is also built around a *system-on-a-chip* (SoC) by TI, the AM3359. All aspects of the hardware design are [open source](http://elinux.org/Beagleboard:BeagleBoneBlack#Hardware_Files), making it possible for others to further build and improve on it.

The BeagleBone Black contains a single-core ARMv7 CPU, 512 MB of RAM, 4 GB of internal storage, and PowerVR SGX 530 graphics - roughly comparable to the graphics capabilities of a top-of-the-line smartphone in 2010.

The board runs a version of the Debian Linux distribution.

### Practical differences to the Raspberry Pi

The board uses a Mini USB connector for power, compared to the more common Micro USB one on the Raspberry Pi.

It uses a Micro HDMI connector ("Type D"), compared to the regular HDMI one on the Pi.

It only comes with a single USB port, which might make a USB hub necessary for using the board with keyboard & mouse.

It comes with 4 GB of internal storage, which makes the microSD card optional (although certain operations, such as updating the operating system, can only be accomplished using a microSD card, so it's best to have one around anyway).

### Updating the BeagleBone Black

Updating the BeagleBone Black to the latest software version is a little bit convoluted: Download the latest [Debian 7 image](http://beagleboard.org/latest-images) from the list of *Recommended Debian Images* and follow the [instructions](http://beagleboard.org/getting-started#update) to unpack the .img file and write it onto a microSD card.

This will make the board boot from an updated software on the microSD card, while the internal storage retains the original software version. It is also possible to update the internal storage instead, but this process is slightly more complicated.

The current software version can be established by running the following in a terminal:

    cat /etc/dogtag

With the Debian 7 image above this outputs e.g. `BeagleBoard.org Debian Image 2015-11-12`.

You will notice that the default desktop environment is very sparse compared to the one one the Raspberry Pi. Right click anywhere on the Desktop to get access to a menu that lets you open a Terminal, among other things.

### Download

Install Processing by running the following in a terminal:

    curl https://processing.org/download/install-arm.sh | sudo sh

Start Processing like this:

    processing