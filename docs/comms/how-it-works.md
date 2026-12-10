---
layout: default
title: How comms works
parent: Comms (Push-to-Talk)
nav_order: 1
permalink: /comms/how-it-works
description: How the OpenMANET push-to-talk comms pipeline moves audio between nodes — talk groups, multicast RTP, P25 IMBE, half-duplex, radio IDs, and loss handling.
---

## Pipeline at a glance

Comms runs the same audio pipeline symmetrically on every node. When you press PTT on one node, the local transmit side wakes up; every other node in the same talk group sits on the receive side:

```
                     ┌────────── Transmit side ──────────┐
 Mic ─► malgo capture ─► IMBE encode ─► (encrypt) ─► RTP packetize ─► multicast UDP
                                                                      │
                                                                      ▼
                                                                  mesh subnet
                                                                      │
                                                                      ▼
 Speaker ◄─ malgo playback ◄─ IMBE decode ◄─ jitter buffer ◄─ (decrypt) ◄─ RTP parse
                     └────────── Receive side  ──────────┘
```

- Capture runs on the audio thread every 20 ms and hands frames to a dedicated encode goroutine (so IMBE encoding and UDP sending never stall the audio thread).
- The capture device is **opened once at startup and stays open for the life of the comms run**. Per-PTT, an atomic TX gate (`SetTxEnabled`) decides whether captured frames reach the encoder; the device itself never opens or closes mid-session. This eliminates the first-cycle stall USB audio class devices used to suffer when the device was opened on every PTT press.
- On the receive side, each multicast port has its own UDP listener, RTP jitter buffer, and playback stream running independently of the others.
- The IMBE vocoder runs in a separate helper program, `imbe-vocoder` (installed at `/usr/bin/imbe-vocoder` by its own package), because the vocoder library is GPL-2.0-only. Every encoder and decoder starts its own helper and resamples between the pipeline's 48 kHz and IMBE's 8 kHz.
- On an [encrypted talk group]({% link comms/encryption.md %}), each frame is encrypted just before sending and decrypted just after receiving. Everything else in the pipeline sees clear IMBE.

---

## Talk groups

A node has five talk groups, channels 1–5, all on multicast address `239.192.41.1`: channel 1 is port 38801, channel 2 is 38803, and so on to channel 5 on 38809. For each one the comms subsystem opens:

- a UDP sender dialled out through the configured mesh interface, with multicast TTL set to 32 — generous enough to survive multi-hop batman-adv + VXLAN + Tailscale paths where each bridge decrements TTL,
- a separate RTCP sender on `port + 1` (5-second Sender Reports only; inbound RTCP is not processed because a multicast PTT topology has no single feedback path),
- a UDP receiver bound with `SO_REUSEPORT` and joined to the multicast group,
- its own **RTP session** (one local SSRC per node), **jitter buffer**, and **playback stream**.

Each talk group has independent **Send** and **Receive** flags that can be flipped at runtime:

- `Send = true` — the mic feeds this group when you PTT.
- `Receive = true` — audio arriving on this group is decoded and played on this node.

A single node can monitor several groups while transmitting on only one. On first startup only the **first** talk group is send/receive-enabled; the others are dormant until you turn them on at runtime (see [Setting up comms]({% link comms/setup.md %}#6-runtime-talk-group-toggles)).

Talk groups can be **named** on the web UI's Comms page (double-click a channel's label). Names are stored on the node (`comms.talkGroupNames`), so every browser connected to it shows the same names.

---

## Half-duplex

Within each talk group, comms enforces half-duplex via a per-port **half-duplex gate**. Every time a packet arrives from a remote talker on a send-enabled port, that port's gate is stamped and a `RemoteRxActive` cache is primed. A PTT attempt that hits the cache is rejected with a "channel busy" log — you cannot transmit on top of somebody else.

A background 100 ms decay loop clears the cache once every send-enabled port's gate has gone quiet, so the next PTT press after the remote talker finishes succeeds immediately.

---

## Jitter buffer & packet loss

Every receive-capable talk group has its own jitter buffer:

- **Prebuffer**: 5 packets (~100 ms) before playout begins, so a brief head-of-stream reorder does not cause a start-of-call glitch.
- **Ring depth**: 24 slots. Packets arriving when the ring is full are counted as overflows and dropped.
- **Packet Loss Concealment**: a missing frame is replaced by the last good frame at halving volume. Sustained loss (more than 10 consecutive missing frames, about 200 ms) falls through to clean silence rather than an endless buzz. IMBE has no in-band FEC, so there is nothing to tune here.
- **New talker handling**: when the RTP SSRC changes, the buffer is reset cleanly and an `RTP SSRC changed; jitter buffer reset` log is emitted. This is the expected signal that a new talker has started on the group.

A 2-second idle reset also catches edge cases where a sender restarts without rotating its SSRC.

---

## Radio IDs

Each node can have a 24-bit **P25 radio ID** (`comms.radioId`, 1–16777215). The node sends it with every voice packet, in an RTP header extension that nodes without radio ID support simply ignore.

- The web UI shows the **talker's** radio ID next to the receiving channel (for example `CH 2 · RID 1001`) and **this node's** own radio ID in the line under the hostname.
- An [FNE gateway]({% link comms/fne-gateway.md %}) sends the talker's radio ID to the P25 system as the call's source, so dispatch sees who is talking. Calls from the P25 side arrive on the mesh with the P25 talker's radio ID.
- Give every node a different radio ID. With none set, the node sends no ID, and the gateway uses its own for that node's calls.

---

## Audio latency layers

Audio stutter can come from four different sources. Each is absorbed by a different buffer, and each has a different tuning knob:

| Class of stutter | Heard by | Absorbed by | Config knob |
|---|---|---|---|
| Network arrival jitter (reorder, late packets) | Local listener | Jitter prebuffer | — (fixed at ~100 ms) |
| Brief packet loss bursts | Local listener | Frame-repeat concealment + jitter buffer | — (automatic) |
| Playback-side OS scheduling stalls | **Local** listener | malgo playback period buffer | `comms.playbackLatencyMs` |
| Capture-side OS scheduling stalls | **Remote** listeners | malgo capture period buffer | `comms.captureLatencyMs` |

Both `playbackLatencyMs` and `captureLatencyMs` default to **60 ms** (three 20 ms frames of slack), which is the right starting point for typical hardware.

> **Capture-side stalls are heard by the people you're talking to, not by you.** If the capture audio thread is preempted, the ADC device buffer overruns and samples are silently dropped *before* they ever hit the encoder. Your local monitor sounds fine; every remote listener hears stutter. This is the least obvious failure mode — always ask a peer, not just yourself.

The per-PTT cycle stats log line surfaces the relevant counters so you don't have to guess which buffer is short:

- `encode_dur_max` / `encode_dur_avg` vs `frame_budget` (20 ms) — if max approaches budget, the node's CPU can't keep up with the vocoder helper; find what else is using the CPU.
- `capture_gap_max` and `capture_late` — the largest inter-arrival between successive capture callbacks and the count of callbacks ≥ 2× budget late. Both signal capture-thread preemption; raise `captureLatencyMs` or hunt the CPU contender.
- `dropped` — frames the producer dropped because the encode channel was full (consumer fell more than 200 ms behind cumulatively).

---

## Volume buttons (OpenVLM - Not Active Yet)

The `openvlm` control source decodes more than just the PTT button. The OpenVLM dongle's VOL+ and VOL− buttons emit aux events on a separate channel, and a built-in `alsa.Controller` translates them into `Master` mixer steps on the ALSA card the OpenVLM was auto-detected as. The card index comes from the `ALSA_CARD` environment variable that comms set during startup; if `ALSA_CARD` is unset or non-numeric, volume events are silently ignored. The default control name is `Master` (one raw step ≈ 1 dB on CM108B). Errors from ALSA are swallowed — a missing mixer never crashes the daemon.

This is automatic in `openvlm` mode and uses a pure-Go ALSA binding, so it works without `alsa-utils` installed on the target.

---

## Web mode

When `controlSource` is set to `web`, the node's audio backend is not initialized at all:

- No capture stream is opened, no playback streams are opened, no sound card is touched.
- The browser is the audio device. It captures mic audio and encodes IMBE itself, using the same vocoder compiled to WebAssembly, then streams the 11-byte frames to the daemon over RPC; the daemon encrypts them if the talk group is encrypted and sends them to the multicast sockets.
- Incoming RTP is decrypted on the node if needed, and the clear IMBE frames are forwarded to the browser for decoding and playback, along with the talker's radio ID. Keys and ciphertext never reach the browser.

This makes comms usable on nodes that have no sound card or whose audio hardware isn't supported — as long as the node can serve the OpenMANET web UI, it can participate in PTT voice.
