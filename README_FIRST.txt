TRAFFICMONITOR - HOW TO BUILD AND INSTALL ON WINDOWS
====================================================

This copy uses LibreHardwareMonitor 0.9.6, which supports Intel Arc
graphics cards such as the Arc B580.

There are two ways to get the program:

   OPTION A - Download the ready-made exe from GitHub. No Visual Studio needed.
   OPTION B - Build it yourself on Windows with Visual Studio (steps 1 to 3).

Both ways finish with step 4 (install) and step 5 (turn on monitoring).


OPTION A - DOWNLOAD THE READY-MADE EXE
--------------------------------------
GitHub builds the program online every time the code is pushed.

1. Sign in to GitHub and open your copy (fork) of this project.
2. Click the "Actions" tab, then "Build Windows x64".
   To start a new build, click "Run workflow".
3. Open the newest run with a green tick. At the bottom, under "Artifacts",
   click "TrafficMonitor-x64" to download the ZIP.
4. Before extracting, right-click the ZIP > Properties > tick "Unblock" > OK.
5. Extract it. It contains the 11 files listed in step 3, plus the skins.
6. Install PawnIO, the driver needed to read CPU temperature. Right-click the
   Start button, open "Terminal (Admin)", run this, then restart the PC:

winget install namazso.PawnIO

7. If the exe does not start, install this small Microsoft package:
   https://aka.ms/vs/17/release/vc_redist.x64.exe
8. Continue with step 4.


OPTION B - BUILD IT YOURSELF
----------------------------
Do steps 1 to 3 in order. Steps 1 and 2 are only needed once.


STEP 1 - EXTRACT AND UNBLOCK
----------------------------
1. Extract the ZIP to a short path, for example:  C:\Dev\TrafficMonitor

2. Windows may block DLL files that came from another computer.
   To unblock them, open PowerShell and run this command
   (change the path if you extracted somewhere else):

   Get-ChildItem "C:\Dev\TrafficMonitor" -Recurse -File | Unblock-File


STEP 2 - INSTALL THE TOOLS
--------------------------
Right-click the Start button, open "Terminal (Admin)", and run these two
commands one at a time. Each command is ONE long line.

1. Visual Studio 2022 Community (free, several GB, takes a while):

winget install Microsoft.VisualStudio.2022.Community --override "--passive --wait --add Microsoft.VisualStudio.Workload.NativeDesktop --add Microsoft.VisualStudio.Component.VC.ATLMFC --add Microsoft.VisualStudio.Component.VC.CLI.Support --add Microsoft.Net.Component.4.7.2.TargetingPack --includeRecommended"

2. PawnIO (the driver needed to read CPU temperature):

winget install namazso.PawnIO

3. Restart the PC.

If Visual Studio 2022 is ALREADY installed, skip command 1. Instead open
"Visual Studio Installer", click Modify, and tick these:
   - Workload:             Desktop development with C++
   - Individual component: C++ MFC for latest v143 build tools (x86 & x64)
   - Individual component: C++/CLI support for v143 build tools (Latest)
   - Individual component: .NET Framework 4.7.2 targeting pack


STEP 3 - BUILD THE EXE
----------------------
1. Double-click TrafficMonitor.sln
   (NOT TrafficMonitor_Lite.sln - that one has no temperatures).
2. If Visual Studio asks to retarget or upgrade the projects, click Cancel.
3. In the toolbar at the top, set the two dropdowns to:
      Release      (NOT "Release (lite)")
      x64
4. In Solution Explorer, right-click the "TrafficMonitor" project > Build.
5. Wait until the Output window says the build succeeded with 0 failed.

The result is in the folder  Bin\x64\Release
These 11 files belong together. Always keep them in the same folder:

   TrafficMonitor.exe
   OpenHardwareMonitorApi.dll
   LibreHardwareMonitorLib.dll
   BlackSharp.Core.dll
   DiskInfoToolkit.dll
   HidSharp.dll
   RAMSPDToolkit-NDD.dll
   System.Buffers.dll
   System.Memory.dll
   System.Numerics.Vectors.dll
   System.Runtime.CompilerServices.Unsafe.dll


STEP 4 - INSTALL IT
-------------------
If you already have TrafficMonitor:
   1. Exit TrafficMonitor.
   2. Make a backup copy of its folder.
   3. Copy the 11 files into that folder and replace the old ones.
      Your settings and skins stay.

If this is a fresh install:
   1. Make a new folder, for example  C:\TrafficMonitor
   2. Copy the 11 files into it.
   3. Also copy the "skins" folder into it. In the Option A download it is next
      to the exe. In the source code it is  TrafficMonitor\skins


STEP 5 - TURN ON CPU AND GPU MONITORING
---------------------------------------
1. Start TrafficMonitor.exe and accept the administrator prompt.
2. Right-click it > Options > General Settings > Hardware Monitoring.
3. Tick CPU and GPU, then click OK.
4. In the display settings, turn on the CPU/GPU usage and temperature items
   you want to see.

If TrafficMonitor offers an update later, do not install it unless you know
it supports your GPU. It would replace this version.


IF SOMETHING GOES WRONG
-----------------------
CPU temperature shows "--"
   PawnIO is missing or not running. Install it (step 2), then restart.

GPU temperature shows "--"
   Check that GPU is ticked (step 5), then update the Intel graphics driver.

"Could not load file or assembly ..."
   One of the 11 files is missing, or the files are blocked.
   Run the unblock command from step 1 on the folder that contains the exe.

Build error mentioning afxwin.h or MFC
   The MFC component is missing (step 2).

Build error mentioning /clr or mscorlib
   The C++/CLI component or the .NET 4.7.2 targeting pack is missing (step 2).

"v143 build tools cannot be found"
   Use Visual Studio 2022, or add the v143 tools in Visual Studio Installer.

A PC without Visual Studio cannot start the exe
   Install this first: https://aka.ms/vs/17/release/vc_redist.x64.exe

A value looks wrong
   Run LibreHardwareMonitor 0.9.6 as administrator and compare. TrafficMonitor
   shows its "GPU Core" load and temperature, and "Core Average" for Intel CPUs.
