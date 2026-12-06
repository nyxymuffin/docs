---
layout: default
title: Mesh Time Sync
nav_order: 13
permalink: /time-sync
description: Keeping every node's clock correct from the mesh itself, with GPS nodes as the time source and no internet.
---

# Mesh Time Sync

Every OpenMANET node keeps accurate time from the mesh itself, without internet access. Nodes with a GPS receiver broadcast authenticated NTP time to the mesh about once a minute. Every other node follows those broadcasts and serves NTP to the EUDs attached to it.

Correct time matters beyond the clock display: TLS certificate checks, log correlation across nodes and TAK timestamps all depend on it. Raspberry Pi based nodes have no real-time clock and boot with a wrong time until something sets it.

---

## How It Works

openmanetd manages `ntpd` on every node and decides each node's role on its own:

| Node | Gets time from | Sends to the mesh |
|------|----------------|-------------------|
| GPS node (gpsd reports a receiver) | The receiver through gpsd, using PPS when the board has a PPS source | An authenticated NTP broadcast every 64 s |
| Gateway without GPS | Internet NTP servers | An authenticated NTP broadcast every 64 s, unless a GPS node is heard |
| Any other node | The broadcasts of the GPS nodes (or gateways) it hears | Nothing; it serves time to its EUDs |

There is nothing to configure for the role. When gpsd reports a receiver, openmanetd adds the GPS reference clocks and the broadcast; when the receiver goes away, the node becomes a client again. A client that hears several GPS nodes lets ntpd choose between them, and a GPS node that loses its fix stops being chosen.

Broadcasts are authenticated with an AES-128-CMAC key that every node derives from the mesh passphrase and mesh ID, so no extra key has to be distributed. Unauthenticated broadcasts are ignored. Anyone who knows the mesh passphrase could send time, which is the same trust boundary as joining the mesh.

openmanetd also seeds ntpd's frequency file at boot from a copy it keeps on flash, so a node is synchronized at its first broadcast after boot instead of spending five minutes measuring its oscillator first.

### No GPS node on the mesh

Without a GPS node, every node falls back to ntpd's orphan mode, and the nodes elect one of themselves as the mesh's **time anchor** so they still share one time:

- A node that hears neither a GPS node nor an anchor for five to ten minutes (the spread avoids several nodes starting at once) starts broadcasting its own clock at stratum 8, below the orphan stratum 10 the others run at, so every node follows it.
- An anchor stops broadcasting when it hears a GPS node steadily (for about eight minutes, so a GPS fix that comes and goes does not restart it each time), a pinned anchor, or another anchor with a lower mesh address. That leaves one anchor per mesh, the same airtime as one GPS node.
- If the anchor disappears, the others notice once its broadcasts stop reaching them (about eight minutes) and elect a new one.

The Web UI shows **ORPHAN** on every node in this state, naming the anchor it follows: the nodes agree with each other, but the time is only as correct as the anchor's clock. Treat orphan time as unsynchronized for anything that needs the real time. A GPS node, when one appears, takes over at stratum 1 and the anchor stands down.

To choose the anchor yourself, set `timesync.alwaysBroadcast: true` on one node. It broadcasts all the time, at stratum 7 when there is no GPS, so an elected anchor yields to it and no other node is elected while it is reachable. When a GPS node is present it keeps broadcasting, relaying the GPS time.

### Internet time on a gateway

A gateway (a node with batman-adv `gw_mode server`, which carries the mesh's internet uplink) without a GPS receiver takes time from internet NTP servers and broadcasts it to the mesh. So a mesh with an uplink but no GPS node gets real time instead of orphan time:

- The servers are the node's original NTP server list (see below), or OpenWrt's `openwrt.pool.ntp.org` servers if none was saved.
- A GPS node always wins. A gateway stops broadcasting once it hears a GPS node steadily (about eight minutes after the GPS node's first broadcast), and starts again about eleven minutes after the last GPS broadcast it heard.
- Several gateways all broadcast; they serve the same internet time.
- If the uplink fails, the gateway falls back to orphan mode, and the time anchor election above takes over.

On the gateway, the Mesh Time panel shows the role as **Gateway** and the source as **Internet NTP** with the server's address.

Internet NTP is plain NTP: neither encrypted nor authenticated. Someone who can tamper with the gateway's internet traffic could shift its clock, and the gateway would pass that time on to the mesh, authenticated with the mesh key. A GPS node is the stronger source when one is available.

Other nodes do not use internet NTP servers. openmanetd removes the server list from every node's NTP settings, keeps a copy in `/etc/openmanetd/ntp-servers.saved` (which a gateway reads), and puts the list back if time sync is disabled.

---

## EUDs

Each node answers NTP queries from the mesh subnet and adds DHCP option 42 (NTP server) to the mesh DHCP pool, pointing each EUD at the node that gave it its address.

Not every EUD uses option 42. Android ignores it and takes time from GPS or the cellular network. Linux EUDs using systemd-networkd or NetworkManager can use it; on others, point the NTP client at the node's mesh address by hand.

---

## Status

The **GPS / GNSS** page in the Web UI has a **Mesh Time** panel showing:

- whether the clock is synchronized, in orphan mode, or not synchronized
- the source: the local GPS (PPS or NMEA), or a mesh broadcast and the node it came from
- the node's role, stratum, offset, jitter and root dispersion
- ntpd's view of each source, with the same tally characters as `ntpq -p`

---

## Configuration

In `/etc/openmanetd/config.yml`:

```yaml
timesync:
  # Manage ntpd for mesh time (default: true)
  enable: true
  # Always broadcast, even without a GPS receiver: makes this node the time
  # anchor instead of the elected one (default: false)
  alwaysBroadcast: false
```

With `enable: false`, openmanetd undoes its setup at the next start: it removes its ntpd fragment and key, restores the saved NTP server list and takes its DHCP option 42 back out, then leaves ntpd alone. GNSS and `alwaysBroadcast` changes take effect when openmanetd restarts.

### Files openmanetd writes

| File | Contents |
|------|----------|
| `/tmp/ntpd.d/openmanet.conf` | The ntpd configuration for mesh time, included by the ntpd init script |
| `/var/etc/ntp.keys` | The broadcast key, readable by root and the ntp group only, rebuilt at every boot |
| `/etc/openmanetd/ntp.drift` | The node's oscillator frequency, copied from ntpd at most every 6 hours |

Do not edit the first two by hand; openmanetd overwrites them.

---

## Troubleshooting

**Clients stay unsynchronized.** Check that at least one node reports a GPS fix on the GNSS page and shows **GPS node · broadcasting** in the Mesh Time panel. Clients follow the next broadcast, so allow up to a minute after the GPS node is synchronized.

**A node shows ORPHAN while a GPS node is up.** It does not hear authenticated broadcasts. Check that it has the same mesh passphrase and mesh ID as the GPS node, and that it reaches the GPS node over the mesh.

**The panel says a file in /etc/ntpd.d configures the gpsd refclocks.** Older Raven and Venice images ship `/etc/ntpd.d/gps.conf`. ntpd uses its refclock lines instead of openmanetd's, which makes NMEA and PPS disagree. Remove the file and restart ntpd.

**The panel says system.ntp.interface limits ntpd.** ntpd only listens on the interfaces listed there. Add the mesh interface (`ahwlan`) or remove the option.

**A GPS node with PPS never reaches PPS.** If the PPS source stays unreachable for five minutes, openmanetd falls back to NMEA time and logs a warning. Check that gpsd is given the PPS device.

**Mesh not configured yet.** Before the setup wizard has run there is no mesh passphrase to derive the key from, and the panel shows that as a configuration message.
