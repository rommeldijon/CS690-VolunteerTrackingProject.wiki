# Volunteer Tracking App - User Guide (v3.0.0)

Welcome to the **User Guide for the Volunteer Tracking App**! This version (v3.0.0) is the final release of a simple but powerful command-line tool that helps volunteers log, view, and manage their service activities.


## Getting Started

1. **Download the app** for your operating system from the [Releases page](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/tag/v3.0.0)
2. **Extract the `.zip` file**
3. **Run the app**:
   - Windows: double-click `VolunteerTracking.exe`
   - macOS: run `./VolunteerTracking` in Terminal (see [Deployment Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Deployment-Guides))


## Register or Log In

When you start the app, you’ll be asked:

Are you a new, returning user, or would you like to exit?

- Choose **New** to register:
  - Enter a username (6+ characters, no special characters)
  - Enter your full name (first and last)
  - Choose a password (must include a capital letter and special character)

- Choose **Returning** to log in:
  - If you forget your password, the app will walk you through resetting it

## Main Menu Options

Once logged in, you’ll see this menu:

What would you like to do? 

`> `Log a New Activity 

`> `View Upcoming Activities
 
`> `Edit/Cancel an Activity
 
`> `Generate an Impact Report 

`> `Log-Off


## Use your **arrow keys** and **Enter** to navigate.

### Log a New Activity

You’ll be asked to provide:
- Organization name and address
- Location (optional, if different from address)
- Date (MM/DD/YYYY)
- Start and End time (you can enter 9 or 930; AM/PM will be selected)
- Activity type (e.g., tutoring, cleanup)
- Optional note

If the time overlaps with an existing activity, the system will **warn you**.

---

### View Upcoming Activities

Displays your future activities in a color-coded table. Conflicting times will be marked in **red**.

You can:
- View details
- Mark activity as **Completed**
- Edit or delete it

---

### Edit / Cancel Activity

- Choose an activity by its date and time
- Pick a field to edit (date, time, type, location, note)
- Or choose to delete the entry entirely

---

### Generate Impact Report

Summarizes your total logged activities:
- Number of sessions
- Total volunteer hours
- Breakdown by activity type

Great for printing or sharing with your volunteer coordinator!

---

### Log-Off

Returns you to the welcome screen or exits the app.

---

## Where Your Data Is Saved

The app uses 3 files in its folder:
- `volunteers.txt` — your login info
- `activities.txt` — all scheduled activities
- `completed_activities.txt` — list of completed activity IDs

To start fresh, delete these files manually.

---

## Tips & Shortcuts

- Type `exit` at any prompt to cancel and return to the main menu
- Enter `930` or `1130` for fast time entry (e.g., 9:30 or 11:30)
- Use arrow keys + Enter to select menu options
- Passwords are hashed for your security — not stored in plain text

