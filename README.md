# Raspberry-Pi-5-Home-Server

A while back, I had a Pi 3 that I shared with a friend during my bachelor's — we used it mostly for face detection experiments with the Pi camera module. Nothing serious, just tinkering.

Now I've got my hands on a Pi 5. I went with the 16GB RAM model because I wanted room to actually run things — a self-hosted cloud, media server, some home automation, and whatever else I end up adding. I love Dockers, try and test them a lot This is basically a box that lets me run the things I want, the way I want. It's a small setup. Nothing fancy. But it works.

---


![[pi5_setup.jpg]]

---

## Hardware

| Component | Model |

|-----------|-------|

| **Board** | Raspberry Pi 5 (16GB RAM) |

| **Storage** | SK Hynix BC901 1TB NVMe SSD (M.2 2230) |

| **M.2 HAT** | Raspberry Pi M.2 HAT+ (PCIe Gen 2) |

| **Power** | Raspberry Pi 27W USB-C Power Supply |

| **Boot Media** | 64GB microSD card (cloned to NVMe — Pi boots from SSD) |

| **Cooling** | Raspberry Pi Active Cooler |

| **I/O** | Smart TV via micro HDMI, wired keyboard + mouse |

**On the SK Hynix:** The Pi 5's PCIe interface caps out at around 500 MB/s. Buying a faster Gen 3 or Gen 4 drive would just hit that ceiling — so I picked a solid, reliable drive that fits what the hardware can actually use rather than paying for speed I'd never see.

**On booting from NVMe:** The OS was cloned from the microSD to the SSD and the Pi is configured to boot directly from NVMe. This guide explains the process well: [Raspberry Pi can boot NVMe SSDs now — Jeff Geerling](https://www.jeffgeerling.com/blog/2021/raspberry-pi-can-boot-nvme-ssds-now/)

---

## OS

**Debian 13 (Trixie)** — 64-bit

## What I'm running

- Self-hosted cloud storage

- Media server

- Music streaming

- Home automation

- Network-level ad blocking

- IoT / smart home devices

---

I'll keep this updated as the hardware or setup changes.