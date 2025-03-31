# Developer Guide – Volunteer Tracking App

<details> <summary>📋 <strong>Click to Expand the Developer Page Content</strong></summary>

Welcome, developer! This guide helps you understand how to set up, contribute to, and extend the Volunteer Tracking System.

---

## Project Setup

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download)
- Git
- A code editor (Visual Studio Code or GitHub Codespaces recommended)

### Clone the Repository

`git clone https://github.com/rommeldijon/CS690-VolunteerTrackingProject.git
cd CS690-VolunteerTrackingProject/VolunteerTrackingProject/VolunteerTracking`



### Run the App

`dotnet run`

### Project Structure

VolunteerTracking/

│

├── Program.cs               # Entry point (split using partial class)

├── ActivityLogger.cs        # Logging new volunteer activities

├── ActivityManager.cs       # Edit / Cancel activity

├── ActivityViewer.cs        # View upcoming activities

├── Authentication.cs        # Login & password handling

├── MainMenu.cs              # Post-login menu options

├── MenuHandler.cs           # Handles logic of user actions

├── Registration.cs          # New user registration

├── ReportGenerator.cs       # Generate impact reports

├── Utils.cs                 # Shared helper methods

├── Validator.cs             # Password and username validation

├── Models/

│   ├── Volunteer.cs         # Volunteer model with CSV parsing and hashing

│   └── Activity.cs          # Activity model with CSV conversion

│

├── volunteers.txt           # Stores registered user data

├── activities.txt           # Stores logged activities

├── completed_activities.txt # Stores completed activity IDs or markers

├── VolunteerTracking.Tests/       # Test project for unit testing

│

├── VolunteerTests.cs

├── ActivityTests.cs

└── UtilsTests.cs


### Branching Workflow

To keep things organized, follow this workflow:

1. Start from main

   `git checkout main`

   `git pull`

2. Create a feature branch

   `git checkout -b feature-<your-feature-name>`

3. Make changes, commit, push

   `git add .`

   `git commit -m "Add: Your short feature description"`

   `git push origin feature-<your-feature-name>`

4. Create **Pull Request**on GitHub.

## Adding a New Feature (Example: Add Email to Registration)

1. Create a new branch:

   `git checkout main`

   `git checkout -b feature-add-email`

2. Modify `Registration.cs` and `Volunteer.cs` to include email.

3. Add any input validation in `Validator.cs`.

4. Test using dotnet run.

5. Push and open a Pull Request.

## **Testing**

1. This is a console app, so testing is mostly manual.

2. Run `dotnet run` and walk through the UI.

3. Future: Unit testing support via xUnit can be added.

## **Contribution Tips**

* Keep methods focused and readable.

* Reuse utility methods from `Utils.cs`.

* Keep UI logic separate from business logic when possible.

* Use `AnsiConsole.MarkupLine` for colored and styled output.

## **Reset the App Data (optional)**

`rm volunteers.txt activities.txt completed_activities.txt`

Related Documents



[Deployment Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-Deployment-Guide)


[User Guide](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-User-Guide)

