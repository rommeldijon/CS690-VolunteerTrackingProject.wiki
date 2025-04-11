Welcome to the Volunteer Tracking App, a cross-platform console application for logging and managing volunteer hours.
This guide is designed to help users install, run, and navigate the app with ease on both Windows and macOS.

## Installation

###  For Windows

1. Download `VolunteerTracking-v2.0.0-win.zip` from the [Releases Page](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases)

    Or you can directly download it from this page by clicking this link: [Volunteer Tracking  App v2.0.0 (for windows)](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/untagged-cade4690e31ab2c03613/VolunteerTracking-v2.0.0-win.zip)

2. Extract the .zip file

3. Double-click VolunteerTracking.exe

   Or run from terminal:

     `VolunteerTracking.exe`

### For macOS (Intel or M1/M2)

1. Download the right version for you from [Releases Page](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases):

   Or you can directly download your version from this page by clicking the link below:

    * [VolunteerTracking-v2.0.0-mac.zip (Intel)](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/untagged-cade4690e31ab2c03613/VolunteerTracking-v2.0.0-mac.zip)

    * [VolunteerTracking-v2.0.0-mac-arm.zip (Apple Silicon)](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases/download/untagged-cade4690e31ab2c03613/VolunteerTracking-v2.0.0-mac-arm.zip)

2. Open Terminal and navigate to the folder:
 
     `cd ~/Downloads/VolunteerTracking-v2.0.0-mac` (or `mac-arm`)

     `chmod +x VolunteerTracking`

     `./VolunteerTracking`

**Note:** macOS may block unknown apps. Go to System Preferences > Security & Privacy > Allow Anyway if prompted.

### A. User Roles and Login Flow

**New User**

* Choose "New" when prompted

* Register with:

   * Full name

   * Unique username

   * Password (must be at least 6 characters, contain one uppercase letter and one special character)

**Returning User**

* Choose "Returning"

* Enter your registered username and password

**Forgot Password?**

* If you enter the wrong password, you’ll be prompted to reset it

* New password must meet security requirements

### B. Logging an Activity

To log a new volunteer activity:

1. Choose "Log a New Activity" after logging in

2. Enter:

   * Organization name

   * Address and location (optional if same as org address)

   * Date (format: MM/DD/YYYY)

   * Start and end time (12-hour format)

   * Activity type

   * Optional note

**Time Validation**

* The app checks that start time is earlier than end time

* If invalid, it will ask you to re-enter both times

**Conflict Detection**

* The app compares your new activity against existing ones

* If there’s an overlap, you’ll see a warning and can choose to proceed or cancel

### C. Viewing and Editing Activities

* View Upcoming Activities

   * See all your upcoming events sorted by date and time

   * Conflicts are highlighted in red

* Edit or Cancel Activities

  Select an activity to:

    * Edit any field: time, date, type, notes, etc.

    * Cancel/delete the entry

**Time edits also enforce validation (start must be before end)**

### D. Generate Impact Report

From the menu, choose "Generate Impact Report":

 * Filter by:

    * Date range

    * Organization

    * Activity type

 * Optionally include notes

 * View results in a formatted table




