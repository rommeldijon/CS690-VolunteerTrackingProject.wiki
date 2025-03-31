# User Guide – Volunteer Tracking App

<details> <summary>📋 <strong>Click to Expand the User Guide Page Content</strong></summary>

## **1. Launching the App**
Once the application is running (see the [Deployment Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-Deployment-Guide)), you'll be greeted with:

📅 Welcome to the Volunteer Tracking System

Then, you'll see a prompt:

Are you a new, returning user, or would you like to exit?

Use the arrow keys and Enter to select your option.

## **2. New User Registration**

If you're a new user:

* Choose "New", then "Yes" to register.

* You’ll be prompted for:

    * Username (must be at least 6 characters, letters/numbers/spaces only)

    * Full Name (first and last)

    * Password (must contain at least 6 characters, 1 capital letter, and 1 special character)

💡 You can type exit at any time to cancel and return to the main menu.

## **3. Returning User Login**

* Enter your username and password.

* If successful, you’ll be logged in and taken to the main menu.

* Forgot your password? You’ll have the option to reset it after a failed login.

## **4. Logged-In Main Menu**

Once logged in, you’ll see the following options:

**Log a New Activity**

* Enter details like:

    * Organization

    * Date, Time (with AM/PM selector)

    * Location and Activity Type

    * Optional Note

* Time entries support shortcuts like 9, 930, or 10:00.

⚠️ If there's a time conflict with an existing activity, the app will warn you!

**View Upcoming Activities**

* See your activities in a styled table.

* Conflicting activities will be highlighted in red.

* You can select an activity to:

    * Mark as Completed

    * Edit

    * Cancel/Delete

**Edit/Cancel an Activity**

   * Choose an activity, then choose whether to edit or delete it.

   * When editing, select which field to update.

**Generate Impact Report**

   * Choose a date range.

   * Optionally filter by organization or activity type.

   * Decide whether to include notes.

   * View a full summary in table format.

**Log-Off**

* Exit your session and return to the welcome screen.

**Where Your Info Is Stored**

* Registered users: volunteers.txt

* Activities: activities.txt

* Completed activities: completed_activities.txt

💡 **Tips**

* Use exit at any prompt to cancel and return to the menu.

* Press Enter when prompted to return to menus.

* Use arrow keys and Enter for selections.

✅  **You’re all set!**

Ready to get started? Launch the app and enjoy organizing your impact!

[Read the Deployment Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-Deployment-Guide)