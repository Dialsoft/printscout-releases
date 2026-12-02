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

## What's new in 1.4.0

- Empty Queues, with proof. "Clear Stuck Jobs" is now **Empty All Queues**, and **Cancel All Jobs** works the same way for one printer. Neither trusts Windows' "OK" any more: Print Scout lists every job, cancels each one, watches to see that it is really gone, and only then reports.
- If jobs refuse to go, the deep clean stops the Print Spooler (forcing it if it is hung), ends stuck printer-driver helpers, deletes the job files from every spool folder (naming any program that has a file locked), starts the spooler again and checks the folders afterwards.
- A result window lists every job, one by one: gone (canceled), gone (deep clean), or STILL THERE with the reason, plus any NEW job that arrived after clearing (something re-sending it). It says "VERIFIED EMPTY" only when Windows itself reports no jobs.
- Emptying one printer no longer removes other printers' jobs without asking: if the deep clean is needed and other printers have waiting jobs, you choose.
- New command line: `PrintScout.exe /emptyqueue <report.txt> [printer | *] [/deep]` empties queues without a window (for scripts and RMM); exit code 0 means verified empty.

Full history: [CHANGELOG.md](CHANGELOG.md)

---
© 2026 Dialsoft LLC. All rights reserved. Built with Claude by Anthropic.
