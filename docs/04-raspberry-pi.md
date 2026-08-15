# Raspberry Pi Server

## Purpose

The Raspberry Pi is used as a Linux server in the Enterprise Network Lab.

## Hardware

| Item | Value |
|---|---|
| Device | Raspberry Pi 3B+ |
| Operating System | Raspberry Pi OS Lite 64-bit (Debian 13 Trixie) |

## Operating System Installation

Raspberry Pi OS was installed from scratch using Raspberry Pi Imager.

### Installation Details

- Raspberry Pi OS Lite (64-bit) was installed.
- A fresh installation was performed on the microSD card.
- The Raspberry Pi was booted successfully after installation.

## Initial Configuration

| Setting | Value |
|---|---|
| Hostname | rpi01 |
| Username | sergey |
| IP Address | 10.0.20.10 (pfSense DHCP static mapping) |
| Architecture | aarch64 (64-bit ARM) |
| OS Base | Debian GNU/Linux 13 (Trixie) |

The operating system installation and architecture were verified from the command line using:

`cat /etc/rpi-issue`

`cat /etc/os-release`

`uname -m`

### Static DHCP Mapping

A static DHCP mapping was added in pfSense for the Raspberry Pi.

| Setting | Value |
|---|---|
| Hostname | rpi01 |
| Reserved IP Address | 10.0.20.10 (pfSense DHCP static mapping) |
| DHCP Server | pfSense |

The Raspberry Pi successfully received the reserved IP address `10.0.20.10`.

### Remote Access

SSH remote access was enabled and tested successfully.

The Raspberry Pi can be accessed remotely using:

`ssh sergey@10.0.20.10`

SSH access was verified from another computer on the network.
