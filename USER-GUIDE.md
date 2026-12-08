# Print Scout User Guide

Print Scout answers one question: **why won't it print?** It checks everything between the Print button and the paper, tells you
what is wrong in plain English, and fixes the common causes with one click.

It is one file, `PrintScout.exe`. There is nothing to install. Copy it to the PC with the problem (or run it from a USB stick) and
double-click it. It works on Windows 10 and Windows 11.

---

## The 60-second version

1. **Start Print Scout.** It checks everything by itself and keeps checking every 10 seconds.
2. **Read the colored banner.**
   - **Red**: something is stopping printing right now. The banner names it.
   - **Amber**: nothing is broken, but there is a heads-up.
   - **Green**: everything Print Scout checks is fine.
3. **Click the printer that will not print** in the top list, then click **Fix This**. Print Scout explains the problem and, if there
   is a safe fix, offers to do it. You are always asked first.
4. **Still not printing, and the list is green?** Click **Test Pages** and print Print Scout's test page. If the test page prints, the printer is fine and the trouble is in
   the program you were printing from.

---

## How printing works (and where it breaks)

A print job passes through five links. Print Scout checks each one.

| Link | What it is | What goes wrong |
|---|---|---|
| The program | Word, the browser, the dealership software | A bad document or the wrong printer picked. Test Page rules this in or out. |
| The Print Spooler | The Windows service that queues every job | It stops or crashes, and then no printer on the PC works and the printer list looks empty. |
| The driver | The translator between Windows and one model of printer | Missing, damaged, or the wrong one ("Generic / Text Only" prints gibberish). |
| The port | Where Windows sends the job: a USB cable, a network address, WSD | The printer's network address changed, a cable is out, or WSD lost track of it. |
| The printer | The machine | Paper jam, empty tray, open door, no toner, switched off. |

---

## The window

### The banner
The overall verdict, as described above. It always names the most serious thing found.

### The top list: Printers on this PC
One row per printer.

- **Health**: the most serious thing found for that printer (PROBLEM, Heads-up, Note, OK).
- **What Print Scout found**: that finding in one line. "(+2 more)" means the bottom list has more for this printer.
- **Jobs**: how many documents are waiting.
- **Connection**: how the printer is attached.
  - *Network (TCP/IP)*: Windows sends jobs to a fixed network address. The most reliable kind.
  - *Network (WSD)*: Windows found the printer by itself. Convenient, but it drops offline more than any other kind.
  - *USB cable*, *Shared from another PC*, *Remote Desktop*, *Built into Windows*.
- **IP address**, **MAC address**, **Host name**: who the printer is on the network. The MAC address comes from the network test or
  Find Printers; "(last seen)" means the printer did not answer this time and Print Scout is showing what it remembered.
- **Model**: the best guess, straight from the printer itself if it answered the network test.
- **Driver**, **Language**, **Driver date**, **Driver version**: the driver and the printer language it speaks (PCL 6, PostScript and so
  on; see "Driver types" below).

Red rows have a problem. Amber rows have a heads-up. Gray rows are Windows' built-in "printers" (Microsoft Print to PDF, XPS,
OneNote, Fax), which are not checked unless you turn that on in Settings.

Double-click a printer for **Details**. Right-click it for a menu.

### The bottom list
Starts as **Problems**: everything Print Scout found, most serious first, with the one-click fix named in the last column.
Double-click a row to read the full explanation and be offered the fix. Or just hover the mouse over a row: the whole explanation
pops up. (Hovering over a printer in the top list shows everything found for that printer.)

The buttons under **Show in the Bottom List** change what it shows:

- **Problems**: the findings.
- **Print Queue**: every waiting job on every printer, who sent it, its status and how long it has waited.
- **Windows Log**: the print errors Windows itself recorded, without digging through Event Viewer.
- **Drivers**: every printer driver installed, its maker, language, date, version, and how many printers use it.
- **Network Printers**: every printer Find Printers found on the network, installed or not, with its IP address, MAC address, host name,
  model, serial number and which printer on this PC uses it.
- **Ports**: every USB and network port, what is plugged in on each, and which printer uses it. See "Which port is each printer using?".

### While a check runs
When Print Scout starts, and whenever you start a check (Check Now, Network Test, or after a fix), a **progress wheel** appears in the
middle of the window with how far the check has got and what it is doing right now. When Print Scout first starts, the printer list
fills in as it goes: the printers appear first (Health says "Checking..."), then their ports, then each network printer's IP and MAC
address as it is tested. What Print Scout found appears when the check is done. Clicks go straight through the wheel to the lists.

### The status bar
While a check you started is running, the status bar also shows a progress bar and what Print Scout is doing at that moment, for example "Asking USB printers how they are" or "Testing network printer 2 of 3". A printer that is
switched off can take a few seconds to give up on. The automatic re-check every 10 seconds runs quietly without a progress bar.

When the check is done it shows when the last check ran, whether the Print Spooler is running, how many printers and waiting jobs there are, and how many network
printers have been tested.

---

## The Home tab

### Check and Network
- **Find Printers**: searches the network for every printer. See "Finding printers on the network" below.
- **Check Now**: checks everything again from scratch, including the network. Use it after you change something at the printer.
- **Network Test**: tests the selected network printer (or all of them if none is selected). See "The network test" below.
- **Details**: everything known about the selected printer on one page.

### Quick Fixes
- **Fix This**: the main button. Explains the selected problem and offers its fix.
- **Restart Spooler**: stops and starts the Print Spooler. The "switch it off and on again" of printing. Waiting jobs are kept.
- **Empty All Queues**: for a job that will not print and will not delete. Removes every waiting job on every printer and then proves it,
  job by job. See "Emptying print queues (with proof)" below. People need to print those documents again.
- **Test Pages**: opens the Test Pages window. See "Test pages and color problems" below.
- **Default Printer**: lists every printer on this PC with the current default checked and starred. Click another printer to make it
  the default (it takes effect at once). If "Let Windows manage my default printer" is on, Windows would soon change the default back
  to whatever was used last, so Print Scout offers to switch that off too; it is also at the bottom of the same list. The default printer
  belongs to the signed-in Windows user, so set it while signed in as the person who uses the PC. You can also right-click a printer and
  choose **Make This the Default Printer**. Every change can be put back from History & Undo.

In the printer list the default printer is in **bold** with a star (★) and "(default printer)" after its name, and the status bar at the
bottom always says which printer is the default (or NONE).

### Windows
- **Devices & Printers**: opens the classic Control Panel window with a picture for each printer. Right-click a printer there for See
  what's printing, Printer properties (ports, sharing, advanced) and Printing preferences.
- **Printers & Scanners**: opens the newer page in Windows Settings, for adding and removing printers and choosing the default printer.

If the window is too narrow to show every button, the ones that do not fit are in a **More** button at the right; click it for a menu.

### Records
- **Save Report**: everything, in a text file, for a ticket or a second opinion.
- **Copy Summary**: a few lines to paste into a ticket, email or chat.
- **History & Undo**: every change Print Scout has made on this PC. See below.
- **Open Log File**: Print Scout's own dated record of what it found and what it changed.

---

## The network test

For a network printer, Print Scout does what a technician does by hand:

1. **Looks the name up.** Does this name or address exist on the network?
2. **Pings it.** Is anything switched on at that address?
3. **Knocks on the print ports.** 9100 (normal printing), 515 (LPR), 631 (IPP/AirPrint), and the web ports 80 and 443. Is it accepting
   jobs?
4. **Asks the printer itself (SNMP).** Paper jam? Out of paper? Door open? How much toner is left? How many pages has it printed?

Step 4 only reads from the printer. Print Scout never changes anything on a printer.

A printer that is switched off takes a few seconds to give up on, so the test is done in the background and the results appear when
they are ready.

---

## Test pages and color problems

**Home → Test Pages** opens a window with a printer list, five kinds of page, and a preview of the chosen page.

| Page | What it shows | Use it when |
|---|---|---|
| **Print Scout test page** (black and white) | The printer, driver, printer language, port, network address and PC it came from; gray steps; line widths; text sizes; a 6-inch ruler | You want proof that printing works, and a record of exactly which printer and driver did it |
| **Color test pattern** | Each toner on its own; red, green and blue mixes; 10%–100% steps of every toner; neutral grays; smooth blends; color boxes inside black outlines; skin tones and other everyday colors | Colors look wrong, faded, tinted or misaligned |
| **Color calibration check** | 24 reference color patches, the lightest (2%) and darkest (98%) steps of every toner, and a checklist of what each fault looks like | Before and after running the printer's own Color Calibration |
| **Windows' own test page** | Windows' standard page | Print Scout's page will not print |
| **Plain text, no driver** | A few lines of plain text sent straight to the printer, skipping the driver | A dot-matrix, forms, receipt or label printer will not print. If this prints and the others do not, the driver is the problem; if this does not print either, it is the connection or the printer. On a forms printer, load the sheet first |

Notes printed on each page say what every part should look like. Measure the ruler: if it is not exactly 6 inches, something is
shrinking or enlarging the page.

**Print in color** (on by default) asks the driver for color for that one page even if the printer is set to grayscale, so a color
page tells you about the printer and not about a setting. Untick it to prove that a grayscale setting is what is turning pages black
and white.

### Color Help

Click **Color Help** in the Test Pages window, pick what the printed pages look like, and Print Scout explains the likely causes, most
likely first, and what to do:

- Colors faded or washed out
- One color missing (no reds, no blues…)
- Everything has a tint
- Colored edges, shadows or fuzzy outlines
- Prints only in black and white
- Streaks, lines, smudges or repeating marks
- Colors different from the screen
- Photos too dark / white areas tinted
- How to run Color Calibration

For HP Color LaserJet printers it gives HP's own steps for that model:

| HP model | Color Calibration on the printer |
|---|---|
| Newer Color LaserJet Pro **MFP** 3301–3303, 4301–4303 | **Menu → Tools → Troubleshooting → Color Calibration → Start** |
| Newer Color LaserJet Pro 4201–4203 (no scanner) | **Menu → Tools → Troubleshooting → Print Quality → Color Calibration → Calibrate Now** |
| Older M-series (M255, M283, M479…) | **Setup → System Setup → Print Quality → Color Calibration → Calibrate Now** |

On the newer models the printer's web page has a **Print Quality** section: **Tools** prints the Print Quality Diagnostic Report, and
**Calibration** sets how often the printer calibrates by itself. On every model the **Supplies Status** report (Reports menu) shows the
toner levels and whether each cartridge is genuine HP. Buttons in Color Help open the printer's web page and its Printing Preferences.

**Faded colors with genuine toner** usually come down to settings, not the cartridges. Check the Supplies Status Page, make sure
EconoMode / toner saving is off, set the paper type to match the paper, and use a quality setting other than Draft. Then run
Calibrate Now and print the Color Test Pattern again.

---

## Emptying print queues (with proof)

**Empty All Queues** (Home tab) and **Cancel All Jobs** (for the selected printer) remove waiting jobs and then **prove** it. Windows
often says "OK" to a cancel even when a job is stuck, so Print Scout never takes its word for it:

1. It lists every waiting job straight from Windows and asks you to confirm.
2. It cancels each job and watches for up to 10 seconds to see that it is really gone.
3. If any refuse (stuck on "Deleting", a hung spooler, locked files, or job files left over in the spool folder), it does the
   **deep clean**: stops the Print Spooler (forcing it if it is hung), ends stuck printer-driver helpers, deletes the job files
   from every spool folder, and starts the Print Spooler again. Windows asks for administrator permission for this part.
4. It lists the jobs again and shows a result window.

The result window lists every job that was waiting, one per line:

| Shown as | Meaning |
|---|---|
| **gone (canceled)** | Canceled normally and verified gone |
| **gone (deep clean)** | Only went away after the deep clean |
| **STILL THERE** | Still in the queue afterwards, with what Windows said. A printer shared from a print server keeps its jobs on the server: remove them there |
| **new** | A job that arrived *after* clearing. If the same document keeps coming back, a program or service is re-sending it: stop it there |

For the deep clean it also shows whether the spooler stopped (or had to be forced), every file deleted, any file that could not be
deleted and which program has it open (such a file is deleted when the PC restarts), and whether anything was left afterwards.
It says **VERIFIED EMPTY** only when Windows itself reports no jobs.

Emptying one printer: the deep clean has to stop the spooler, which affects every printer. If other printers have waiting jobs,
Print Scout asks whether to remove those too, or to delete only the stuck printer's job files.

For scripts and RMM tools: `PrintScout.exe /emptyqueue C:\temp\result.txt *` empties every queue without a window
(`*` = all printers, or give a printer's name in quotes; add `/deep` to always do the deep clean). It writes the same report to the
file, and the exit code is 0 only when the queues are verified empty. It needs to run as administrator for the deep clean.

---

## USB printers, dot-matrix and forms printers

### Which port is each printer using?
The printer list has a **Port** column: the exact port each printer prints to. For a USB printer it adds whether a printer is
plugged in on that port right now, and the model that printer reports, for example `USB002  (plugged in: ACCEL-7450)` or
`USB001  (NOTHING plugged in)`.

For the whole picture, click **Ports** under *Show in the Bottom List*. It lists every USB and network port on the PC:

| Column | What it shows |
|---|---|
| Port | USB001, USB002, IP_10.0.0.5, WSD-... |
| Type | USB, USB (multi-function), Network (TCP/IP), Network (WSD) |
| What is on it | The model the USB printer itself reports, or the network address |
| Right now | USB: plugged in or not, and what the printer says (online, paper, error) |
| Printers on this PC that print to it | Which installed printer uses that port |

Red row: a printer prints to this port but nothing is plugged in there. Amber row: a printer is plugged in on this port but no
printer on this PC prints to it (it was probably moved to this socket), or it reports a problem. Double-click a row for the Details
of the printer that uses it.

For a printer on a USB cable, Print Scout asks **the printer itself** how it is, straight over the cable: is it online, does it have
paper, is it in an error state? It also reads the printer's own model name and the printer languages it says it speaks. You see all of
this in **Details**, together with every USB printer port on the PC (USB001, USB002...) and which ones have a printer plugged in.

This matters most for dot-matrix and forms printers, such as the flatbed CDK / ADP / AMT Datasouth 7450 used for deal forms. They
often look perfectly fine while telling Windows "no paper" or "not online", and Windows then fails every job at once with a bare
"Error".

### Port tools: which printer is really on which port
On the **Tools** tab, the **Ports** group (and the right-click menu in the **Ports** view) works on the port picked in the Ports list:

| Button | What it does |
|---|---|
| **Identify Port** | Prints a page straight to that port, with no driver and no print queue, saying in big letters which port it is. The printer that prints it is the one on that port. Works for USB ports and network printers. Load a sheet first on a forms printer |
| **Port Info** | Everything known about the port: plugged in or not, Device Manager's instance path and hardware ID, the model and printer languages (emulations) the printer reports, which printers use it. Double-clicking a port does the same |
| **Use This Port** | Makes a printer print to that port (undo from History & Undo) |
| **Delete Port** | Deletes the port if no printer uses it. For a dead USB port, Windows forgets the unplugged device behind it and the Print Spooler restarts for a few seconds |
| **Clean Up USB Ports** | Deletes every old USB port with nothing plugged in that no printer uses, after showing you the list |

A port a printer uses cannot be deleted; point the printer at another port first. A USB port with a printer plugged in is not deleted,
because Windows would simply make it again.

### A forms or dot-matrix printer prints gibberish
"Generic / Text Only" is often the right driver for these printers (dealership systems such as CDK and Reynolds send the printer's
own codes), so Print Scout only notes it. When the output is gibberish, check in this order:

1. **Is the job going to the right printer?** Use **Identify Port** on the port the printer uses. If the page comes out somewhere
   else, or not at all, point the printer at the port the right printer is really on (**Use This Port**).
2. **Does the printer's emulation match?** **Port Info** lists the emulations the printer says it supports (for example
   EPSON, IBM, OKI). Set the printer's own Emulation menu to what the dealership system's setup asks for. If the driver is a
   specific one (Epson, IBM, Oki, PCL), Print Scout warns when the printer does not list that language.
3. **Is Windows in the way?** Switch off bidirectional support for the printer.

If something Print Scout reports is meant to be that way, right-click it and choose **Hide this for this printer**.

### "The printer says it has no paper (no sheet or form loaded)"
On a printer that takes one sheet or form at a time this is normal until someone loads one. But when **Enable bidirectional
support** is on, Windows hears "no paper" and can fail the job at once. Two ways round it:

1. Load the sheet **first**, wait until the printer has pulled it in and its screen no longer says PAPER OUT, then print.
2. **Fix This** switches off bidirectional support for that printer. Windows then just sends the job and the printer waits for the
   sheet. (The printer's ink or ribbon messages stop showing in Windows.) Undo it from History & Undo.

### "The printer says it is NOT online"
The printer was taken offline at the printer: its ONLINE or SELECT light is off. Pressing Tear Off, Load/Eject or Park, opening the
menu or opening the cover does this on many forms printers. Press ONLINE so the light stays on.

### "The printer says it is in an error state"
It is online and has paper but reports an error: look at its screen for a jam, an open cover, a ribbon problem or an overheated head.

### "Jobs fail on this USB printer: try switching off bidirectional support"
Jobs are in error, and Windows is asking the printer for its status during every job. Many older, dot-matrix and label printers
answer badly. **Fix This** switches bidirectional support off (undo from History & Undo).

### "Set to USB001, but a printer is now plugged in as USB003"
Windows makes a new USB port for every socket, hub and dock a printer has been plugged into. The printer is set to a port with
nothing on it. **Fix This** switches it to the port it is really on (undo from History & Undo), then offers a test page. Or plug it
back into the socket it used before.

### "Device Manager reports a problem with this printer's USB connection"
Usually a bad cable, a weak hub or dock, or a printer that needs switching off and on. Plug it straight into the PC.

### "The printer's own model name does not match its driver"
Fine if the maker or the dealership system told you to use that driver (many forms printers copy another printer's language).
Otherwise install the right driver.

If Print Scout cannot ask the printer (Details says so), the printer may simply not support it, the port was busy printing, or Windows
would not let it open the port. Nothing is printed or changed by asking.

---

## Printers on a WSD port

WSD ("Web Services for Devices") is the way Windows adds network printers it finds by itself. It works, but printers on WSD ports
tend to drop **Offline** at random, so Print Scout flags it as a heads-up.

A WSD port has no address of its own, so Print Scout looks for it in three places, in this order:

1. **Windows' device list** (the one Device Manager uses). The printer's queue and the WSD device Windows found sit in the same
   "device box"; the WSD device there holds the printer's IP address.
2. **The registry**, where older Windows versions kept the WSD device's web address.
3. **The network itself.** Print Scout sends the same "any WSD devices out there?" search Windows uses. Each WSD printer answers
   with its ID and address; the answer is matched to the printer by that ID, or by asking each device its model name
   (for example "MB2236i" fits "Lexmark MB2236i"). If two printers of the same model answer, Print Scout says so rather than guess.

The address shows in the **IP address** column. **Details** has a section *How Print Scout looked for this WSD printer's address*
listing what each of the three places said, so if it still finds nothing you can see why.

The WSD finding always offers **Fix This: Switch to a Standard TCP/IP port**. If Print Scout found the address it uses it; if not, it
asks you to type it (look on the printer's screen, or print its network configuration page). Either way it first checks that
something answers on the printing port (9100) at that address, and warns you if nothing does. Print Scout then makes a Standard
TCP/IP port named `IP_<address>` (raw printing on port 9100, status by SNMP) and points the printer at it. The driver, the
printer's settings and its name stay the same, and the old WSD port is kept so **History & Undo** can switch it back.

Before you do it, **reserve the printer's address** in the router's or firewall's DHCP settings (UniFi, Meraki...) or set it fixed on
the printer, because a TCP/IP port always goes to the same address. If the address ever changes anyway, Print Scout notices and
offers to point the port at the new one. Afterwards Windows may find the printer over WSD again and add a second copy; delete
the copy and switch WSD off in the printer's own settings.

---

## Printers on a maker's own network port

Most network printers use Windows' **Standard TCP/IP** port, which keeps the printer's address where Print Scout reads it directly.
Some makers install their own port software instead (Epson's *EpsonNet Print Port*, HP's *HP Standard TCP/IP Port*, and others from
Brother, Canon, Kyocera...). Print Scout shows these as **Network (*name of the port software*)** and finds their IP address in one of
these ways:

1. from the maker's own port settings in the registry;
2. from the port name, when the port is named after the address;
3. from the MAC address in the port name. Epson names its ports `EP` plus the last six characters of the printer's MAC address
   (`EP863CBC`), Brother uses the whole MAC (`BRW30C9AB186BD4`). Print Scout looks that up among the devices this PC has recently
   talked to, or among the printers **Find Printers** found, and remembers it.

Details says where the address came from. If none of these works, the finding **"Print Scout cannot see this printer's IP address yet"**
explains why and, when the port name holds part of the MAC address, **Fix This** runs Find Printers to match it.

---

## Finding printers on the network

**Find Printers** (Home tab) knocks on the print ports (9100, 515 and 631) of every address on this PC's network, plus the networks the
installed printers are on, and asks each printer that answers what it is. The **Network Printers** view then lists every one:

- IP address, MAC address and host name
- model and serial number
- which print ports it answers on
- which printer on this PC uses it, or "not installed on this PC"

Installed printers are green. Double-click any row for its details and its web page, and for how to add it to this PC (its address is
copied for you).

**Printers that moved.** Every time a printer answers, Print Scout remembers its MAC address and serial number. If the router later
gives it a new address, Windows keeps sending jobs to the old one and the printer looks "Offline". Print Scout then searches the
network by itself, recognizes the printer at its new address, and **Fix This** points Windows at it. To stop it happening again, give
the printer a DHCP reservation in the router (Print Scout shows the MAC address to use).

It takes about 5 to 30 seconds and only reads. Nothing is changed on any printer.

---

## Driver types

Help → **Driver Types** explains all of this in more detail. The short version:

| Language | What it is | Use it for |
|---|---|---|
| **PCL 6** (PCL XL, Kyocera KX) | HP's modern printer language, understood by almost every office laser printer | Everyday office printing. The usual best choice. |
| **PCL 5 / 5e** | The older HP language | Older programs, forms and check printing that need it. |
| **PostScript** (PS, BR-Script, KPDL) | Adobe's language; pages look exactly the same everywhere | PDFs, graphics, Macs, layouts that must not shift. |
| **XPS / v4 / Class Driver** | Microsoft's newer, simpler drivers | Easy installs. Often missing stapling, trays, secure print and codes. |
| **UFR II** | Canon's own language | Canon imageRUNNER copiers only. |
| **Host-based (GDI)** | The PC draws each page | Cheap printers. Only the maker's exact driver works. |
| **ESC/P** | Epson dot matrix | Multi-part forms. |
| **ZPL / EPL / DPL** | Label printer languages | Key tags, parts and shipping labels. |

- **Model-specific vs universal:** a universal driver (HP Universal Printing, Canon Generic Plus, Kyocera KX and others) covers many
  models from one maker and is easier to manage across many PCs, at the cost of a few model-specific extras.
- **Type 3 vs Type 4:** Type 3 is the maker's traditional driver; Type 4 is Microsoft's newer, simpler design.
- **Driver date and version:** an old date is fine if the printer works. Update for a specific problem, after a Windows update breaks
  printing, or for a security fix, and always from the maker's own site (**Tools → Find Driver**).

---

## What the findings mean

### "Nothing answers at the printer's address"
Windows is sending jobs to an address where nothing is listening. Most often the printer is off or unplugged, or **its address
changed** because the router handed it a new one. Print a network configuration page from the printer's own control panel and compare
its address with the one Print Scout shows. If they differ, either set the printer back to the old address or change the port
(Tools → Properties → Ports → Configure Port).

### "Windows shows this printer Offline, but it is on the network and accepting jobs"
The classic false Offline. The printer's port has **SNMP Status Enabled** ticked, the printer does not answer SNMP, and Windows
concludes it is offline. **Fix This** switches that off and restarts the spooler. It can be put back from History & Undo.

### "Windows is holding every job: Use Printer Offline is ticked"
"Use Printer Offline" is an on/off switch for each printer in Windows (in the printer's queue window: **Printer** menu **→ Use Printer
Offline**). While it is ticked, Windows accepts every job but keeps it in the queue and never sends it, however healthy the printer is.
Someone may have ticked it, but more often Windows ticks it by itself when it loses touch with the printer: a USB cable unplugged, the
printer switched off, or a network printer that stopped answering. Windows does not always untick it when the printer comes back.

When Print Scout can tell why, it says so: for example "nothing is plugged in on this printer's USB port". Fix the connection first,
then **Fix This** unticks the switch and the waiting jobs print. If Windows keeps ticking it again, the connection keeps dropping.

### "The printer is paused"
The queue is paused. **Fix This** resumes it.

### "A job is stuck Deleting and blocking the queue" / "A job has an error and is blocking the queue"
One bad job holds up everything behind it. For "Deleting", **Fix This** runs Empty All Queues (all waiting jobs on the PC are removed).
For "Error", fix the printer first, then **Fix This** cancels that printer's jobs.

### "The Print Spooler service is not running"
No printer on this PC can print. **Fix This** starts it. If it stops again within seconds, a damaged job or a bad driver is crashing
it: run Empty All Queues and look at the Windows Log view for the driver file it names.

### "The printer says: paper jam / out of paper / a door is open / out of toner"
This came from the printer itself. Deal with it at the printer.

### "The printer has moved to (new address)"
The printer is answering at a new address with the same MAC address or serial number. **Fix This** points Windows at the new address
and restarts the spooler. "A printer of the same model was found at…" is the same idea, but recognized only by model, so check it
first.

### "This color printer is set to print in black and white"
The driver's default is grayscale, so everything prints without color. **Fix This** opens Printing Preferences: turn off "Print in
Grayscale" on the Color (or Paper/Quality) tab. Leave it if the office set it on purpose to save toner.

### "A color toner is low — colors may print faded"
The printer itself reported a cyan, magenta or yellow cartridge at 15% or less. **Fix This** opens Color Help.

### "Driver is unavailable"
The driver's files are missing. **Fix This** (or **Tools → Find Driver**) finds the driver on the maker's own website.

### "Windows' detailed print log is switched off"
Windows can write a line for every print job, but ships with it off. Switch it on for a printer that only fails now and then; after
the next failure the **Windows Log** view shows exactly what happened.

### "Print Scout is running as SYSTEM" / "as a different user"
Many printers belong to the person, not the PC. If Print Scout is started from ScreenConnect Backstage, an RMM script, or "Run as
different user", it cannot see that person's printers. Start it on their own desktop, as them.

### "Uses a WSD port"
Not broken, but the least reliable kind of connection. If this printer keeps dropping offline, reserve its IP address in the
router and use **Fix This** to switch it to a Standard TCP/IP port (it asks for the address if it could not find it).

### "Windows is allowed to change the default printer by itself"
Windows makes whichever printer was used last the default. This is why printouts "go to the wrong printer". **Fix This** turns it off.

### "This looks like a duplicate printer"
Windows installed the same printer twice ("Copy 1"). One of the two is usually dead. Send a Test Page to each, then remove the dead
one in Windows' Printers & scanners.

### "Uses a generic Windows driver" / "Uses the Generic / Text Only driver" / "The printer's driver is missing"
Install the manufacturer's driver for that model.

---

## The Tools tab

Shortcuts to Windows' own windows for the selected printer (**Open Queue**, **Properties**, **Printing Preferences**), **Find Driver**
(searches the maker's own website for this model's driver), and to **Printers & Scanners**, the classic **Devices & Printers**, the
**Add a Printer** wizard (choose "Add a printer using an IP address or hostname" for the most reliable kind of connection), **Print
Server** properties (drivers and ports), **Print Management**, the **printer's web page**, and the **Windows Troubleshooter**.

With **Show expert tools** switched on in Settings, an **Advanced** group appears. These buttons act on the selected printer whether
or not Print Scout found anything wrong with it:

- **Pause / Resume**, **Offline / Online**, **Set Default**, **Cancel All Jobs**
- **SNMP Status Off**: for a network printer that keeps showing Offline
- **Add Print to PDF**: switches on Windows' Microsoft Print to PDF feature
- **Remove Printer**: cannot be undone from Print Scout
- **Run as Admin**: not normally needed; Print Scout asks for permission when a fix needs it

---

## History & Undo

Print Scout never changes anything without asking, and it writes down everything it changes.

**Home → History & Undo** lists every change with the date and time. Changes that flipped a switch can be ticked and put back:

- SNMP status on a port
- A port pointed at a printer's new address
- Windows' detailed print log
- Use Printer Offline
- Paused / resumed
- The default printer
- "Let Windows manage my default printer"
- The Print Spooler's startup type

Changes that only cleared something away (restarting the spooler, cancelling jobs, clearing stuck jobs) have nothing to put back.
They are listed so there is a record.

---

## Settings

Every setting takes effect the moment you click it.

| Setting | What it does | Starts as |
|---|---|---|
| Keep checking automatically | Re-checks the spooler, printers and jobs every 10 seconds | On |
| Test network printers automatically | Network test at startup, on Check Now, after a fix, and every 2 minutes | On |
| Ask each printer what is wrong (SNMP) | Adds step 4 to the network test | On |
| Read Windows' print logs | Fills the Windows Log view (errors, and every job if the detailed log is on) and notes recent errors | On |
| Also check Windows' built-in printers | Includes Print to PDF, XPS, OneNote, Fax and PDF makers in the health check | Off |
| Show expert tools | Shows the Advanced group on the Tools tab | Off |
| Keep a log file | Writes findings and every change to a dated text file | On |
| Always on top | Keeps the window in front | Off |
| Check for updates automatically | Looks for a new version at startup and every 6 hours | On |

---

## Administrator permission

Print Scout runs as an ordinary program. Looking is free: no permission is needed to check anything. When a **fix** needs
administrator rights (anything involving the Print Spooler, SNMP status, or Print to PDF), Windows shows its usual permission prompt
at that moment. If you answer No, nothing is changed.

On a PC where you are not an administrator, Windows asks for an administrator's name and password instead.

---

## Updates

Print Scout checks for a newer version by itself. When there is one, a yellow bar appears under the ribbon with what is new and an
**Update now** button. Nothing is installed until you click it. It then replaces itself and restarts in a few seconds, keeping your
settings.

If Print Scout is in a protected folder such as Program Files it cannot replace itself. Keep it on the Desktop, in Downloads, or on a
USB stick.

---

## For technicians

- **Test an address before installing the printer:** `PrintScout.exe /nettest 192.168.1.50` runs the four-step network test against
  that address and shows the result. Add a community name after the address if the printer does not use `public`.
- **Search a different network:** `PrintScout.exe /scanrange 192.168.20.0/24` makes Find Printers search only that range (for a printer
  VLAN this PC can reach but is not on).
- **See every kind of finding without a broken printer:** `PrintScout.exe /demo` shows made-up printers. Nothing on the PC is read or
  changed in demo mode.
- **Where things are kept:** settings and the change history are in the registry under `HKCU\Software\Dialsoft\PrintScout`. The log
  file is `%LOCALAPPDATA%\Dialsoft\PrintScout\PrintScout-log.txt`. Remembered MAC addresses and serial numbers are under
  `...\PrintScout\Known`. Deleting both removes every trace of Print Scout.
- **What Empty All Queues does, exactly:** stops any service that depends on the spooler (such as Fax), stops the spooler, deletes the
  files in the spool folder, starts the spooler, and starts the dependent services again.

---

© 2026 Dialsoft LLC. All rights reserved. Built with Claude by Anthropic.
