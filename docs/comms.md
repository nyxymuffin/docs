---
layout: default
title: Comms (Push-to-Talk)
nav_order: 11
has_children: true
permalink: /comms
description: P25 push-to-talk voice comms for OpenMANET nodes — architecture overview, encryption, the DVM FNE gateway, and per-device setup.
---

## Overview

Comms is the OpenMANET push-to-talk (PTT) voice subsystem. It runs as part of `openmanetd` and carries live audio between nodes over the mesh as **P25 Phase 1 IMBE** voice in RTP on multicast UDP. A node runs five parallel **talk groups** (each on its own multicast port), enforces half-duplex within each group, and takes PTT events from a selectable control source. A browser-only **web mode** is also available for nodes that have no sound card at all.

Because the voice is P25, comms can also:

- **Encrypt** talk groups with P25 AES-256, the same algorithm P25 radios use — see [Encrypted talk groups]({% link comms/encryption.md %}).
- **Bridge to P25 systems** through a DVMProject FNE, with one node acting as the gateway — see [DVM FNE gateway]({% link comms/fne-gateway.md %}).
- **Identify talkers** with a 24-bit P25 radio ID per node, shown to listeners and passed on to the FNE.

---

## At a glance

| Parameter | Value |
|---|---|
| Codec | P25 Phase 1 IMBE, 88 bits per frame (4.4 kbps voice) |
| Codec sample rate | 8 kHz (the audio pipeline runs at 48 kHz and resamples) |
| Frame size | 20 ms, one 11-byte codeword per RTP packet |
| Loss concealment | Repeat the last frame at halving volume; no in-band FEC |
| Encryption | Optional per talk group: P25 AES-256 (algorithm `0x84`) |
| Transport | RTP over multicast UDP |
| RTP payload type | 100 (dynamic, IMBE) |
| RTP clock rate | 8000 Hz |
| Talk groups | 5 channels on `239.192.41.1`, ports 38801, 38803, 38805, 38807, 38809 |
| RTP MTU | 1400 bytes |
| RTCP Sender Report interval | 5 s (outbound only; inbound RTCP not processed) |
| Default playback / capture latency hint | 60 ms each |

> **Not compatible with Opus builds.** Earlier OpenMANET releases sent Opus (RTP payload type 111). A P25 node ignores Opus packets, and an Opus node cannot decode IMBE, so update every node on the mesh together. The ATAK Voice plugin doesn't send IMBE either — see [ATAK Voice plugin interop]({% link comms/atak-voice-plugin.md %}).

---

## Control sources

Comms supports several PTT control sources, selected by the `comms.controlSource` config key:

- **`openvlm`** *(default)* — OpenVLM USB HID dongle. GPIO3 on the dongle is the PTT button: press → `PTTDown`, release → `PTTUp` (hold-to-talk). VOL+ / VOL− buttons on the dongle also drive the system ALSA mixer via a built-in `alsa.Controller` aux event handler.
- **`web`** — Browser-driven PTT. The browser owns audio I/O and the node's audio backend is bypassed entirely, so this mode works on nodes with no sound card.

---

## In this section

- [How comms works]({% link comms/how-it-works.md %}) — operator-level walkthrough of the audio pipeline, talk groups, half-duplex, radio IDs, and loss handling.
- [Setting up comms]({% link comms/setup.md %}) — enable comms on a node, pick a control source, wire the hardware, and verify it's working.
- [Encrypted talk groups]({% link comms/encryption.md %}) — load AES-256 keys (including KFDtool `.ekc` containers) and encrypt talk groups.
- [DVM FNE gateway]({% link comms/fne-gateway.md %}) — connect the mesh to a P25 system through a DVMProject FNE.
- [ATAK Voice plugin interop]({% link comms/atak-voice-plugin.md %}) — why the Voice plugin no longer joins comms talk groups.

---

## See also

- [OpenMANETd Daemon]({% link openmanetd.md %}) — the daemon that hosts the comms subsystem.
- [Networking]({% link networking.md %}) — mesh interface and multicast routing context.
- [Web UI]({% link web-ui.md %}) — the browser Comms page, including the P25 / FNE Gateway panel.
