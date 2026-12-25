# Auto WAN (beta)

Auto WAN connects your sites over any mix of internet and private links. You
tell each node which ports are WAN and what is on its LAN side. The controller
works out the tunnels, picks the best path for each kind of traffic, and moves
traffic when a link gets slow or fails.

- Runs on your own RHEL 9, AlmaLinux 9 or Rocky Linux 9 machines (x86-64)
- No cloud service and no account; it works on a closed network
- Tunnels with no encryption, AES-256-GCM or WireGuard, chosen per zone
- Low overhead: GRE over IP/UDP adds 36 bytes to a packet, and the optional
  fast tunnels (IP in UDP) add only 28

## Try it

1. Download all files in the folder [`v0.1.0-beta1`](v0.1.0-beta1): press
   **Code**, then **Download ZIP** on this page to get them in one go.
2. Open `user-guide.html` in a browser and follow **Quick start**. You need
   one controller and two nodes; virtual machines are fine.

## What goes where

![Controllers get the controller package, nodes get the agent package, optional monitors get a probe package; the admin PC and the LANs get nothing](deployment.svg)

## Check the download

The packages are signed. The file `RPM-GPG-KEY-autowan` must show this
fingerprint (`gpg --show-keys RPM-GPG-KEY-autowan`):

```
82C58B2EDD3B8EA126A0356A120ABC49EC45E24A
```

The user guide shows how to import the key and check the packages.

## Before you start

This is a beta. It is free to try, with no warranty and no promise of
support. Do not put a network that you depend on behind it yet. The terms are
under **Notices** in the user guide. This page holds downloads only; the
source code is not published.

## Tell us what went wrong

Open an **Issue** here with the version (`autowan-agent version`), what you
did and what happened. Issues are public: leave out real addresses, names,
keys and passwords.
