# GiTIA

Version control for TIA Portal projects in a small team, a bit like GitHub Desktop.
Use one shared Git repository (Bitbucket or GitHub) with one folder per project. Each folder contains
the latest archive (`Project.zapNN`, stored in Git LFS) and a `lock.txt` file while someone has checked out the project.
The Git history is the project history. No dedicated server is required.

## Workflow

1. **In the morning:** select a project and choose **Check out (Sjekk ut)**. The project is locked under your name,
   and the latest version is downloaded to the downloads folder as `date_user_project.zapNN`. Open it in TIA (Retrieve).
   If you already have the latest version locally, choose **Lock (Lås)** instead.
2. **In the evening:** choose **Upload new version (Last opp ny versjon)**, select a project (or *New project… (Nytt prosjekt…)*),
   then enter what changed and who is uploading. The app connects to the running TIA instance, compiles all devices
   (and asks whether to continue if compilation fails), saves and archives the project, then uploads it. Your lock is released.
   If the TIA step fails, the app explains what went wrong and how to do it manually, and lets you select the `.zap` file yourself.
   For plants where uptime is the top priority, enable *Ask how well the change has been tested (Spør hvor godt endringen er testet)*
   under **Settings (Innstillinger)**. You will then also be asked to describe how well the change has been tested on the plant;
   this appears in a separate history column.
   With *Show comment field (Vis kommentarfelt)* enabled, you can also add an optional upload comment.

The history shows *What changed (Hva er endret)*, *Tested (Testet)*, and *Comment (Kommentar)* columns. Double-click a version
to edit its description (anyone can do this), for example, changing “NOT TESTED” to “Tested OK”, or adding a comment
about a known issue.
The Git history is never rewritten: the updated text is stored in `meldinger.txt` in the project folder. The commit message itself
contains the fields `[Tested: …] [Comment: …]` followed by the change description.

Other users' checkouts are shown in red. If you download a project that someone else has checked out, you will see a clear warning.
An abandoned checkout can be cleared with **Break lock (Bryt låsen)**.

## Setup

- Create an empty repository on Bitbucket or GitHub with Git LFS enabled (both support it). Everyone needs write access.
- On each PC:
  - [Git for Windows](https://git-scm.com), which includes Git LFS and Git Credential Manager. A sign-in window opens the first time.
  - TIA Portal **V21** with Openness, and your Windows user added to the **Siemens TIA Openness** group (sign out and back in afterward).
    The first time the app connects, TIA will ask for access; choose *Yes*.
- Start `GiTIA.exe`, then enter the repository URL and your name under **Settings (Innstillinger)**.

Settings are stored in `%APPDATA%\GiTIA\settings.xml`; the app's local copy of the repository is stored in `%LOCALAPPDATA%\GiTIA\`.

## Build

Requires the .NET SDK and TIA Portal V21 installed (the code references the Openness DLL from that installation).

```
dotnet build GiTIA.sln
dotnet test tests/GiTIA.Core.Tests
```

Share `src/GiTIA/bin/Release/net48/GiTIA.exe` with your colleagues (build it with `dotnet build GiTIA.sln -c Release`).
The EXE is a single file with no other DLLs; Siemens DLLs are loaded from the TIA installation.

## Limitations

- TIA Portal V21 only. Supporting another version requires changing the `Siemens.Engineering.Base` reference and the registry key in `Tia.cs`, then rebuilding the app.
- Archives are large. Every upload is stored in Git LFS, so keep an eye on your Bitbucket/GitHub storage quota.
