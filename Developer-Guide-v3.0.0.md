# Developer Guide (v3.0.0)

Welcome to the **Developer Guide for Volunteer Tracking App v3.0.0**. This version represents the final release of a console-based volunteer management system, developed in C# with .NET 8 and Spectre.Console.

---

## Project Structure

| File                        | Purpose |
|-----------------------------|---------|
| `Program.cs`               | Entry point; starts the menu system |
| `MainMenuHandler.cs`       | Routes login/register logic using `IPromptService` |
| `MenuHandler.cs`           | Handles user flow for login, password reset, etc. |
| `MainMenu.cs`              | Displays the main menu for logged-in users |
| `ActivityLogger.cs`        | Logs a new volunteer activity |
| `ActivityViewer.cs`        | Displays upcoming activities in a styled table |
| `ActivityManager.cs`       | Edits or cancels existing activities |
| `ActivityEditor.cs`        | Isolated logic for modifying activity fields |
| `Authentication.cs`        | Login and password reset logic |
| `Registration.cs`          | New user registration logic |
| `SpectrePromptService.cs`  | Real input/output handler via Spectre.Console |
| `Utils.cs`                 | Reusable helpers for input validation, sorting, time formatting |
| `Validator.cs`             | Password and username validation rules |
| `Models/Volunteer.cs`      | Data model for registered users |
| `Models/Activity.cs`       | Data model for volunteer activities |
| `Tests/*.cs`               | xUnit test files for all major modules |

---

## Testing the App

The project uses **xUnit** and mocking techniques for unit testing.

### Run all tests:


`dotnet test`


## Notable test files:

- `ActivityTests.cs` — serialization/parsing

- `MenuHandlerTests.cs` — full login + reset flow

- `AuthenticationTests.cs` — password reset with mock prompts

- `ValidatorTests.cs` — password/username rules

- `UtilsTests.cs` — date/time parsing and formatting

- `ActivityEditorTests.cs` — mock editing fields

## Configuration

All user and activity data is stored in CSV-formatted text files:

`volunteers.txt`

`activities.txt`

`completed_activities.txt`

These can be reset (manually deleted) during testing or demo scenarios.

**Design Notes**

- `IPromptService` abstracts all user I/O → helps testability

- `Spectre.Console` enhances CLI menus with color and selection

- Activity time conflict detection uses a robust overlap check

- Passwords are stored securely via `SHA256` hashing

## Build & Publish 

Build self-contained apps:

`dotnet publish -c Release -r win-x64 --self-contained true -o ./publish/win-x64`

`dotnet publish -c Release -r osx-arm64 --self-contained true -o ./publish/osx-arm64`

## Contribution Guidelines##

This is a student-focused educational project. For future contributions:

- Maintain modular design via partial classes and utility files

- Preserve Spectre.Console styling and formatting consistency

- All new features must include unit tests
