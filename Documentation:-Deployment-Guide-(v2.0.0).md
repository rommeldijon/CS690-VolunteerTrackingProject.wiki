# Deployment Guide - Volunteer Tracking App - v2.0.0

Welcome to the v2.0.0 release of the Volunteer Tracking System! This guide explains how to set up and run the app on Windows and macOS(Intel and Apple Silicon) without requiring .NET runtime installations.

# System Requirements

<html>
<body>
<!--StartFragment-->
Platform    |    Architecture    |    File

Windows     |       x64          | `VolunteerTracking-v2.0.0-win.zip`

macOS       |     Intel (x64)    | `VolunteerTracking-v2.0.0-mac.zip`

macOS       |     M1/M2 (ARM)    | `VolunteerTracking-v2.0.0-mac-arm.zip`

# Windows Setup (See macOS after Windows Guide Below)

## 1. Download and extract:

* Visit the [Releases](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases) section of the repository.

* Get the file: `VolunteerTracking-v2.0.0-win.zip` or click the link to download the file directly from this page:
[VolunteerTracking-v2.0.0-win.zip](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/untagged-cade4690e31ab2c03613/VolunteerTracking-v2.0.0-win.zip)

* Extract it to any folder.

## 2. Run the App

Double-click on `VolunteerTracking.exe`, 

Or run from terminal:

`.\VolunteerTracking.exe`

Wait for the app to show on your screen (it might take a while).

### The screen or terminal will look similar to this: 

![VolunteerApp_InitialScreen](https://github.com/user-attachments/assets/8d6694af-e47a-4d4d-9c94-2ae5b02f6225)



# macOS Setup (Intel or Apple Silicon)

## 1. Download

* Visit the [Releases](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases) section of the repository.

* Download the Correct Zip`:

  * `VolunteerTracking-v2.0.0-mac.zip (Intel/x64)` or download it from this page by clicking this link: [VolunteerTracking-v2.0.0-mac.zip](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/untagged-cade4690e31ab2c03613/VolunteerTracking-v2.0.0-mac.zip)

  * `VolunteerTracking-v2.0.0-mac-arm.zip (Apple M1/M2)` or download it from this page by clicking this link: [VolunteerTracking-v2.0.0-mac-arm.zip](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/untagged-cade4690e31ab2c03613/VolunteerTracking-v2.0.0-mac-arm.zip)

## 2. Make the File Executable

In Terminal, navigate to the extracted folder:

* `cd ~/Downloads/VolunteerTracking-v2.0.0-mac`  (or `mac-arm`)

* `chmod +x VolunteerTracking`

## 3. Run the App

* `./VolunteerTracking`
Wait for the app to show on your screen (it might take a while).

### The screen or terminal will look similar to this: 

![VolunteerApp_InitialScreen](https://github.com/user-attachments/assets/8d6694af-e47a-4d4d-9c94-2ae5b02f6225)


### macOS may warn you about unsigned binaries. If so:

* Go to System Preferences > Security & Privacy

* Click "Allow Anyway" for `VolunteerTracking`

* Then re-run the app from terminal





