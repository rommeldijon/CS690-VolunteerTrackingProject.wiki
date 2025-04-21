## Deployment Guide: Volunteer Tracking App v3.0.0

Welcome to the final deployment instructions for the Volunteer Tracking App, version 3.0.0. This guide covers how to download, install, and run the application on both Windows and macOS (Intel & ARM/M1/M2), as well as how to run automated tests.

**What's Included in Version 3.0.0?**

- Self-contained builds for Windows and macOS (no .NET installation required)

- Polished Spectre.Console interface

- Data stored in local text files (volunteers.txt, activities.txt)

- Secure password hashing and reset workflow

- Full CRUD for volunteer activities

- Built-in unit testing with xUnit

**System Requirements**

Platform | Min OS Version | Architecture 

- Windows | Windows 10 or later | x64

- macOS (Intel) | macOS Monterey or later | x64

- macOS (Apple Silicon) | macOS Monterey or later | x64

(.NET is not required for all three platforms)

**Download the Application**

Visit the [Releases page](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/tag/v3.0.0) and download the correct file:

Platform | File

- Windows x64 | `VolunteerTracking-win-x64.zip`

- macOS x64 | `VolunteerTracking-osx-x64.zip`

- macOS x64 | `VolunteerTracking-osx-arm64.zip`

**Installation & Execution Instructions**

**Windows Instructions**

- Download VolunteerTracking-win-x64.zip.

- Right-click → Extract All to unpack the folder.

- Double-click `VolunteerTracking.exe` or `VolunteerTracking (type: Application)` to run the application.

(**Note:** If Windows Defender SmartScreen blocks the app, click More info > Run anyway.)

The UI will look similar to this:

![VolunteerApp_InitialScreen](https://github.com/user-attachments/assets/2a7f3e4a-c7b1-4c75-8034-84f8d64bc681)

**macOS Instructions**

macOS may block unsigned apps. Follow steps below to allow execution.

**Setup**

1. Download either:

- `VolunteerTracking-osx-x64.zip` (Intel Macs)

- `VolunteerTracking-osx-arm64.zip` (Apple Silicon)

2. Double-click to extract the folder.

3. Open Terminal and navigate to the folder:

`cd ~/Downloads/VolunteerTracking-osx-arm64`   (or `osx-x64`)

4. Make the binary executable:

`chmod +x VolunteerTracking`

5. Run the app:

`./VolunteerTracking`

**Allow Execution If Blocked**

If you see `"VolunteerTracking" cannot be opened because the developer cannot be verified`:

1. Open System Preferences > Security & Privacy.

2. Click "Allow Anyway".

3. Re-run the app from Terminal with `./VolunteerTracking`.

The UI will look similar to this:

![VolunteerApp_InitialScreen](https://github.com/user-attachments/assets/b7a7efc4-a19b-43d1-97fb-844429bd1a41)

**App Data Location**

File | Description

`volunteers.txt` | Stores user registration info

`activities.txt` | Logs all scheduled activities

`completed_activities.txt` | Tracks completed logs

**See Also**

- [User Guides](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/User-Guides)

- [Deployment Guides](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Deployment-Guides)


