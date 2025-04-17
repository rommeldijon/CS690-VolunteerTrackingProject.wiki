# Volunteer Tracking App – Developer Guide Index

Welcome, developers! This page links to version-specific developer guides for the Volunteer Tracking App.
Use the version that matches the codebase you are working with.

## Available Versions

## [Developer Guide v1.0.0](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Documentation:-Developer-Guide)

* Prototype version using basic console input

* Requires .NET 8 installed locally

* Not fully testable

* Fewer abstractions and no separation of prompt logic

* Good for understanding the origin of the project

## [Developer Guide v2.0.0](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Developer-Guide-%E2%80%90-Volunteer-Tracking-App-v2.0.0)

* Fully testable architecture with IPromptService abstraction

* 34 passing unit tests using xUnit

* Cross-platform support: builds native executables for Windows and macOS

* Uses Spectre.Console for user-friendly UI

* Modular file design with partial Program class

* Start/end time validation and activity conflict detection

* Ideal reference for future development and contributions

## [Developer Guide v3.0.0](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Developer-Guide-v3.0.0)

* Final release with fully modular structure and refined UX

* Centralized screen transitions using `ClearWithHeader()`

* 100% test coverage across 8 key components using xUnit

* Improved error handling (e.g., malformed CSV detection)

* Testable design using `IPromptService` abstraction

* Self-contained native builds for Windows and macOS (x64 & ARM)

* Conflict-aware activity scheduling with intelligent time checks

* Perfect reference for beginner-friendly .NET architecture

## Related Links

[Deployment Guides](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Deployment-Guides)

[User Guides](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/User-Guides)

[Releases](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/releases)

