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

## What's new in 1.4.3

- IP addresses for printers on a maker's own network port (EpsonNet Print Port, HP Standard TCP/IP Port, Brother, Canon and others) instead of Windows' Standard TCP/IP port. Before, these showed as "Other" with no IP address. Print Scout now finds the address:
  - in the maker's port settings in the registry, or
  - from the port name itself (an IP address), or
  - from the MAC address in the port name (Epson "EP863CBC", Brother "BRW30C9AB186BD4"), matched against the addresses this PC has recently talked to, or against Find Printers (and remembered).
- These printers now show as "Network (<port software>)" and get the network test, MAC address and host name like any network printer.
- When the address really cannot be seen, Print Scout says so and, if the port name holds part of the MAC address, offers Find Printers to match it.

Full history: [CHANGELOG.md](CHANGELOG.md)

---
© 2026 Dialsoft LLC. All rights reserved. Built with Claude by Anthropic.
