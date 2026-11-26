# Effects

Loop 2 runs through five effect inserts: Bitcrush, Filter, Flanger, Delay and Reverb. **You choose their order**; the
default is the one shown here:

```
 Loop 2 ──► Bitcrush ──► Filter ──► Flanger ──► Delay ──► Reverb ──┐
                                                                    ├──► out
 Loop 1 (dry) ──────────────────────────────────────────────────────┘
```

Each insert exists once and has **one set of settings**, shared by all Loop-2 regions. What differs per region is
only **whether an insert is on**. So you can, for example, send only region C through delay and reverb while the
other regions stay dry. Effects apply to Loop 2 only; Loop 1 is always dry.

![The effects panel: effect list on the left, edit view of the selected effect on the right](images/effects.png)

## The FX panel

The panel has two parts:

- **Effect list (left):** one row per effect, always all five, in chain order. Each row has a **drag handle**, the
  effect's **colour**, its **name** and a **quick switch** on the right that turns the effect on or off for the
  selected region (it reads *no region* and is disabled while no Loop-2 region is selected).
- **Edit view (right):** the settings of the effect selected in the list. Click a row to select it.

Drag a slider sideways; a double-click resets it to its default. The settings are not host parameters, so they
cannot be automated (see [[Host Integration]]).

## Reordering

Drag a row by its handle (or its body) up or down to change the order. The order is **global**: it is the same for
all regions and is saved with each preset and with the project. The effect strip under the Loop-2 lane follows the
same order.

If you reorder while effects are sounding, they are muted for about 50 ms so that the change does not click.

## Switching inserts per region

- **Insert strip** under the Loop-2 lane: each Loop-2 region has five markers in chain order and in the effect
  colours: filled = on, outline = off. Click a marker to switch it; this also selects the region. A region too
  narrow for five markers shows one combined marker; switch it in the panel.
- **Effect list:** the quick switch of each row, for the selected region.

Toggling a switch of the region that sounds is heard immediately. New regions start with all inserts off.

## Behaviour

- The switches follow the Loop-2 region that started last. A drawn silence switches all inserts off.
- **Reverb, Flanger and Delay ring out:** when a region ends, a region without them starts or the host stops, their
  input fades out but their tail keeps sounding.
- **Bitcrush and Filter** have no tail: switching them crossfades between the dry and the processed signal.
- An insert that is off passes the signal unchanged.
- Right-click audition of a Loop-2 region runs through that region's inserts.

## Parameters

### BITCRUSH

| Label | Range | Default | Notes |
|---|---|---|---|
| Bits | 1 – 16 | 8 | Bit depth, whole steps. |
| Rate | ×1 – ×64 | ×4 | Downsampling factor, whole steps. |
| Mix | 0 – 100 % | 100 % | Share of the crushed signal. |

At **1 bit** there are three levels (−1, 0, +1): material peaking below half scale (−6 dBFS) becomes silent.

### FILTER

| Label | Range | Default | Notes |
|---|---|---|---|
| Type | LP, HP, BP, NOTCH, PEAK, LP24 | LP | Six buttons, see below. |
| Cutoff | 20 Hz – 20 kHz | 2.0 kHz | Logarithmic slider. |
| Resonance | 0 – 100 % | 20 % | |
| LFO Rate | 1/32 – 2 bars | 1/4 | Note values, synced to the host tempo. |
| LFO Depth | 0 – 100 % | 0 % | 0 switches the LFO off. 100 % swings the cutoff ±2 octaves. |
| LFO Shape | SINE, TRI, SAW, SQR | SINE | See below. |

**Types:** LP (low-pass), HP (high-pass) and BP (band-pass) are the classic three. NOTCH removes a band around the
cutoff. PEAK leaves the signal unchanged away from the cutoff and boosts the band around it (about +6 dB at the
cutoff; resonance narrows it). LP24 is a low-pass with a steeper slope (24 dB per octave). Switching the type while
sound is playing crossfades in about 5 ms, so it does not click.

**LFO:** the cutoff is modulated in time with the host tempo, so the filter pumps with the music. Rate steps through
the same 15 note values as the delay (1/32 up to 2 bars; bars follow the host's time signature). The phase follows
the host position, so the sweep stays aligned with the bar grid and jumps along when the host relocates. Without a
host tempo it uses the last known one (120 BPM before any). While no Loop-2 region sounds and the effect chain is
idle, the LFO pauses. Shapes: **SINE** and **TRI** sweep smoothly, **SAW** falls from the top and jumps back up each
cycle, **SQR** alternates between the highest and lowest cutoff (a hard chop). Every shape starts at its peak on the
cycle start. The cutoff never leaves 20 Hz to just under Nyquist.

### FLANGER

| Label | Range | Default | Notes |
|---|---|---|---|
| Rate | 0 – 5 Hz | 0.30 Hz | Free-running, no tempo sync. **0 stops the sweep** (standing flanger). |
| Depth | 0 – 100 % | 50 % | |
| Feedback | −90 – +90 % | 40 % | Negative values invert the feedback. |
| Mix | 0 – 100 % | 50 % | |
| Manual | 0 – 100 % | 50 % | Position of the sweep while Rate is 0. |

At **Rate 0** the flanger stands still at the position set by **Manual** (a fixed comb filter; moving Manual
shifts it). At Rate above 0 Manual has no effect. In standing mode both channels use the same position, so there is
**no stereo offset**; in sweeping mode the right channel runs a quarter cycle ahead for stereo width. Switching
between the two modes crossfades in about 10 ms.

### DELAY

| Label | Range | Default | Notes |
|---|---|---|---|
| Time | 1/32 – 2 bars | 1/8 | Note values, synced to the host tempo (see below). |
| Feedback | 0 – 90 % | 40 % | |
| Mix | 0 – 100 % | 30 % | |
| Reverse | off / on | off | The echoes play backwards. |

**Time** steps through 15 note values: 1/32, 1/16 triplet, 1/16, 1/8 triplet, 1/16 dotted, 1/8, 1/4 triplet, 1/8
dotted, 1/4, 1/2 triplet, 1/4 dotted, 1/2, 1/2 dotted, 1 bar, 2 bars. Bars follow the host's time signature. The delay
follows the host tempo; without one it uses the last known tempo (120 BPM before the host has sent any).

**Reverse:** every repeat is played backwards; the dry signal is untouched. The reversed block is limited to about
15 seconds, which is 2 bars of 4/4 below about 32 BPM; slower than that, the longest time settings are shortened.
Switching Reverse on or off, and changing Time, crossfade without clicks. The delay's tail rings out after the
region ends.

### REVERB

| Label | Range | Default |
|---|---|---|
| Mix | 0 – 100 % | 30 % |
| Size | 0 – 100 % | 50 % |
| Damping | 0 – 100 % | 50 % |

## Where effects are stored

The settings, the effect order and the per-region switches are saved with the project and in presets. Switches
belong to Loop-2 regions: they move with their regions when you add or remove boundaries, and they are deleted when
you replace Loop 2 (the slider settings stay). A pass slot stores no effects; a replayed pass uses the current
switches.

## Compatibility

Banks are saved in **bank format 7**. Projects and banks from older plugin versions load: they get the default
order and default Delay and Manual settings. Older plugin versions that re-save a newer project drop what they do not
know: the effect order, Delay, Manual and the new filter types and LFO. They refuse banks saved in a newer bank format.
