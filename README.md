<p align="center"><img src="screenshots/logo.png" alt="Speccy 2026 logo" width="96"></p>
<h1 align="center">Speccy 2026</h1>
<p align="center">Free Windows tool that lists every component in your PC and shows live temperatures</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-GPL-3.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-1.34.84-informational">
</p>

<p align="center"><a href="#screenshots">Screenshots</a> · <a href="#features">Features</a> · <a href="#how-to-install">How to install</a> · <a href="#requirements">Requirements</a> · <a href="#faq">FAQ</a></p>

<p align="center">
  <a href="https://software-expert.cc/download_speccy-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

Speccy 2026 is Piriform's system information utility, build 1.34.84, and it answers a plain question fast: what hardware is inside this PC? The Summary page shows the operating system, CPU with its socket and clock speed, RAM sticks with channel and timings, motherboard and BIOS, graphics cards, storage drives and network adapters on one screen, and each block opens into a fuller report.

The part people install it for is temperature. Speccy reads the CPU, graphics card and drive sensors and updates them while the window is open, which is how you notice a cooler that stopped spinning before the machine shuts itself off. Results can be saved as a snapshot file, XML or plain text, so a tech support thread gets the exact specs instead of four round trips of questions.

The free edition does everything described here. The paid Professional tier, 19.95 EUR, only adds automatic updates and priority support. This repository covers the Windows build: install steps, the interface in screenshots, and a short FAQ. The button above leads to our own download page.

## Screenshots

![Speccy summary window listing operating system, CPU, RAM, motherboard and graphics with temperatures](screenshots/speccy-2026-1.png)

<p align="center">
  <a href="https://software-expert.cc/download_speccy-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## Features


- **One summary page:** The Summary tab groups CPU, RAM, motherboard, graphics, storage, network and operating system in a single scrollable list with the key numbers already filled in.
- **Hardware details:** Deeper tabs list CPU instructions and cache, memory module part numbers with timings, BIOS version and date, graphics card properties, drive model, S.M.A.R.T. rounds and network adapters with IP and MAC.
- **Live temperature readings:** Sensor values stream while the window stays open, so you can watch CPU and GPU temperatures rise under load and fall back at idle.
- **Snapshot, XML and text export:** File -> Save snapshot writes a file you can hand to a technician or compare against the same scan after a hardware change.
- **Inventory for upgrades:** Free memory slots and the type of RAM already installed are visible, which settles the question of whether another stick will fit.
- **Drive health and running time:** The storage tab shows capacity, free space, file system and the drive's reported health attributes, plus how many hours the disk has been powered on.
- **Small footprint:** The tool installs in one pass, idles at a few MB of memory and does not run a background service or a browser engine.

## What's new in 1.34.84

- **One summary page**
- **Hardware details**
- **Live temperature readings**
- **Snapshot, XML and text export**

## How to install

1. Run the installer from the download page and let it finish. The free edition needs no email or account.
2. Open Speccy. The Summary tab appears first and fills in as the scan runs, which takes a few seconds.
3. Click any block to open its tab for detail: CPU, RAM, Motherboard, Graphics, Storage, Network, Operating System.
4. Leave the window open to watch temperatures, or use File -> Save snapshot to export the current state as a .speccy, XML or text file.
5. Use Options -> Check for updates on the Professional edition, or update manually in the Free edition by reinstalling from the vendor page.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 7, 8, 8.1, 10 and 11 (32-bit and 64-bit installers) | Windows 10/11 x64 |
| Processor | Any x86 CPU, 1 GHz or faster | Dual-core x64 |
| Memory (RAM) | 512 MB | 2 GB or more |
| Disk Space | About 60 MB for the program files | SSD, any free space |
| Graphics | No dedicated GPU needed to list hardware | Any card; sensor readings depend on the drivers |
| Network | Not required for scanning or reading temperatures | Connection for updates and the Professional licence |

## Compatibility

- Windows 7, 8, 8.1, 10 and 11, both 32-bit and 64-bit editions
- Sensors come from the motherboard and GPU drivers, so readings vary by board: most Intel and AMD desktop chips report temperatures, many laptops report a smaller set
- S.M.A.R.T. data requires the drive to expose the standard attributes, which covers the usual SATA and NVMe models
- Snapshots open on any PC with Speccy installed, and XML or text exports open anywhere
- Only the Windows edition is documented here; Piriform does not ship Speccy for macOS or Linux

## FAQ

<details>
<summary>Is Speccy free?</summary>

Yes. The Free edition is a full system information tool with no time limit, no ads and no account requirement. Professional costs 19.95 EUR and adds automatic updates and priority support. This repository documents the Windows build and does not host the installer.

</details>

<details>
<summary>Which version does this page cover?</summary>

Build 1.34.84, the current release on Piriform's download page. Older builds can be found on the vendor's builds page.

</details>

<details>
<summary>Is the portable version still available?</summary>

The vendor has moved downloads behind the current installer, so the page describes the standard installer path.

</details>

<details>
<summary>Why do temperatures show as N/A?</summary>

Speccy reads the sensors your board and driver expose. On some laptops and virtual machines no sensor is exposed at all, and desktop boards differ in which rails they report. Install the chipset and GPU drivers first.

</details>

<details>
<summary>Will it slow down the machine?</summary>

No. The scan runs once and the window stays idle afterwards, using a few MB of memory. Nothing runs in the background once the window is closed.

</details>

<details>
<summary>Can I share the snapshot with someone else?</summary>

Yes. File -> Save snapshot writes a file you can send; XML and text exports are easier to read in a forum post. Review the file before sharing because it names the machine and the signed-in user.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cc/download_speccy-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>


*Search tags: speccy 2026 · speccy 2026 free download · speccy 2026 full version · speccy 2026 offline installer · speccy 2026 windows 11 · speccy 2026 windows 10 · speccy 2026 setup · speccy 2026 x64*

## Credits

This guide and its screenshots were prepared by independent maintainers. Windows is a trademark of Microsoft Corporation. All product names, logos, and brands are property of their respective owners.

## License

Released under the GPL-3.0 License. Copyright (c) 2026 Alexey Petrov.
