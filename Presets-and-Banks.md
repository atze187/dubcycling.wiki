# Presets and Banks

A **preset** is a complete setup: both loops with their bars, regions and names, the rules, the effects and the
pass slots. A **bank** is a folder that holds several presets together with the loop files they use, for example
one bank per live set or per style. Because a bank carries its own samples and uses relative paths, you can copy,
move or pass it on as it is.

Presets are for preparing and finding setups again, not for switching while playing: loading takes a moment.
Your DAW project stores the full state anyway; presets are for reusing it across projects and machines.

![The top bar with the BANK and PRESET fields, SAVE, SAVE AS and the bank menu](images/top-bar.png)

## Controls

| Control | Meaning |
|---|---|
| **BANK** | Chooses which presets the PRESET list shows and which bank SAVE and SAVE AS write to. **Loads nothing.** The selected bank is ticked. |
| **PRESET** | Shows the active preset (*No preset* without one). Choosing an entry loads it; the active preset is ticked. |
| **SAVE** | Overwrites the active preset. Without an active preset in the selected bank it asks for a name, like SAVE AS. |
| **SAVE AS** | Saves the current state as a new preset; a name field with **OK** and **CANCEL** replaces the PRESET field. |
| **⋯** | *New bank…*, *Export bank…*, *Import bank…*, *Open presets folder*. |

On first use there is no bank yet: SAVE and SAVE AS then also ask for a bank name and create the bank.
*New bank…* creates one directly.

## Loading

Pick a preset in the PRESET list. If the current state has unsaved changes (compared with the preset you last loaded
or saved), the row asks *Discard unsaved changes?* with **LOAD** and **CANCEL**; nothing is replaced until you
confirm. Loading replaces loops, regions, rules, effects and pass slots, and turns replay off. It does **not** change
the play mode (Autoplay/MIDI) or the learned MIDI notes; those belong to the plugin instance.

A sample missing from the bank's `samples/` folder makes that loop *File missing*; the rest of the preset loads.

## Saving

- SAVE refuses while a loop is missing or unreadable, and says which one. An empty loop slot is saved as empty.
- Loop files are copied into the bank's `samples/` folder on save, not on load. A file already there is reused.
  A different file with the same name gets a counter (`name (2).wav`).
- The plugin never deletes anything from `samples/`.
- Preset names: up to 32 characters, unique within the bank (case-insensitive). To overwrite, use SAVE.
- Bank names: up to 64 characters, valid as a folder name on every system, unique.
- Presets are listed in the order they were created, banks alphabetically.
- Presets cannot be deleted or renamed in the plugin yet. `bank.json` is readable JSON; *Open presets folder* opens
  the folder in your file manager.

## Where banks live

```
Documents/Dubcycling/Presets/
  <Bank>/
    bank.json
    samples/
      loop1.wav
      ...
```

Every subfolder of `Documents/Dubcycling/Presets` that contains a `bank.json` is a bank.

## Export and import

- **Export bank…** writes the selected bank as a zip (suggested name `<Bank>.zip`) with one top folder named after
  the bank. It packs only the samples that at least one preset uses. If a needed sample is missing, the export stops
  and names the file instead of writing an incomplete zip.
- **Import bank…** unpacks such a zip into the presets folder and selects the bank. It never overwrites: if the name
  exists, the bank is imported as `Name (2)`. Only `bank.json` and files in `samples/` are taken.
- Unpacking a zip into the presets folder by hand works just as well.

## What a preset contains

| In the preset | Not in the preset |
|---|---|
| Both loops: file (relative path), content hash, bars, region boundaries, region names | Play mode (Autoplay / MIDI) |
| Rules: weight, GATE/ONE, REV and MIX of every mapping | Learned MIDI notes of the pass slots |
| Effect settings, effect order and per-region switches | |
| The 8 pass slots | |

## Bank format versions

`bank.json` carries a version number. Each feature that older versions could not keep raised it:

| Version | Adds |
|---|---|
| 1 | Loops, regions, names, rules (weight, mode) |
| 2 | Effect settings and switches |
| 3 | MIX per mapping |
| 4 | Pass slots |
| 5 | REV per mapping |
| 6 | Effect order (Delay and Flanger Manual settings ride along) |
| 7 | Filter types Notch, Peak, LP24 and the Filter LFO |

The plugin reads every version up to its own. Saving a preset into an existing bank rewrites the whole `bank.json`
in the current version. **Older plugin versions refuse banks with a newer version** (they report it as too new and
never write to it), so once you save into a bank with a new version, older versions cannot open that bank any more.
