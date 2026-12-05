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

## What's new in 1.5.0

- **Port tools** (Tools tab → Ports, or right-click a port in the Ports view):
  - **Identify Port** prints a page straight to a USB port or a network printer, with no driver and no print queue, saying in big letters which port it came from. You can see which printer is really on USB001, USB002...
  - **Port Info** shows everything known about a port: whether a printer is plugged in on it right now, Device Manager's instance path and hardware ID for the USB device behind it, the model and the printer languages (emulations) the printer reports, and which printers use it.
  - **Use This Port** makes a printer print to the picked port (undo from History & Undo).
  - **Delete Port** deletes a port no printer uses: a dead USB port (Windows forgets the unplugged device behind it), a network port or a local port.
  - **Clean Up USB Ports** deletes every old USB port with nothing plugged in that no printer uses, in one go.
- "Generic / Text Only" is no longer called a problem on dot-matrix, forms, receipt and label printers (such as the CDK 7450), where it is often the right driver. Instead Print Scout explains the usual causes of gibberish on those printers.
- New check for USB printers: the driver's printer language does not match the languages the printer says it understands (a common cause of gibberish).
- Hide a finding: right-click it → "Hide this for this printer" when something is meant to be that way. Right-click → "Show hidden findings again" brings them back.

Full history: [CHANGELOG.md](CHANGELOG.md)

---
© 2026 Dialsoft LLC. All rights reserved. Built with Claude by Anthropic.
