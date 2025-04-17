# Maintenance & System Guide – Volunteer Tracking App

This guide summarizes the maintenance, system requirements, and troubleshooting instructions for all three versions of the Volunteer Tracking App. Use this guide to reset your environment, rerun the app, or perform developer-level updates.

---

## Version Overview

| Version  | Type                  | Deployment           | Maintenance Level |
|----------|-----------------------|----------------------|--------------------|
| v1.0.0   | CLI-only (.NET req.)  | Run from source      | Minimal            |
| v2.0.0   | Executable snapshot   | Windows/macOS `.zip` | Moderate           |
| v3.0.0   | Final feature release | Cross-platform builds | ✅ Full support     |

---

## System Requirements

| Version | Platform(s)          | .NET SDK Required | Notes |
|---------|----------------------|-------------------|-------|
| v1.0.0  | Windows/macOS/Linux  | ✅ Yes             | .NET 6+ |
| v2.0.0  | Windows/macOS        | ❌ No              | Self-contained builds |
| v3.0.0  | Windows/macOS x64/ARM| ❌ No              | Final version, tested & complete |

---

## Maintenance by Version

---

### v1.0.0 – Developer CLI

**How to Run:**
`dotnet run`

**Maintenance Tasks:**

Update `Program.cs` for behavior changes

Must have .NET SDK installed

No test suite — manual validation only

Delete `volunteers.txt` and `activities.txt` to reset

**When to Use:**

For learning source structure

For hands-on CLI experimentation

### v2.0.0 – Executable Snapshot

**How to Run:**

- Extract `.zip`

- Windows: double-click .exe

- macOS: run via Terminal with ./VolunteerTracking

**Maintenance Tasks:**

- No build or code updates required

- Clear `.txt` files in app directory to reset

- Cannot add new features unless source is rebuilt

**When to Use:**

- Quick offline use

- No setup or dependencies required

### v3.0.0 – Final Release

**How to Run:**

- Same as v2.0.0 (cross-platform .zip)

**Maintenance Tasks:**

- Modular structure: partial classes and utility files

- Tests: run with `dotnet test`

- Rebuild for other platforms:

`dotnet publish -c Release -r win-x64 --self-contained true -o ./publish/win-x64`

- Clean up or backup:

   - `volunteers.txt`

   - `activities.txt`

   - `completed_activities.txt`

### Troubleshooting:

| Issue               | Solution                                                      |
|---------------------|---------------------------------------------------------------|
| macOS won't launch  | Use `chmod +x` and approve via Security & Privacy             |
| Password rejected   | Ensure it meets validation: 6+ chars, 1 capital, 1 special    |
| Overlapping times   | Check activity conflict warning during log/edit               |
| Data corruption     | Delete `.txt` files and restart fresh                         |

**When to Use:**

- Final presentation/demo

- Real-world testing scenarios

- Codebase for future contributions

## Testing (v3.0.0 Only)

`dotnet test`

**Covers:**

- Authentication

- Activity editing

- Input validation

- Menu flow

- CSV parsing

## File Overview (All Versions)

| File                       | Purpose                                                       |
|----------------------------|---------------------------------------------------------------|
| `volunteers.txt`           | Use `chmod +x` and approve via Security & Privacy             |
| `activities.txt`           | Ensure it meets validation: 6+ chars, 1 capital, 1 special    |
| `completed_activities.txt` | Check activity conflict warning during log/edit               |

All files are stored in the same folder as the executable or source.

## Recommendations

| If you want to                       | Use This Version     |
|--------------------------------------|----------------------|
| Learn by editing code                | v1.0.0               |
| Run without installing .NET          | v2.0.0 or v3.0.0     |
| Use the latest and most polished app | v3.0.0               |
| Extend with new features/tests       | v3.0.0               |

For deployment instructions, see the [Deployment Guides](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Deployment-Guides).

