# LineageOS 20 for ASUS_P00I

Android 13 on the ZenPad 3S 10 LTE. LineageOS 20 from the
[LineageOS-UL](https://github.com/LineageOS-UL) manifest, which keeps it running on
kernels without eBPF, with a device tree written for this tablet, a kernel built from
ASUS' 3.10 sources and the Nougat vendor blobs taken off your own tablet. It runs as a
daily tablet with SELinux enforcing, at the Android security patch level of February
2026. The current release is `payne_40`, on the
[Releases](https://github.com/payne1982/droid-salvage/releases) page; what changed since
the first, `payne_32`, is [below](#changes-since-payne_32).

It replaces LineageOS 16 (Android 9), whose image `payne_31` stays on the same page and
whose page is now [README-LOS16.md](README-LOS16.md). 16 is not worked on any more.

- **what the hardware is, and where each piece comes from:** [HARDWARE.md](HARDWARE.md)
- **the kernel:** [../kernel/](../kernel/) — ASUS' sources, with what Android 13 needs
  from newer kernels brought back to 3.10
- **how it was built, problem by problem:** [BUILDING-LOS20.md](BUILDING-LOS20.md)
- **how it came about:** [../ROADMAP.md](../ROADMAP.md)

## What works

Every item below has been checked on the tablet, under SELinux enforcing, on the
builds that led to this image; `payne_40` itself was installed over them with the data
kept, and checked for what it changes.

| | |
|---|---|
| display, touch, the magnetic cover | yes — the display hardware composes the layers, as on stock |
| audio: speaker, microphone, wired headset and its microphone | yes — music is decoded by the DSP (checked with MP3) |
| Wi-Fi | yes — it reconnects by itself with the screen off, and stays connected on a router with one name on both bands and WPA2/WPA3 (since `payne_37`) |
| Bluetooth, with audio | yes — headphones, in AAC |
| sensors | yes |
| hardware video decoding: H.264, HEVC (up to 4K), MPEG-4, VP8, VP9 | yes, at 30 frames a second |
| hardware video encoding (camera recording, screen recording) | yes |
| cameras, rear and front: photos and video | yes — see *Known* for Aperture |
| GPS | yes — first fix outdoors in 15 s |
| mobile network with a SIM: the PIN, data on LTE, SMS in both directions, airplane mode | yes — **no voice calls**, see below. The access point names and the manual choice of network are in Settings (since `payne_40`) |
| microSD, exFAT included (a 256 GB card) | yes — as portable storage; ejected, taken out and put back |
| USB: adb with on-screen authorisation, file transfer (MTP) to a Windows PC | yes — adb also stays reachable across a restart and `adb root` (since `payne_37`) |
| data usage: the counters apps read, and the history Android keeps for *Settings → Network → Data usage* | yes (since `payne_37`) — checked in the system's records, by interface and by app |
| a mobile data limit, Data Saver, and the per-app switches: *Background data*, *Unrestricted data*, LineageOS' *Network access* and its Wi-Fi and mobile toggles | yes (since `payne_40`) — the limit pauses mobile data once reached; apps lose the network in Doze, in battery saver and in app standby, as on stock |
| charging: from a computer, from a Quick Charge 3 adapter at 9 V, with the system off | yes — with the system off it shows the level and starts Android when the power key is held |
| standby | yes — one night unplugged, eight hours: about 1% of the battery |
| the time across a restart without a network | yes |
| DRM: Widevine level 3 | yes — provisioned by Google's server |
| a PIN on the lock screen, asked for again after a restart | yes |
| Google apps | yes, with MindTheGapps; see below |

Not there:

- **Voice calls.** The modem turns them down by itself, as on 16 and as on stock, which
  had no dialer; [README-LOS16.md](README-LOS16.md) has what was found. There is no Phone
  app. That includes emergency numbers: do not count on this tablet to call one.
- **Widevine level 1.** Level 3 works; streaming services usually give it standard
  definition. What stands in the way of level 1 is no longer on the tablet. With the
  trustlet ASUS ships in `/system` the TrustZone loads it, and Android reports level 1
  with HDCP 2.2; the copy in the modem partition, the only one earlier images had, is
  an older build the TrustZone refuses. But a level 1 device needs a certificate from
  Google's provisioning server before any service gives it a licence, and the server
  turns this tablet down (HTTP 403), for Prime Video as for a plain request. Stock kept
  the certificate it was given in `/data`, which installing this ROM formats. Level 1
  without it plays nothing at all, so the image leaves the trustlet out and stays at
  level 3, which Google does provision. BUILDING-LOS20.md has the details under 29
  November.
- **Encryption of `/data`.** Android 13 no longer has the full-disk kind, and the
  file-based kind needs kernel support a 3.10 does not have. `/data` is not encrypted:
  whoever has the tablet and a recovery can read it.

Known, and left as they are:

- Wi-Fi does not use management frame protection (802.11w), as stock did not. With it
  on, the Wi-Fi chip's roaming between a router's 2.4 and 5 GHz radios lost the
  connection every few minutes.

- Scrolling in heavy apps is not perfectly smooth, though without tearing or visible
  slowdowns. Apps from the Play Store start out uncompiled; Android compiles them while
  the tablet charges and is idle, and they run better from then on.
- Photos taken in Aperture, LineageOS' camera, come out turned by 90 degrees when the
  screen's rotation is locked in landscape. With rotation left automatic they come out
  the right way up; Open Camera gets them right either way.
- On the setup wizard's Wi-Fi page the word "Internet" is cut short.
- Once, after the cable came out, the tablet could not suspend for a quarter of an
  hour. It has not happened again, and why it did is not known.

Not tested yet — none of these is known to be broken, and none is known to work:

- **A device on the Wi-Fi hotspot, and USB tethering.** Since `payne_39` the hotspot
  starts, stays up with its forwarding and NAT rules in place, and stops, with mobile
  data on and off. Whether a phone connected to it gets to the internet has not been
  tried, nor has USB tethering.
- **USB OTG**: sticks, keyboards, mice.
- **MMS.**
- **the other USB modes** in the notification: PTP, MIDI.
- **a card formatted NTFS.**
- **screen casting** (Miracast).

## Changes since payne_32

`payne_40` is `payne_32` with these fixes, and nothing else: the LineageOS sources and
the security patch level are the same.

- **Wi-Fi that kept dropping** on a router with WPA2/WPA3 and one name on both bands,
  every few minutes and for 2 to 22 seconds. Management frame protection is off, as on
  stock.
- **adb lost after every restart of adbd**, `adb root` included, until the cable was
  replugged. adbd now uses the USB code the 3.10 kernel supports from the start.
- **Data usage read zero** everywhere: the counters apps read, the history in
  Settings, and with them Data Saver and the data limits had no rules to act through.
  netd now installs Android 9's accounting rules when there is no eBPF.
- **The kernel log filled with register dumps**, twice a second, of calls to `bpf()`,
  which this kernel does not have. They are no longer made over and over, nor printed.
- **The hotspot switched itself off** a second after it came up. Android 13 sets
  tethering up with a firewall target, `TCPMSS`, and an IPv6 match, `rpfilter`, that
  the kernel did not have. It has both now.
- **Switching the hotspot off restarted the tablet**, once it could be switched on: a
  kernel bug in Qualcomm's SIP additions to connection tracking, met when Android
  removes the rules it added for the hotspot. Fixed in the kernel.
- **The per-app network switches did nothing**, nor did Doze, battery saver or app
  standby cut apps off: Android 13 keeps those lists in eBPF maps. On this kernel they
  are now firewall rules, as Android 11 made them without eBPF.
- **The access point names and the choice of network were missing** from the SIM's
  page in Settings, because Android saw a tablet without calls as having no phone at
  all. Calls stay off.

Details, with what was seen on the tablet, are in [BUILDING-LOS20.md](BUILDING-LOS20.md)
under 7, 11 and 24 November.

## Installing

You need the [TWRP for this tablet](../README.md) (`payne_17` was used here) and **a
full backup first**, `persist` included. The TWRP README explains why that is not
boilerplate.

1. **Coming from the stock Android 7 or from LineageOS 16, format data** in TWRP
   (*Wipe → Format Data*). This erases everything on internal storage. Going from 16
   to 20 keeping the data has not been tried: 20 is signed with other keys, and Android
   refuses system apps signed by someone else unless that is migrated first.
2. Install the zip from TWRP. It writes `system` and `boot` only; the recovery stays,
   and the `boot` image is already signed for this bootloader.
3. If you want the Google apps, install them now, before the first boot (below).
4. Reboot. The first boot takes a few minutes.

Updating from one build to the next is step 2 alone, without a wipe. Leave `/data`
mounted in TWRP while installing, as it is by default: the script that carries the
Google apps across an update keeps its temporary files there, and without it they are
lost.

The image is a `userdebug` build signed with its author's own keys, not with AOSP's
public test keys. adb is off until you switch it on in the developer options, and asks
before trusting a computer.

## Google apps

None are in the image. The package checked here is
[MindTheGapps 13.0.0 for arm64](https://github.com/MindTheGapps/13.0.0-arm64/releases)
(the build of 25 October 2023), the one LineageOS' wiki names for 20. Install its zip
from TWRP right after the ROM and before the first boot.

With it Google's setup wizard goes through, the Assistant opens on a long press of
*home*, and the Play Store offers apps at its first start and installs them. The Play
Store may say the device is not certified; Google's remedy is to register the tablet at
<https://www.google.com/android/uncertified/> with its Google Services Framework ID.
[README-LOS16.md](README-LOS16.md) shows how to read it; the ID is new after every
*Format Data*.

## Building

[BUILDING-LOS20.md](BUILDING-LOS20.md) has the steps, what the build host needs, and
every problem met on the way with what was done about it. Signing with keys of your own
works as described for 16 in [README-LOS16.md](README-LOS16.md), with the additions
listed in BUILDING-LOS20.md.

Nothing proprietary is committed here: not the blobs, which are not ours to
redistribute, and not ASUS' init scripts, which are theirs. Both come off your own
tablet.

## Credits

[LineageOS](https://lineageos.org/), and [LineageOS-UL](https://github.com/LineageOS-UL),
whose forks are what let Android 13 run on a 3.10 kernel at all. The Galaxy Tab S2 and
Sony Kitakami trees of LineageOS 20, with SoCs of the same years, were the reference for
some of the fixes. Kernel sources published by ASUS.
