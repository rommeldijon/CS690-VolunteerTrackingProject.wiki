# Deployment Guide – Volunteer Tracking App

<details> <summary>📋 <strong>Click to Expand the Deployment Page Content</strong></summary>


This page describes how to download, run, and use the Volunteer Tracking App.

---

## Requirements

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download)
- Git
- Optional: GitHub Codespaces or Visual Studio Code

---

## Clone the Repository

1. Open a terminal or Git Bash.
2. Run:

   ```bash
   git clone https://github.com/rommeldijon/CS690-VolunteerTrackingProject.git
   cd CS690-VolunteerTrackingProject/VolunteerTrackingProject/VolunteerTracking

## Run the Application

You can run the application using the .NET CLI:

`dotnet run`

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
