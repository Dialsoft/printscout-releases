# Print Scout release notes

## 1.5.6 (2026-12-25)
- New: an installer. PrintScout-Setup.exe installs Print Scout in C:\Program Files\Dialsoft\Print Scout for everyone who uses the computer, with the animated Dialsoft logo, a Start menu group, an optional desktop shortcut, and an entry in Settings > Apps for uninstalling. It is DialKit, the installer all Dialsoft products share. The portable PrintScout.exe is still there for those who prefer it.
- The installer finds an installed copy by itself and updates it where it is, keeping your settings. Uninstalling keeps your settings unless you tick the box to delete them.
- Auto-update works for an installed copy too: it downloads the new Setup, Windows asks for permission once, Print Scout closes, and Setup updates it and opens it again.

## 1.5.5 (2026-12-09)
- Fixed: the Print Scout window could turn completely blank (plain gray, with no buttons or lists) while still working, especially after resizing it, restoring it from the taskbar, or over remote control. The main window was allowed to paint its gray background over everything inside it.
- Resizing the window is now smooth: everything moves in one step instead of being erased and redrawn piece by piece.
- Extra safety: the whole window is redrawn after a resize, after restoring it from the taskbar, when the screens change, and when someone reconnects by Remote Desktop or ScreenConnect or unlocks the PC.

## 1.5.4 (2026-12-08)
- New **Default Printer** button on the Home tab: lists every printer with the current default checked and starred; click another to make it the default. Print Scout checks that Windows really took it.
- If "Let Windows manage my default printer" is on (Windows would change the default back to whatever was used last), Print Scout offers to switch it off. It can also be switched from the same list.
- Right-click a printer: **Make This the Default Printer**.
- The default printer now stands out: bold, with a star and "(default printer)" in the list, and its name in the status bar.

## 1.5.3 (2026-12-07)
- WSD printers: the IP address is now found on PCs where 1.5.2 found nothing (Windows 11 keeps it where only Windows' own device functions can read it). Print Scout now looks in three places: Windows' device list, the registry, and, if those have nothing, by asking the network the same "any WSD printers here?" question Windows asks, matching the answer by the printer's ID or model name.
- Details for a WSD printer now lists where Print Scout looked for the address and what it found.
- **Switch to a Standard TCP/IP port** is now always offered for WSD printers. If the address is not known, it asks you to type it. Before switching, it checks that a printer answers at that address and warns you if nothing does.
- For troubleshooting: `PrintScout.exe /wsdscan report.txt` writes everything Windows and the network say about WSD printers.

## 1.5.2 (2026-12-07)
- IP addresses for printers on WSD ports. Print Scout now reads the address of the WSD device Windows found (its "LocationInformation", e.g. http://192.168.1.50:80/...), matched to the printer, and shows it in the IP address column and Details. The printer then gets the network test, MAC address and host name like any network printer.
- New fix for WSD printers: **Switch to a Standard TCP/IP port**. It makes a Standard TCP/IP port at the printer's address (raw printing on port 9100, status by SNMP) and points the printer at it; the driver, settings and name stay the same. The old WSD port is kept, so it can be switched back from History & Undo.
- Fixed: switching a printer's port, "Use Printer Offline" and bidirectional support could fail with "access denied" even for an administrator. Print Scout now changes only the one setting it needs to (found by the new automatic Windows tests, which now flip each of these switches on a real printer).

## 1.5.1 (2026-12-05)
- Fixed: Print Scout could close by itself, with no message, while using the port tools (and some other commands). The automatic re-check every 10 seconds replaced the list of printers and ports while a question or menu was open, and the command then used the old list. Now a check that finishes while you are in the middle of something waits until you are done.
- If Print Scout ever does crash, it now says so instead of vanishing, and saves the details to PrintScout-crash.txt (next to the log file) so the cause can be found.

## 1.5.0 (2026-12-05)
- **Port tools** (Tools tab → Ports, or right-click a port in the Ports view):
  - **Identify Port** prints a page straight to a USB port or a network printer, with no driver and no print queue, saying in big letters which port it came from. You can see which printer is really on USB001, USB002...
  - **Port Info** shows everything known about a port: whether a printer is plugged in on it right now, Device Manager's instance path and hardware ID for the USB device behind it, the model and the printer languages (emulations) the printer reports, and which printers use it.
  - **Use This Port** makes a printer print to the picked port (undo from History & Undo).
  - **Delete Port** deletes a port no printer uses: a dead USB port (Windows forgets the unplugged device behind it), a network port or a local port.
  - **Clean Up USB Ports** deletes every old USB port with nothing plugged in that no printer uses, in one go.
- "Generic / Text Only" is no longer called a problem on dot-matrix, forms, receipt and label printers (such as the CDK 7450), where it is often the right driver. Instead Print Scout explains the usual causes of gibberish on those printers.
- New check for USB printers: the driver's printer language does not match the languages the printer says it understands (a common cause of gibberish).
- Hide a finding: right-click it → "Hide this for this printer" when something is meant to be that way. Right-click → "Show hidden findings again" brings them back.

## 1.4.5 (2026-12-04)
- A round progress wheel in the middle of the window while a check runs: how far it has got (in percent) and what it is doing right now. It shows when Print Scout starts and whenever you start a check (Check Now, Network Test, after a fix); the automatic 10-second re-check stays quiet.
- When Print Scout starts, the printer list fills in as the check goes: printers appear first, then their ports, then the IP and MAC address of each network printer as it is tested. The findings appear when the check is done. The banner shows the percentage too.

## 1.4.4 (2026-12-04)
- Printers on HP's own port (HP Standard TCP/IP Port, HPTCPMON.DLL) now get their IP address. Windows reports that port software by its file name, so Print Scout was looking in the wrong place; it now finds the real name and, if needed, looks for the port under every kind of port software.
- When the maker's port settings hold only the printer's MAC address (HP's "HWAddress"), Print Scout finds the IP address from it.
- The port software is shown by its proper name ("HP Standard TCP/IP Port" instead of "HPTCPMON.DLL").

## 1.4.3 (2026-12-04)
- IP addresses for printers on a maker's own network port (EpsonNet Print Port, HP Standard TCP/IP Port, Brother, Canon and others) instead of Windows' Standard TCP/IP port. Before, these showed as "Other" with no IP address. Print Scout now finds the address:
  - in the maker's port settings in the registry, or
  - from the port name itself (an IP address), or
  - from the MAC address in the port name (Epson "EP863CBC", Brother "BRW30C9AB186BD4"), matched against the addresses this PC has recently talked to, or against Find Printers (and remembered).
- These printers now show as "Network (<port software>)" and get the network test, MAC address and host name like any network printer.
- When the address really cannot be seen, Print Scout says so and, if the port name holds part of the MAC address, offers Find Printers to match it.

## 1.4.2 (2026-12-04)
- Check Now shows its progress: a progress bar in the status bar and what it is doing at each step (reading printers, asking USB printers, testing network printer 2 of 3...). The automatic re-check every 10 seconds stays quiet.
- New **Windows** group on the Home tab: **Devices & Printers** opens the classic Control Panel window, **Printers & Scanners** opens the new Settings page.
- "Use Printer Offline" is now explained fully: what the switch is and where it lives, how it gets switched on (often by Windows itself when it loses the printer), and, when Print Scout can tell, why it happened on this printer (for example: nothing is plugged in on its USB port).
- Hover over a finding to read its whole explanation; hover over a printer to see everything found for it.
- When the window is too narrow for every button, the ones that do not fit go into a **More** button instead of disappearing. (The Save Report, Copy Summary and History & Undo buttons were cut off on the Home tab before; they are back.)
- Print Scout now fits small screens: it opens no bigger than the screen and can be made much narrower than before.

## 1.4.1 (2026-12-03)
- New PORT column in the printer list: the exact port each printer prints to (USB001, USB002, IP_10.0.0.5...). For USB it also says whether a printer is plugged in on that port right now and which model, so with several USB printers you can see which is which.
- New **Ports** view (Show in the Bottom List): every USB and network port, what is on the other end (the model the USB printer itself reports, or the network address), what the printer says right now (online, paper, error), and which printers on this PC print to it. Red = a printer prints to a port with nothing plugged in; amber = a printer is plugged in on a port nobody prints to (it probably moved there). Double-click a row for that printer's Details.
- The saved report has a PORTS section, and each printer's Details shows its port with what is plugged in on it.

## 1.4.0 (2026-12-02)
- Empty Queues, with proof. "Clear Stuck Jobs" is now **Empty All Queues**, and **Cancel All Jobs** works the same way for one printer. Neither trusts Windows' "OK" any more: Print Scout lists every job, cancels each one, watches to see that it is really gone, and only then reports.
- If jobs refuse to go, the deep clean stops the Print Spooler (forcing it if it is hung), ends stuck printer-driver helpers, deletes the job files from every spool folder (naming any program that has a file locked), starts the spooler again and checks the folders afterwards.
- A result window lists every job, one by one: gone (canceled), gone (deep clean), or STILL THERE with the reason, plus any NEW job that arrived after clearing (something re-sending it). It says "VERIFIED EMPTY" only when Windows itself reports no jobs.
- Emptying one printer no longer removes other printers' jobs without asking: if the deep clean is needed and other printers have waiting jobs, you choose.
- New command line: `PrintScout.exe /emptyqueue <report.txt> [printer | *] [/deep]` empties queues without a window (for scripts and RMM); exit code 0 means verified empty.

## 1.3.0 (2026-12-02)
- USB printers: Print Scout now asks the printer itself over the USB cable whether it is online, has paper and is in an error state. This finds the common case where a dot-matrix or forms printer looks fine but is telling Windows "no paper" or "not online", so Windows fails every job at once with a bare "Error".
- Forms and flatbed printers (such as the CDK / ADP / AMT 7450): explains that "paper out" is normal until a sheet is loaded, and offers to switch off bidirectional support so Windows sends the job and the printer waits for the sheet (undo from History & Undo).
- New check: jobs failing on a USB printer with bidirectional support on. Fix This switches it off.
- Moved USB printers: when a printer is set to a USB port with nothing plugged in (USB001) and a printer is plugged in on another port (USB003), Fix This switches it over (undo from History & Undo).
- Device Manager problems with the printer's USB connection (codes 10, 28, 43, 45 and others) are now shown in plain English.
- The printer's own model and printer languages (its "device ID") are shown in Details, with a note when they do not match the driver.
- Details lists every USB printer port on the PC, which ones have a printer plugged in, and which printers use each.
- New plain-text test in Test Pages: sends a few lines straight to the printer without the driver, to tell a driver problem from a connection or printer problem.

## 1.2.1 (2026-11-20)
- Color Help now gives the right Color Calibration steps for HP's newer Color LaserJet Pro models (3301-3303, 4301-4303 and 4201-4203: Menu, Tools, Troubleshooting, Color Calibration) and keeps the older Setup, System Setup, Print Quality steps for M-series models such as the M283 and M479.
- For the newer HP models it also points to the Print Quality section of the printer's web page (Print Quality Diagnostic Report and automatic calibration settings).

## 1.2.0 (2026-11-20)
- New Test Pages window (Home tab, Test Pages): pick a printer and print Print Scout's own pages, with a preview of each.
- Print Scout test page (black and white): the printer, driver, language, port, network address and PC it came from, gray steps, line widths, text sizes and a 6-inch ruler to catch shrunk pages.
- Color test pattern: each toner on its own, two-toner mixes, 10%-100% steps of every toner, neutral grays, smooth blends, color boxes inside black outlines to check the colors line up, and everyday colors. Notes on the page say what each part should look like.
- Color calibration check page: 24 reference color patches, the lightest and darkest steps of every toner and a checklist of what each fault looks like. Print it before and after the printer's own Color Calibration.
- "Print in color" option prints the color pages in color even when the driver is set to grayscale.
- New Color Help: pick what you see (faded, a color missing, a tint, colored edges, black and white only, streaks, different from the screen, dark photos) and Print Scout explains the likely causes and what to do, with the exact Color Calibration steps for HP Color LaserJet printers.
- New check: a color printer whose driver is set to print in black and white. New note when a color toner the printer reports is low.

## 1.1.0 (2026-11-17)
- Every printer now shows its IP address, MAC address and host name, its model, and its driver's printer language (PCL 6, PostScript and so on), date and version.
- New Find Printers (Home tab): searches the network for every printer, installed on this PC or not, and lists each one's IP address, MAC address, host name, model, serial number and print ports in the new Network Printers view.
- Moved printers: when a network printer stops answering, Print Scout searches the network and recognizes it at its new address by its MAC address or serial number. Fix This points Windows at the new address (undo from History & Undo).
- "Driver is unavailable": spots printers whose driver files are missing.
- New Find Driver (Tools tab, and Fix This for driver problems): works out the maker and model and searches the maker's own website for the driver.
- New Driver Types guide (Help tab): PCL 6, PCL 5, PostScript, XPS/v4, UFR II, host-based, dot matrix and label printers explained in plain English, plus Type 3 vs Type 4 and universal drivers.
- Windows' detailed print log (PrintService/Operational): Print Scout tells you when it is off, switches it on with one click, and shows every job from it in the Windows Log view next to the errors.
- Warns when Print Scout runs as SYSTEM (for example from ScreenConnect Backstage or an RMM script) or as a different user than the person signed in, because their own printers are invisible to other accounts.
- After Restart Spooler or Clear Stuck Jobs, offers a test page to prove printing works.
- Tools tab: new Devices & Printers and Add a Printer buttons. Open Log File moved to the Home tab.

## 1.0.0 (2026-11-17)
- First release. Checks the whole printing chain on a Windows PC and explains what is wrong in plain English.
- Print Spooler check: is the service running, set to start automatically, and free of leftover job files?
- Every printer: paused, Use Printer Offline, error states, missing or generic driver, duplicate "Copy 1" printers, and the kind of connection (network address, WSD, USB, shared from another PC).
- Every print queue: finds jobs stuck on Error or Deleting, and jobs that have been waiting too long.
- Network test for network printers: name lookup, ping, print ports (9100, 515, 631) and web ports, then asks the printer itself (SNMP) about paper jams, empty trays, open doors, toner levels and page count.
- Spots the classic "shows Offline but is switched on" cause (SNMP status on the port) and fixes it with one click.
- Fix This: explains the selected problem and offers a safe one-click fix. Quick fixes for Restart Spooler, Clear Stuck Jobs and Test Page.
- Print Queue, Windows Log (Windows' own print errors) and Drivers views in the bottom list.
- History & Undo: every change Print Scout makes is recorded, and the switches it flips can be put back.
- Save Report and Copy Summary for tickets, a log file, Tools tab with shortcuts to Windows' own printer windows, expert tools (off by default), automatic updates, Share tab, and detailed tooltips on every control.
