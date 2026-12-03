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
- Empty print queues with proof: every job canceled, checked, deep clean if needed, and a job-by-job result ("VERIFIED EMPTY" only when Windows reports none)
- USB printers: asks the printer itself over the cable whether it is online, has paper or is in error (dot-matrix and forms printers such as the CDK 7450), and spots printers set to the wrong USB port
- Test Pages: Print Scout's own test page, a plain-text test that skips the driver, a color test pattern and a color calibration check page, plus Color Help for faded, missing or tinted colors
- Windows' own print logs, including the detailed log that records every job

## What it fixes

Restart Spooler, Clear Stuck Jobs, printers falsely shown Offline, Use Printer Offline, paused printers, Windows changing the default printer, a missing Microsoft Print to PDF, bidirectional support on forms printers, USB printers set to the wrong port. You are always asked first, and every change is recorded in History & Undo.

Read the [User Guide](USER-GUIDE.md). 

## What's new in 1.4.1

- New PORT column in the printer list: the exact port each printer prints to (USB001, USB002, IP_10.0.0.5...). For USB it also says whether a printer is plugged in on that port right now and which model, so with several USB printers you can see which is which.
- New **Ports** view (Show in the Bottom List): every USB and network port, what is on the other end (the model the USB printer itself reports, or the network address), what the printer says right now (online, paper, error), and which printers on this PC print to it. Red = a printer prints to a port with nothing plugged in; amber = a printer is plugged in on a port nobody prints to (it probably moved there). Double-click a row for that printer's Details.
- The saved report has a PORTS section, and each printer's Details shows its port with what is plugged in on it.

Full history: [CHANGELOG.md](CHANGELOG.md)

---
© 2026 Dialsoft LLC. All rights reserved. Built with Claude by Anthropic.
