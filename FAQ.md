### Q: OctoScreen doesn't work, or doesn't install, or doesn't display correctly.  What's wrong?
A: It's impossible to know.  The best getting started resource I know of is Chris Riley's video, [OctoScreen - Octoprint Raspberry Pi -Touch Screen Plugin - Chris's Basement](https://www.youtube.com/watch?v=OJ59hXSyBoI&t=72s)

### Q: My screen is 480x320.  When I run, the screen "resizes" and shifts things around, and some of the controls are "beyond the screen" and don't fit.
A: This is a known issue, and it's being looked into.  What's happening is that your screen is 480x320 but OctoScreen is requiring 548x348 (ish) pixels.  OctoScren is built using GTK (a Linux GUI library) and when a control takes up more space than what's available, instead of clipping the window, GTK expands the entire window.  This causes your 480x320 to expand to 548x348, but it's still only able to display 480x320.  Please read the articles [Setting Up OctoScreen and Your Display](https://github.com/Z-Bolt/OctoScreen/wiki/Setting-Up-OctoScreen-and-Your-Display) and [Installing OctoScreen with a 3.5" 480x320 TFT screen](https://github.com/Z-Bolt/OctoScreen/wiki/Installing-OctoScreen-with-a-3.5%22-480x320-TFT-screen).

### Q: How do I invert the Z-axis button?
A: You need to install the OctoPrint-Z-Bolt-OctoScreen plugin (https://github.com/Z-Bolt/OctoPrint-Z-Bolt-OctoScreen), and then go into OctoPrint's settings, navigate to the OctoPrint-Z-Bolt-OctoScreen plugin, and then check the invert Z-axis button.

### Q: Does OctoScreen work using a distro other than OctoPi?
A: At this time, the only distro that's supported is OctoPi.  It might work in other distros, but the only known working (and supported) distro is OctoPi.

### Q: Can I use multiple displays?
A: No.  OctoScreen is intended to be used as a small touchscreen controller for your 3D printer, allowing you to control it.  OctoScreen uses GTK, and when it ruins, it assumes it's the only display you have connected.

### Q: I'd like the screen to turn blank after a few minutes.  How do I do that?
A: See the solutions posted at https://github.com/Z-Bolt/OctoScreen/issues/132 and https://github.com/Z-Bolt/OctoScreen/issues/96