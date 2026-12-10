---
layout: default
title: Encrypted talk groups
parent: Comms (Push-to-Talk)
nav_order: 3
permalink: /comms/encryption
description: Encrypt OpenMANET comms talk groups with P25 AES-256 — key files, KFDtool .ekc containers, mapping talk groups to keys, and strict mode.
---

## Overview

Any comms talk group can be encrypted with **P25 AES-256** (TIA-102 algorithm `0x84`), the same voice encryption P25 radios use. Each talk group is bound to one **key ID**; every node on that talk group needs the key with that ID.

- Each 20 ms IMBE frame is encrypted on the node just before it is sent and decrypted just after it arrives. Frames stay the same size.
- Because this is standard P25 encryption, encrypted calls can pass through an [FNE gateway]({% link comms/fne-gateway.md %}) to P25 radios that hold the same key — the gateway itself needs no keys.
- Keys never appear in logs, snapshots, or API responses, and never reach the browser: in web mode the node encrypts what the browser sends and decrypts what it plays.

> **What P25 encryption does not do.** It has no integrity check. A node with the right key ID but a different key plays noise instead of refusing the call, and frames are not protected against tampering or replay. Treat it as P25-grade voice privacy.

---

## 1. Load the keys

A node reads its keys from one **key file**, `comms.encryption.keyFile` (default `/etc/openmanetd/keys`). Load the same keys on every node that should share an encrypted talk group. Only **AES-256** keys are used.

### Import a KFDtool key container (recommended)

If your keys are in a KFDtool or DVMProject KFDEKC key container (`.ekc`):

1. In the web UI, open the **Comms** page and press **AUDIO** in the toolbar.
2. In the **P25 / FNE Gateway** panel, under **Key container**, choose the `.ekc` file and enter its password.
3. Press **Import keys**. The panel lists the key IDs it loaded and how many unusable keys it skipped.

Importing **replaces** the node's keys with the container's AES-256 traffic keys and restarts comms. DES and ARC4 keys and key-encryption keys are skipped, and a container with two different keys under one key ID is rejected. The password is used once to unlock the container and is never stored.

### Or write a plain key file

One key per line, `<key ID> <64 hex digits>`. Key IDs are 1–65535, in decimal or `0x` hex. Lines starting with `#` are comments:

```
# key ID  AES-256 key
0x1234    0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

Keep it private: `chmod 600 /etc/openmanetd/keys`.

### Or point at the container directly

`keyFile` can also be an `.ekc` container, with its password in the same path plus `.pass` (for example `/etc/openmanetd/keys.ekc.pass`, `chmod 600`). Comms then unlocks the container every time it starts, which is slow on MIPS routers. Importing it once (above) avoids that and avoids storing the password.

---

## 2. Encrypt talk groups

### Web UI

In the **P25 / FNE Gateway** panel, under **Encrypted talk groups**, each channel has a key ID field:

- Type the key ID in hex (for example `1234` or `0x1234`); the field suggests the key IDs loaded on the node. Leave it blank for a clear talk group.
- Press **Save encryption**. Comms restarts.

With a plain key file, a key ID that isn't in it is refused before saving. A key file that is still an `.ekc` container can't be read until comms unlocks it at start, so there the check happens when comms restarts.

### Config file

```yaml
comms:
  encryption:
    keyFile: /etc/openmanetd/keys
    talkGroups:        # talk group (channel) number: key ID
      2: 0x1234
```

Set the same key ID for a talk group on every node that uses it.

---

## 3. What to expect

- The Comms page's encryption chip shows **SECURE · KID …** while the active channel is encrypted, and **CLEAR** otherwise.
- **Strict mode.** An encrypted talk group drops clear calls, and any talk group drops encrypted calls it has no key for. Dropped calls still mark the channel busy, so half-duplex never lets you talk over a call you can't hear.
- **Joining mid-call works.** Every packet carries its own encryption sync, so a node that tunes in partway through a call starts playing at the next packet.
- **Comms won't start insecure.** If an encrypted talk group's key is missing, or the key file can't be read, comms refuses to start rather than running that talk group in the clear. The error names the problem.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Calls on an encrypted talk group are silent on one node | That node has no key with the talk group's key ID, or the talk group is clear on one side and encrypted on the other. | Make the key ID and key match on every node. |
| Calls play as loud noise | Same key ID, different key. P25 encryption can't detect this. | Re-import the same keys on both nodes. |
| Save fails with "no readable key file" | No keys are loaded yet. | Import keys first, then encrypt talk groups. |
| Comms stops after importing new keys | A talk group is encrypted with a key ID the new keys don't include. | Import a container that includes it, or clear that talk group's key ID. |

The `crypt_*` counters in the instrumentation snapshot (`comms.ports[*]`) count encrypted, decrypted, and dropped frames per talk group.

---

## See also

- [DVM FNE gateway]({% link comms/fne-gateway.md %}) — carry encrypted talk groups to P25 systems.
- [How comms works]({% link comms/how-it-works.md %}) — where encryption sits in the audio pipeline.
