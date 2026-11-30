# Demo_Videos

Screen recordings and camera footage of the lab, for the Dec 11 demo and the report.

**The video files themselves are gitignored** — same rule as `Security_Capture/Captures/*.pcap`
(Luis, Nov 16, 2026): large binaries and attack evidence stay on the local disk and the lab
USB, never on GitHub. This README is committed so the repo records that the footage exists
and how it is named. OneDrive still backs the files up.

## Layout

| Folder | Holds |
|---|---|
| `Raw/` | Exactly as recorded. Never edited, never re-cut in place. |
| `Edited/` | Cuts made from `Raw/`. Always reproducible from a raw file. |

Never edit a file in `Raw/`. If a cut is wrong, make a new one in `Edited/`.

## Naming

Same shape as `Security_Capture/Captures/README.md`:

`YYYYMMDD_HHMM_<scenario>_<target>_<short-description>.mp4`

- `<scenario>` is the scenario number (`S10`, `S3`, …) when the clip is a run from
  `Security_Capture/Scenarios.md`, or `demo` when it is a walkthrough that is not a
  scenario run.
- `<target>` is the system name used everywhere else (`BSH-Door`, `FH-HVAC`, …), or
  `campus` when the clip covers several.
- `HHMM` is the recording start time. Composite edits cut from more than one raw file
  drop `HHMM` and carry the date only.
- An edit made from a raw file keeps the raw file's name and adds `_edit`.
- No `_v2`, `_final`, `_new`. A re-record is a new recording with a new timestamp.

## What is here (Nov 27, 2026)

Recorded Nov 23, 2026. All three raws are **screen capture only, with no audio** — the
audio tracks are digital silence (−91 dB, measured). No sensor or bench footage exists yet.

| File | Length | Content |
|---|---|---|
| `Raw/20261123_1655_demo_campus_fullstack-tour.mp4` | 1:49 | Perspective HMI + alarm log, PowerBox popups, OpenPLC runtime, Proxmox, Gateway connections |
| `Raw/20261123_1656_demo_campus_designer-views.mp4` | 0:54 | Ignition Designer: PowerBox and HVAC detail views, Property Editor, Tag Browser |
| `Raw/20261123_1701_demo_campus_live-device-control.mp4` | 2:22 | Live client: FireAlarm, Door, Elevator and HVAC popups operated, values responding |
| `Edited/20261123_1655_demo_campus_fullstack-tour_edit.mp4` | 1:28 | Above, static holds removed |
| `Edited/20261123_1701_demo_campus_live-device-control_edit.mp4` | 1:28 | Above, static holds removed |
| `Edited/20261123_demo_campus_reel_edit.mp4` | 1:27 | All three sources, 9 segments, 1920×1080 |
| `Edited/20261123_demo_campus_reel-titled_edit.mp4` | 1:29 | The reel plus a title card and burned-in segment labels |

All edits are 1× speed — segments were cut out, nothing was sped up, so the response time
between a command and a value changing is the real one.

## Still to record (two videos, max 1:30 each)

Per Luis's professor, Nov 27, 2026:

1. **Normal operation** — the system and the software, *with the sensors working*.
   Covers `Scenarios.md` Scenario 1 (baseline) and Scenario 2 (authorized door access).
2. **The attacks** — planned as Scenario 10 (Red/Blue composite).

Two things to know before filming, both from `STATUS.md`:

- **There is no intrusion state in the HMI.** The `Device` UDT `Status` member is
  0 green / 1 yellow / 2 red and tracks *heartbeat age* only; blue (recovering) and
  intrusion red are not built. During an attack the Campus_Map dots stay **green** —
  the nodes are healthy, they are just being commanded. The visible evidence is in the
  detail popups, the alarm journal and the physical rig, not the dots.
- **BSH-Door `DoorPosition` reads true with the gate both open and closed** (reed switch,
  GPIO 34, open item since Oct 29). Do not use door position as proof on camera; use the
  `ACCESS_GRANTED` pulse.
