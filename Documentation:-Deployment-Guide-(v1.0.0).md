# Deployment Guide – Volunteer Tracking App v1.0.0

<details> <summary>📋 <strong>Click to Expand the Deployment Page Content</strong></summary>

# For Windows (See macOS after Windows Guide below)

This page describes how to download, run, and use the Volunteer Tracking App.

Requirements: 

* A Windows 10 or 11 computer

* .NET is not required (self-contained app)

* Internet connection for downloading the app

* Download link from the GitHub [Releases](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases) page

## Step 1: Download the App

1. Visit the [Releases](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases) section of the repository.

2. Under the latest release (e.g., v1.0.0), look for the file:

`VolunteerTrackingProject_v1.0.0.zip`

3. Click to download the `.zip` file to your computer or click the link below to download the file directly from this page:

[VolunteerTrackingProject_v1.0.0.zip](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/v1.0.0/VolunteerTrackingProject_v1.0.0.zip)

## Step 2: Extract the Files

1. Locate the .zip file in your Downloads folder.

2. Open the folder named `publish`.

3. Click on VolunteerTracking (Type: `Application`) then click/choose

      `Extract All...`

4.  A new screen will show, go ahead open the folder named `publish` again. 

5.  Click on VolunteerTracking (Type: `Application`) then

    wait for the app to show on your screen (it might take a while).

- (For some users, there might be 'Warning Protection' message that will show on your screen. You may choose to continue to run the app.)

The "Welcome" Screen will look similar to this:

=== Welcome to the Volunteer Tracking System ===

Are you new, returning user, or would you like to exit?

 New
 
 Returning

 Exit

NOTE: The app runs in a console window. Use the arrow keys and follow prompts to interact with the app.


## Need Help?

* Reach out via Issues tab on GitHub.
* Refer to the [User Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-User-Guide) for how to use the app.

# For macOs

This section explains how to download and run the Volunteer Tracking App on a Mac using the prebuilt .zip release.

Requirements:

* macOS 11.0 (Big Sur) or later

* No need to install .NET (app is self-contained)

* Internet connection for downloading the app

* Download link from the GitHub [Releases](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases) page

## Step 1: Download the App

1. Go to the [Releases](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases) page.

2. Find the latest release tagged v1.0.0-macos.

3. Click to download the file or click the link below to download the file directly from this page:

 [Volunteer.Tracking.App.v1.0.0-osx.zip](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/v1.0.0-macos/Volunteer.Tracking.App.v1.0.0-osx.zip)

## Step 2: Unzip the App

Locate the `Volunteer.Tracking.App.v1.0.0-osx.zip` file in your Downloads folder.

Double-click to unzip it. A folder named publish will appear.

## Run the App

1. Open the Terminal.

2. Navigate into the publish folder:

  `cd ~/Downloads/publish`

3. Make the app executable:

  `chmod +x VolunteerTracking`

4. Run the app:

  `./VolunteerTracking`


The "Welcome" Screen will look similar to this:

=== Welcome to the Volunteer Tracking System ===

Are you new, returning user, or would you like to exit?

 New
 
 Returning

 Exit

NOTE: The app runs in a console window. Use the arrow keys and follow prompts to interact with the app.

### Tips
* If you get a "permission denied" error, double-check you used `chmod +x`.

* If you see “app can’t be opened because Apple cannot check it for malicious software”, go to System Preferences > Security & Privacy and allow the app manually.

## Need Help?

* Reach out via Issues tab on GitHub.
* Refer to the [User Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-Deployment-Guide-(v1.0.0)) for how to use the app.
