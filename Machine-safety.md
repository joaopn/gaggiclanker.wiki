gaggiclanker writes exactly one kind of thing to the machine's storage, a **profile**, and only while a person has the **Writes** switch on. It never deletes a shot, never writes a notes card, never changes a machine setting. This is a property of the code, enforced by a test, not a convention.

## Everything that can reach the machine

```mermaid
flowchart TB
  subgraph Reads["Ten reads (always allowed)"]
    R["list and load profiles, shot notes, OTA settings,<br/>index, recent shots, .slog files, notes JSON,<br/>status, settings"]
  end
  subgraph Gate["Seven writes, behind deviceWritesEnabled (off by default)"]
    PW["Five profile operations:<br/>save, delete, select, favourite, unfavourite"]
    FL["start_flush"]
    MO["change_mode (brew / standby)"]
  end
  SYNC["Board write phase<br/>at the end of a sync"] --> PW
  FB["Top bar: Flush"] --> FL
  MB["Top bar: Switch to Brew / Standby"] --> MO
  AGENT["Any agent or model tool"] -. "no path" .-x Gate
```

| Write | Started by | Recorded |
|---|---|---|
| The five profile operations | Only the board write phase at the end of a sync, with the switch on | Every attempt, refused ones included, is a `device_writes` row listed under **Recent writes** on the Device page |
| Flush | A person's click on **Flush**, shown only with the switch on; refused unless the machine is in brew mode with nothing running | Not recorded: it stores nothing |
| Mode switch | A person's click on **Switch to Brew / Standby**, shown only with the switch on; refused while a shot or flush runs (the firmware would end it) or the machine is not ready; waits for the state frame that confirms it | Not recorded: it stores nothing |

**How it is enforced.** The machine client's public surface is two closed lists, ten reads and seven gated writes; its sender is private and reachable only through the gate. A test fails the build if an eleventh read or an eighth write appears, or if any other request type shows up anywhere in the module, docstrings included. Shot delete, notes save, index rebuild, profile reorder and everything that moves the hardware are on the test's forbidden list. Widening the surface means moving a request type from the forbidden list to the allowed one, an edit nobody makes by accident.

**The gate** is re-read on every write rather than cached, because the person turning it off is usually the one who has just seen something they did not like. A client built without a gate (a test, a script) gets one that denies everything, so read-only is what you get by forgetting.

**The chat adds a caller, not writes.** Every tool declares one of two permission classes, `read` or `propose` (which writes to gaggiclanker only), and the registry refuses anything else. Nothing a tool is handed leads to the machine client; a test walks the object graph to check it.

## The four layers between a profile and the machine

```mermaid
flowchart LR
  D["Profile document"] --> L1["1. Schema<br/>strict pydantic,<br/>mirrors the firmware's"]
  L1 --> L2["2. Safety policy<br/>narrower than the firmware"]
  L2 --> L3["3. Round trip<br/>save, read back, compare"]
  L3 --> M["Machine"]
  L4["4. Simulator gate<br/>the real firmware, built natively"] -. "checks layers 1–3 in CI" .-> L3
```

| Layer | What it checks | What it cannot see |
|---|---|---|
| **1. Schema** | Strict model of the firmware's profile schema; the same models validate *inbound* shots, notes and index rows, which is what sends a bad shot to quarantine | That 140 °C is valid JSON and a ruined shot |
| **2. Safety policy** | 60–100 °C, 0–12 bar, 0–10 ml/s, phases 0.5–120 s, at most 10 phases, a dose of 0 or 1–100 g, a ratio stop of at most 10, and a profile that ends in a volumetric or pumped stop or a bounded duration. Bounds are settings (Settings → Profile safety) | That the firmware silently dropped a field it did not recognise |
| **3. Round trip** | After a save, load it back and compare the canonical document with its name; a mismatch puts the recorded document back (or removes a new file) and is reported on the sync run | That a faithfully stored profile will crash at brew start |
| **4. Simulator** | Every profile fixture saved to the firmware's display simulator and read back; one drafted profile synced, selected, brewed to completion, switched off and synced away; ids, stars and selection kept through renames and new versions | — |

**Clamp versus check — the difference is the design.** `clamp()` moves numbers into range **and says what it moved**, and that list is shown on the proposal card beside Approve: a silent clamp is a profile nobody approved presented as one they did. `check()` reports what a clamp cannot fix, and that is a refusal: eleven phases is rejected, never trimmed to ten, because truncating would change what the profile brews while claiming to have made it safe.

**Stop conditions are shown, not gated.** The drafting prompt tells the model never to move a `targets` entry unless asked, and an edit that does has the change listed on its card. A gate there was a dead end for a proposal that lands as a new profile.

`scripts/profile_gate.py` runs all four layers over a profile file from a shell: the cheapest way to check a hand-written profile.

## Guards on every save and removal

Before saving over a profile's own file, a sync checks, in order: the machine is not running a process (a running shot is not in the index yet and would be linked to the new version); the machine's shots have been pulled completely, and pulled again if the machine announced a shot since; those shots are linked to the version the file holds now; the machine is idle once more right before the save; and a fresh load of the file holds exactly what the archive recorded. A file edited on the display since stays as a conflict.

A file is **removed** only when, on a fresh load read again just before the delete, its content is exactly what was recorded, no other live profile stands on it, and the selection has been moved to another profile that is on. Who made the file decides nothing: every profile the app has synced is the app's to manage.

**Accepted residue.** A shot that starts during the save itself, or one that ends while the connection is down between the pull and the save, can be linked to the wrong version. No announcement reaches the app in either case.

## Why the layers are in this order

Each catches a class the next cannot see, and only the first three are cheap enough to run on every request. The simulator is also what makes layer 3 trustworthy: if the real firmware added a field the canonical form does not drop, every sync would report a mismatch and the feature would be unusable.
