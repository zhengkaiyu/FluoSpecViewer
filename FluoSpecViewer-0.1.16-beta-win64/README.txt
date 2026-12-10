FluoSpecViewer  (beta)
======================

A fluorescence microscope drawn as a bench of parts, the light traced through
it, and an estimate of what each detector would read for the dyes on the
stage. Every number is a theoretical estimate from what is on file about each
part; nothing is a recommendation.

Running it
----------
Unzip the zip at the top of a drive, so that it makes a folder of its own
there (for example C:\FluoSpecViewer-0.1.16-beta-win64), and double-click
FluoSpecViewer.exe in that folder. A USB stick works too. Nothing is installed
and nothing is written outside this folder. Keep the folder together: the exe
needs the DLLs, the "platforms" folder and fluospec.fsvpack beside it.

Windows may show a "Windows protected your PC" screen the first time, because
this beta is not code-signed. "More info" -> "Run anyway" gets past it.

If Windows Security blocks FluoSpecViewer.exe, or removes it from the folder,
allow the folder: open Windows Security, then Virus & threat protection ->
Manage settings (under "Virus & threat protection settings") -> Add or remove
exclusions -> Add an exclusion -> Folder, and choose this folder. If the exe
was removed, unzip again. Windows may ask for an administrator's approval
for this; on a PC your institute manages, ask its IT staff.

It needs 64-bit Windows 11 or Windows 10 and nothing else: no installation,
no administrator rights to run it, no network connection. The first page of
USER-GUIDE.pdf has the system requirements, which build this is, and the
license.

Author and license
------------------
Kaiyu Zheng, kaiyuzheng@gmail.com. Copyright (C) 2026 Kaiyu Zheng.

FluoSpecViewer is free software under the GNU General Public License,
version 3 or (at your option) any later version, and comes with no warranty:
LICENSE.txt is the license. THIRD-PARTY.txt says what else is in this folder
(the Qt libraries, under the GNU Lesser General Public License version 3,
LGPL-3.0.txt; Microsoft's runtime) and whose the library's data are.

New in 0.1.16
-------------
- Two-photon pulsed saturation and action cross-sections. Pulsed 2P/3P
  excitation now models per-pulse two-level excitation plus inter-pulse
  fluorescence decay, capping emission strictly at one photon per laser pulse
  (times quantum yield) and separating bare excitation rate k_ex = (eta*sigma2)/QY
  from action cross-sections during ground-state depletion (using QY = 1 as an
  explicit upper bound when QY is not on file so partial 2P entries remain
  estimable).
- Broadband lamp power calibration, filter ranking, and NIR truncation notes.
  Broadband lamps calibrated at the source or monitor tap integrate upstream
  throughput over the lamp spectrum; filter/set ranking supports unpinned
  broadband lamps and finite-linewidth LEDs; and detection filters whose
  measured CSV stops short of a 2P/NIR laser wavelength emit an explicit note.
- Semrock 45-degree dichroics reclassified. Seven 45-degree Semrock beamsplitters
  (FF699-FDi01-t1/t3 and LPD02-532/633/785/830/1064RU) are now listed under
  Dichroics rather than Filters (1,243 filters, 389 dichroics).
- Library auto-discovery, Image window export, and UI polish. Double-clicking
  FluoSpecViewer.exe automatically loads fluospec.fsvpack beside the exe, the
  last library opened via File -> Open library..., or a build/checkout library;
  the Image window adds Copy (Ctrl+C) and Save PNG... buttons with the
  calibrated micrometre scale bar; and bench objective labels, chart laser/band
  annotations, Windows 11 field-of-view spinboxes, and empty Component details
  headers no longer clip or overlap at 1366 x 768.
- International path/CSV support and leaner zip. Windows profiles, packs, and
  curve imports handle non-ASCII UTF-8 paths and European semicolon/decimal-comma
  CSV files cleanly regardless of system locale, and unused software-OpenGL/D3D
  compiler DLLs are omitted (portable zip reduced from 41 MB to 25 MB).

New in 0.1.15
-------------
- Twelve more two-photon dye spectra and four new dyes (269 fluorophores, 51
  states with a 2P spectrum). Four dyes with digitised action cross-section
  spectra from Muetze et al. 2012 Fig. 5 join the library (rhodamine 110,
  sulforhodamine 101 with 1P figures in ethanol from PhotochemCAD, BODIPY TR,
  and resorufin); Alexa Fluor 350, 488, 568, and 594 carry measured action
  cross-section spectra digitised from Zipfel's data in Thermo Fisher's
  Molecular Probes Handbook Note 1.5 Fig. 3; and Calcium Green-1, Calcium
  Orange, Fluo-3 (Ca2+-bound), and Oregon Green 488 BAPTA carry peak-brightness
  shapes from Muetze et al. 2012 Fig. 4 scaled to published single-wavelength
  cross-sections tabulated by Ricard et al. 2018, with explicit notes on their
  accuracy away from the anchor wavelength.

New in 0.1.14
-------------
From the users of 0.1.13.
- FIGURES ON SCANNING RIGS HAVE CHANGED. The laser's focus had been worked
  out 1.41 times too narrow and too shallow (0.14 um wide on the shipped
  confocal, where it is 0.19 um), in every version up to 0.1.13. With the
  focus its right size the same power drives each molecule half as hard, so
  it saturates less, and the focus holds 2.8 times as many molecules. On
  the shipped confocal at 10 uM, EGFP now reads 594 counts per pixel (it
  read 369) and fluorescein 999 (it read 574); on the two-photon rig EGFP
  reads 177 (it read 160). Camera rigs are not affected. Your profiles
  open as before and show the new figures.
- The dark theme on Windows 10. There the window stayed light whatever
  View -> Theme said, because the style Qt draws with on Windows 10 has no
  dark look. On Windows 10 the dark theme is now drawn with Qt's own Fusion
  style; on Windows 11 nothing changes. Help -> Report a problem says which
  style the window is drawn with.
- What each control is. The dwell, the exposure, the zoom, the field and
  the image's size say what the figure is, what changing it does, and
  where it comes from (the dwell from your scan speed: read it off your
  acquisition software or protocol); the sliders had no tooltip but their
  range. Every button, slider and box
  of the rig's panels and every column heading of its tables has a tooltip,
  and longer ones are set as a paragraph.
- What the words in Results mean. Rest the pointer on counts/px, SNR, or
  any row of the step-by-step table (photon flux, saturation, effective QE
  and the rest) for what it is.
- A line between the three rig-type buttons and the two stand buttons
  (upright, inverted) in the Microscope panel: they are two settings.
- The rig's panels are taller and the chart under them shorter: they have
  the height they ask for, up to 83% of the column (it was 66%), and keep
  it as you change rig or add dyes. The Sample and Detection tables ask
  for four rows at most, with a scroll bar past that: a rig seldom has
  more than four dyes or detectors. Once you drag the divider under the
  panels, or the one under the diagram, the heights are yours until View
  -> Reset layout. If you had dragged one of them in an earlier version,
  set it once more: heights saved before 0.1.14 are worked out afresh.
- The picture is of a cell. The virtual scan images a pyramidal neuron,
  drawn in micrometres, in place of the round blobs, so the picture
  follows the field of view and the pixel: on the confocal, zoom 4 shows
  the soma, 53 um across, and zoom 1 shows 212 um of the cell with nothing
  finer than a pixel in it. The neuron is drawn by rule and is not a
  reconstruction of a real cell. Its spines (about 11,000, each its own
  size, standing out all round the dendrites) and its axon (an initial
  segment, thin collaterals, varicosities) are drawn to published
  measurements of rat and mouse pyramidal cells; the user guide's section 9
  gives the papers. The rest of it is round figures. A small picture is
  centred beside the soma, where a branch of a dendrite, spiny by then,
  turns back past it and an axon collateral ends in a bouton: at zoom 20
  on the confocal (10.6 um) the picture holds part of the soma, spines and
  a bouton.
- The pictures are in Results. Each channel that is on has a section of
  Results: a small picture, 128 px across and larger in a wide panel
  (double-click it for the Image window, which shows it large), and beside
  it the channel's name
  and a line or two for each dye (its counts and SNR, its share of what
  the channel reads, and the share of its own light that lands there), any
  transmitted light, and what the channel reads in all; with two or more
  dyes, after a line, the single-dye controls' figures for that channel:
  each dye's share of what the dyes give it, estimated and as the beads'
  noisy picture reads (where no transmitted light reaches the channel, the
  estimated share is the dye's share of the reading above it). The
  merge and which dye is where come first, the ratio after the channels.
  The strip of pictures beside the bench is gone. Nothing in Results is
  wider than the panel at 1366 x 768: until now the third channel's column
  was cut at its edge there.
- Zoom, field and image, on every rig. No rig has a pixel slider any more.
  Each has a zoom, 1 to 50; a field of view, which you can type; and an
  image size, picked from a list or typed as one number or two (600, or
  1024 x 256), from 16 to 8192 pixels a side. The pixel resolution is read
  beside the field: the field of view over the pixels along the image's
  longer side. Only the zoom and the objective change the field of view;
  the image's size does not. Typing a field sets the zoom that gives it.
  The largest field follows the objective: the rig's field number (18 mm;
  Rig -> Field number... changes it) over the square root of two and the
  magnification, 212 um behind a 60x. Fit another objective and the field
  and the pixel change with it. On a scanning rig the line also says how
  many pixels wide the laser's focus is.
- On a camera rig the field number is the camera's: its sensor's longer
  side times the square root of two (a square sensor's diagonal). The
  shipped widefield rig has 18.83 mm (2048 pixels of 6.5 um): 666 um behind
  its 20x in pixels of 0.325 um, as before. The Zeiss stand has its
  Axiocam 705's own 2464 x 2056 pixels of 3.45 um: 425 um across in pixels
  of 0.1725 um, as before. The zoom on a camera rig stands for a
  magnification changer or a camera adapter. Counts on a camera rig go
  with the pixel's area, so twice the zoom, or twice the pixels along the
  image, leaves each pixel a quarter of them.
- The picture is always the whole field of view. It has a pixel for every
  pixel of the image up to 1024 along its longer side; a larger image is
  drawn with 1024, each the mean of the image's pixels it covers, and every
  figure quoted is still for one pixel of the image. An image that is not
  square gives a picture of its shape.
- A rig you saved before keeps its pixel. A scanning rig opens with 512
  pixels a side and the zoom that gives its pixel; a camera rig with 2048
  a side and that zoom, or at zoom 1 with the field number that gives its
  pixel where 2048 of them span more than 18 mm.
- On a widefield rig the lit field is a setting of its own, not the field
  of view. A rig of your own with none on file starts at 200 um as before;
  where it images more than it lights, its picture is dark outside the lit
  square: set the lit field to your stand's. It goes no wider than the
  objective shows (its field number over its magnification), where the
  library has the objective's field number.
- WIDEFIELD FIGURES ON THE SHIPPED RIGS HAVE CHANGED. The shipped widefield
  rigs now light all they image: the halogen rig and both rigs of the IX73
  profile 665.6 um, the Zeiss stand 425.1 um (all three lit the middle
  200 um before). The same lamp power over the larger patch gives each
  pixel 11 times fewer counts on the halogen rig and the IX73 rigs, and
  4.5 times fewer on the Zeiss stand.
- Where each dye is. The Sample table has a third column, "where": cytosol,
  whole cell, nucleus, membrane, mitochondria or vesicles. Double-click it
  to choose. DAPI, Hoechst, MitoTracker, DiI, LysoTracker and their like
  start where they are sold for, everything else in the cytosol. It is
  saved in the profile. A stain that starts in the membrane starts at
  100 uM, its concentration in the membrane itself; change it as you would
  any other.
- What a pixel holds. A new section of Results, for the dye and channel on
  show: what a pixel takes its light from, how much of that the dye's part
  of the cell fills, and the counts and SNR of that pixel beside the figure
  for the dye spread evenly. On a scanning rig the tables for evenly spread
  dye do not change with the zoom or the image's size, because the light in
  a pixel comes from the laser's focus; what a small structure reads does
  change, and this is where it shows.
- The Image window: View -> Image window (Ctrl+I), or double-click the
  small picture beside a detector. Each channel large, the merge of them,
  the ratio, and a scale bar; beside the picture, how the channel is shown:
  its histogram with a black and a white level to drag or type, a gamma,
  its colour or grey, Auto and Reset (every channel starts on Auto, and the
  profile keeps the rest). Drag the picture to move over the
  cell or the beads. It stays open beside the main window. A picture
  enlarged keeps its pixels square, there, in Results and in the small
  picture beside a detector. A double-click on a picture in Results opens
  it on that picture.
- Transmitted light. A transmitted-light channel's picture shows the
  unstained cell in brightfield, phase contrast or DIC, chosen in the Image
  window and kept with the rig. Its brightness is the engine's estimate;
  the cell's refractive indices and the methods' settings are illustrative.
- Every detector counts everything that reaches it: the dyes' light, and
  the light of any lamp or laser that comes on through the specimen to it,
  as far as its filters pass it. A camera rig gives brightfield, phase
  contrast or DIC this way: drag a condenser and a lamp from the library
  onto the two places under the specimen, and the camera's picture is the
  lamp's light through the cell, with the dyes' light in it; choose the
  contrast in the Image window and the lamp's power in the Excitation
  table. Results lists it as "transmitted light" in what each channel
  reads, and every SNR counts it as background. A lamp under the specimen
  that is left on is in the beads' readings too. The confocal's T-PMT is
  counted by the same rule: its beam is as before, and it now takes in the
  little of the dyes' light that reaches it besides.
- Transmitted-light lamps in the library (search it for "transmitted"):
  Evident's, Zeiss's and Leica's, as each maker names them, and CoolLED's
  pT-100-WHT, which fits most stands. Where the maker publishes a spectrum
  (Evident's True Color LED and its halogen lamp with a daylight filter,
  CoolLED's pT-100-WHT) the curve is read off the maker's picture; where
  not, it is the library's generic halogen or white LED, and the lamp's
  notes and every estimate that uses it say so. Microwatts are the range
  for a camera: on the shipped widefield rig 10 uW of the white LED gives
  about 38,000 counts a pixel in 50 ms.
- The Custom wavelength (edit me) source can be set to any wavelength: in
  the Excitation table's nm cell, or on the track under the table, which
  runs across every wavelength a dye in the library can be excited at
  (200 to 1404 nm). It was fixed at 500 nm.
- The single-dye controls are beads, 10 um across, one for each dye and
  one with every dye, 20 um apart: choose them as the specimen in the
  Image window. They are imaged as the cell is, so the zoom, the image's
  size and the focus act on them alike (they were round blobs that no
  zoom or image size changed). The bleed-through figures are read off the
  beads in view, whichever specimen is on show; a bead out of view, or
  with no pixel wholly inside it, gives "no reading".
- Help -> Report a problem now also says how long the last refresh of the
  window took. If the window feels slow with a large image, that line is
  what to send.
- Each copy reads its own library. Started from a shortcut whose "Start in"
  folder was an older version's, the program read that folder's
  fluospec.fsvpack: the new program on the old library. It now reads the one
  beside it first.
- A profile that names parts this library does not have says so. A window
  lists them when the profile opens, with the rigs they are in and the
  library file that was read; light stops where they are named. (With
  0.1.13 an end user's IX73 cubes showed empty, on an older library, and
  nothing said why.) Saving such a profile keeps those parts in it, so it
  opens whole again with a library that has them; before, saved, it could
  become a file the program would not open. Help -> Report a problem lists
  them too, and names the library file.
- The Olympus IX73 profile in the userdata folder: each of its two rigs
  now has the stand's halogen bulb and a 0.55 NA condenser above the
  specimen, the bulb's line last in Excitation and unticked (tick it to add
  its light; its 0.001 mW is an example), and open positions for your own
  parts: one more in the filter cube turret and one in the OptoSplit, and
  three more in the nosepiece (open 1, open 2, open 3). With the bulb off
  its figures are as before.

New in 0.1.13
-------------
From the first users of 0.1.12: a turret had the number of positions it
came with, a part could only be put in the position that was in the light
path, and nothing showed what a turret held.
- Every turret has a window of its own. Click the turret's name in the
  Microscope panel (it is underlined), or right-click its n/N tab on the
  bench, or use Rig -> Set up a turret. It draws the wheel with its
  positions numbered and lists what each holds, for a cube turret, a filter
  wheel and a nosepiece alike. It stays open beside the main window.
  - Positions: type how many, 1 to 24. More are added empty. Fewer takes
    empty positions off the end; a position that holds a part is never
    dropped by a change of number.
  - Drag a filter set (cube turret), a filter (wheel) or an objective
    (nosepiece) from the library onto a position, in the drawing or in the
    list. For a cube, a single filter goes on the Exciter or Emitter cell
    of the list.
  - Drag one position onto another to swap them. What is in the light path
    stays in it.
  - Double-click a position to turn it into the light path. Delete empties
    the selected one.
  - The turret's name is typed in this window now. (A double-click on the
    name in the Microscope panel used to rename it; a click there opens
    the window.)
- An empty position is a real one, called "open", and can be turned into
  the light path: an open wheel position passes everything; with an open
  cube position there is no dichroic, so the lamp does not reach the
  specimen; with an open nosepiece position there is no objective, nothing
  is counted, and the diagram's notes and Results say so.
- A rig can be given more turrets. The library has a Turrets heading with
  an empty Filter cube turret, Filter wheel and Nosepiece: drag one onto an
  empty cell of the bench and it is a new turret of the rig, with six open
  positions, and its window opens to fill them. A cube turret takes three
  free cells (the one it is dropped on, the one to its left and the one
  above). Deleting a turret's cells from the bench removes the turret.
- Olympus (Evident) filter cubes are in the library: 25 filter sets under
  Filter sets, vendor "Evident (Olympus)", named as Evident names them
  (U-MWIBA3, U-FBW, U-FGFP, ...). Search "evident", "U-M" or a
  fluorophore. Evident publishes only nominal bands for them ("475/30x,
  505DM, 530/40m") and no curves, so each part is an IDEALISED band or edge
  drawn from those figures: grey in Component details, "(idealised)" in the
  chart's legend, and named under "Assumptions and missing data" in
  Results. Treat counts through them as rougher than through a set with
  measured curves.
- An estimate now says when a curve it used is idealised. It did not
  before; the few idealised parts the library had were marked everywhere
  else.
- Six more idealised filters and two more Olympus cubes, from a user's own
  inventory, for parts no maker has a curve for: D520/30m, D525/30m,
  D610/40m, D630/50m and E390LP (named as Chroma's discontinued D and E
  series are), a 380/20 exciter of no recorded maker, and two Olympus cubes
  as their labels read where the label's dichromatic mirror is not the
  catalogue's: "U-FCFP as labelled, DM455" and "U-FYFP as labelled, DM515",
  beside Evident's own entries for the two units.
- A profile that has a rig of its own opens on that rig (File -> Open
  profile, or Saved profiles), and the status line names it. It used to
  open on whatever rig was at the same place in the Rig list.
- The list of rigs says that it is one. The box under the rig buttons has
  the word "rig" in front of it; opened, it shows every rig's name whole.
  Rig -> Show a rig is the same list, with the rig on show ticked. "Duplicate
  this rig..." is now "Save as a new rig...": it adds a copy of the rig
  shown to the list under a name of its own, which is how a second
  configuration of one microscope is kept to come back to. Save profile
  keeps every rig in the list.
- CoolLED's pE-800 and pE-800fura are in the library, a light source for
  each channel ("CoolLED pE-800fura, 340 nm channel", ...). Put one light
  source's channels in one cell of the bench and tick the ones that are on.
  CoolLED publishes these spectra as pictures only, with no wavelength
  scale, so they are DIGITISED and good to about 5 nm; Results says so.
  (The pE-800's 470 nm channel is Chroma's data.) The two excitation
  filters CoolLED supplies with the pE-800fura, BP340/20 and BP380/20, are
  under Filters, digitised from the charts in CoolLED's manual.
- The window for a cell of light sources shows every source when there are
  many (an eight-channel light source): the ports shrink to fit.
- Results: under "Showing ... in ...", every dye on the stage is listed with
  the channels as links ("EGFP in OptoSplit long (L), OptoSplit short
  (S)"): a click shows that pair in the tables that are for one pair (What
  each optic does, Power for SNR, step by step). Opening a profile or
  showing another rig, the channel is the one that reads the selected dye
  most; it used to be the first channel, which could be the dye's
  bleed-through.
- Results: "Power for equal readings", beside the concentrations for equal
  readings. With the concentrations as they are, the power of each line
  that is on at which the selected channel and each other one would read
  the same. Worked out by the same estimate, two-photon lines and
  saturation included. ">10 W" means ten watts is not enough; a dash, that
  no power up to ten watts does it.
- Results, Power for SNR: a line whose name gives its wavelength no longer
  repeats it ("470 nm, at 470 nm").
- One profile comes in the userdata folder: "Olympus IX73 with OptoSplit",
  an Olympus IX73 with a CoolLED light source, a Cairn OptoSplit and an
  ORCA-Flash4.0 V3, as two rigs (one with the pE-800fura, one with the
  plain pE-800). File -> Saved profiles lists it; the program still starts
  on Default. The light powers in it are examples, and what was assumed is
  in each rig's notes: set them to your own microscope.
- A turret can also be made of parts that are on the bench: right-click a
  filter (Put this filter in a filter wheel), an objective (Put this
  objective on a nosepiece), or a selected dichroic with its filters (Make
  a cube turret of these). "Take the turret apart" in its window is the way
  back.
- The + and - over the turret table: + puts the selected set in the
  turret's first open position, or adds one when none is open; - takes the
  cube out and leaves its position open. (- used to remove the position.)
- Light sources sharing a cell have a window too: right-click a source on
  the bench, or a line in Excitation, and choose "Set up this source", or
  use Rig -> Set up the light sources. Drag a light source from the
  library onto the empty port to add it, or onto a source to take its
  place; tick, power and name in the list.
  - "One at a time" makes the cell one port that takes one source at a
    time, like a lamphouse with a halogen or a mercury arc on it: switching
    one on switches the others off, in the window and in the Excitation
    table. Unticked, the sources are combined and all that are ticked are
    on, as before. The shipped rigs are unchanged: the widefield rig's two
    lamps are a combined source until you tick it.
- Fixed: with a nosepiece turned away from the objective a rig came with,
  Results said the light was "collected through ..., not the illuminating
  objective", and the focus was worked out for the objective the rig came
  with. The objective in the light path is the one used now. No count on
  the shipped rigs changes (the two with a nosepiece are widefield rigs,
  and every position of both gives the counts 0.1.12 gave); the note is
  gone. A scanning rig given a nosepiece focuses through the objective
  that is in the path.
- A profile saved by 0.1.13 opens in 0.1.12, which reads a "one at a time"
  port as a combined source with the same ticks.
- The manual (USER-GUIDE.pdf, Help -> User manual) is rewritten. It says
  how to use the program and nothing else: the window, a ten-minute
  walk-through, the rig, turrets, light sources, detectors, the sample, the
  bench, the chart, Results, the library, profiles, and every key and mouse
  action. Each panel and window has a picture, taken from the program
  itself, with its controls numbered and explained in the list under it.
  The first page says which version this is and when it was built, who
  wrote it, what it needs to run, and its license. What an estimate
  assumed, and what it had nothing on file for, the program says itself:
  "Assumptions and missing data", at the foot of Results. It also pictures
  the right-click menus of the bench and the Quick start window, says
  whom to send a problem report to, and leaves no line of a paragraph
  alone at the top or the foot of a page.
- Help -> Quick start named the Rig menu's "Duplicate this rig", which is
  "Save as a new rig" since 0.1.13; it now says so.
- The program is free software under the GNU General Public License,
  version 3 or later (LICENSE.txt). Help -> About FluoSpecViewer says so,
  with the author's name and address.

New in 0.1.12
-------------
0.1.11 was used for the first time by someone who had not read the manual.
What went wrong for them is fixed, and what they could not find is now in
reach.
- Fixed: on a rig just switched to, the wavelength box and slider under the
  Excitation table moved and the laser stayed where it was until a row was
  clicked in the table.
- Fixed: a detector that no light reaches (its dichroic taken out, say) was
  still given counts, as if nothing stood in its path. It reads nothing now,
  Results says "nothing on the bench brings light to it", and the chart
  draws no curve for it.
- Fixed: the mouse wheel over the turret table turned a turret, and Ctrl+Z
  did nothing while the cursor was still in the Fitted box. The table shows
  all its rows, the wheel scrolls the panel, and Ctrl+Z undoes.
- Fixed: the fitted view of the two-photon rig cut off the start of the
  objective's and the condenser's names.
- Fixed: on your own copy of a filter, typing a new centre or width renamed
  its band and moved none of its light, because the copy kept the maker's
  measured curve. Those rows are locked while a measured curve is attached,
  and say why; "Idealised band instead of the curve..." under the details
  gives the curve up, and the band is then what you type, drawn as you type.
  The part's notes then open by saying the curve was given up.
- Fixed: every widefield estimate assumed a lit field 200 micrometres
  across and said so nowhere. It is the "field" control in the Microscope
  panel now, 200 to begin with, and the notes give it. On a widefield rig
  the pixel and the field follow the objective's magnification when you fit
  another.
- A list of rigs by name in the Microscope panel, and a Rig menu: Duplicate
  this rig (the way to add your own microscope: copy the nearest example,
  then change its parts), Rename, Put back as shipped, Delete.
- The program starts where you left off: in the same profile, on the same
  rig. A very first start fills the screen, shows the confocal, and opens
  the Quick start over the right of the window, clear of the rig panels,
  once.
- The manual is USER-GUIDE.pdf in this folder, and Help -> User manual
  opens it. The Quick start stays open while you work.
- Results says at its top which dye and channel its lower tables are about,
  and how to choose another.
- "One line at a time", beside the + and - buttons of Detection: sequential
  acquisition, each channel read with its own line alone ("read with",
  under the table while it is ticked).
- A confocal's channels say that the pinhole is not modelled: it is taken
  as passing all the in-focus light.
- Figures are written out up to a million (630, not 6.3e+02); units read uM,
  um and us with a proper micro sign; the chart's readout beside the pointer
  is in per cent, like its axis, and gives a blocked wavelength as "<0.01%".
- The columns share the window's width and follow it when it changes, so a
  wide screen gives the library, the rig panels and Results more room. Drag
  a divider and the widths are yours; View -> Reset layout hands them back.
  The rig column is always wide enough for its panels, and the library is
  never squeezed under 200 pixels.
- The Excitation, Sample and Detection tables keep up to three rows in view
  however short the window; the rig panels then scroll as one column.
- The boxes beside the sliders write a figure without padding zeros
  (0.05 mW, 2 us), a slider sets a round figure (three significant figures;
  type into the box for more), and in a narrow panel a box gives up its
  arrows before it cuts its figure. Hovering over a name that a narrow table
  has cut short shows it whole.
- A filter or dichroic clicked on the diagram is picked out on the chart.
- File -> Export results (a web page or plain text) and File -> Export
  diagram as PNG. These and the chart's PNG and CSV exports open in your
  Documents folder, then in the folder the last export went to (they used
  to open in the program's own folder).
- Fixed: parts selected on the bench stayed selected, by position, on the
  next rig switched to.
- Fixed: after everything of your own had been put back or deleted, Save
  answered "Nothing of your own to save yet" and left it in the profile, to
  come back at the next start.
- A new message on the status line is picked out for a moment.
- On Windows 11 the bar marking a selected table cell no longer covers the
  first letter of its text.
A profile saved by 0.1.12 opens in 0.1.11, which ignores what is new in it.

New in 0.1.11 (for users of 0.1.10)
-----------------------------------
Two additions asked for after 0.1.10.
- A light source's box shows which side it emits from, as a detector's
  shows which side it collects at: a bright edge on that side, bright when
  its light reaches the specimen, in the warning colour when it does not,
  faint when it is switched off. Hovering says it in words.
- Several light sources can share one cell as a combined source, each still
  a line of its own with its own tick, wavelength and power. Hold Shift
  while dropping a source from the library onto a source on the bench to
  add it (a drop without Shift still replaces). The combination is one box
  with a row per source, greyed when that source is off, and one beam
  striped with the sources that are on. A click on a row shows that source
  and selects its line, so the power slider sets it alone. Dragging moves
  the whole combination and R turns it whole; hold Alt while dragging to
  pull one source out, or right-click -> "Take ... out of the combined
  source". The widefield rig's halogen and mercury lamps are drawn this
  way.
- Fixed: the Microscope panel's "dwell" label was cut to "dwe" on some
  Windows displays.

New in 0.1.10 (for users of 0.1.9)
----------------------------------
What the first testers of 0.1.9 asked for, and two faults found while
answering them.
- Fixed: a light source moved so that its beam no longer reaches the
  specimen still lit it in the results, the virtual-scan pictures and the
  transmitted-light detector, although the diagram drew no beam for it. A
  line whose light never gets to the specimen now contributes nothing, just
  as if it were switched off, and its notes say so. (The shipped rigs give
  the same figures as before: every line on them arrives.)
- Fixed: on the confocal, with one laser moved off its mirror, the other
  laser's beam was drawn only as far as the first cell out of its box. It
  is drawn all the way to the specimen now.
- Fixed: on the widefield rig, grabbing the lamp you can see (the halogen)
  moved the switched-off mercury lamp stacked behind it, so the beam did not
  follow. The lamp in front now takes the click.
- While you drag a part, the diagram shows where the light would go if you
  let go there, with the parts turned as the drop would turn them.
- A detector's box shows which way its sensor faces: a bright edge with a
  short arrow into it, bright when light reaches it and in the warning
  colour when none does. Hovering says it in words.
- The selected excitation line has a power slider under the wavelength one:
  logarithmic, from 0.1 uW up to the source's rated power (100 mW for the
  confocal's two lasers, 2500 mW for the MaiTai), or to 1 W where the library
  has no rating. One drag is one Ctrl+Z.
- The library search takes words with * and ? as wildcards ("ET*50m",
  "semrock 525"), each word to be found in a part's name, part number or
  vendor. The .* button beside the box switches it to a regular expression
  (it only took regular expressions before, where "*50m" is not valid).
- A click on a part in the diagram shows it in Component details and leaves
  the library's selection and search as they were. A double-click selects
  it in the library. Turning a part is now R, or right-click -> Turn (a
  double-click used to turn it).
- The rig panels are two to a row: Microscope beside Excitation, Sample
  beside Detection, and at the foot About this diagram beside the Spectra
  legend. At 1366 x 768 every rig panel is in view without scrolling; each
  row's divider moves on its own and is remembered.

New in 0.1.9 (for users of 0.1.8)
---------------------------------
The last small gaps of the beta, closed.
- Your sample is saved with your profile: the dyes on the stage, their
  concentrations and the SNR target for the power table. Opening the
  profile, or starting on it, puts them back. The dye the program picked
  for a rig is not kept (it follows the rig); once you add, remove or
  retype a dye, the sample is yours. A profile saved by 0.1.8 simply has
  no sample in it.
- Undo is one history per rig: Ctrl+Z undoes the last change to the rig
  you are looking at, never one made on another rig.
- The results panel can search the library for whole filter sets for the
  selected dye (a link under the emission-filter ranking): exciter,
  dichroic and emitter ranked together, with the rig's own lasers and the
  channel's own detector. With several dyes on the stage it ranks for
  separating them. Nothing on the rig is changed.
- Dragging the specimen across the bench and back puts every part back as
  it was. Before, the two-photon rig's pickoff could come back drawn the
  other way, and the confocal could come back with neither laser reaching
  the specimen.
- The chart's legend calls a dye's dashed curve its "1P excitation" (it
  said "1P absorption", though most are excitation scans). On the light
  theme the yellow and green curves are darker, so every curve stands out
  from the white.
- View -> Theme ticks the theme on screen.
- A detector collects only the light arriving at its face. Turn one away
  from the light and it collects nothing, and the notes under the diagram
  say so; it used to collect from any side.
- A turret position can be renamed: type over its name in the Fitted box
  and press Enter.
- Component details say where each of a dye's figures came from
  (extinction coefficient, quantum yield, lifetime, two-photon figure) in
  the Where from column, not only in the notes.
- Data: Alexa Fluor 488's, 647's and 680's excitation and Alexa Fluor
  680's emission are Chroma's curves again, as they cover more of the
  spectrum than Thermo Fisher's (Thermo's is kept beside each). Alexa Fluor
  647 now reads 51 counts per pixel in the halogen widefield's GFP cube
  (it read none), and 7.5 % less on the confocal. DsRed, DsRed2, AsRed2,
  ZsYellow1 and mKillerOrange have FPbase's extinction coefficients, so
  they can be estimated on a one-photon rig.

New in 0.1.8 (for users of 0.1.7)
---------------------------------
The library, mostly: more parts have their makers' own curves, and more dyes
can be counted.
- Semrock's filters and dichroics are Semrock's own curves: its typical
  measured spectrum where Semrock serves one (453 parts), a measured record
  that is not titled as the typical one (36), one coating run's DiskMapper
  record (18), and Semrock's design curve only where that is all it serves
  (54). Each part's Where from says which. 66 current Chroma parts that had
  no curve now have Chroma's.
- Zeiss's filters, dichroics, 217 filter sets and 25 light sources, as
  Zeiss's own data (the Colibri 7 LEDs included).
- 1041 objectives: 161 Evident, 125 Nikon and 752 Zeiss, many with
  transmission curves read off the makers' charts (marked digitised); the
  rest are taken as a flat 0.90 and say so. An objective no longer blocks
  beyond the end of its curve: it passes what it passes at that end, and
  the estimate says when that is used. The two-photon rig's 25x water
  objective has Nikon's curve.
- Zeiss's Axiocam cameras (305, 506, 702, 705, 712, 807 and 820 mono) with
  their quantum efficiency from Zeiss's brochure, and a fourth example rig,
  a Zeiss widefield (HXP 120 V, four cubes, Axiocam 705 mono, five
  Plan-Apochromat objectives; its 10 mW at the sample is an example). The
  H10770PA-40 photomultiplier has a real QE curve instead of a placeholder:
  its photocathode's, from Hamamatsu's H16722 sheet.
- Dye curves from the dyes' makers: 65 dye states use Thermo Fisher's own
  curves and 34 ATTO dyes ATTO-TEC's.
- 158 of the 218 dyes from Chroma's Spectra Viewer can now be estimated on
  a one-photon rig (127 in 0.1.7), with extinction coefficients from the
  makers' own tables (Thermo Fisher's Molecular Probes Handbook, AAT
  Bioquest, ATTO-TEC) and a few from PhotochemCAD. The calcium indicators
  (fura-2, indo-1, fluo-3, fluo-4, rhod-2, Calcium Green-1, Oregon Green
  488 BAPTA-1) have quantum yields, from the papers that made them and the
  Handbook, so they are no longer counted as if every absorbed photon came
  out: fluo-4, for one, reads 0.14 of what it did. More dyes have
  lifetimes. Each dye's notes name the file every figure came from.
- Some figures changed: DAPI's are now Thermo Fisher's (24,000 /M/cm at 358
  nm, quantum yield 0.34 on DNA; FPbase's 27,000 and 0.58 before), which
  alone halves DAPI's estimates; Rhodamine 6G's quantum yield is methanol's,
  0.93.
- Two-photon: GCaMP6f has a two-photon spectrum (both states), from
  Janelia's measurements. EYFP comes twice, named by where its two-photon
  data come from: "EYFP (2P: Blab et al. 2001)", one published figure (25
  GM at 960 nm) held flat, and "EYFP (2P: Spiess et al. 2005)", a published
  spectrum scaled to that figure. They share everything else; pick the one
  you want. mEGFP has a published figure of 300 GM at 960 nm, labelled
  with its authors (Rizzo et al. 2006); it is about ten times EGFP's, and
  its notes say so.
- The window: each dye has one colour for all its curves; dye names are
  shown in full in the results; Component details wraps long text instead
  of scrolling sideways.
- The window opens on the best dye for the rig that is not an upper bound.

New in 0.1.7 (for users of 0.1.6)
---------------------------------
- Extinction coefficients, and mostly quantum yields, for 127 of the 218
  dyes from Chroma's Spectra Viewer, so a one-photon rig can now estimate
  them: the fluorescent proteins and many dyes (ATTO, Janelia Fluor HaloTag
  conjugates, CAL Fluor, Quasar, Cy3B, Cy5.5) from FPbase's records, the
  Alexa Fluor dyes from Thermo's Molecular Probes Handbook. Each dye's notes
  name the file every figure came from. On a one-photon rig 95 of the 264
  dyes still cannot be estimated, among them the calcium indicators, the
  membrane and organelle stains and the Qdots, for which no figures were
  found yet. Where a dye's curve and the
  source disagree about where its absorption peaks (DsRed, DsRed2, AsRed2,
  ZsYellow1, mKillerOrange), no extinction coefficient was entered, and the
  notes say why.
- Upper bounds are marked. A dye with no quantum yield on file is counted
  as if every absorbed photon came out, and one with no lifetime as if it
  never saturated. Such a dye is estimated like any other, but the results
  now say "Upper bounds:" above the tables, naming it and what it lacks,
  and its Component details have an "estimates" row saying the same. They
  can come out brighter than a fully described dye: on the confocal's red
  channel Cy3B, CAL Fluor Red 590 and Quasar 570 now read highest for that
  reason.
- Lifetimes for ATTO 488, 550, 565, 594 and 647N, JF549 and JF646, so their
  saturation is now modelled and some estimates drop: ATTO 565 on the
  confocal's red channel reads about half what 0.1.6 showed.
- Rhodamine 6G and Rhodamine B have quantum yields (0.95 and 0.45); their
  two-photon estimates had counted every absorbed photon as emitted.
- The dye the window opens with is the best one for the rig shown, and it
  follows the rig until you change the sample yourself. In 0.1.6 switching
  to the confocal kept mWasabi, which the confocal could not estimate.
- On a two-photon rig the spectra chart runs past 1150 nm when a dye's
  two-photon spectrum or a tunable laser goes further, so the far-red Alexa
  Fluor and Cy dyes' spectra (1219-1319 nm) are drawn.

New in 0.1.6 (for users of 0.1.5)
---------------------------------
- 218 more dyes and proteins, from Chroma's Spectra Viewer. They come with
  their excitation and emission curves and nothing else (no extinction
  coefficient or quantum yield), so they are for comparing spectra with
  filters and with each other: on a one-photon rig the results say they
  cannot be estimated, and what is missing. Eight curves already in the
  library were replaced by the viewer's where it covers more of the band
  (Alexa Fluor 488, 555, 647 and 680, DAPI, ATTO 594 and 647N); each dye's
  notes say which and why.
- Two-photon spectra for 36 dyes, from published papers: most read off the
  papers' plots and marked "digitised", three read from a table, and
  mNeonGreen's a published curve scaled to its one measured value. A
  two-photon rig draws them on the chart, and the estimate now follows the
  spectrum's shape instead of holding one published value flat. Some
  estimates move a lot: at 920 nm tdTomato reads about 2.5 times lower and
  mCherry about 19 times lower than in 0.1.5, which had used their 1050 and
  1080 nm values; the two-photon rig now opens on mWasabi.
- Where a dye's two-photon spectrum was not measured at the laser's
  wavelength (the far-red Alexa Fluor and Cy dyes were measured only from
  1219 to 1319 nm), the results say it cannot be estimated there instead of
  showing zero.
- mCitrine's two-photon values were Citrine's, a different protein; they are
  corrected.
- Component details shows where each of a dye's curves came from, including
  its two-photon spectrum, and whether that is an action cross-section.

New in 0.1.5 (for users of 0.1.4)
---------------------------------
If you used 0.1.4: anything typed into Component details there one key at a
time kept only its first character -- names and numbers alike, so "525.5"
became 5. Check any part you changed that way. The library's Origin column
marks it "edited by you" (a library part; its details now offer "Put the
library's version back") or "added by you" (a part of your own).

Also in 0.1.5:
- Dark by default, whatever Windows is set to: the program is mostly read in
  a darkened microscope room. View -> Theme switches to Light, or to
  following Windows. The spectra chart follows the theme, so in the dark
  theme it is dark too, and PNG exports are saved as the screen shows them
  (switch to the light theme first for a white figure).
- In 0.1.4 on a dark Windows desktop, the chart's buttons (zoom, fit, log,
  legend, PNG, CSV) were white on the white chart. They can be read in
  either theme now, and so can the Spectra legend panel and the coloured
  text in the other panels.
- Library parts are read-only: duplicate one to change it. Lines, channels
  and turrets can be renamed.
- Help -> Quick start lists the mouse and keyboard controls in a table.

Your work
---------
Profiles -- your own parts, edited figures, loaded curves, rigs, groups -- the
window layout, and where you left off (the profile and the rig the next
start opens on) are kept in the "userdata" folder beside the exe, so they
travel with the stick. Deleting that folder makes the program keep profiles
in your Windows application-data folder instead (%APPDATA%\FluoSpecViewer)
and the window layout in the Windows registry, like an installed program
would.

Reading
-------
USER-GUIDE.pdf is the user manual: how to use the program, panel by panel,
with a picture of each panel and window, its controls numbered and explained
under it, a ten-minute walk-through and every key and mouse action. Help -> User
manual in the program opens it. Help -> Quick start is a short summary, with
the mouse and keyboard controls in a table.

Reporting a problem
-------------------
Help -> Report a problem copies a block of text to the clipboard -- which
build, which data and from which file, which rig, any problems the bench
reported, and any parts the profile named that the library lacked. Paste it
into your message along with what you did, what you expected, and what
happened instead. Nothing is sent anywhere automatically.

What is in the folder
---------------------
FluoSpecViewer.exe   the program
fluospec.fsvpack     the library: dyes, filters, dichroics, sets, detectors,
                     objectives, light sources, and the rigs on file
fsvpack.exe          command-line tool: "fsvpack info fluospec.fsvpack" lists
                     what the library holds; "fsvpack validate" checks it
Qt6*.dll, platforms\, styles\, imageformats\, iconengines\, ...
                     the Qt runtime the program is built on
msvcp140.dll, vcruntime140.dll, ...
                     the Microsoft Visual C++ runtime
userdata\            your profiles and settings (see above), and one
                     profile to start from, ix73-optosplit.fsvprofile
USER-GUIDE.pdf       the user manual
LICENSE.txt          the program's license: the GNU General Public License,
                     version 3
THIRD-PARTY.txt      what in this folder is not the program's own, and under
                     what terms
LGPL-3.0.txt         the license of the Qt libraries
