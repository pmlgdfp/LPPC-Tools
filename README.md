# LPPC Tools

The complete Faro package for EuroScope.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/LPPC-Tools/releases/latest) · [Manual in PDF](manual/LPPC-Tools-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/LPPC-Tools/total?label=downloads)

![LPPC Tools](images/screen-ground.png)

## Install and use, in short

1. First install EuroScope and the official LPPC package of the vACC, and check that they work.
2. Download [`LPPC-Tools-Quick.exe`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
3. When it says **Done**, open EuroScope with the profile **LPPC APS**, wait for **Ready** in the **INFO** tab, close and open again.
4. When you connect, type your name, CID and password again. The package does not include anybody's data.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**LPPC Tools** has everything you need to control at Faro: maps, plug-in, font, profiles and applications.

### What it is for

- Install everything at once.
- Have the same version on all the Faro controllers.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/LPPC-Tools/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`LPPC-Tools-Quick.exe`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope and installs, with no questions. |
| [`LPPC-Tools-Setup.exe`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-Setup.exe) | Normal. Installer where you choose the folder. |
| [`LPPC-Tools.zip`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools.zip) | Everything in a folder, with this manual and the licences. |
| [`LPPC-Tools-with-bat.zip`](https://github.com/pmlgdfp/LPPC-Tools/releases/latest/download/LPPC-Tools-with-bat.zip) | The same, with .bat programs that do some of the steps. |

### The quick way

1. First install EuroScope and the official LPPC package of the vACC, and check that they work.
2. Close EuroScope.
3. Double-click **LPPC-Tools-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
4. When it says **Done**, open EuroScope with the profile **LPPC APS**, wait for **Ready** in the **INFO** tab, close and open again.
5. When you connect, type your name, CID and password again. The package does not include anybody's data.

### The normal way and by hand

1. First install EuroScope and the official LPPC package of the vACC, and check that they work.
2. Close EuroScope and extract the zip.
3. Copy what is in the **EuroScope** folder of the zip to `C:\Program Files (x86)\EuroScope` and accept replacing.
4. In `LPPC\Letra`, right-click **EuroScope.ttf** > **Install for all users**.
5. Open EuroScope with the profile **LPPC APS**, wait for **Ready** in the **INFO** tab, close and open again.
6. When you connect, type your name, CID and password again. The package does not include anybody's data.

### Removing

Install the official LPPC package of the vACC again over it.

## On the radar

### The ground radar

![The ground radar](images/screen-ground-numbered.png)

### The approach radar

![The approach radar](images/screen-radar-numbered.png)

## Everything inside

The package has all these tools, already switched on. Each one also has its own project, with manual and installer.

### Lists

| Tool | What it does | Downloads |
|---|---|---|
| [Departure List](https://github.com/pmlgdfp/Departure-List) | The departure list of your airport | ![Departure-List](https://img.shields.io/github/downloads/pmlgdfp/Departure-List/total?label=) |
| [ETWR List](https://github.com/pmlgdfp/ETWR-List) | Flights that are going to enter your sector | ![ETWR-List](https://img.shields.io/github/downloads/pmlgdfp/ETWR-List/total?label=) |
| [Sector List](https://github.com/pmlgdfp/Sector-List) | All the flights of your sector in one list | ![Sector-List](https://img.shields.io/github/downloads/pmlgdfp/Sector-List/total?label=) |
| [Traffic Management List](https://github.com/pmlgdfp/Traffic-Management-List) | Sequence of the arrivals, with time and holding | ![Traffic-Management-List](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Management-List/total?label=) |
| [Uncontrolled List](https://github.com/pmlgdfp/Uncontrolled-List) | Flights that belong to nobody | ![Uncontrolled-List](https://img.shields.io/github/downloads/pmlgdfp/Uncontrolled-List/total?label=) |
| [Lost List](https://github.com/pmlgdfp/Lost-List) | Flights that lost the radar signal | ![Lost-List](https://img.shields.io/github/downloads/pmlgdfp/Lost-List/total?label=) |

### Aircraft and labels

| Tool | What it does | Downloads |
|---|---|---|
| [Radar Labels](https://github.com/pmlgdfp/Radar-Labels) | Aircraft labels with a font that is easy to read | ![Radar-Labels](https://img.shields.io/github/downloads/pmlgdfp/Radar-Labels/total?label=) |
| [Extended Label](https://github.com/pmlgdfp/Extended-Label) | Everything about a flight in a black box | ![Extended-Label](https://img.shields.io/github/downloads/pmlgdfp/Extended-Label/total?label=) |
| [CPDLC Labels](https://github.com/pmlgdfp/CPDLC-Labels) | See on the callsign who is connected by CPDLC | ![CPDLC-Labels](https://img.shields.io/github/downloads/pmlgdfp/CPDLC-Labels/total?label=) |
| Always Callsign | The callsign always visible in the label |  |
| [Aircraft Symbols](https://github.com/pmlgdfp/Aircraft-Symbols) | Aircraft as small circles, on the radar and on the ground radar | ![Aircraft-Symbols](https://img.shields.io/github/downloads/pmlgdfp/Aircraft-Symbols/total?label=) |
| [Ground Traffic Filter](https://github.com/pmlgdfp/Ground-Traffic-Filter) | Aircraft on the ground do not show on the radar | ![Ground-Traffic-Filter](https://img.shields.io/github/downloads/pmlgdfp/Ground-Traffic-Filter/total?label=) |
| [Traffic Beyond Range](https://github.com/pmlgdfp/Traffic-Beyond-Range) | See aircraft beyond the EuroScope range | ![Traffic-Beyond-Range](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Beyond-Range/total?label=) |
| [Conflict Alert](https://github.com/pmlgdfp/Conflict-Alert) | Conflict alert between two aircraft | ![Conflict-Alert](https://img.shields.io/github/downloads/pmlgdfp/Conflict-Alert/total?label=) |
| [Altitude Alert](https://github.com/pmlgdfp/Altitude-Alert) | A warning when an aircraft is too low | ![Altitude-Alert](https://img.shields.io/github/downloads/pmlgdfp/Altitude-Alert/total?label=) |

### Maps, routes, colours and font

| Tool | What it does | Downloads |
|---|---|---|
| LPFR Radar Map | The radar map of southern Portugal for TopSky |  |
| [LPFR Airport Map](https://github.com/pmlgdfp/LPFR-Airport-Map) | The ground of Faro airport for the Ground Radar | ![LPFR-Airport-Map](https://img.shields.io/github/downloads/pmlgdfp/LPFR-Airport-Map/total?label=) |
| [Second Radar](https://github.com/pmlgdfp/Second-Radar) | A second map inside the radar | ![Second-Radar](https://img.shields.io/github/downloads/pmlgdfp/Second-Radar/total?label=) |
| [Routes and Vectors](https://github.com/pmlgdfp/Routes-and-Vectors) | Route with times, vectors and directs on the map | ![Routes-and-Vectors](https://img.shields.io/github/downloads/pmlgdfp/Routes-and-Vectors/total?label=) |
| VFR Routes | The route of VFR flights, with times |  |
| LPPC Airspace Plan | The military areas of the day switch on by themselves |  |
| LPPC Map Updates | A warning when the vACC changes the ground maps |  |
| Radar Colours | The colours of a modern radar for TopSky and Ground Radar |  |
| [Radar Font](https://github.com/pmlgdfp/Radar-Font) | A radar font for EuroScope | ![Radar-Font](https://img.shields.io/github/downloads/pmlgdfp/Radar-Font/total?label=) |
| [TopSky Fonts](https://github.com/pmlgdfp/TopSky-Fonts) | The numbers of the areas grow with the zoom | ![TopSky-Fonts](https://img.shields.io/github/downloads/pmlgdfp/TopSky-Fonts/total?label=) |

### Windows, bar, mouse and keyboard

| Tool | What it does | Downloads |
|---|---|---|
| [Message Window](https://github.com/pmlgdfp/Message-Window) | All the messages in a window with tabs | ![Message-Window](https://img.shields.io/github/downloads/pmlgdfp/Message-Window/total?label=) |
| METAR Bar | METAR, TAF and ATIS letter in the top bar |  |
| NOTAM Window | The NOTAMs of the airports inside the radar |  |
| [Airport ATIS](https://github.com/pmlgdfp/Airport-ATIS) | The ATIS of any airport, made and updated by itself | ![Airport-ATIS](https://img.shields.io/github/downloads/pmlgdfp/Airport-ATIS/total?label=) |
| [Radar Clock](https://github.com/pmlgdfp/Radar-Clock) | The radar clock, in UTC | ![Radar-Clock](https://img.shields.io/github/downloads/pmlgdfp/Radar-Clock/total?label=) |
| [Active Positions](https://github.com/pmlgdfp/Active-Positions) | Positions online and their frequencies | ![Active-Positions](https://img.shields.io/github/downloads/pmlgdfp/Active-Positions/total?label=) |
| [Sensor Status](https://github.com/pmlgdfp/Sensor-Status) | State of the radars and other sensors | ![Sensor-Status](https://img.shields.io/github/downloads/pmlgdfp/Sensor-Status/total?label=) |
| [Full Screen](https://github.com/pmlgdfp/Full-Screen) | EuroScope in full screen with the F11 key | ![Full-Screen](https://img.shields.io/github/downloads/pmlgdfp/Full-Screen/total?label=) |
| [Radar Mouse](https://github.com/pmlgdfp/Radar-Mouse) | The mouse as on a radar system | ![Radar-Mouse](https://img.shields.io/github/downloads/pmlgdfp/Radar-Mouse/total?label=) |
| Radar Keys | The F keys as on a radar keyboard |  |
| Airline Callsigns | The radio names of the airlines that are missing |  |

### Tower and ground

| Tool | What it does | Downloads |
|---|---|---|
| [Runway Sequence](https://github.com/pmlgdfp/Runway-Sequence) | Electronic strips for the tower: the parked aircraft in one list, the moving ones in the other | ![Runway-Sequence](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=) |
| [DEP ARR List](https://github.com/pmlgdfp/DEP-ARR-List) | Departures and arrivals on the ground radar | ![DEP-ARR-List](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-List/total?label=) |
| [DEP ARR Timer](https://github.com/pmlgdfp/DEP-ARR-Timer) | Seconds until each arrival and since each departure | ![DEP-ARR-Timer](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-Timer/total?label=) |
| [LPFR APP Window](https://github.com/pmlgdfp/LPFR-APP-Window) | The Faro approach map on the ground radar | ![LPFR-APP-Window](https://img.shields.io/github/downloads/pmlgdfp/LPFR-APP-Window/total?label=) |
| [LPFR Slots](https://github.com/pmlgdfp/LPFR-Slots) | Take-off slots (CTOT) for Faro | ![LPFR-Slots](https://img.shields.io/github/downloads/pmlgdfp/LPFR-Slots/total?label=) |
| LPFR Auto Clearance | Squawk and level already given to the departures of Faro |  |
| [LPFR TMA](https://github.com/pmlgdfp/LPFR-TMA) | One more position at Faro: LPFR_U_APP, 119.130 | ![LPFR-TMA](https://img.shields.io/github/downloads/pmlgdfp/LPFR-TMA/total?label=) |

### Applications

| Tool | What it does | Downloads |
|---|---|---|
| [Airport Wind](https://github.com/pmlgdfp/Airport-Wind) | The runway wind in full screen | ![Airport-Wind](https://img.shields.io/github/downloads/pmlgdfp/Airport-Wind/total?label=) |
| [Runway Manager](https://github.com/pmlgdfp/Runway-Manager) | The timeline of the runway | ![Runway-Manager](https://img.shields.io/github/downloads/pmlgdfp/Runway-Manager/total?label=) |
| [Arrivals Departures](https://github.com/pmlgdfp/Arrivals-Departures) | The CDM lists of arrivals and departures | ![Arrivals-Departures](https://img.shields.io/github/downloads/pmlgdfp/Arrivals-Departures/total?label=) |

## Step by step

### Starting at the tower

1. Open the ground radar screen: the strips, the list, the timer and the APP window are already in place.
2. Give the clearance with **CLR**, in the **DEP Sequence**. With **PUSH**, the strip goes to the **RWY Sequence**.

### Starting at the approach

1. Open the radar screen and use **Shortcut...** to open the windows.
2. Click an aircraft to see the Extended Label and write to it.
3. The holding lists of TopSky already have the points of Faro: **GEBTI**, **KOPAV** and **GIMAL**.

### Runway alerts

1. Ground Radar warns when an aircraft enters the runway without a clearance (**RWY INCURSION**) or takes off without one (**NO TOF CLR**).
2. So that it knows who is cleared, drag the departure above the red strip when you tell it to line up, and click **T/O** when you clear the take-off.
3. The buttons **RIM** and **CBM**, on the bar of the ground radar, switch the alerts off and on again.

### Connecting as LPFR_U_APP

1. Only the first time: open EuroScope with the right button > **Run as administrator**, wait for **Ready** in the **INFO** tab, close it and open it normally.
2. In **CONNECT**, choose the profile **LPFR_U_APP**. The frequency is **119.130**.
3. The area turns dark on the map. It works like **LPFR_APP**, but from FL110 to FL240.
4. A flight assumed by you shows **ASSU FRTMA**. With **LPFR_APP** online, that position stays up to FL100.

### Working with another controller

1. With the package on both, what one changes in the strips, the stands and the ATIS appears on the other in 1 to 3 seconds. With GND and TWR online, each one moves only its own strips.

> [!NOTE]
> If the vACC releases a new LPPC package, install it and open EuroScope twice: the plug-in puts back what is missing.

## Commands

| Command | What it does |
|---|---|
| `.LFRDEP` | Departure List. |
| `.LFRGDL` | Global Departure List: departures from aerodromes without a tower. |
| `.LFRSECT` | Sector List. |
| `.LFRETWR` | ETWR List. |
| `.LFRTML` | Traffic Management List. |
| `.LFRUNC` | Uncontrolled List. |
| `.LFRLOST` | Lost List. |
| `.LFRCLOCK` | Clock. |
| `.LFREXT` | Extended Label. |
| `.LFRSENSOR` | Sensor Status. |
| `.LFRPOS` | Positions online. |
| `.LFR2ND` | Second radar. |
| `.LFRMSG` | Message Window. |
| `.LFRMET` | METAR and TAF. |
| `.LFRNOTAM` | NOTAM button. |
| `.LFRSEQ` | RWY Sequence: strips of the moving aircraft. |
| `.LFRDSEQ` | DEP Sequence: strips of the parked departures. |
| `.LFRVL` | V and L buttons on the arrivals and T/O on the departures of the RWY Sequence. |
| `.LFRARR` | DEP / ARR List. |
| `.LFRTIMER` | Timer. |
| `.LFRTRF 315` | Aircraft beyond range, up to FL315. |
| `.LFRSTCA` | Conflict alert for VFR. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |
| `.LFRTIDY` | Arranges the windows of the ground radar. |
| `.LFRSYNC` | Switches the sharing with the other controllers on or off. |
| `.LFRAPP` | APP window of the ground radar. |
| `.LFRATIS` | ATIS window. |
| `.LFRSYNC` | Switches the sharing with the other controllers on or off. |
| `.LFRHELP` | Shows all the commands. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Windows does not let you open the file. | Right-click the file > **Properties** > tick **Unblock** > **OK**. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/LPPC-Tools/issues).

## Source code

The package is in [`EuroScope`](EuroScope), with the folders as they are on the computer and without the programs, which come in the zip. The code of the plug-in is in [`src`](src).

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

[`fontset.cpp`](installer/fontset.cpp) is what installs the font and checks that it is the one Windows uses.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
