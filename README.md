<img src="screenshots/lansift-icon.png" align="right" width="100" alt="LanSift icon">

# LanSift

Shows who is on your home network, and helps you find out who is to blame when the internet acts up. One Windows
program, no installer, no administrator rights.

**Download:** LanSift-0.1.0.zip on the [Releases](../../releases) page. More of my programs are on
[level103.com](https://www.level103.com).

LanSift is **freeware, not open source**. This page has the download, the pictures and a place to report problems; the
source code is not published.

| | |
|---|---|
| ![LAN Discovery](screenshots/01-lan-discovery.png) | ![Ping-O-Scope](screenshots/02-ping-o-scope.png) |
| ![Path](screenshots/03-path.png) | ![Traffic](screenshots/04-traffic.png) |

The network in these pictures is made up.

## What it does
- **LAN Discovery** finds the devices on your network, also the ones that ignore pings, with their names, vendors and a
  live ping meter. Your own names and notes stay with a device when its address changes. It marks what is new, moved or
  missing since the last scan.
- **Ping-O-Scope** pings your router, your provider and two addresses outside once a second and draws them like an
  oscilloscope. It keeps every bad moment, with a verdict on where the trouble started. Leave it on overnight and look
  in the morning.
- **Path** shows every step of the way to a website, up to six at once, with the loss and delay of each step.
- **Traffic** shows how busy this PC's connection is, and who hands out the addresses on your network. If your router can
  send NetFlow 9 reports, it also shows which devices use the network most, and for what. A MikroTik can; most simple
  home routers can't.
- **F1** opens the guide, which is built into the program.

## Good to know
- Only use it on your own network, or where you have permission.
- It asks about 50 addresses a second at the most, checks with you before a range of more than 1,024, and changes nothing
  on other devices.
- Its verdicts and the kinds of devices are good guesses. They can be wrong.
- IPv4 only for now.
- With a VPN on, "Provider" in the Ping-O-Scope is the VPN's machine. Switch the VPN off to check your own line.
- It keeps its data in files next to the program and writes nothing to the registry.
- Apart from the pings and name questions you start yourself, it only goes online when you click Check for updates. That
  reads a version number from level103.com and nothing else.
- It has no code signing certificate, so Windows SmartScreen may warn you the first time.

Windows 10 or 11, 64-bit.

## Licence and credits
Free to use, at home or at work, and to give to others unchanged. The full terms, including the no-warranty part, are in
[LICENCE.txt](LICENCE.txt).

The vendor names come from the public list of the IEEE. The logos belong to their companies, which have nothing to do with
LanSift; the drawings come from [Simple Icons](https://simpleicons.org). The Android robot is reproduced or modified from
work created and shared by Google and used according to terms described in the Creative Commons 3.0 Attribution License.
