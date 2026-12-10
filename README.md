# AcadFlaUI.Automation

C# + FlaUI framework for AutoCAD desktop automation using thin screen objects and command-driven workflows.

## Prerequisites

- Windows with AutoCAD installed
- [.NET SDK](https://dotnet.microsoft.com/download) (this repo targets `net10.0`)
- Optional: [FlaUInspect](https://github.com/FlaUI/FlaUInspect) to capture control names for new screen objects

## Configure AutoCAD path

1. Copy `tests/Acad.Automation.Tests/config/appsettings.local.json.example` to `appsettings.local.json` in the same folder.
2. Set `AutoCAD:ExePath` to your `acad.exe`.

Or set environment variable `ACAD_AUTO_AutoCAD__ExePath` (double underscore for nested keys).

## Build

```powershell
dotnet build AcadFlaUI.Automation.slnx
```

## Run smoke test

Launches AutoCAD once per test run, runs `NEW` + `LINE`, saves a screenshot on failure under `artifacts/`.

```powershell
dotnet test tests/Acad.Automation.Tests/Acad.Automation.Tests.csproj --filter "Category=Smoke"
```

## Project layout

| Project | Purpose |
|---------|---------|
| `Acad.Automation.Core` | Session, FlaUI root, command input, waits, config |
| `Acad.Automation.Screens` | Thin screen objects (`MainWindowScreen`, `DrawingSurface`) |
| `Acad.Automation.Workflows` | Multi-step flows composed from screens |
| `Acad.Automation.Tests` | NUnit tests and fixtures |

## Documentation

See **[docs/AUTOMATION_GUIDE.md](docs/AUTOMATION_GUIDE.md)** for the full flow (open → draw → save → quit), command entry (`RunCommand` vs `AnswerPrompt`), configuration, and troubleshooting.

## Extend

1. Capture a dialog in FlaUInspect → add `Screens/Dialogs/YourDialog.cs`.
2. Compose a workflow in `Acad.Automation.Workflows`.
3. Prefer `RunCommand` / `CommandInput` for drawing operations; use UI only when required.