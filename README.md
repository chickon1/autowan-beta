![Auto WAN: SD-WAN on the servers you already own](header.png)

**Free beta 0.1.0** · [Download](v0.1.0-beta1) · [Quick start](#try-it) · [Report a problem](../../issues)

Auto WAN connects your sites over any mix of internet and private links. You
tell each node which ports are WAN and what is on its LAN side. The controller
works out the tunnels, picks the best path for each kind of traffic, and moves
traffic when a link gets slow or fails.

## What makes it stand out

- **Little overhead**, encrypted or not: from 28 bytes per packet without
  encryption and 60 with it. See [the table](#overhead-per-packet).
- **The Linux kernel moves the packets.** The agent used 14 to 16 MB of memory
  and at most 0.2% of one core while forwarding in our tests. (Link
  aggregation is the exception: it runs in the agent.)
- **Yours from end to end.** It installs on bare metal or in virtual machines
  with RHEL 9, AlmaLinux 9 or Rocky Linux 9 (x86-64). There is no cloud service
  and no account, and it works on a closed network.
- **Any mix of links.** Fiber, cable, cellular, LEO and GEO satellite, each
  with its own delay allowance. Voice, video and signaling have their own
  limits.
- **Keeps running without the controller.** Tunnels stay up, and a node that
  restarts comes back on its last settings.
- **Encryption per zone.** None, AES-256-GCM or WireGuard. As an option, two
  nodes agree their AES keys between themselves every hour, and the controller
  never holds them.
- **One flow over several links**, packet by packet, as an option for sites
  with several slower links (up to about 1 Gbit/s).

Measured in our own tests: 2.7 Gbit/s between two sites over the internet,
194 nodes on one controller, and 1.87 million sessions at once on a node with
4 vCPU and 8 GB.

### Overhead per packet

| Tunnel | Encrypted | Bytes added | Share of a 1,500-byte packet |
| --- | --- | --- | --- |
| Fast tunnels: IP in UDP (option) | No | 28 | 1.9% |
| GRE over IP/UDP (default) | No | 36 | 2.4% |
| WireGuard | Yes | 60 | 4.0% |
| AES-256-GCM (IPsec ESP in UDP) | Yes | 62 to 65 | 4.1 to 4.3% |

The figures include the outer IPv4 and UDP headers. You choose the encryption
per zone, so a private link need not pay for encryption it does not need.

## Try it

1. Download all files in the folder [`v0.1.0-beta1`](v0.1.0-beta1): press
   **Code**, then **Download ZIP** on this page to get them in one go.
2. Open `user-guide.html` in a browser and follow **Quick start**. You need
   one controller and two nodes, on bare metal or as virtual machines.

## What goes where

![Controllers get the controller package, nodes get the agent package, optional monitors get a probe package; the admin PC and the LANs get nothing](deployment.svg)

## Recommended network cards

Any card that Enterprise Linux 9 has a driver for should work. For new
hardware, choose from this list:

| Speed | Card or port | Driver | Tried with Auto WAN |
| --- | --- | --- | --- |
| 1 Gbit/s | Intel I210 or I350 | `igb` | Not yet |
| 1 Gbit/s | Broadcom BCM5719 or BCM5720 | `tg3` | Not yet |
| 2.5 Gbit/s | Intel I226 | `igc` | Not yet |
| 10 Gbit/s | Broadcom NetXtreme-E | `bnxt_en` | **Yes**, 2.7 Gbit/s over the internet with fast tunnels |
| 10 Gbit/s | Intel X710 | `i40e` | Not yet |
| 10/25 Gbit/s | Intel E810 | `ice` | Not yet |
| 10/25 Gbit/s | NVIDIA ConnectX-4 Lx or newer | `mlx5_core` | Not yet |
| VM on VMware vSphere | VMXNET3 | `vmxnet3` | **Yes** |
| VM on KVM | virtio | `virtio_net` | **Yes** |

**Running the node as a virtual machine?** We recommend passing the WAN ports
through to it (PCI passthrough or SR-IOV) for the best speed. VMXNET3 and
virtio work well when that is not possible.

Better avoid Realtek 2.5 Gbit/s ports (RTL8125) and Mellanox ConnectX-3. The
user guide says why, and has more advice on ports and virtual machines.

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
