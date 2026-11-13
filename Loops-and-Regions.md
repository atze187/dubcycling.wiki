# Loops and Regions

Dubcycling plays two stereo loops. **Loop 1** is the master: it plays all the time and follows the host's song
position. **Loop 2** is the slave: it never runs on its own, only its regions are played, one at a time, when a
[[rule|Rules]] picks them. Both loops are time-stretched to the host tempo, so they stay in time with the host and
with each other.

![Loop 1 and Loop 2 lanes with region boundaries, beat grid, playheads and the insert strip](images/loops-regions.png)

## Loading a loop

Click **LOAD** in the loop's header and pick a file, or drag a file from your file manager onto the lane.
Accepted formats: **wav, mp3, flac, aif, aiff**, mono or stereo.

- Loading into an empty slot (or one without regions and rules) happens at once.
- **Replacing** a loop that has regions or rules asks first (*Replace Loop 1?*): its regions and **all** rules,
  including those between Loop 1 and Loop 2, are deleted. Loop-2 effect switches go with its regions; the effect
  slider settings stay.
- A file that cannot be read is refused with *Not loaded: …* in the status field; the slot is unchanged.

The plugin stores only a reference to the file (path, name and a hash of its content), not the audio itself.
See [Missing files](#missing-files).

## Bars and tempo

**BARS** is the length of the loop in whole bars (1–256). When you load a file it is suggested from the file's
length and the host tempo (120 BPM if the host has sent none yet). Correct it with the arrows or by typing a number.

The plugin stretches the loop so that its bars fill exactly that many host bars, and follows tempo changes live.
If the bars are wrong, the loop plays at the wrong speed: twice as fast with half the bars, and so on.

If the loops have different lengths, they still line up: the combined length is the least common multiple of both,
shown as *Cycle: n Bars* in the top bar (3 and 4 bars give a 12-bar cycle).

## Regions

A region is the part of a loop between two boundaries. A loop without boundaries is one region.

| Action | How |
|---|---|
| Add a boundary | Double-click in the lane |
| Remove a boundary | Double-click on it |
| Move a boundary | Drag it |
| Free placement | Hold **Shift** while you add or drag |
| Select a region | Click it |
| Hear a region | Right-click it |
| Rename a region | Double-click its name (bottom left in the lane) |

Rules, names and effect switches **move with their regions**: adding a boundary splits a region (the new right
half keeps the effect switches of the old region), removing one merges two regions and keeps the **left** region's
rule and name. Dragging a boundary changes nothing but the boundary.

## Beat grid

The lanes show a grid in quarter-note beats: faint lines per beat, stronger lines per bar. The beats per bar come
from the numerator of the host time signature (4 without host information), so in 6/8 a bar has six lines.
New and dragged boundaries always **snap** to the grid unless you hold Shift. Where the beats would be too dense
to draw, only bar lines are shown and boundaries snap to bars; where even those are too dense, there is no grid
and no snapping. Existing boundaries are never moved onto the grid on their own.

## AUTO: boundaries at transients

**AUTO** suggests boundaries at transients, meant for drum loops, snapped to the grid. If the lane already has
boundaries it asks first (*Replace regions of Loop n?*): the suggestion replaces all of them. Rules are kept,
but may then point to regions that no longer exist (see [[Rules]]). If nothing is found the status field says
*No transients found* or *No boundaries on the grid*.

## Names

Regions are called A, B, C… by default. Double-click a name in the lane (or in a rule row, for Loop-2 regions)
to rename it, up to 16 characters. An empty name goes back to the letter. Names are saved with the project and
the preset.

## Audition

A **right-click** on a region plays it once, from start to end, mixed on top of whatever is playing. It also works
with the host stopped, at the host's last tempo. A Loop-2 region plays through its effect inserts; the rule's MIX
and REV do not apply (audition always plays forwards).

## Playheads and the teaser

A white line shows each loop's position. The Loop-2 region that sounds is tinted green; while a reversed region
plays, the Loop-2 playhead moves backwards.

The draw for the next Loop-1 region is made 150 ms before Loop 1 gets there, and Loop 2 shows it building up: the
coming region fades in, or *SILENCE* dims the lane. What is shown is what plays, unless you edit or the transport
jumps in between.

## Missing files

When a project's loop file is gone, the plugin looks for a file with the same name and content in the folder of
the other loop and the folder of the last file you loaded in this session. Regions, rules and bars are always kept.
If it finds nothing, the lane says *File missing* and the button turns into **RELINK**: click it (or drop the file
on the lane) to point the slot to the file. Relinking one loop also finds the other one if it was moved into the
same folder.
