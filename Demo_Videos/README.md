# Demo_Videos

Screen recordings and camera footage of the lab, for the Dec 11 demo and the report.

**Only the two finished videos in `Published/` are in git** (Luis, Dec 9, 2026). This
supersedes the Nov 16, 2026 rule that kept all video off GitHub. `Raw/` and `Edited/` stay
gitignored, same rule as `Security_Capture/Captures/*.pcap`: large binaries and attack
evidence stay on the local disk and the lab USB. This README is committed so the repo records
what footage exists and how it is named. OneDrive still backs the files up.

## Layout

| Folder | Holds |
|---|---|
| `Raw/` | Exactly as recorded. Never edited, never re-cut in place. |
| `Edited/` | Cuts made from `Raw/`. Always reproducible from a raw file. |
| `Published/` | The two videos shown in the root `README.md`, and the only video in git: the CyberCampus film (re-encoded from the 186 MB edit to 34.7 MB, H.264, same 1:38 and 1080p, because GitHub refuses files over 100 MB) and the scenario reel (copied as is, 10.3 MB). README pictures are frames from the film, in `docs/images/`. |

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

## What is here (Dec 1, 2026)

Nov 23 raws: **screen capture only, no audio** (digital silence, −91 dB measured).
Nov 30 / Dec 1 raws add real camera footage with real audio (phone clips, elevator clip).

| File | Length | Content |
|---|---|---|
| `Raw/20261123_1655_demo_campus_fullstack-tour.mp4` | 1:49 | Perspective HMI + alarm log, PowerBox popups, OpenPLC runtime, Proxmox, Gateway connections |
| `Raw/20261123_1656_demo_campus_designer-views.mp4` | 0:54 | Ignition Designer: PowerBox and HVAC detail views, Property Editor, Tag Browser |
| `Raw/20261123_1701_demo_campus_live-device-control.mp4` | 2:22 | Live client: FireAlarm, Door, Elevator and HVAC popups operated, values responding |
| `Raw/20261130_1740_demo_campus_software-tour.mp4` | 3:33 | Perspective client walkthrough: Gateway connections, Campus Map, BSH-Elevator/FireAlarm popups, OpenPLC runtime/Monitoring, Alarms and Event Log |
| `Raw/20261130_demo_FH-Door_status-led.mov` | 0:11 | Phone, FH-Door node status LED, real audio |
| `Raw/20261130_demo_FH-Door_rfid-reader.mov` | 0:23 | Phone, FH-Door RFID reader, real audio |
| `Raw/20261201_1559_demo_proxmox_vm-overview.mp4` | 0:16 | Proxmox web UI: VM 100 (openplc-docker) summary + Notes IP map, VM 101 (scada-hmi) console, VM 102 (Kali) console |
| `Raw/20261201_demo_BSH-Elevator_physical-move.mov` | 0:15 | Phone, physical elevator: OLED reads Floor 1 at the start, Floor 3 by the end (real move), real audio |
| `Raw/20261201_2112_demo_BSH-Elevator_ignition-control.mp4` | 0:57 | Ignition BSH-Elevator popup: Call 3 pressed, Moving true, arrives Floor 3 (matches the physical clip's move, not frame-synced to it) |
| `Edited/20261123_1655_demo_campus_fullstack-tour_edit.mp4` | 1:28 | Static holds removed |
| `Edited/20261123_1701_demo_campus_live-device-control_edit.mp4` | 1:28 | Static holds removed |
| `Edited/20261123_demo_campus_reel_edit.mp4` | 1:27 | All three Nov 23 sources, 9 segments, 1920×1080 |
| `Edited/20261123_demo_campus_reel-titled_edit.mp4` | 1:29 | The reel plus a title card and burned-in segment labels |
| `Edited/20261130_demo_video1_normal-operation_edit.mp4` | 1:27 | **Video 1 deliverable.** Title, 8 captioned photos, 2 FH-Door phone clips, screen tour, 3 Proxmox beats, 3 physical+control elevator beats — see below |
| `Raw/20261201_2202_S10_campus_attack-screen.mp4` | 1:52 | Full S10 Red/Blue composite run (`s10_redblue.py`): pre-flight, capture start, S3/S4/S5/S6/S7/S11 activate, restore. Silent, screen only |
| `Raw/20261201_S10_campus_physical-testbed.mov` | 1:18 | Phone, static overhead shot of the whole physical testbed during the same S10 run. Real audio (ambient); no attack-synchronized event visible in it (no door motion, no audible buzzer) — used as an establishing shot, not scenario-specific proof |
| `Raw/20261202_1806_S4_BSH-FireAlarm_terminal-hmi-screen.mp4` | 0:28 | S4 (false fire alarm) screen capture: Kali terminal on the left, Ignition Campus Map on the right. Silent-ish audio (−48 dB mean). Start time `1806` derived from the file's save time (18:07), not read from the recording |
| `Raw/20261204_S4_BSH-FireAlarm_physical-rig.mov` | 0:06 | Phone, physical FireAlarm node, alarm LED lit from the first frame; phone-saved as portrait (4K, −90° rotation). Metadata creation time is Dec 4, 21:25 local (recording or export time, not confirmed) — **not the same take or day as the S4 screen capture**; no common clock |
| `Edited/20261202_S4_BSH-FireAlarm_terminal-physical_edit.mp4` | 0:06 | Side by side, 1920×1080: left 1280 px terminal + Ignition (whole screen recording, 1.5 s–7.1 s), right 640 px physical rig, scenario title and real-world model (TRITON/TRISIS 2017, Maroochy 2000, ATT&CK T1692.001/T0880, from `Scenarios.md` Scenario 4) on the left, "Physical rig" on the right, 1× speed, physical clip's audio. Built with ffmpeg, not Premiere/Express. Not time-synced — the labels claim no scenario match. Style set for the following scenario videos |
| `Raw/20261202_1808_S5_BSH-Elevator_terminal-hmi-screen.mp4` | 0:19 | S5 (elevator lockout) screen capture, silent: Kali terminal left, Ignition BSH-Elevator popup right. Lockout true from the first frame; restore command typed at about 15.6 s, popup shows Lockout false after. Start time `1808` derived from the file's save time (18:08) |
| `Raw/20261204_S5_BSH-Elevator_physical-rig.mov` | 0:11 | Phone, physical BSH-Elevator front: a hand moves over the sensor modules; the OLED reads "Elevator Ready / Floor 1" (read at 3.0 s, full-res crop). 4K portrait, −90° rotation, real audio. Metadata creation time Dec 4, 21:51 local; no common clock with the screen capture. Does **not** by itself show a lockout |
| `Edited/20261202_S5_BSH-Elevator_terminal-physical_edit.mp4` | 0:11 | S5 in the same layout as the S4 cut. Screen capture 8.0 s–19.2 s (lockout shown, then restore and Lockout false), physical clip in full. Labels from `Scenarios.md` Scenario 5 (Industroyer/CrashOverride 2016, Ukraine 2015, ATT&CK T1692.001/T0827); right panel "Physical rig" only. Not time-synced |
| `Raw/20261202_1809_S6_FH-PowerBox_terminal-hmi-screen.mp4` | 0:19 | S6 (building-wide power cut) screen capture, silent: Kali terminal left, Ignition Campus Map right. Blackout output already on screen at the start (FC 15, FH-PowerBox .124, coils 0-2 = 0); restore command typed at about 10 s. Start time `1809` derived from the file's save time (18:10) |
| `Raw/20261204_S6_FH-PowerBox_physical-rig.mov` | 0:14 | Phone, FH building: dark at 0.5 s, 4 s and 8 s (no LEDs lit), LEDs lit (green, red) by 13.5 s — the recovery. Moment of the change not located. 4K portrait, −90° rotation, real audio. Metadata creation time Dec 4, 21:58 local; no common clock with the screen capture |
| `Edited/20261202_S6_FH-PowerBox_terminal-physical_edit.mp4` | 0:14 | S6 in the S4/S5 layout. Screen capture 4.4 s–18.6 s (blackout output, then restore), physical clip in full. Labels from `Scenarios.md` Scenario 6 (Ukraine 2015, Industroyer, ATT&CK T1692.001/T0826); right panel "Physical rig" only. Not time-synced |
| `Raw/20261202_1812_S7_BSH-PowerBox_terminal-hmi-screen.mp4` | 0:31 | S7 (power box, single rail) screen capture, silent: Kali terminal left, Ignition Campus Map right. FireAlarm rail cut (FC 5, coil 1 = 0, BSH-PowerBox .114) already on screen at the start; restore command typed at about 5.5 s, run at about 6 s. The BSH node dot on the Campus Map goes green → orange (6 s) → red (13 s). The next scenario's command (`s11_hvac.py restore`) is typed at the end, from about 29 s. Start time `1812` derived from the file's save time (18:12) |
| `Raw/20261204_S7_BSH-PowerBox_physical-rig.mov` | 0:15 | Phone, BSH building: FireAlarm node's green LED lit at 0 s, dark from 1 s to 10 s, lit again from 11 s (1 fps crop strip; transitions located to the second). 4K portrait, −90° rotation, real audio. Metadata creation time Dec 4, 22:05 local; no common clock with the screen capture |
| `Edited/20261202_S7_BSH-PowerBox_terminal-physical_edit.mp4` | 0:15 | S7 in the S4/S5/S6 layout. Screen capture 0 s–15.1 s (stops before the next scenario's command is typed), physical clip in full. Labels from `Scenarios.md` Scenario 7 (Ukraine 2015, ATT&CK T1692.001/T0826); right panel "Physical rig" only. Not time-synced |
| `Raw/20261202_1759_S8_campus_hmi-screen.mp4` | 1:19 | S8 (cross-building cascade) screen capture, silent, **Ignition HMI only (no terminal)**. Map → BSH-FireAlarm popup opens (4.5 s, Alarm false) → Alarm true by 8 s (cursor on the Alarm ON button) → popup closed (about 19 s) → about 49 s of static Campus Map → BSH-Elevator popup with Lockout true (69–77 s) → map. Start time `1759` from the file's creation tag (17:59:57) |
| `Raw/20261204_S8_campus_physical-rig.mov` | 0:21 | Phone: hand presses the BSH fire-alarm pull station (green LED lit), close-up of the elevator OLED (reads "Elevator Ready / Floor 1" at 8 s and 12 s), then the laptop showing the BSH-Elevator popup with Lockout true. 4K portrait, −90° rotation, real audio. Metadata creation time Dec 4, 22:10 local; no common clock with the screen capture |
| `Edited/20261202_S8_campus_hmi-physical_edit.mp4` | 0:21 | S8 in the S4–S7 layout, shortened from 1:19: screen capture 4.6–17.6 s (FireAlarm popup, Alarm false → true) then a hard cut to 69.0–77.1 s (Elevator popup, Lockout true); the 49 s of static map between them is removed. Physical clip in full. Labels from `Scenarios.md` Scenario 8 (Industroyer, Stuxnet, ATT&CK T1692.001/T0831). Left panel is HMI only. Not time-synced |
| `Raw/20261202_1814_S11_FH-HVAC_terminal-hmi-screen.mp4` | 0:16 | S11 (HVAC setpoint tampering) screen capture, silent: Kali terminal left, Ignition FH-HVAC popup right. Terminal shows `s11_hvac.py` writing TARGET_TEMP_C (HR 0) = 900 (90.0 °C) to 192.168.50.121 (output on screen from about 1.4 s, with an earlier run's output above it); HMI Target reads 24, then 90 from about 3.8 s; restore typed at about 10.5 s, run at about 12.7 s, Target back to 24. Temperature stays 19.1–19.2 °C, Enabled and Compressor stay false throughout. Start time `1814` from the file's creation tag (18:14:13). **No physical clip for S11** |
| `Edited/20261202_1814_S11_FH-HVAC_terminal-hmi-screen_edit.mp4` | 0:16 | S11, screen capture only, kept whole except the last 0.3 s (16.2 s). Single full-width panel (1500 px) on a 1920×1080 canvas; title, subtitle and real-world model (Oldsmar 2021, Stuxnet, ATT&CK T0836/T0831) from `Scenarios.md` Scenario 11. Silent audio track |
| `Edited/20261130_demo_campus_ignition-gateway_edit.mp4` | 0:35 | One program per video, cut from `20261130_1740_demo_campus_software-tour.mp4` (0–35.4 s). Ignition Gateway web console: Services Overview, Device Connections, Diagnostics Overview, Logs, Execution, Gateway Scripts. Single full-width panel, title + subtitle + two bottom lines, silent audio track |
| `Edited/20261130_demo_campus_ignition-perspective_edit.mp4` | 0:44 | Ignition Perspective HMI, from the same raw, three stretches joined with hard cuts: Campus Map (79.6–86.4 s), one device popup, BSH-Elevator (86.6–95.4 s), Alarms and Event Log (159.5–188.0 s). Replaces the first 2:13 cut of this video, which Luis found too long; that cut is reproducible from the raw. The map shows some red node dots and the log lists NodeOffline alarms, as recorded on Nov 30 |
| `Edited/20261130_demo_campus_openplc-runtime_edit.mp4` | 0:19 | OpenPLC Runtime web UI (BSH-FireAlarm container, 192.168.50.112:8080), from the same raw: Dashboard 132.8–137.8 s joined to Dashboard and Monitoring 142.5–156.8 s. Only OpenPLC is on screen; the recording's 4 s detour into the Perspective BSH-FireAlarm popup (138–142 s) is cut out. This is the clean replacement for the 0:24 cut Luis asked to restore, which held that detour. The Runtime Logs show the BSH-FireAlarm-ESP32 disconnect/reconnect messages as recorded on Nov 30 |
| `Edited/20261201_demo_campus_proxmox-ve_edit.mp4` | 0:08 | Proxmox VE 9.2.2, cut from `20261201_1559_demo_proxmox_vm-overview.mp4` only (Dec 1), three hard-cut stretches: VM 100 summary with its Notes IP map (1.5–3.9 s), VM 101 console desktop (7.7–10.2 s), VM 102 Kali login (12.8–15.5 s); the "Connecting..." waits are cut out. Replaces the first 0:34 cut, which also held the Nov 30 Proxmox stretch of the software tour (Luis asked for it shorter). Silent. The tree also lists a VM 204 (not named in the labels) |
| `Edited/20261208_demo_campus_cybercampus-film_edit.mp4` | 1:38 | **The real demo 1 video** (per Luis, Dec 8), edited by a friend, not built here: 1920×1080, with audio. Title "CYBERCAMPUS"; buildings named Bonilla Science Hall (BSH) and Founders Hall (FH); Elevator, Fire Alarm, Door, Power Box and HVAC cards with phone clips; a "readings, sensor to screen" / "commands, screen to motor" chain. Copied unchanged from Downloads; not watched end to end by me (frames every 6 s checked). Supersedes `20261130_demo_video1_normal-operation_edit.mp4` as the demo 1 cut |
| `Edited/20261207_demo_campus_scenarios-reel_edit.mp4` | 1:13 | Scenario reel titled "CyberCampus" (renamed from "CyberCity" on Dec 8 to match the film above), S4–S8 and S11 (S9, S10 not included), in the card style of a friend's edited video: title card, "how it connects" chain (with the Kali scenario host), then one card per scenario with the screen capture and, for S4–S8, the phone clip, trimmed to short stretches (listed in `Logs/2026-12-07.md`), plus building tag, command, real-world model and ATT&CK IDs; end card. Background is a still of the Campus Map. Silent audio track; no 3D flythrough. Not time-synced. Built with ffmpeg from the Raw files above |
| `Edited/20261201_demo_video2_attack-scenarios_edit.mp4` | 1:27 | **Video 2 deliverable.** Title, physical testbed (before), capture-start beat, S3/S4/S5/S6, **physical rig — both LEDs lose power together**, S7, **physical rig — one node faults green→red then loses power**, S11, restore, recovered map — see below |

All edits are 1× speed — segments were cut out, nothing was sped up, so the response time
between a command and a value changing is the real one.

### `Edited/20261130_demo_video1_normal-operation_edit.mp4` — build notes

Built from the Nov 23/30/Dec 1 raws above plus 8 photos (not in this folder — see the
scratchpad used to build it). Rendered as one independent file per segment, then joined
with ffmpeg's concat demuxer (video stream-copied, audio re-encoded fresh at the join —
see `Logs/2026-12-01.md` for why: stream-copying AAC audio across independently-encoded
segment files glitches at each join). Photo captions do not claim a BSH/FH building
identity for any photo except the one with direct evidence (a handwritten "FH" label in
frame) — nobody has supplied that mapping yet.

### `Edited/20261201_demo_video2_attack-scenarios_edit.mp4` — build notes

Cut points were read directly off the terminal's own progress output (`s10_redblue.py` prints
a `===== HH:MM:SS  SN <name> =====` header plus a before/attack/after/Tell block per scenario),
not guessed from a contact sheet. Same per-segment-render + concat-demuxer pipeline as Video 1
(see its build notes above for why). The S6 beat's Campus Map dots going green→orange→red and
the restore beat's dots going back to green are real, timestamp-correlated effects of that run,
not staged.

**Revised after Luis's review** (first cut had captioned the Alarms-log/pre-existing-NodeOffline
content and a closing caveat about an unrelated BSH dot — both removed per his request) to
instead use two real events found on frame-by-frame review of `IMG_8175.MOV`, the physical-rig
phone clip, which the first cut had treated as plain B-roll:
- One building's **two status LEDs lose power together**, lit through source t=44, dark by t=45.
- The other building's **single node's LED goes green → blinking red → solid red** (t≈32 green,
  t≈34-37 blinking, t≈40 solid red), then later also goes dark.
Both are real, frame-verified transitions, not staged — but this phone clip has **no common
clock** with the screen recording (separate devices), so the captions describe what each clip
shows on its own rather than claiming an exact scenario match; the two events happen in the same
rough window as the S6/S7 power-cutting attacks on the screen side, which is why they're placed
next to those beats, not because the timestamps were matched directly.

## Still to record (two videos, max 1:30 each)

Per Luis's professor, Nov 27, 2026:

1. **Normal operation** — the system and the software, *with the sensors working*.
   Covers `Scenarios.md` Scenario 1 (baseline) and Scenario 2 (authorized door access).
   **Video 1 above is the current cut of this.**
2. **The attacks** — Scenario 10 (Red/Blue composite). **Video 2 above is the current cut of
   this** — not yet confirmed watched end-to-end by Luis.

Two things to know before filming, both from `STATUS.md`:

- **There is no intrusion state in the HMI.** The `Device` UDT `Status` member is
  0 green / 1 yellow / 2 red and tracks *heartbeat age* only; blue (recovering) and
  intrusion red are not built. During an attack the Campus_Map dots stay **green** —
  the nodes are healthy, they are just being commanded. The visible evidence is in the
  detail popups, the alarm journal and the physical rig, not the dots.
- **BSH-Door `DoorPosition` reads true with the gate both open and closed** (reed switch,
  GPIO 34, open item since Oct 29). Do not use door position as proof on camera; use the
  `ACCESS_GRANTED` pulse.
