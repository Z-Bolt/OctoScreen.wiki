# Introduction
Announcing OctoScreen version 2.6.  Much work went into this release, and there is still much more to be done.  But first, before we discuss what's in the release, we need to discuss what's not in this release...


# What's Not In This Release
Much work went into version 2.6, but there is still much work and improvements to be done.  In order to get this release out, some features and improvements had to be delayed.  These include:

* Custom buttons.  OctoScreen is customizable, but at the screen level.  What this means, is that you can customize how you navigate from panel to panel, but not the buttons themselves.  This feature is one of the main reasons why I started working on the OctoScreen project, and I have big plans for adding customized buttons in the future.

* Enhanced file system support.  When printing, OctoScreen currently only list the files which reside on the Raspberry Pi, and doesn't list files that are on the SD card.   A future release will include the ability to browse and print files from multiple sources, including the local file system as well as the SD card.

* Print preview.  I haven't researched this feature yet, but I plan to look into parsing gcode files and displaying embedded images when they exist, and give the user a preview of the model that will be printed (and possibly a preview of the model while it's being being printed as well, though screen limitation may prevent this)

* Overhaul of the button layout and rendering engine.  An issue that has plagued this project, is if the screen isn't big enough to display the graphics and the UI elements, the screen is resized and results in the screen expanding and shifting, resulting in the screen appearing to be cut off.  A fix for this issue has recently been found and documented, and hopefully this will no longer be an issue.  If users still report seeing this issue, the fix for this will require overhauling the layout and render engine.  Nearly all of the images are SVGs and can be scaled to fit the size of the screen, but this will take some effort to implement, and my hope is that the solution that's been documented will work and an overhaul won't be needed.

* Overhaul of the application's state machine.  Several users have reported problems starting OctoScreen and have reported their systems rebooting.  Couple this with OctoPrint's sort-of-wonky state machine when printing (when printing, there's really two states - warming up, and printing, and when in the "warming up" phase, OctoPrint is unresponsive to commands)... and the app can seem locked up, or unresponsive at times.  OctoScreen uses a state machine (a fancy way to say that it has different states (or "modes") like "connecting" or "printing", or "idle").  I looked over the existing code which handles the state, and my first impression was that it didn't directly match OctoPrint's states.  It's too early to tell, but I might spend some time looking into revamping the OctoScreen's internal state machine.


Now that version 2.6 has been released and the infrastructure is there, I now plan on working on these features.  OK, now onto what's in the version 2.6 release...



# What's In the Version 2.6


## User Interface and User Experience Improvements
* Changed the toolhead image to hotend.  Up close, the toolhead image is descriptive, but in normal use (say, 4 or more feet away from the screen), it looks more like a square, and when I first used OctoScreen, I didn't understand why the hotend was a square (and beside, a hotend heats up, not the toolhead) so I created SVGs to represent the hotends.

![image](https://user-images.githubusercontent.com/10328858/101994561-102c1a80-3c78-11eb-8452-0a715f3b7629.png)



* No circle indicating the toolhead number or hotend number when there is only one toolhead.  OctoScreen supports up to four toolheads, but the majority of printers only have a single toolhead.  When there are two or more hotends the number (a circle with a number in the middle) is present on the hotend:

![image](https://user-images.githubusercontent.com/10328858/101994585-4bc6e480-3c78-11eb-99e2-3346646bf8ef.png)

![image](https://user-images.githubusercontent.com/10328858/101994594-64cf9580-3c78-11eb-91d2-ecab90691028.png)


...but when there is only one hotend is present, the "1" is not displayed:

![image](https://user-images.githubusercontent.com/10328858/101994610-80d33700-3c78-11eb-8f30-112c3f24a086.png)



* Toolhead and hotend indexing conformity.  In the previous version, at times the user saw "tool0" through "tool3" (0-based) and at other times saw "tool1" through "tool4" (1-based).  I standardized OctoScreen so everything displayed is 1-based.



* Color bars are no longer just decorative, they are now informative and indicate that the user will be taken to a different screen.  When you see a button like this:

<move button>

...instinctively, what does that mean to you?  And what do you expect will happen when you press the button?  Will pressing the button do something, or will the user be navigated to a different screen (AKA panel)?  With software, there usually isn't much side effect of experimenting and pressing buttons we don't know and don't know what they will do, but we're working with 3D printers here, and pressing a button can have consequences, like heating a hotend, or causing a toolhead to go crashing into the bed.

Now, in version 2.6, when you see a button with a solid bar underneath it:

<move button>

...it means that pressing the button will take you a different screen:

<move screen>


And when you see a button which doesn't have a solid bar underneath it

<extrude>

...you know that touching the button will perform an action.





* Dashed bars have been added.   When you see this button in the Filament screen:

<distance>

...what does it mean?  If you press it, will the extruder extrude 20mm of filament?  Or does pressing the button perform another action?  In version 2.6, when you see a button which has a series of dashes underneath it, it means that the button is a toggle button and doesn't have an immediate action.  For example, pressing on the distance button cycled between 1mm, 10mm, 20mm, 50mm, 100mm, and then back again.


* Yellow bars indicate user interaction is needed.  When you print:

<print list>


...or attempt to shutdown or restart:

<3 button in system>


...the user is now presented with a confirmation dialog box:

<confirmation>




* Reorganized the buttons and layouts of the standard screens (Home, Filament, Move, fan, Temperature)


* The System screen contains additional information, like the OctoPrint version, and what the screen size is:

<system>








## Bug Fixes
* Changed filename clip length in the print panel from 35 to to 20 to prevent the screen from expanding and going past the screen's bounds.
* Fixed a bug where pressing cancel during printing before the hotend and bed have warmed up caused a system crash and reboot.
* Added fatal_error_window.go to display fatal startup messages.  This gives the user more direct feedback and makes it clearer what the issue is.
* Fixed a bug when navigating between panels.  When navigating from panel to panel, pressing the back button should always take the user back to the previous panel.  There was a bug where, if the panel was a sub-panel of multiple container-panels, pressing the back button wouldn't always take the user back to the previous panel.
* The Temperature Presets panel now limits the number of presets displayed.  Having more than 10 presets caused the screen to be resized.  The Temperature Presets panel now limits the number of temperature preset button to 10.




## Infrastructure
* Improved logging
* Added logging of environment variables



## Refactoring
* Renamed variable to be more descriptive.  Renamed things like "b" to "button" (or "b" to "buffer", or "b" to "byte", etc...)
* Broke large files up into smaller, reusable components.
* Organized files.  The ui directory now contains mostly panel files.  The uiWidgets directory was created for button classes and other UI components, and the utils directory was created for utility files.

