# Vaeneth — Adaptive Music

A state-driven adaptive music system for Unreal Engine 5.7. Horizontal
re-sequencing (tracks change with game state) and vertical remixing (stems fade
in and out with intensity), authored entirely in Blueprint and driven from a
small C++ facade so no node ever asks you for a world context.

---

## 1. Quick start

1. Drop the `Vaeneth` folder into your project's `Plugins/` directory and
   restart the editor. The content ships inside the plugin — there is nothing
   else to copy.
2. Open `L_VN_MusicDemo` and press Play. Walk towards **+X** through the seven
   stations.
3. Duplicate `DA_VN_DemoMusicSet` and point it at your own audio.

Nothing else is required. The subsystem creates itself on first use.

---

## 2. The demo map

| Station | What it shows |
|---|---|
| 1 — Exploration zone | A zone proposes a state; the subsystem arbitrates |
| 2 — Second exploration zone | Overlapping zones resolve by priority |
| 3 — Combat zone + 3 enemies | Vertical remix: 1 / 2 / 3 threats → 0.2 / 0.4 / 0.6 |
| 4 — Dialogue zone | Music ducks to 0.1 on enter, returns on exit |
| 5 — Ambient source | A diegetic radio ducks the score inside its radius |
| 6 — Narrative triggers | A scripted state, and a second trigger clearing it |
| 7 — Portal | Music survives a level change |

**Debug overlay** — top-left, showing track, intensity, threat count, active
zone count and duck multiplier.

**Debug keys** — `Page Up` / `Page Down` step the intensity by 0.1 so you can
hear the vertical remix without spawning enemies. Stand inside the combat zone
but out of enemy range (around `-700, -900`); the threat system overrides the
keys the moment an enemy engages. These are Debug Key events: they fire in the
editor and in development builds only, and are stripped from shipping.

---

## 3. Core concepts

### States and arbitration

Zones do not set the music state. They **register** with the subsystem,
proposing a state and a priority, and `ResolveActiveZones` picks the winner.
The scale used in the demo:

| Source | Priority |
|---|---|
| Baseline exploration zone (`Zone_01_Exploration`) | 5 |
| Local zones | 10 |
| Combat zone | 50 |
| Active threats | 100 |

The numbers are yours to choose — only their order matters. A baseline zone
covering the whole playable area at a low priority gives you a fallback that
every other zone can outrank.

Because arbitration re-runs on every change, leaving a zone or killing the last
enemy makes the music fall back on its own — you never script the way back.

### Intensity and the vertical remix

Intensity is a 0–1 value driving layer volumes. Each layer in a track defines an
`[IntensityMin, IntensityMax]` window; inside that window the layer fades to its
volume, outside it fades to zero, using the layer's own `FadeTime`. No Tick is
involved.

Threats feed intensity through `ThreatsForFullIntensity` (default 5), so three
engaged enemies give 0.6.

### Ducking

`BeginDialogue` / `EndDialogue` stack. If a cutscene starts during a dialogue,
the music only returns when the last request is released. `DuckMultiplier`
combines with master volume and layer volumes rather than overwriting them, so
everything returns to its exact level.

---

## 4. Blueprint API

All nodes live under **Vaeneth | Music** and fill in the world context
themselves.

| Node | Purpose |
|---|---|
| `SetMusicSet` | Load a MusicSet and cache its states and rules |
| `SetMusicState` | Switch state, honouring transition rules |
| `SetIntensity` | Drive the vertical remix directly |
| `ModifyThreatCount` | +1 when an enemy engages, −1 when it disengages |
| `EnterZone` / `LeaveZone` | Register or unregister a zone |
| `SetStateOverride` / `ClearStateOverride` | A scripted state inside arbitration |
| `BeginDialogue` / `EndDialogue` | Stackable ducking |
| `PlayStinger` | One-shot over the music |
| `SetMasterVolume` | Global level |
| `StopMusic` | Fade out and go silent |
| `NotifyLevelTravel` | **Call immediately before `Open Level`** |
| `RegisterMusicListener` / `UnregisterMusicListener` | Subscribe an actor |
| `ShowDebugOverlay` | Toggle the diagnostics overlay |
| `ApplySettings` | Apply a settings DataAsset |

### Listening to the music

Implement `BPI_VN_MusicListener` on any actor and register it. Only the events
you implement are called:

- `OnMusicStateChanged(NewState)`
- `OnMusicIntensityChanged(NewIntensity)`
- `OnMusicTrackStarted(Track)`

Useful for driving VFX, UI or a camera in step with the tension.

---

## 5. Authoring a MusicSet

A MusicSet holds states, each with one or more tracks, plus transition rules.

Per track: base sound, layers, BPM, bars per section, volume, fade times,
`bLooping`, shuffle and repeat-avoidance.

Per layer: sound, `IntensityMin`, `IntensityMax`, volume, fade time.

Per transition rule: from-state, to-state, mode, fade times and an optional
stinger. With no matching rule, a default crossfade is used.

Track duration is read from the asset — there is no field to fill in. This
matters only for states holding several tracks, where the subsystem schedules
the move to the next one. A state built on a single looping track needs no
scheduling: it plays until the state changes, which is the intended behaviour
and the most common setup.

---

## 6. Saving and restoring

`GetSnapshot` returns a serialisable struct: MusicSet path, state, intensity,
track index, playback position and master volume. Store it in your own
SaveGame and pass it back to `ApplySnapshot`.

The MusicSet is recorded by asset path rather than by pointer, because a hard
reference does not survive serialisation.

Playback position is restored: `ApplySnapshot` feeds it to the `StartTime` pin
of the incoming fade, so the track resumes where it stopped.

---

## 7. Known limitations

- **Playback position follows world time, not the audio clock.** Pausing the
  game or changing `Global Time Dilation` makes the reported position drift.
  Harmless for a save file; worth knowing if you rely on it for anything tighter.
- **A saved position past the end of a track is undefined.** This can only
  happen if you swap the MusicSet between two saves.
- **`ShowDebugOverlay` needs a world context.** Call it from an actor or a Level
  Blueprint, not before any other API call has run.
- **Level travel must be announced.** Call `NotifyLevelTravel` immediately
  before `Open Level`, otherwise stale-world detection treats the change as a
  session restart and cuts the music.
- **Transitions are not beat-synchronised.** Crossfades start when you ask for
  them. Quartz-based quantisation is planned for a later version.

---

## 8. Under the hood

The subsystem is a Blueprint `GameInstanceSubsystem`: it survives level changes
by design, which is why music continues across `Open Level` without any work on
your side. The trade-off is that such a subsystem has no world of its own, so
the C++ facade hands it the caller's world on every call — that is the whole
reason the `VaenethCore` module exists, and why no node in the API shows a
`WorldContextObject` pin.

The module supplies four functions Blueprint cannot reach on its own:
`GetSoundDuration`, `IsSoundLooping`, `GetVaenethSubsystem` and
`GetImplicitWorldContext`.

---

## 9. Requirements and licensing

Unreal Engine 5.7. No third-party plugin or asset dependency.

The demo audio is included and released under CC0 1.0 Universal. Per-track
authors and sources are listed in `Documentation/CREDITS.md`.

---

## 10. Support

Questions, bug reports and feature requests: https://github.com/alexandre5674/Vaeneth-Core/issues

Documentation: https://github.com/alexandre5674/Vaeneth-Core
