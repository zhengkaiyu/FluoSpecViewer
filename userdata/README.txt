This folder is where FluoSpecViewer keeps your work when it runs as a portable
copy: the profiles you save (*.fsvprofile) and the window layout and text size
(FluoSpecViewer\FluoSpecViewer.ini).

It is found by its name. While a folder called "userdata" sits beside
FluoSpecViewer.exe, everything is kept here and nothing is written elsewhere
on the computer. Delete the folder and the program keeps profiles in your
Windows application-data folder instead (%APPDATA%\FluoSpecViewer), and the
window layout and text size in the Windows registry.

Profiles are plain JSON: copy one to another computer's userdata folder, or
mail it to a colleague, and File -> Saved profiles will list it.

One profile comes with the program: ix73-optosplit.fsvprofile, "Olympus IX73
with OptoSplit" in File -> Saved profiles. It is an Olympus IX73 with a
CoolLED light source, a Cairn OptoSplit and an ORCA-Flash4.0 V3, as two rigs:
one with a pE-800fura, one with a plain pE-800. Each also has the stand's
halogen bulb and a condenser above the specimen, the bulb's line unticked,
and open positions in the two cube turrets and the nosepiece for your own
parts. The program does not open it by itself: a first start is on Default,
and choosing it in Saved profiles opens it. The light powers in it are
examples, and each rig's notes say what else was assumed. Save your changes
to it under a new name (File -> Save profile as...) to keep the one that came
with the program as it was.
