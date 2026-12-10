# CyberCity — labeling cheat sheet for the normal-operation video

CyberCity is a small 3D-printed smart campus: **two buildings, four systems each (8 in total)**, all monitored and controlled from one computer dashboard.

## The 8 systems

**Building 1 — BSH**

| Label | What it is |
|---|---|
| **BSH Elevator** | 3-floor elevator with a motor, 3 floor buttons and a small display. Can be called from the buttons or from the dashboard. |
| **BSH Fire Alarm** | Buzzer and colored LED, a manual pull station, a flame sensor and a gas/smoke sensor. |
| **BSH Door** | Gate with an RFID card reader, a servo arm, an IR sensor and a status LED. A valid card opens it. |
| **BSH Power Box** | Relays that switch power to the other systems in the building. |

**Building 2 — FH (Founder's Hall)**

| Label | What it is |
|---|---|
| **FH HVAC** | Air-conditioning unit: temperature sensor, relay and fan. FH has an HVAC instead of an elevator. |
| **FH Fire Alarm** | Same as the BSH Fire Alarm. |
| **FH Door** | Same as the BSH Door. |
| **FH Power Box** | Same as the BSH Power Box. |

## The software and infrastructure

| Label | What it is |
|---|---|
| **ESP32** | The small board wired to each system's sensors and motors. There are 8, one per system. It is the physical "brain" of that system. |
| **OpenPLC** | Software that acts as an industrial controller (a PLC). Each ESP32 has its own OpenPLC, running in its own container. It reads the ESP32 constantly and passes the data up to the dashboard. |
| **Proxmox** | The server software that hosts the virtual machines. It runs the OpenPLC machine, the Ignition machine and a Kali machine (the Kali machine is not part of normal operation). |
| **Ignition** | The industrial software platform that powers the dashboard. Its Gateway is the server, and its Designer is the tool used to build the screens. |
| **SCADA** | The role Ignition plays: it supervises the whole campus and collects data from all the PLCs, with alarms, logging and rules. Short for "Supervisory Control and Data Acquisition". |
| **HMI** | The screens a person looks at and clicks. Here that is Ignition's **Perspective** screens (Human-Machine Interface). |
| **Campus Map** | The main HMI screen: a picture of each building with one dot per system. Green means the system is alive and reporting; yellow means it is late; red means it is lost. |
| **Detail popup** | Click a dot to see that system's live values and control buttons, such as "Call 3" on the elevator or "Alarm ON" on the fire alarm. |
| **Alarms panel** | The list of active alarms and the event log. |
| **Heartbeat** | A number each ESP32 counts up once per second. If it stops climbing, the dashboard marks that system offline. |

## How it connects

Sensor or motor → **ESP32** → **OpenPLC** → **Ignition (SCADA/HMI)** → what you see on screen. Commands travel the opposite way: a button on screen moves a real motor, opens a door or sounds a buzzer.

## Don't label

- **Don't label which building a photo shows** unless it is visible in the frame. Only one photo has a handwritten "FH" label.
- **Don't use the word "attack"** in this video.
- **Don't point at the BSH Door's "door position" value.** It reads the same open and closed (known bug).
- **Don't call a green dot "secure".** Green only means the system is alive and reporting.
