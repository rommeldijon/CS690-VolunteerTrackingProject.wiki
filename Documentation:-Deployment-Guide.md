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
Option 1: Open a terminal or Git Bash.
 - Run:

   ```bash
   git clone https://github.com/rommeldijon/CS690-VolunteerTrackingProject.git
   cd CS690-VolunteerTrackingProject/VolunteerTrackingProject/VolunteerTracking

Option2: GitHub Codespaces (Recommended)

1. Go to the repository: CS690-VolunteerTrackingProject
2. Click the `<>` Code button
3. Choose `Codespaces` tab → `Create codespace on main`

## Run the Application

Once inside the `VolunteerTracking` directory: 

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
