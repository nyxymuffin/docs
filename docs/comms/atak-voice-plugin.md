---
layout: default
title: ATAK Voice plugin interop
parent: Comms (Push-to-Talk)
nav_order: 5
permalink: /comms/atak-voice-plugin
description: The ATAK Voice plugin (Vx) no longer joins OpenMANET comms talk groups now that comms carries P25 IMBE voice.
---

## Overview

The ATAK **Voice plugin** ("Vx", v1.7.8 and later) has a **Multicast** channel type that sends voice as RTP over multicast UDP. Earlier OpenMANET releases carried comms as Opus, and a Vx multicast channel set to a talk group's address and port could share that talk group with OpenMANET nodes.

**That no longer works.** Comms now carries **P25 IMBE** voice (RTP payload type 100). The Voice plugin doesn't send IMBE, so OpenMANET nodes discard its packets, and the plugin can't play the IMBE that nodes send.

---

## What still works

- An Android TAK device joined to the mesh can still use the OpenMANET **web UI** Comms page in its browser for PTT. The browser encodes and decodes IMBE itself, so no plugin is needed. See [Web UI]({% link web-ui.md %}).
- The Voice plugin's **Mumble** path is unaffected; it was always a separate, server-mediated system unrelated to OpenMANET comms.
- Keep Vx multicast channels off the comms ports (38801–38809 on `239.192.41.1`). Nodes ignore the traffic, but it still uses mesh airtime.

---

## See also

- [Comms overview]({% link comms.md %}) — what changed with P25.
- [How comms works]({% link comms/how-it-works.md %}) — the P25 pipeline, talk groups, half-duplex.
