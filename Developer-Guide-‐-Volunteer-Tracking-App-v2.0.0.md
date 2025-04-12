# Developer Guide - Volunteer Tracking App v2.0.0

Welcome, developer! This guide will help you understand the internal structure of the Volunteer Tracking App v2.0.0, how to build and test it, and how to contribute or extend the codebase.

## Project Structure

VolunteerTrackingProject/

├── VolunteerTracking/            # Main application

│   ├── ActivityLogger.cs     
    
│   ├── ActivityManager.cs

│   ├── ActivityViewer.cs

│   ├── ActivityEditor.cs

│   ├── Authentication.cs

│   ├── MainMenu.cs

│   ├── MainMenuHandler.cs

│   ├── MenuHandler.cs

│   ├── Program.cs

│   ├── Registration.cs

│   ├── ReportGenerator.cs

│   ├── Utils.cs

│   ├── Validator.cs

│   ├── IPromptService.cs         # Mockable input interface

│   ├── SpectrePromptService.cs   # Console implementation

│   ├── Models/

│      ├── Volunteer.cs

│      └── Activity.cs

│

│   ├── volunteers.txt # Stores registered user data

│   ├── activities.txt # Stores logged activities

│   ├── completed_activities.txt # Stores completed activity IDs or markers

│

├── VolunteerTracking.Tests/      # xUnit test project

│   ├── ActivityEditorTests.cs

│   ├── ActivityTests.cs

│   ├── AuthenticationTests.cs

│   ├── MenuHandlerTests.cs

│   ├── UnitTest1.cs

│   ├── UtilsTests.cs

│   ├── ValidatorTests.cs

│   └── VolunteerTests.cs

## Key Features in v2.0.0

* Full unit test coverage (34 tests)

* Cross-platform builds: Windows & macOS

* Testable input architecture via IPromptService

* Start time vs end time validation

* Modular files with partial Program class

* Local file storage (.txt) for volunteers and activities

## Testing & Mocking

**Testing Framework**

* Uses xUnit

* Run with: `dotnet test`

## Mocking User Input

* All user prompts are abstracted behind the IPromptService interface.

* This makes core features like login, editing, and password reset testable.

* Example:

  `var mockPrompt = new MockPromptService(new[] { "Note", "Updated Note" });`

  `ActivityEditor.Edit(ref activity, mockPrompt);`

## Running the App

**From Source (Developer Mode)**

`cd VolunteerTracking`

`dotnet run`

## Building Executables

`dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true`

See full deployment instructions [here.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Deployment-Guides)

## Customizing the App

Want to ....

* Add or change activity fields | Modify: `Activity.cs`, `LogNewActivity()`

* Add a new menu item | Modify: `MenuHandler.cs` or `Program.cs`

* Change validation rules | Modify: `Validator.cs`, `Utils.cs`

* Redesign prompts or menus | Modify: SpectrePromptService.cs

## Coding Conventions

* C# 10 / .NET 8

* PascalCase for method names

* camelCase for variables

* `Program.cs` uses a partial class split across files

* `PromptForInput()`, `AskUsername()` are used for testable input

## Version History

Version | Highlights

v1.0.0  | CLI-based, required .NET to be installed

v2.0.0  | Testable, cross-platform, self-contained

## Contributing

1. Fork this repository

2. Clone your fork

3. Use a feature branch (git checkout -b new-feature)

4. Run tests: dotnet test

5. Submit a pull request

## Resources

[Deployment Guides](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Deployment-Guides)

[User Guides](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/User-Guides)

[Releases Page](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases)

