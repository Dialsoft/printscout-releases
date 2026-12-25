# Print Scout

**Why won't it print?** Print Scout checks everything between the Print button and the paper on a Windows PC, explains what is wrong in plain English, and fixes the common causes with one click.

## Download

Two ways to get it (Windows 10, 11 and Server, 64-bit). Both keep themselves up to date.

- **[Download PrintScout-Setup.exe](https://raw.githubusercontent.com/Dialsoft/printscout-releases/main/PrintScout-Setup.exe)**: the installer. Puts Print Scout in Program Files for everyone who uses the computer, with a Start menu group, a desktop shortcut and an entry in Settings > Apps for uninstalling.
- **[Download PrintScout.exe](https://raw.githubusercontent.com/Dialsoft/printscout-releases/main/PrintScout.exe)**: portable. One file, nothing to install: double-click it, or carry it on a USB stick.

## What it checks

- The Print Spooler service
- Every printer: paused, offline, error, driver, connection type
- Every print queue: stuck jobs
- Network printers: ping, print ports, and what the printer itself reports (paper jam, empty tray, open door, toner levels)
- Every printer's IP address, MAC address, host name, model, driver language, date and version
- Find Printers: every printer on the network, installed or not, and printers that moved to a new address
- Empty print queues with proof: every job canceled, checked, deep clean if needed, and a job-by-job result ("VERIFIED EMPTY" only when Windows reports none)
- USB printers: asks the printer itself over the cable whether it is online, has paper or is in error (dot-matrix and forms printers such as the CDK 7450), and spots printers set to the wrong USB port
- Test Pages: Print Scout's own test page, a plain-text test that skips the driver, a color test pattern and a color calibration check page, plus Color Help for faded, missing or tinted colors
- Windows' own print logs, including the detailed log that records every job

## What it fixes

Restart Spooler, Clear Stuck Jobs, printers falsely shown Offline, Use Printer Offline, paused printers, Windows changing the default printer, a missing Microsoft Print to PDF, bidirectional support on forms printers, USB printers set to the wrong port. You are always asked first, and every change is recorded in History & Undo.

Read the [User Guide](USER-GUIDE.md). 

## What's new in 1.5.6

- New: an installer. PrintScout-Setup.exe installs Print Scout in C:\Program Files\Dialsoft\Print Scout for everyone who uses the computer, with the animated Dialsoft logo, a Start menu group, an optional desktop shortcut, and an entry in Settings > Apps for uninstalling. It is DialKit, the installer all Dialsoft products share. The portable PrintScout.exe is still there for those who prefer it.
- The installer finds an installed copy by itself and updates it where it is, keeping your settings. Uninstalling keeps your settings unless you tick the box to delete them.
- Auto-update works for an installed copy too: it downloads the new Setup, Windows asks for permission once, Print Scout closes, and Setup updates it and opens it again.

Full history: [CHANGELOG.md](CHANGELOG.md)

---
© 2026 Dialsoft LLC. All rights reserved. Built with Claude by Anthropic.
