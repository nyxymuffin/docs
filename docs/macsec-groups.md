---
layout: default
title: MACsec Groups
nav_order: 13
permalink: /macsec-groups
description: Encrypt traffic for a subset of radios on the mesh with per-group MACsec keys, shared radio to radio by QR code.
---

# MACsec Groups (Experimental)

A MACsec group gives a subset of radios its own encrypted network on top of the shared mesh. Every radio still joins the mesh with the mesh-wide WPA3 passphrase, but traffic inside a group is encrypted again with a key only the group's members hold. A radio that is not in the group still forwards the group's frames across the mesh, but it cannot read them.

There is no key server to run and no radio that has to be present. One radio generates a group key, you copy it to the other members by QR code, and whichever members are on the mesh elect a **key leader** among themselves. If the key leader leaves, the rest elect another within seconds. If the mesh splits, each side elects its own, and they settle on one again when the split heals.

> **Status:** experimental. The software is complete, but group keying has not yet been run on real nodes (the Phase 0 bench tests are still owed). Treat it as a preview until those results are in.

---

## How it works

| Layer | What protects it | Who holds the key |
|-------|------------------|-------------------|
| Mesh links (802.11s) | WPA3 SAE | Every radio on the mesh |
| Group traffic | MACsec (IEEE 802.1AE), keyed by MKA in pre-shared-key mode | Members of that group only |

Each group on a radio gets:

- **A VLAN of `bat0`.** Group N uses 802.1Q VLAN 3000+N (`bat0.3001` for group 1). MACsec cannot sit on `bat0` directly, because `bat0` is a port of the `br-ahwlan` bridge.
- **A MACsec device** named `macsec-grpN` on that VLAN, run by its own `wpa_supplicant_macsec`.
- **A bridge** named `br-grpN` with its own subnet and firewall zone.

Group addresses reuse the radio's host part of its mesh address. A radio at `10.41.25.72` is `10.201.25.72` in group 1, `10.202.25.72` in group 2, and so on up to group 8 (`10.208.x.y`). Because mesh host parts are unique, group addresses are unique too.

The group key is a 32-byte connectivity association key (CAK) with a 16-byte name (CKN), both from the kernel's random number generator. Members use it to agree on a short-lived data key, which the key leader rotates. Any member can be key leader: the one with the lowest MAC address wins the election.

---

## Create a group

1. Open **Settings → Groups** on one radio.
2. Under **New Group**, enter a name, pick a group number (1–8) and leave the cipher on **Node default** unless you have a reason to change it.
3. Leave **Start now** on and press **Create group**.

The group appears in the list. With no other members yet, its state is **No peers**.

## Add a radio to a group

On the radio that already has the group:

1. In the **Groups** list, press **Show key** on the group's row.
2. Read the warning and press **Show key** again. A QR code appears under the list.

On the radio you are adding:

1. Open **Settings → Groups**.
2. Under **Join Group**, press **Scan QR** and photograph the code, or use **Paste code** for a code shared as text. It starts with `OPENMANETGK1:`.
3. Check the group name, number and source radio, then press **Join group**.

Press **hide** on the first radio as soon as the second one has scanned the code. **Anyone who can see the code can join the group**, so share it in person and never in a chat or a screenshot you keep.

The mesh-join code (Settings → Wireless → Share Mesh) and a group code are separate on purpose. Sharing the mesh never hands out a group key, and each scanner rejects the other kind of code.

## Read the state

| State | Meaning | What to do |
|-------|---------|------------|
| **Secured** | A data key is installed and at least one other member is live | Nothing |
| **No peers** | The group runs but no other member is reachable | Check that another member is on and in range |
| **Starting** | The supplicant has just started or MKA has not finished | Wait a few seconds |
| **Failed** | The supplicant stopped or MKA reported a failure | See [Troubleshooting](#troubleshooting) |
| **Disabled** | The key is stored but the group is off on this radio | Turn it on with the toggle |

**Peers** is the number of other members this radio can hear. **Key leader** shows `This node` or the MAC address of the member currently elected to hand out data keys. **Fingerprint** is a short code derived from the key: two radios with the same fingerprint hold the same key, which lets you check a join without showing the key.

## Rotate a key or handle a lost radio

A radio that is lost, captured or handed to someone else still holds every group key it had. **Rotate every group it held:**

1. On a radio you control, create a new group with the same number (delete the old one first, or use a free number).
2. Share the new key to every remaining member. When a member already holds the old key at that number, **Join group** stops with a message naming the stored group; press **Replace stored group** to swap it.
3. Delete the old group from any radio that still has it.

The lost radio keeps the old key, which no longer matches anyone.

## Limits

- Up to **8 groups** per radio.
- **Members can reach each other's radios.** A group's firewall zone accepts input, so any member can reach another member's own services (web UI, SSH) on its group address.
- **Voice is not moved into a group.** Push-to-talk talkgroups stay on the mesh network. A later change can move voice onto a group bridge.
- **ATAK CoT stays on the mesh**, in the clear to every mesh member.
- **Multicast inside a group is flooded.** batman-adv cannot see into MACsec frames to optimise multicast, so group multicast reaches every radio on the mesh (still encrypted).
- **Licensing:** FCC Part 97 forbids encryption meant to hide content. Radios using groups must run under Part 15 or another rule that allows encryption.

## Troubleshooting

All commands run on the radio as root.

Check the supplicant for group N (here group 1):

```sh
wpa_cli_macsec -p /var/run/wpa_supplicant_macsec/grp1 -i bat0.3001 status
```

`Secured=Yes` and a non-zero `live_peers` mean the group is up. The supplicant calls the key leader the *key server* (its MKA name): `key_server_sci` is the key leader's ID. Ignore `Is Key Server`, which always reads `No` in this supplicant version.

Check the MACsec device and its peers (one receive channel per live peer):

```sh
ip macsec show macsec-grp1
```

Read the supplicant log (it logs to syslog as `wpa_supplicant`):

```sh
logread -e wpa_supplicant
```

**After a mesh split heals,** a radio that rejoins should reach the rest of its group within about 15 seconds. The supplicant shipped with group keying carries a fix for an upstream issue where the key leader missed a returning radio's key. As a safety net, openmanetd checks every 5 seconds: if the key leader is missing a live member's key, or members stay unable to see each other, for 20 seconds, it restarts that group's supplicant, at most every 30 seconds. Each restart logs a warning:

```sh
logread -e "missed a member's key"
```

Common causes of **No peers** or **Failed**:

- **Keys differ.** Compare fingerprints on both radios. If they differ, share the key again.
- **Ciphers differ.** The cipher travels with the key, so a re-shared key fixes this too.
- **The MACsec kernel module is missing.** `lsmod | grep macsec` should list `macsec`. Images with group keying include `kmod-macsec` and `wpa_supplicant_macsec`.

Group keys live in `/etc/openmanetd/groupkeys/` (one root-only file per group) and survive firmware upgrades. Never copy these files off a radio; share keys with **Show key** instead. Deleting a group removes its file, but flash storage can keep old blocks, so treat a radio that held a key as holding it until the group is rotated.

If groups do not come back after a reboot, `logread -e "MACsec groups"` shows the restore attempts. The radio retries for about five minutes while the mesh comes up; after that, toggle the group off and on in Settings → Groups.

---

## See also

- [Web UI](./web-ui) — where the Groups page lives.
- [Networking](./networking) — the mesh addressing that group addresses build on.
- [OpenMANETd Daemon](./openmanetd) — the daemon that stores keys and runs the supplicants.
