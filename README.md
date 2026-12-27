# LPPC Tools

The complete Faro package for EuroScope.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/LPPC-Tools-Manual-EN.pdf)

![LPPC Tools](images/screen-ground.png)

## Install and use, in short

1. First install EuroScope and the official LPPC package of the vACC, and check that they work.
2. Close EuroScope and extract the zip.
3. Copy what is in the **EuroScope** folder of the zip to `C:\Program Files (x86)\EuroScope` and accept replacing.
4. In `LPPC\Letra`, right-click **EuroScope.ttf** > **Install for all users**.
5. Open EuroScope with the profile **LPPC APS**, wait for **Ready** in the **INFO** tab, close and open again.
6. When you connect, type your name, CID and password again. The package does not include anybody's data.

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

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`LPPC-Tools-Setup.exe`](download/LPPC-Tools-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`LPPC-Tools.zip`](download/LPPC-Tools.zip?raw=true) | Everything in a folder, with this manual and the licences. |
| [`LPPC-Tools-with-bat.zip`](download/LPPC-Tools-with-bat.zip?raw=true) | The same, with .bat programs that do some of the steps. |

### Step by step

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

## Step by step

### Starting at the tower

1. Open the ground radar screen: the strips, the list, the timer and the APP window are already in place.
2. Assume the flight and follow it on the strip, from **On Ground** to **Airborne**.

### Starting at the approach

1. Open the radar screen and use **Shortcut...** to open the windows.
2. Click an aircraft to see the Extended Label and write to it.

### Connecting as LPFR_TMA

1. Only the first time: open EuroScope with the right button > **Run as administrator**, wait for **Ready** in the **INFO** tab, close it and open it normally.
2. In **CONNECT**, choose the profile **LPFR_TMA**. The frequency is **119.130**.
3. The area turns dark on the map. It works like **LPFR_APP**, but from FL110 to FL240.
4. A flight assumed by you shows **ASSU FRTMA**. With **LPFR_APP** online, that position stays up to FL100.

### Working with another controller

1. With the package on both, what one changes in the strips, the stands and the ATIS appears on the other in 1 to 3 seconds.

> [!NOTE]
> If the vACC releases a new LPPC package, install it and open EuroScope twice: the plug-in puts back what is missing.

## Commands

| Command | What it does |
|---|---|
| `.LFRDEP` | Departure List. |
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
| `.LFRSEQ` | Runway strips. |
| `.LFRARR` | DEP / ARR List. |
| `.LFRTIMER` | Timer. |
| `.LFRTRF 315` | Aircraft beyond range, up to FL315. |
| `.LFRSTCA` | Conflict alert for VFR. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |
| `.LFRTIDY` | Arranges the windows of the ground radar. |
| `.LFRAPP` | APP window of the ground radar. |
| `.LFRATIS` | ATIS window. |
| `.LFRHELP` | Shows all the commands. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Windows does not let you open the file. | Right-click the file > **Properties** > tick **Unblock** > **OK**. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/LPPC-Tools/issues).

## Source code

The package is in [`EuroScope`](EuroScope), with the folders as they are on the computer and without the programs, which come in the zip. The code of the plug-in is in [`src`](src).

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
