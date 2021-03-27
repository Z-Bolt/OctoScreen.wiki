There are many options for displays that will work with OctoScreen and your Raspberry Pi.  If your display is not working properly, I'm not able to provide support, and you should seek out the manufacturer of your display for drivers, configuration settings, and help getting your display working.  That being said, here are some tips on getting your system up and running and working with OctoScreen.

## Supported Hardware
At this time, only the [Raspberry Pi 4](https://amzn.to/39LPvvF) and [Raspberry Pi 3B](https://amzn.to/39S34d5) are supported.  Other CPUs like the Raspberry Pi Zero and BeagleBone are not supported.  They might work, but if you encounter problems, it's up to up you to troubleshoot and work through them.

## Supported Distros
Only use OctoScreen with the [OctoPi](https://octoprint.org/download/) distro.  Do not install OctoScreen on a system that already has a GUI shell installed.  OctoScreen expects to run on a system where it is the only GUI application running.  It might be tempting to have only one Raspberry Pi and use it for all your needs, but you will most likely face issues.  Either purchase a Raspberry Pi dedicated to OctoPrint and OctoPi, or purchase an SD card dedicated to OctoPrint and OctoPi.

## Known Displays - Pimoroni HyperPixel 4" Capacitive Touch Display
[Chris Riley](https://www.youtube.com/channel/UCqRiv7rQuxge63bqJ2hVNUQ) posted an excellent video on [how to set up a Pimoroni HyperPixel with OctoScreen](https://www.youtube.com/watch?v=OJ59hXSyBoI).  In fact, if you are are running into issues configuring your display but it's not a HyperPixel, it's still worth watching his video, as it has a lot of great advice and tips.  This is the display that I regularly use and I recommend it.  It works, there are setup instructions that are known to work, it has a capacitive touch display so you can use your finger and don't need a stylus, and I find the 4" 800x480 form factor better than the 3.5" 480x320 screens.

[Pimoroni HyperPixel - 4.0" high-Resolution Touchscreen for Raspberry Pi](https://shop.pimoroni.com/products/hyperpixel-4)

**NOTE: You will need the version of HyperPixel which has capacitive touch, and will need the rectangular version, not the square version.**


## Known Displays - 3.5" Displays Which Connect via HDMI

OctoScreen is based on [Golang](golang.org), usually this means that is
dependency-less, but in this case [GTK+3](https://developer.gnome.org/gtk3/3.0/gtk.html)
is used, this means that GTK+3 libraries are required to be installed on
the system. Be sure that graphical environment is additionally installed.  Required packages can
be installed using:

```sh
sudo apt-get install libgtk-3-0 xserver-xorg xinit x11-xserver-utils
```
Also you may need to install video drive, usually **no screens found** error indicates this. Please find manual here:
[https://github.com/ssvb/xf86-video-fbturbo/wiki/Installation](https://github.com/ssvb/xf86-video-fbturbo/wiki/Installation)

Next, the recommended way to install OctoScreen is use the `.deb` packages
from the [Releases](https://github.com/Z-Bolt/OctoScreen/releases) page. The packages
are available for Debian Stretch based distributions such as Raspbian and OctoPi.

For example for a Raspbian Stretch:
```sh
wget https://github.com/Z-Bolt/OctoScreen/releases/download/v2.7.0/octoscreen_2.7.0-1_armhf.deb
sudo dpkg -i octoscreen_2.7.0-1_armhf.deb
```
_(NOTE: This document is not kept up to date, and the build listed above might not be the latest release.  To install the latest release, see https://github.com/Z-Bolt/OctoScreen/releases)_
<br />
<br />


## Known Displays - 3.5" Displays Which Connect via the GPIO Pins
There are many inexpensive 3.5" 480x320 screens available on Amazon.  For the most part, it seems they are clones of each other and use the same Waveshare LCD35 drivers.  (not confirmed, but many of the 3.5" 480x320 displays on Amazon seem to be the same)  This screen has been problematic - it's cheap and popular, but is only 480x320 and OctoScreen requires a minimum display of 548x348... there's a way to scale the screen to a higher resolution (giving the impression it's a larger display) but this can be tricky to set up and get working properly.

@mattglg, @DanielP5433 were _**VERY**_ helpful in tracking down the issue and coming up with a working set of instructions.  I consolidated the instructions and posted the instructions at [Installing OctoScreen with a 3.5" 480x320 TFT screen](https://github.com/Z-Bolt/OctoScreen/wiki/Installing-OctoScreen-with-a-3.5%22-480x320-TFT-screen).  @Protean-Man also wrote up an install guide and posted his instructions at [Octoprint Setup Help](https://docs.google.com/document/d/1VqGRo5G0RhrmktN6hTTUKQ6RQ4XaNL3gvYlSf5ktHAo)

Here is a list of screens that are known to work, though searching on Amazon you will find many that are similar, but under different brand names:
* [Pimoroni HyperPixel - 4.0" high-Resolution Touchscreen for Raspberry Pi](https://shop.pimoroni.com/products/hyperpixel-4) (This is the 4" 800x480 screen that I bought)
* [Kuman 3.5 Inch 480x320 TFT Touch Screen at Amazon.com](https://www.amazon.com/gp/product/B01CNJVG8K) (This is the 3.5" 480x320 screen that I bought)
* [Raspberry Pi 3 B+ 3.5 inch Touch Screen with Case at Amazon.com](https://www.amazon.com/gp/product/B07N38B86S)
* [ELEGOO 3.5 Inch TFT LCD 480x320 Screen For Raspberry Pi at Amazon.co.uk](https://www.amazon.co.uk/dp/B01MRQTMTD)
* [5 inch or 7 inch TFT LCD Display Capacitive Touch Screen DSI Connector 800x480 For Raspberry Pi 4 Pi 3 B+ at Aliexpress](https://www.aliexpress.com/item/33024647905.html?spm=a2g0s.9042311.0.0.27424c4dfhwZGs)
