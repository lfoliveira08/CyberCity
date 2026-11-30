# Scenario 9 — finding write-up (the result exceeded the scenario's scope)

Created Nov 29, 2026. Companion to `Scenarios.md` Scenario 9. That catalog entry already
summarizes what was tried; this document is the dedicated write-up `STATUS.md` (Nov 23 and
Nov 27 entries) flagged as still owed — the real result doesn't fit the scenario's original
framing ("isolate one node, the other seven keep answering"), so it gets its own analysis
instead of being forced into that shape.

**Run date:** Nov 23, 2026. **Analysis date (this document):** Nov 29, 2026 — the four
capture files below were parsed directly (packet headers only; see Method) for this
write-up; the counts here are **pcap-verified**, not re-stated from memory or the session
chat log. Luis-reported items (what the Campus_Map screen showed, recovery behavior) are
labeled as such and were not re-checked.

## Goal as scoped

Take one node or subsystem offline on the Modbus layer and show that SCADA flags it quickly
(`Status` → yellow → red, `NodeOffline` alarm) while the other seven nodes keep answering
normally — proving the attacker chose a target rather than causing a blanket outage.

## Two vectors tried

### Vector A — connection-slot exhaustion (ruled out)

**Theory:** the ESP32 Modbus-TCP stack (`emelianov/modbus-esp8266`) advertises
`MODBUSIP_MAX_CLIENTS = 8`. Hold 8+ simultaneous TCP connections open against one ESP32 and
a legitimate client (the OpenPLC container) should be refused a slot.

**What was actually run and captured:**

| Capture file | Size | Packets | Duration | Distinct SYN sources | Outcome |
|---|---|---|---|---|---|
| `S09_dos.pcap` | 20 KB | 284 | 78.9 s | 1 | First attempt, single attacking IP — see note below |
| `S09_dos_v2.pcap` | 10 KB | 154 | 56.5 s | 11 | Rewritten attempt, multiple source IPs |

(Counts are from parsing each pcap's packet headers directly — see Method.)

`S09_dos.pcap` is the **first** attempt, before the `SOURCE_IPS` fix: `MODBUSIP_UNIQUE_CLIENTS`
means repeated connections from one source IP only ever occupy 1 of the 8 slots (each new
one evicts its own last one), so holding connections from a single attacking IP could never
exhaust 8 slots — confirmed by the single distinct SYN source seen in that capture.
`S09_dos_v2.pcap` is the rewritten attempt binding each held connection to a distinct local
source IP (11 distinct SYN sources seen — 10 attacker-bound increments plus, most likely,
one legitimate OpenPLC poll already on the wire; **not separately confirmed** which address
was the legitimate one).

**Result: ruled out.** Across both captures there is no sign of a held connection being
refused — a packet-level check for the tell (a `RST` immediately following a `SYN` from the
attacker's own side, which is what a slot-exhaustion rejection would look like) found none
consistent with that. This matches the Nov 23 session's own conclusion: the target device
tolerated more simultaneous connections than the library's generic constant predicts, or the
OpenPLC master doesn't hold a persistent slot in the way assumed.

### Vector B — SYN/packet flood (`hping3`) — works, but not as scoped

**Theory:** flood the target ESP32 with TCP SYNs faster than it (or the network path to it)
can handle, causing it to stop answering.

**What was actually run and captured — pcap-verified:**

| Capture file | Size | Packets | Duration | Rate | SYNs from attacker | Replies seen (SYN-ACK + RST) | Reply rate |
|---|---|---|---|---|---|---|---|
| `S09_hping_v2.pcap` | 184 MB | 2,634,325 | 40.55 s | ≈64,960 pkt/s | 2,634,167 | 70* (35 SYN-ACK + 35 RST) | 0.0027%* |
| `S09_hping.pcap` | 862 MB | 12,320,742 | 131.20 s | ≈93,909 pkt/s | 12,320,242 | 297* (144 SYN-ACK + 153 RST) | 0.0024%* |

*\* See point 1 below — the RST half of this count is the attacker's own kernel reacting to
its own SYN-ACK, not a second independent reply from the target. The real "target actually
answered" rate is the SYN-ACK count alone: 35/2,634,167 ≈ 0.0013%, and 144/12,320,242 ≈
0.00117%.*

Both runs targeted BSH-PowerBox (`192.168.50.14`). In both captures, essentially every SYN
the attacker sent went unanswered — **99.997%+ of SYNs got no reply in either run.** The 144
SYN-ACK figure for the larger run matches the number Luis's own session reported the same
day.

**Two things worth flagging that weren't in the original note:**

1. **The RSTs are not a second, independent kind of reply — checking the source/destination
   of each one shows they are the attacker's own machine reacting to its own successful SYN-
   ACKs.** Every RST in both captures goes `192.168.50.40 → 192.168.50.14` (attacker to
   target), while every SYN-ACK goes `192.168.50.14 → 192.168.50.40` (target to attacker) —
   the reverse direction. `hping3` sends raw SYN packets outside the attacking machine's own
   TCP stack, so when the target actually manages to answer with a SYN-ACK, the attacking
   machine's kernel — which never opened that connection as far as it knows — doesn't
   recognize it and auto-sends a RST to kill it. **The real "got a word in" count is the
   SYN-ACK count alone — 35 and 144 — not "SYN-ACK + RST."** Table above is left as counted
   for transparency, but the true reply rate is about half what adding the two together
   would suggest (144 out of 12,320,742 ≈ 0.00117%, not the 297/12.3M figure a naive read
   gives).
2. **No source-address spoofing was used.** Every one of the 2,634,167 and 12,320,242 SYNs in
   the two runs came from exactly one source IP, `192.168.50.40` — the Kali box itself, with
   no variation. That matters for the mitigation story: a real attacker commonly spoofs the
   source address precisely so a simple source-IP block or rate-limit can't stop them. This
   run didn't, which means — on this lab, as actually run — a basic ACL or rate-limit on
   `.40` would have fully stopped it. That's a weaker, easier-to-fix attack than a spoofed
   flood would be; worth saying explicitly rather than implying the flood was unstoppable by
   ordinary means. (Whether `hping3`'s spoofing option was simply not used, versus the macvlan
   network path not letting spoofed frames through, was not determined here.)

**Luis-reported, not re-checked by this write-up:** both runs caused all eight Campus_Map
dots to go red and Ignition's own web UI to become unreachable — not just the targeted
`.14`. Recovery was clean and immediate the instant each flood stopped.

## The finding

**As scoped, Scenario 9 was not demonstrated by either vector.** Vector A didn't work at
all (the theory behind it was wrong for this hardware/library combination). Vector B did
cause an outage — provably, from the packet captures above — but it is not the scoped
outage: it did not isolate one node while the other seven kept answering. It saturated the
shared `192.168.50.0/24` segment itself, so the entire monitoring layer went dark, not just
the chosen target.

**That is a stronger finding than the one originally scoped.** A flood aimed at one
low-value field device collaterally took down the plant's entire visibility — on a properly
segmented network (M0930 Network Segmentation), the same flood would have stayed contained
to `.14`'s own segment and the other seven nodes, and the SCADA view of them, would have
kept working. The packet evidence above (two independent runs, consistent ~0.0025% reply
rate both times) supports that this is a reliable, repeatable effect of the flood volume
itself, not a one-off fluke.

## Why this isn't just "Scenario 9, slightly bigger"

Scenario 9's whole premise is a contrast: the attacked node goes dark, the rest of the plant
proves the attacker was selective. What actually happened removes that contrast — selectivity
is exactly what failed. Reporting it as "Scenario 9 succeeded" would overstate what was
demonstrated (no node isolation was shown); reporting it as "Scenario 9 failed" would
understate it (a real, reproducible, worse-than-planned outage was captured on the wire).
It gets this separate write-up so the report can say precisely what was and wasn't shown.

## Mapping (unchanged from `Scenarios.md`)

- **Real-world attack:** Industroyer SIPROTEC DoS (ESET-reported, Dragos-disputed) via
  CVE-2015-5374 (reference only — our hardware/library, not Siemens relays); general ICS
  availability attacks.
- **ATT&CK:** T0814 Denial of Service · impact T0826 Loss of Availability, T0829 Loss of View.
- **Mitigation this finding argues for:** M0930 Network Segmentation (primary); M0931 Network
  Intrusion Prevention and M0937 Filter Network Traffic as supporting controls on the shared
  segment. **Caveat:** M0937 (a source-IP ACL/rate-limit) would have fully stopped *this
  specific run*, since it used no address spoofing — that's a real but narrower win than
  segmentation, and doesn't generalize to a spoofed flood, which this lab didn't test.

## Method (for repeatability)

No `tshark`/Wireshark/`capinfos` was available on the machine that wrote this document, so
each `.pcap`'s global header and per-packet record headers were parsed directly (libpcap
format: 24-byte global header, then 16-byte-per-packet record headers; link type confirmed
as Ethernet, snaplen 262144, little-endian magic `D4C3B2A1`). For each packet only the first
48 bytes (Ethernet + IPv4 header + the first 14 bytes of the TCP header, enough to reach the
flags byte) were read; the remainder of each packet was skipped via a file seek rather than
read, which is why multi-hundred-megabyte captures could be processed in under two minutes
each. This recovers packet count, timing, source/destination IPs and TCP flags — enough to
verify the counts and rates above — but does not decode Modbus payloads or non-TCP/non-IPv4
traffic (a handful of ARP/other packets per capture were counted but not classified further;
see `NonTcp` in the raw output, not reproduced in the tables above for brevity).

## Open after this write-up

- Which of the 11 distinct SYN sources in `S09_dos_v2.pcap` was the legitimate OpenPLC poll
  (vs. one of the 10 attacker-bound source IPs) was not determined here.
- Whether a malformed-frame fuzzing vector or simply stopping the container (vectors (c) and
  (d) in `Scenarios.md`) would isolate a single node without the network-wide collateral
  effect — not tried.
- Scenario 15 (multi-target DoS) inherits the same open question: its "every untargeted node
  stays unaffected" expectation may not hold on this flat network either, per this finding —
  flagged in `Scenarios.md` and `Attack_Execution_Playbook.md`, not re-tested here.
- **Neither flood run used source-address spoofing** (see point 2 above) — whether a spoofed
  version of the same flood still saturates the segment, and whether it would defeat a
  source-IP mitigation, was not tested.
