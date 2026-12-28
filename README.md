# Albion OS 10.0

Albion OS is a Linux desktop built around one HTML-based interface. It runs as a live system from a USB stick or disc, and it can be installed to a drive from the boot menu. The desktop, apps and settings are written in HTML, CSS and JavaScript and run inside Electron. The system underneath is Ubuntu 24.04 LTS.

This is version 10.0. It is a working test release, not a finished replacement for Windows or macOS. Read the status table and the limitations before you rely on it.

## Install the full ISO

Use the complete file, `albion-os-10.0-desktop.iso`. Don't use any partial or split copy.

1. **Check the checksum** against the SHA-256 value published with this release.
   - Windows PowerShell: `Get-FileHash albion-os-10.0-desktop.iso -Algorithm SHA256`
   - macOS or Linux: `shasum -a 256 albion-os-10.0-desktop.iso`
2. **Write it to a USB stick (4 GB or more) or a DVD.**
   - Rufus (Windows) or balenaEtcher (any system). Writing erases the stick.
   - Linux: `sudo dd if=albion-os-10.0-desktop.iso of=/dev/sdX bs=4M status=progress && sync`. Replace `sdX` with your stick's device name, and check it twice.
3. **Start the computer from the stick or disc.** You may need to open the boot menu (often F12, F10, Esc or Del) and choose the USB stick or disc.
4. **Choose an entry in the GRUB menu:**
   - **Albion OS 10.0**: runs the live system. Nothing is saved after you shut down.
   - **Install Albion OS to a drive (ERASES the drive you choose)**: starts the installer.

## Requirements

- A 64-bit (x86_64) PC or laptop. ARM devices such as Apple silicon Macs and Raspberry Pi are not supported.
- 2 GB of RAM minimum. 3 GB or more recommended.
- A USB stick of 4 GB or more, or a DVD.
- A drive of 8 GB or more to install to. Everything on that drive is erased.
- An internet connection is optional. Some features need it.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/74240831-38c7-4988-a937-60b6efb0008f" />

## Live system

On first start, Albion OS asks you to create a user: a username, a password and an avatar. After that, the lock screen asks for your password. Type it and press Enter, or click Unlock.

The live system runs from memory. Files, settings and passwords you change are lost when you shut down. Keep the stick or disc plugged in while it runs, because the system reads parts of itself from there. Removing it while the system runs can freeze the system.

## Install to a drive

1. The installer lists drives of 8 GB or more. It never offers the drive you booted from.
2. Enter the number of the drive to erase.
3. Type the drive's name to confirm (for example, `sda`).
4. Type `ERASE` in capital letters.

It creates the partitions (a boot partition, a BIOS boot partition and the system partition), copies Albion OS to the drive, and installs the boot loader. When it finishes, remove the stick or disc and press Enter to restart.

**Warnings**
- The installer erases the whole drive you choose. It does not keep Windows or any other system on that drive.
- Back up everything first.
- To keep Windows, install Albion OS on a separate drive, not the one with Windows.
- Only the BIOS install path has been tested. UEFI installs are not verified.

## Status at a glance

| Area | Status |
|---|---|
| Live boot from USB or disc (BIOS) | Tested in virtual machines and an emulator |
| Live boot in VMware Workstation | Desktop seen running |
| Live boot in an Android emulator (Limbo) | Reaches the setup screen (slow) |
| Install to a drive, BIOS | Tested on a virtual disk |
| Install to a drive, UEFI | Not tested on real UEFI hardware |
| Desktop apps (Notes, Calculator, Paint, Terminal, etc.) | Tested in the desktop test harness |
| Browser with tabs, history and favorites | Tested in the desktop test harness; web pages need internet |
| Wi-Fi and Ethernet | Code written and tested for missing hardware only; not tested on a real Wi-Fi card |
| VPN (OpenVPN, WireGuard) | Import and connect code written; not tested with a real VPN server |
| Bluetooth (scan, pair, send and receive files) | Code written; not tested with a Bluetooth adapter |
| Printers and scanners | Code written; not tested with a real printer or scanner |
| Shared folders (Windows / SMB) | Code written; not tested with a real server |
| USB, SD and CD/DVD drives | Code written; not tested with real USB, SD or CD drives |
| Archive extraction (zip, 7z, tar, tar.gz, tar.bz2, tar.xz) | Tested with real archives |
| Task Manager | Live CPU, RAM, disk and network numbers; per-app network needs live traffic to confirm |

"Tested" means we ran the feature and checked it. "Code written" means the feature exists but hasn't been checked on that hardware or service.

## Everything in the image

**Desktop**
- Lock screen with a password box. Press Enter to unlock.
- Wallpaper, colors and theme settings.
- Start menu, taskbar, status bar and notification toasts.
- Login and account setup on first start.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/dd887c2b-9de7-4dde-87b8-ff8d39b683f6" />

**Apps**
- **File Explorer:** browse files and folders, extract archives (zip, 7z, tar, tar.gz, tar.bz2, tar.xz). A Drives section lists USB, SD and CD/DVD drives with mount and unmount buttons. A Network shares section lists connected shared folders.
- **Terminal:** a real shell on the system.
- **Browser:** tabs, history, favorites with icons, and links that open in new windows as new tabs. Web pages need an internet connection.
- **Paint:** brush, pencil, spray, eraser, line, rectangle, ellipse, fill, color picker and text tools. Undo and redo, a color palette, size and opacity controls, opening images, and saving PNG files.
- **Task Manager:** live CPU, RAM, disk space, disk activity and network speed per adapter. The process list shows CPU, RAM, disk read and write rates, and network use per process where the system reports it.
- **Notes, Calculator, Tic Tac Toe, Video Player, Audio Player, Image Viewer:** basic versions. The video and audio players need you to pick a file manually.
- **HTML Maker 10.0:** write HTML with a live preview and export the result.
- **Eco App System:** import your own offline HTML apps.
- **Settings 2.0:** the settings pages below.

**Settings**
- **System:** language, performance profile and factory reset.
- **Network:** Wi-Fi scan and connect, Ethernet status and disconnect.
- **VPN:** import an OpenVPN (.ovpn) or WireGuard (.conf) file, then connect, disconnect or remove it.
- **Bluetooth:** turn it on or off, scan, pair, connect, disconnect, send a file, and turn on receiving.
- **Printers & Scanners:** list printers, find printers on the network or USB, add one, print a file to the default printer, list scanners, and scan a page to `~/Scans`.
- **Shared Folders:** connect to a Windows or SMB share. The password is asked each time and isn't saved.
- **Account:** change the username and password. The current password is required.
- **Personalization, Apps & Features, About.**

**System components in the image**
- Ubuntu 24.04 LTS base, Linux kernel and drivers.
- Electron runtime for the desktop.
- NetworkManager (Wi-Fi and Ethernet), with the OpenVPN plugin and WireGuard tools.
- BlueZ (Bluetooth), bluez-obexd and bluez-tools (file transfer).
- CUPS (printing), SANE and sane-airscan (scanning).
- cifs-utils (Windows shares).
- nethogs (network use per process).
- 7-Zip and tar (archive extraction).
- parted, dosfstools, GRUB (installer).
- lsblk, mount, eject (drives).

**Files in the image**
- A test HTML file at `/mnt/albion-storage/`, for private testing. It is not part of the release.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/dfe5d647-0396-40f9-a618-ee4fd95cd9e0" />

## Known limitations

- **The installer doesn't copy `/mnt`** to the drive.
- **Hardware support** depends on the Linux kernel. Some Wi-Fi, Bluetooth and graphics chips may not work. Check your hardware before you install.
- **The live session runs as root**, and the Electron app runs with its sandbox disabled. Both are known weaknesses. Don't use this release for banking, work secrets or other sensitive data.
- **Updates aren't automatic.** The installed system doesn't update itself yet.
- **Account changes** change the Albion OS login only, not the Linux root password.
- **Emulators and virtual machines** are slower than real hardware, and some input can behave differently.
- **Boot messages** such as "journald failed" or "overlay not supported" can appear. They're harmless in this release.
- **ARM devices** aren't supported.

## Licenses and credits

Albion OS includes software from many projects, each under its own license: Ubuntu and its packages, Electron, Tabler Icons (MIT license), and others. Their notices are included in the system. Music and other media belong to their owners unless their license says otherwise. Read the license notices before you redistribute.

## Reporting problems

Open an issue and include:
- the hardware or virtual machine you used (make, model, RAM, and whether it's real or virtual),
- the steps that led to the problem,
- what you expected and what happened, and
- whether you tested on a real computer or in a virtual one.

Report security problems privately before publishing details.

## Support & Contributions

Have a problem, suggestion, bug report, or contribution?

Contact Albion Corporation:

📧 Email: HaqifMarkola.gmail.com

We welcome:
- Bug reports
- ISO contributions
- HTML/CSS/JavaScript improvements
- Feature suggestions
- Community forks

All submissions are reviewed before being accepted or released.

Thank you for supporting Albion OS!
