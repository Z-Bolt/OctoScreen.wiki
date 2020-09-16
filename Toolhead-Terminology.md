There is a lack of consistency when describing the toolhead/extruder/hotend/nozzle of a 3D printer, especially in the OctoPrint ecosystem.  To level set, this document describes the various parts that make up a toolhead:

![image](https://user-images.githubusercontent.com/10328858/93288688-549b3d80-f791-11ea-9b0e-63ac55be58c1.png)

**Extruder**.  The component that moves the filament.

**Hotend**.  The component that heats the plastic into a molten state.

**Nozzle**.  The component that distributes the plastic (and is part of the overall hotend assembly).

**Toolhead**.  The toolhead (or sometimes called the printhead) is comprised of each of these parts.
<br />
(if the extruder is a direct drive extruder.  Bowden extruders are typically attached to the frame and not part of the toolhead)
<br />
<br />
<br />
So why is this an issue?  Why the need for a document labeling and describing these components?  There's a lack of consistency in the OctoPrint ecosystem.
<br />
<br />
The Navbar Temp plugin calls it Tool:
<br />
<img src="https://user-images.githubusercontent.com/10328858/93289719-ead06300-f793-11ea-88ab-cdaeaeaa2aad.png" width="500px" />
<br />
<br />
<br />
...as does the Dashboard plugin:
<br />
<img src="https://user-images.githubusercontent.com/10328858/93289757-02a7e700-f794-11ea-9d8d-eba9f8f6d0d9.png" width="500px" />
<br />
<br />
<br />
The Temperature tab page calls it Hotend:
<br />
<img src="https://user-images.githubusercontent.com/10328858/93289947-7944e480-f794-11ea-8bbe-880185c1db75.png" width="500px" />
<br />
<br />
<br />
...and in the Temperature Settings page, it's called Extruder:
<br />
<img src="https://user-images.githubusercontent.com/10328858/93290102-d17be680-f794-11ea-89af-ecdb1dee1230.png" width="500px" />
<br />
(note: just to clarify, you actually can't set the temperature of an extruder)
<br />
<br />
<br />
<br />
Even OctoPrint's SDK intermingles the terminology:
<br />
<img src="https://user-images.githubusercontent.com/10328858/93290174-fcfed100-f794-11ea-9597-bbf823fdac21.png" width="500px" />
<br />
<br />
So, just to level set, in OctoScreen, when you set the temperature, you are controlling the hotend.  When you extrude or retract plastic, you are using the extruder.  And when you move the assembly, you are moving the toolhead.

