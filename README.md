# Print Scout

**Why won't it print?** Print Scout checks everything between the Print button and the paper on a Windows PC, explains what is wrong in plain English, and fixes the common causes with one click.

## Download

**[Download PrintScout.exe](https://raw.githubusercontent.com/Dialsoft/printscout-releases/main/PrintScout.exe)** (Windows 10 and 11, 64-bit)

One file. Nothing to install: double-click it. It keeps itself up to date.

## What it checks

- The Print Spooler service
- Every printer: paused, offline, error, driver, connection type
- Every print queue: stuck jobs
- Network printers: ping, print ports, and what the printer itself reports (paper jam, empty tray, open door, toner levels)
- Every printer's IP address, MAC address, host name, model, driver language, date and version
- Find Printers: every printer on the network, installed or not, and printers that moved to a new address
- USB printers: asks the printer itself over the cable whether it is online, has paper or is in error (dot-matrix and forms printers such as the CDK 7450), and spots printers set to the wrong USB port
- Test Pages: Print Scout's own test page, a plain-text test that skips the driver, a color test pattern and a color calibration check page, plus Color Help for faded, missing or tinted colors
- Windows' own print logs, including the detailed log that records every job

## What it fixes

Restart Spooler, Clear Stuck Jobs, printers falsely shown Offline, Use Printer Offline, paused printers, Windows changing the default printer, a missing Microsoft Print to PDF, bidirectional support on forms printers, USB printers set to the wrong port. You are always asked first, and every change is recorded in History & Undo.

Read the [User Guide](USER-GUIDE.md). 

## What's new in 1.3.0

- USB printers: Print Scout now asks the printer itself over the USB cable whether it is online, has paper and is in an error state. This finds the common case where a dot-matrix or forms printer looks fine but is telling Windows "no paper" or "not online", so Windows fails every job at once with a bare "Error".
- Forms and flatbed printers (such as the CDK / ADP / AMT 7450): explains that "paper out" is normal until a sheet is loaded, and offers to switch off bidirectional support so Windows sends the job and the printer waits for the sheet (undo from History & Undo).
- New check: jobs failing on a USB printer with bidirectional support on. Fix This switches it off.
- Moved USB printers: when a printer is set to a USB port with nothing plugged in (USB001) and a printer is plugged in on another port (USB003), Fix This switches it over (undo from History & Undo).
- Device Manager problems with the printer's USB connection (codes 10, 28, 43, 45 and others) are now shown in plain English.
- The printer's own model and printer languages (its "device ID") are shown in Details, with a note when they do not match the driver.
- Details lists every USB printer port on the PC, which ones have a printer plugged in, and which printers use each.
- New plain-text test in Test Pages: sends a few lines straight to the printer without the driver, to tell a driver problem from a connection or printer problem.

Full history: [CHANGELOG.md](CHANGELOG.md)

---
© 2026 Dialsoft LLC. All rights reserved. Built with Claude by Anthropic.
