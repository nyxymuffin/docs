---
layout: default
title: MACsec Group
nav_order: 13
permalink: /macsec-groups
description: Put a radio in an encrypted MACsec group with its own key, shared radio to radio by QR code.
---

# MACsec Group (Experimental)

A MACsec group gives a set of radios its own encrypted network on top of the shared mesh. A radio is in at most one group. Every radio still joins the mesh with the mesh-wide WPA3 passphrase, but traffic inside a group is encrypted again with a key only the group's members hold. A radio that is not in the group still forwards the group's frames across the mesh, but it cannot read them.

There is no key server to run and no radio that has to be present. One radio generates a group key, you copy it to the other members by QR code, and whichever members are on the mesh elect a **key leader** among themselves. If the key leader leaves, the rest elect another within seconds. If the mesh splits, each side elects its own, and they settle on one again when the split heals.

> **Status:** experimental. The software is complete, but group keying has not yet been run on real nodes (the Phase 0 bench tests are still owed). Treat it as a preview until those results are in.

---

## How it works

| Layer | What protects it | Who holds the key |
|-------|------------------|-------------------|
| Mesh links (802.11s) | WPA3 SAE | Every radio on the mesh |
| Group traffic | MACsec (IEEE 802.1AE), keyed by MKA in pre-shared-key mode | Members of that group only |

### Group name and ID

Everything about a group except its key comes from its **name**. Every member works out the same values from it:

| Value | Example for `CT` | Range |
|-------|------------------|-------|
| Group ID, shown next to the name | `37D9` (shown as `CT · 37D9`) | 4 hex characters |
| VLAN on `bat0` | `bat0.3566` | 1024–4093 |
| Subnet | `10.102.0.0/16` | `10.64.0.0` to `10.127.255.255`, never the mesh's `10.41.0.0/16` |

The name travels inside the shared key, so members always agree on it, and it cannot be changed after the group is created. Names are compared exactly, so `CT` and `ct` are different groups.

Two teams can pick the same name. Their groups then share an ID, VLAN and subnet, but their keys differ, so neither can read the other's traffic. Check the **Fingerprint** to tell two same-named groups apart.

### What the radio sets up

- **A VLAN of `bat0`** for the group. MACsec cannot sit on `bat0` directly, because `bat0` is a port of the `br-ahwlan` bridge.
- **A MACsec device** named `macsec-grp` on that VLAN, run by `wpa_supplicant_macsec`.
- **A bridge** named `br-grp` with the group's subnet and its own firewall zone.

The radio's group address reuses the host part of its mesh address: a radio at `10.41.25.72` in group `CT` is `10.102.25.72`. Because mesh host parts are unique, group addresses are unique too.

The group key is a 32-byte connectivity association key (CAK) with a 16-byte name (CKN), both from the kernel's random number generator. Members use it to agree on a short-lived data key, which the key leader rotates. Any member can be key leader: the one with the lowest MAC address wins the election.

---

## Create a group

1. Open **Settings → Group** on one radio.
2. Under **New Group**, enter a name your team will recognise. Leave the cipher on **Node default** unless you have a reason to change it.
3. Leave **Start now** on and press **Create group**.

The group appears under **This Node's Group** with its ID, subnet and VLAN. With no other members yet, its state is **No peers**.

If the radio is already in a group, **Create group** stops with a message naming that group. Press **Replace** to leave it and create the new one.

## Add a radio to a group

On the radio that already has the group:

1. Under **This Node's Group**, press **Show key**.
2. Read the warning and press **Show key** again. A QR code appears under the list.

On the radio you are adding:

1. Open **Settings → Group**.
2. Under **Join Group**, press **Scan QR** and photograph the code, or use **Paste code** for a code shared as text. It starts with `OPENMANETGK2:`.
3. Check the group name and source radio, then press **Join group**.
4. If the radio is already in another group, joining stops with a message naming it. Press **Replace** to switch groups.

Codes from earlier builds, which used group numbers and start with `OPENMANETGK1:`, are refused. Share the group again from an updated radio.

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

With no group, the panel reads **This node is not in a group.**

**Peers** is the number of other members this radio can hear. **Key leader** shows `This node` or the MAC address of the member currently elected to hand out data keys. **Fingerprint** is a short code derived from the key: two radios with the same fingerprint hold the same key, which lets you check a join without showing the key.

## Rotate a key or handle a lost radio

A radio that is lost, captured or handed to someone else still holds its group key. **Rotate the group:**

1. On a radio you control, create a new group. You can reuse the name; the new group gets a fresh key either way. Press **Replace** when asked.
2. Share the new key to every remaining member. Each one stops at **Join group** with a message naming the old group; press **Replace** to switch.

The lost radio keeps the old key, which no longer matches anyone.

## Leave a group

Press **Leave group** under **This Node's Group** and confirm. This stops the group and erases its key from the radio.

## Limits

- **One group per radio.** Joining or creating another group replaces it.
- **Members can reach each other's radios.** A group's firewall zone accepts input, so any member can reach another member's own services (web UI, SSH) on its group address.
- **Voice is not moved into a group.** Push-to-talk talkgroups stay on the mesh network. A later change can move voice onto a group bridge.
- **ATAK CoT stays on the mesh**, in the clear to every mesh member.
- **Multicast inside a group is flooded.** batman-adv cannot see into MACsec frames to optimise multicast, so group multicast reaches every radio on the mesh (still encrypted).
- **Licensing:** FCC Part 97 forbids encryption meant to hide content. Radios using groups must run under Part 15 or another rule that allows encryption.

## Troubleshooting

All commands run on the radio as root.

Check the supplicant. The VLAN number is the group's VLAN from the Group page (here `CT`, VLAN 3566):

```sh
wpa_cli_macsec -p /var/run/openmanet-macsec/grp.ctrl -i bat0.3566 status
```

`Secured=Yes` and a non-zero `live_peers` mean the group is up. The supplicant calls the key leader the *key server* (its MKA name): `key_server_sci` is the key leader's ID. Ignore `Is Key Server`, which always reads `No` in this supplicant version.

Check the MACsec device and its peers (one receive channel per live peer):

```sh
ip macsec show macsec-grp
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

The group key lives in `/etc/openmanetd/groupkeys/group.json` (root-only) and survives firmware upgrades. A radio upgraded from a build with numbered groups keeps one of them: the lowest-numbered group that was on, or the lowest-numbered one if none was. It erases the others and logs each one by name (`logread -e "MACsec groups"`). Never copy these files off a radio; share keys with **Show key** instead. Leaving a group removes the file, but flash storage can keep old blocks, so treat a radio that held a key as holding it until the group is rotated.

If the group does not come back after a reboot, `logread -e "MACsec group"` shows the restore attempts. The radio retries for about five minutes while the mesh comes up; after that, toggle the group off and on in Settings → Group.

---

## See also

- [Web UI](./web-ui) — where the Group page lives.
- [Networking](./networking) — the mesh addressing that group addresses build on.
- [OpenMANETd Daemon](./openmanetd) — the daemon that stores keys and runs the supplicants.
