# Legacy-Laptop-Arch-HomeLab

# 🔧 Project Phoenix: Reviving a 2008 Compaq Laptop into an Arch Linux Security Lab

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Hardware](https://img.shields.io/badge/hardware-Compaq%20Presario%20CQ40-blue)
![OS](https://img.shields.io/badge/target%20OS-Arch%20Linux-1793D1?logo=archlinux&logoColor=white)
![Focus](https://img.shields.io/badge/focus-SOC%20%7C%20Pentest%20Lab-red)

> Taking a "dead" 2008 laptop apart, diagnosing it down to a faulty RAM slot, safely backing up and wiping its data, and rebuilding it as a lightweight Arch Linux machine for SOC and network-attack practice on my own home network.

---

## 📑 Table of Contents
1. [Why This Project](#-why-this-project)
2. [Hardware Specs (Discovered)](#-hardware-specs-discovered)
3. [The Journey (Phase by Phase)](#-the-journey-phase-by-phase)
4. [Problems Log](#-problems-log)
5. [Key Commands Used](#-key-commands-used)
6. [What I Learned](#-what-i-learned)
7. [Roadmap](#-roadmap)
8. [Photos](#-photos)
9. [Safety & Ethics Note](#-safety--ethics-note)

---

## 🎯 Why This Project

I had two old laptops that "didn't work" and an old LAN-only desktop. Instead of throwing them away, I decided to:

- **Learn hardware from the inside**: what every component does, where it sits, and how it fails.
- **Practise real troubleshooting**: diagnose a non-booting machine methodically instead of guessing.
- **Handle data responsibly**: back up personal files, then securely wipe the disk.
- **Build a dedicated lab machine**: a lightweight Arch Linux box I can attack, defend, monitor (Wireshark on both ends), and use for SOC-style projects (honeypots, log analysis, ARP/network experiments) **only on my own network**.

---

## 🖥️ Hardware Specs (Discovered)

| Component | Details | Notes |
|---|---|---|
| **Model** | Compaq Presario CQ40-315TU | `TU` = Intel CPU + integrated graphics |
| **Year** | ~2008–2009 | Original RAM stick dated 2008 (week 28) |
| **CPU** | Intel Pentium Dual-Core **T3400 @ 2.16 GHz** | 64-bit, 2 cores. Hardware virtualization (VT-x) likely unsupported, to confirm |
| **Chipset / GPU** | Intel Mobile 4-series chipset with integrated graphics | Graphics borrow system RAM (shared memory) |
| **RAM slots** | 2 × DDR2 SO-DIMM (laptop size) | ⚠️ **Slot 1 faulty**, slot 2 working |
| **RAM installed** | 1 × 2 GB Hynix PC2-6400S (DDR2-800) | ~1.9 GiB usable (rest shared with graphics) |
| **Spare RAM** | 1 × 1 GB Hynix PC2-6400S (original, 2008) | Works, but only slot 2 is usable |
| **Storage** | WD 250 GB 2.5" SATA HDD (WD2500BEVT) | Zero-wiped, ready for Arch |
| **Optical drive** | Optiarc DVD RW AD-7561S | Could be swapped for an HDD/SSD caddy later |
| **Wi-Fi** | Broadcom **BCM4312** 802.11b/g | Linux driver `b43`, needs extra firmware. Max ~54 Mbps |
| **Modem** | Agere 56K dial-up (MDC card) | Legacy, unused |
| **Firmware** | Legacy BIOS (no UEFI, no Secure Boot) | Boot menu `F9`, setup `F10`, startup menu `Esc` |
| **CMOS battery** | CR2032 coin cell (wired) | Keeps the BIOS clock and settings |
| **Ports** | USB 2.0, VGA, RJ45 (LAN), RJ11 (modem), audio, card reader | |

---

## 🛠️ The Journey (Phase by Phase)

### Phase 0: Planning and inventory ✅
- Took stock of what I had: 2 broken laptops (one currently missing), an old LAN-only desktop, and spare RAM.
- Learned that **laptop RAM (SO-DIMM) and desktop RAM (DIMM) aren't interchangeable**, and that **DDR generations aren't compatible** with each other.
- Checked whether my main laptop could take the old RAM: **no**, because modern thin laptops have **soldered LPDDR5** RAM.

### Phase 1: Disassembly and hardware study ✅
Opened the laptop completely and identified each part and its role:

- **Bottom bays:** DVD drive, hard disk, Wi-Fi card, RAM, CMOS battery
- **Under the keyboard:** ZIF ribbon connectors (latch first, then slide the cable)
- **Display assembly:** LCD panel, display cable through the hinge, webcam, Wi-Fi antennas in the lid
- **Top cover:** power button board and touchpad, each with its own ribbon cable
- **Motherboard:** CPU (socketed), chipset, BIOS flash chip, fan and heat pipe, DC jack

**Screw sizes printed on the chassis:** `M2.5×5`, `M2.5×7`, `M2×4`. In practice, mostly PH1 and PH0 Phillips bits.

> 📝 **Lesson:** my screw management was poor during the first teardown. Next time: one compartment per step, or a cardboard "screw map".

### Phase 2: Diagnosis: why won't it boot? ✅
**Minimum boot test:** only the board, 1 RAM stick, the screen, the power button and the charger.

**Symptoms observed:**
- Power LED turns white, so power is reaching the board ✅
- Wireless LED amber (expected, because the Wi-Fi card was removed)
- Fan spins, then stops
- **Caps Lock blinks 4 times** in a repeating pattern
- No display

**Interpretation:** HP laptops report failed startup checks (**POST**, the Power-On Self-Test) as Caps Lock blink codes. A 4-blink pattern pointed at the graphics / memory-controller area, which lives inside the chipset on this model.

**RAM isolation test:**

| Test | Stick | Slot | Result |
|---|---|---|---|
| A | 2 GB | Slot 1 | ❌ Blink error |
| B | 2 GB | Slot 2 | ✅ Boots |
| C | 1 GB | Slot 1 | ❌ Blink error |
| D | 1 GB | Slot 2 | ✅ Boots |
| E | Both | Both | ❌ Blink error |

**Root cause:** a **faulty RAM slot 1**.
**Fix:** run on **a single 2 GB stick in slot 2**.

### Phase 3: Hardware validation with a live OS ✅
Booted **Tails** (a live OS that runs entirely from RAM) from a USB drive to test everything **without touching the internal disk**:

- ✅ Display, keyboard, USB ports, sound
- ✅ **Wi-Fi connected to the internet**, so the Broadcom card works on Linux
- ⚠️ Very slow with Tor Browser: Tails keeps the whole OS in RAM, and ~1.9 GB isn't enough for it

### Phase 4: Reassembly ✅
- Reassembled myself, in reverse order, testing the boot before closing the covers.
- Both Wi-Fi antenna wires were black, so MAIN/AUX were identified by markings on the ends (swapping them only slightly affects signal).

### Phase 5: Data backup ✅
**Goal:** save personal files from the old Windows install before wiping.

1. **Identified the USB drives** with `lsblk`, `blkid` and `fdisk`. One stick still held an old Tails image (a hidden system partition, with no personal data).
2. **The Disks app formatting timed out on the old laptop** (slow, generic USB stick plus old hardware), so I moved the job to my main Linux machine.
3. **Verified the stick's real capacity** with `f3probe`. Result: genuine 64 GB, not a fake-capacity drive.
4. **Rebuilt it cleanly:** `wipefs` → `parted` (MBR) → `mkfs.exfat` (no 4 GB file-size limit).
5. **Copied only personal folders** from the Windows install and data partitions, skipping system files and executables.
6. **Hit "dirty" NTFS partitions** after the laptop was powered off mid-copy. These need to be read-only mounted or have the dirty flag cleared.
7. Copy speed settled at ~5–7 MB/s, the stick's real write speed once the RAM write cache filled.

### Phase 6: Secure wipe ✅
- Overwrote the entire 250 GB disk with **zeros** (single pass) using GNOME Disks.
- **Why one pass is enough:** on a hard disk, a full overwrite makes old data unrecoverable. "Deleted" files are only removed from the index, while overwriting destroys the data itself.

### Phase 7: Arch Linux preparation ✅
- Downloaded the official Arch ISO from an official Arch mirror.
- **Verified its SHA-256 checksum** against the published value (to make sure the file isn't corrupted or tampered with).
- Flashed it to USB with the Linux Mint USB Image Writer.
- BIOS: set the date and time (lost after unplugging the CMOS battery) and put USB first in the boot order.
- **Hardware findings that shape the install:**
  - Legacy BIOS → MBR partitioning + GRUB (BIOS mode)
  - Broadcom `b43` firmware isn't on the Arch ISO → use **phone USB tethering** during the install
  - ~1.9 GB RAM → lightweight stack + zram

### Phase 8: Arch Linux install 🔜
_To be documented._

---

## 🐞 Problems Log

| # | Problem | Symptom | Root Cause | Fix | Lesson |
|---|---|---|---|---|---|
| 1 | Laptop won't boot | Fan spins/stops, Caps Lock blinks ×4, no display | Faulty RAM slot 1 | Single stick in slot 2 | Isolate one variable at a time |
| 2 | Old RAM reuse | Wanted to move RAM to other machines | SO-DIMM vs DIMM, DDR generations, soldered RAM | Keep for DDR2 laptops only | Check form factor + generation first |
| 3 | Screws mixed up | Hard to reassemble | No sorting system | Sort by length/thread, printed labels, shortest-safe rule | Screw map from step one |
| 4 | Disk format failed | `Timed out waiting for object (udisks-error-quark)` | Slow USB stick + old machine | Format on a faster host with CLI tools | Know when to switch tools |
| 5 | Fake-drive risk | Generic "VendorCo ProductCode" sticks | Unbranded flash memory | `f3probe` capacity test (passed) | Verify, don't trust |
| 6 | Copy getting slower | ETA kept growing | Write cache filled, slow flash, many small files, USB 2.0 | Patience / smaller selection | Early speeds can mislead |
| 7 | Partitions won't mount | `wrong fs type, bad option, bad superblock` | NTFS "dirty" flag after unclean power-off | Read-only mount / clear dirty flag | Always eject and shut down cleanly |
| 8 | Tails very slow | Tor processes want ~3 GB RAM | Tails runs fully in RAM, ~1.9 GB available | Work offline, Files/Disks only | Pick tools that match the hardware |
| 9 | Wi-Fi on Arch | Firmware not in installer | Broadcom `b43` needs proprietary firmware | USB tethering, then install firmware | Check driver needs before installing |

---

## 💻 Key Commands Used
> Device names below are placeholders (`/dev/sdX`). Always confirm the right device with `lsblk` first.

```bash
# Identify drives and partitions
lsblk -o NAME,SIZE,MODEL,LABEL,MOUNTPOINTS
lsblk -f /dev/sdX
sudo blkid /dev/sdX1
sudo fdisk -l /dev/sdX
sudo dmesg | tail -20

# Verify a USB stick's real capacity (destructive)
sudo f3probe --destructive --time-ops /dev/sdX

# Wipe, partition and format a USB stick as exFAT
sudo wipefs -a /dev/sdX
sudo parted -s /dev/sdX mklabel msdos mkpart primary 1MiB 100%
sudo mkfs.exfat -n BACKUP /dev/sdX1

# Open "dirty" NTFS partitions read-only
ntfs-3g -o ro /dev/sdXN /mnt/point

# Hardware discovery
lscpu | grep "Model name"
lspci -k | grep -A3 -i network
free -h

# Verify an ISO download
sha256sum archlinux-*.iso
```

---

## 🧠 What I Learned
- **Hardware:** RAM form factors and generations, SPD chips, ZIF connectors, CMOS/RTC, BIOS flash, thermal paste, heat pipes, POST blink codes
- **Diagnostics:** minimum boot testing, one-variable-at-a-time isolation, reading LED codes
- **Storage:** partition tables (MBR vs GPT), file systems (FAT32 / exFAT / NTFS / ext4), mounting, write caching, "magic bytes" (`EFI PART` GPT signature)
- **Data handling:** verified backups, safe ejecting, NTFS dirty flags, secure zero-wiping
- **Integrity:** SHA-256 checksum verification, fake-capacity flash detection
- **Linux CLI:** `lsblk`, `blkid`, `fdisk`, `parted`, `wipefs`, `mkfs`, `dmesg`, `lspci`, `lscpu`, `free`

---

## 🗺️ Roadmap

### Done
- [x] Teardown and component identification
- [x] Diagnose the boot failure (faulty RAM slot 1)
- [x] Validate hardware with a live OS
- [x] Reassemble
- [x] Back up personal data
- [x] Securely wipe the HDD
- [x] Download, verify and flash Arch Linux
- [x] Configure the BIOS

### Next
- [ ] Install Arch Linux (manual: MBR + GRUB, `linux-lts`)
- [ ] Wi-Fi: Broadcom `b43` firmware
- [ ] Memory tuning: zram + swap file
- [ ] Lightweight desktop: i3 + st + rofi, no display manager
- [ ] Remote access: SSH (key-only) + Tailscale
- [ ] Firewall + hardening baseline
- [ ] Lab projects:
  - [ ] Wireshark captures on both machines (ARP, DNS, handshakes)
  - [ ] Honeypot (e.g. Cowrie) + log analysis
  - [ ] Intentionally vulnerable target (Docker), attacked from my main laptop
  - [ ] Network topology documentation
- [ ] Optional upgrades: SSD, USB Wi-Fi dongle, laptop screen → external monitor (controller board)

---

## 📸 Photos

| Stage | Photo |
|---|---|
| Bottom view with covers open | ![Bottom view with covers open](images/bottom-open.jpeg) |
| RAM sticks and labels | ![RAM sticks and labels](images/ram-sticks.jpeg) |
| Motherboard and cooling | ![Motherboard and cooling](images/motherboard.jpeg) |
| Display assembly | ![Display assembly](images/display.jpeg) |
| Top cover (palm rest) | ![Top cover](images/top-cover.jpeg) |
| HP boot option menu | ![HP boot option menu](images/boot-menu.jpeg) |
| Hardware discovery output | ![lscpu, lspci and free output](images/lscpu-lspci-free.jpeg) |

---

## ⚖️ Safety & Ethics Note
- This machine is a **personal lab device**. All attack and monitoring experiments are run **only on my own devices and my own home network**.
- Serial numbers, product IDs, network details, account names and personal backup contents are **intentionally left out** of this write-up.
- Hardware work was done with the power disconnected, the battery removed and static discharged first.

---

*Author: Arrush Vir Singh, cybersecurity student · Last updated: December 2026*
