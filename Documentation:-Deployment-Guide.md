# Deployment Guide – Volunteer Tracking App

<details> <summary>📋 <strong>Click to Expand the Deployment Page Content</strong></summary>


This page describes how to download, run, and use the Volunteer Tracking App.

---

## Requirements

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download)
- Git
- Git Bash (Windows only)
- A Code Editor (e.g. Visual Studio Code)
- OR GitHub Codespaces enabled in your GitHub Account
---

## Clone the Repository
Option 1: Open a terminal or Git Bash. (Click here to download [Git Bash)](https://git-scm.com/)
 - Run:

   ```bash
   git clone https://github.com/rommeldijon/CS690-VolunteerTrackingProject.git
   cd CS690-VolunteerTrackingProject/VolunteerTrackingProject/VolunteerTracking

Option 2: GitHub Codespaces 

1. Go to the repository: CS690-VolunteerTrackingProject or open this URL in your browser:  `https://github.com/rommeldijon/CS690-VolunteerTrackingProject`
2. Click the `<>` Code button
3. Choose `Codespaces` tab
  * You will see two tabs:
     * `local`
     * `codespaces` - choose this one
4. Click the plus sign '+' and choose 'Create codespaces on `main`
     * It may take a while for GitHub to spin up a full environment in your browser.
     * You can always refresh and try it again.
5. Run the App Inside Codespaces

## Run the Application

Once inside the `VolunteerTracking` directory: 

(If not there yet, run `cd VolunteerTrackingProject/VolunteerTracking` to get to the right directory)

Run the app by

`dotnet run`

This will compile and launch the console-based volunteer tracking system.

You should see the welcome screen in your terminal:

📅 Welcome to the Volunteer Tracking System

## Notes

* The app runs in the terminal/console.
* Files like `volunteers.txt` and `activities.txt` will be generated automatically in the same directory.
* Use arrow keys to navigate menus, and press `Enter` to select.

## Resetting Data (Optional)

To start fresh, you can delete the following files:

`rm volunteers.txt activities.txt completed_activities.txt`

## Need Help?

* Reach out via Issues tab on GitHub.
* Refer to the [User Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-User-Guide) for how to use the app.
