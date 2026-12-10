---
layout: default
title: DVM FNE gateway
parent: Comms (Push-to-Talk)
nav_order: 4
permalink: /comms/fne-gateway
description: Bridge OpenMANET comms talk groups to a P25 system through a DVMProject FNE, with one mesh node acting as the gateway.
---

## Overview

One node on the mesh can act as a **gateway** to a [DVMProject](https://github.com/DVMProject) **FNE** (the network core of a DVM P25 system). The gateway logs in to the FNE as a peer and bridges chosen mesh talk groups to P25 talk groups in both directions:

- **Mesh → P25.** A call on a bridged mesh channel goes to the FNE on its P25 talk group, with the talker's [radio ID]({% link comms/how-it-works.md %}#radio-ids) as the source.
- **P25 → mesh.** A call the FNE sends for that talk group plays on the mesh channel, with the P25 talker's radio ID.
- **Encrypted calls stay encrypted.** [Encrypted talk groups]({% link comms/encryption.md %}) pass through as ciphertext in both directions, so the gateway needs no traffic keys. Radios on the P25 side need the same key.

```
 mesh nodes ── channel 1 ──┐                         ┌── TG 31337 ── P25 radios,
                           ├─ gateway node ── FNE ───┤               consoles,
 mesh nodes ── channel 2 ──┘   (one per mesh)        └── TG 31338    other peers
```

> **Only one gateway per mesh.** Two gateways would each send the other's calls back, so both would echo.

---

## 1. Before you start

From the FNE's operator, get:

- the FNE's **address and port** (for example `fne.example.org:62031`),
- the **peer ID** the FNE expects from this gateway, and its **password**,
- the **identity** string, if the FNE checks one,
- the **P25 talk group IDs** to bridge,
- the **preshared key** (64 hex digits), if you'll connect over the open internet with the FNE's link encryption.

The gateway node also needs a [radio ID]({% link comms/how-it-works.md %}#radio-ids) and working comms (see [Setting up comms]({% link comms/setup.md %})).

### Connecting over the internet or a VPN

- **Open internet:** set the preshared key. The gateway then wraps every packet in the FNE's AES-256 link encryption, matching the FNE's peer link setting.
- **VPN** (for example the [BLOS]({% link blos.md %}) overlay): the preshared key is optional; without one, traffic to the FNE is plain UDP inside the VPN.

---

## 2. Set up the gateway

### Web UI

On the gateway node, open the **Comms** page, press **AUDIO** in the toolbar, and find the **P25 / FNE Gateway** panel:

1. Set the **Radio ID** if the node doesn't have one.
2. Switch on **FNE gateway (one node per mesh)**. The FNE fields appear.
3. Fill in **FNE address**, **Peer ID**, and **Identity**.
4. Enter the **FNE password**, and the **Preshared key** if you use one. Both are write-only: the panel only shows whether they are set. Leave them blank to keep the current values; **Remove preshared key** clears the key.
5. Under **Bridged talk groups**, press **+ Add talk group** for each mesh channel to bridge, and enter the channel (1–5) and its P25 talk group ID. Each channel maps to one P25 talk group, and each P25 talk group to one channel.
6. Press **Save**. Comms restarts and the gateway logs in to the FNE.

### Config file

```yaml
comms:
  radioId: 1234567
  fne:
    enable: true
    address: fne.example.org:62031
    peerId: 9000123
    identity: MESH-GW
    secretFile: /etc/openmanetd/fne
    talkGroups:        # mesh channel: P25 talk group ID
      1: 31337
      2: 31338
```

The password and preshared key live in the secret file (default `/etc/openmanetd/fne`, `chmod 600`), never in `config.yml`:

```
password <FNE peer password>
presharedKey <64 hex digits>
```

The `presharedKey` line is optional.

---

## 3. Verify it's working

In the `openmanetd` log on the gateway:

```
comms: FNE gateway configured link_encrypted=true master=fne.example.org:62031 talk_groups=2
fne: logged in master=fne.example.org:62031 peer_id=9000123
```

`link_encrypted=true` means the preshared key is in use. Then make a call from each side:

- Key up on a bridged mesh channel; the P25 side should hear it on the mapped talk group, showing your node's radio ID.
- Key up on the P25 talk group; mesh nodes should hear it on the mapped channel. The web UI shows the P25 talker's radio ID next to the channel.

The `comms.fne` section of the instrumentation snapshot shows `connected`, login and NAK counts, and calls and frames in each direction.

---

## How the bridge behaves

- **Link upkeep.** The gateway pings the FNE every 5 seconds and reconnects after 5 missed pings, a NAK, or the FNE closing the connection. It announces itself on each bridged talk group when it logs in.
- **Latency.** Mesh voice is grouped into P25 voice blocks of 9 frames before it goes to the FNE, which adds about 180 ms toward the P25 side. A call ends after 200 ms of silence.
- **Half duplex across the bridge.** Whichever side is talking keeps the talk group; frames from the other side are dropped until it's free.
- **Strict encryption still applies.** A clear call from the P25 side is refused on an encrypted mesh talk group, and mesh nodes drop encrypted calls they have no key for.
- **Gateway problems don't stop the mesh.** If the gateway's settings are wrong, the log says `FNE gateway not started` and the mesh talk groups keep working without it.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No `fne: logged in` line | Wrong address or port, the FNE is unreachable, or the peer ID or password is wrong. | Check the values with the FNE's operator; check the node can reach the FNE. |
| Logs in, then keeps reconnecting | Pings are lost, or the preshared key doesn't match the FNE's link setting. | Check the network path; confirm whether the FNE expects link encryption. |
| P25 calls don't play on an encrypted mesh channel | The P25 talk group carries clear calls, which strict mode refuses. | Use a clear mesh channel for that talk group, or encrypt the P25 side with the same key. |
| P25 radios hear noise from the mesh | Same key ID, different key. | Load the same key on both sides. |
| Calls echo | A second gateway is bridging the same talk groups. | Run only one gateway per mesh. |

---

## See also

- [Encrypted talk groups]({% link comms/encryption.md %}) — keys and strict mode.
- [How comms works]({% link comms/how-it-works.md %}) — talk groups, half-duplex, and radio IDs.
- [BLOS]({% link blos.md %}) — the VPN overlay that can carry the FNE link.
