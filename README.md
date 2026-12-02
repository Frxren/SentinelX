# SENTINEL X

Windows endpoint security application (WPF / .NET 10 LTS, MVVM). **Phase 3: real-time detection, behaviour monitoring and incidents.**

> SENTINEL X **detects and reports. It does not block, quarantine, delete or terminate anything**, in real time or on demand.
> Its rule set is small: it is not a replacement for your antivirus. Keep Malwarebytes or Microsoft Defender enabled. SENTINEL X never changes them.
> What works today and what does not: [docs/PHASE3_REPORT.md](docs/PHASE3_REPORT.md). How detection works: [docs/DETECTION_ENGINE.md](docs/DETECTION_ENGINE.md).

## What it does

- **Real-time file scanning** of folders you choose (default: Downloads and Desktop). New or changed files are scanned once they stop changing. Any time monitoring was not running, or events were lost, is shown as a *gap* and followed by a catch-up scan.
- **Process behaviour monitoring:** process starts with parent and command line, checked against explainable behaviour rules. Example: Office starting PowerShell.
- **Persistence monitoring:** Run keys, Startup folders, services, scheduled tasks, Winlogon and IFEO are compared with a baseline.
- **Incidents:** alerts about the same file are grouped with its activity, the processes it started and their ancestry, as a timeline and a process tree.
- **On-demand scans** (quick / folders / files) with YARA, a hash list, signature checks and explainable verdicts.
- **Risk classes:** *Suspicious*, *Likely malicious* and *Confirmed malware*. Confirmed requires an exact known-bad hash or a high-confidence malware signature. Being unsigned, packed or high-entropy is never enough on its own.
- **Signed rule packages** (ECDSA P-256), installed atomically with rollback. SENTINEL X keeps working offline on the last verified package.
- Windows security status, live activity, processes, network and performance views, as in Phases 1–2.

## Requirements

- Windows 10/11 x64
- .NET SDK 10.0.404 or a later 10.0.x feature band (pinned in `global.json`)
- Microsoft Visual C++ 2015–2022 x64 redistributable (needed by the YARA engine)
- No administrator rights are needed

## Build, test, run

```powershell
dotnet build SentinelX.sln
dotnet test SentinelX.sln
dotnet run --project src/SentinelX.App
```

The executable is `src\SentinelX.App\bin\Debug\net10.0-windows\SentinelX.exe`. If the repository path is very long, set a short build folder first: `$env:SENTINELX_BUILD_ROOT = "C:\b\sx"`.

## Verify an installation

1. `dotnet test SentinelX.sln`: all tests should pass (222 at the end of Phase 3).
2. `powershell -ExecutionPolicy Bypass -File tools\ui-smoke.ps1 -Iterations 3`: starts the real app 3 times against a throw-away data folder, opens every page through UI Automation, and checks the log. It should end with `UI SMOKE: PASSED`.
3. In the app, open **Overview**. Under *Protection*, real-time file scanning, process behaviour and persistence monitoring should read *Running*, and *Detection rules* should read *Verified* with the version.
4. Real-time check with a harmless file: in a watched folder (for example Downloads), create a text file named `test.pdf.exe`, for example with `Set-Content "$env:USERPROFILE\Downloads\test.pdf.exe" "harmless"`. Within a few seconds the Incidents page shows a *Suspicious*, low-confidence incident (misleading double extension) with "SENTINEL X took no action". Delete the file yourself afterwards.
5. Optional sustained and crash-recovery test (about 17 minutes; isolated data folder): `powershell -ExecutionPolicy Bypass -File tools\sustained-test.ps1`.
6. Optional benchmark: `dotnet run --project tools/SentinelX.Bench -c Release -- --out docs\benchmarks\my-run.md`. It reads System32, the .NET runtime folder and your quick-scan locations, and modifies nothing.

## Layout

```
src/SentinelX.Core         Models, interfaces, event journal, settings, assessment rules, JSON logger
src/SentinelX.Data         SQLite schema (v3) + repositories
src/SentinelX.Inspection   Hashing, PE parsing, Authenticode/catalog signatures, Mark-of-the-Web, version info
src/SentinelX.Scanning     Scan engine, signed rule packages (Rules/), combiner, real-time scanner,
                           behaviour/persistence monitors, incident correlator
src/SentinelX.Monitoring   Security status, processes (+ command lines), folders, persistence snapshot, TCP, performance
src/SentinelX.App          WPF shell, view models, views, tray notifications, composition root
tests/SentinelX.Tests      Unit + OS integration tests (inspection, scanning, rules, calibration, real-time, behaviour, data)
tests/SentinelX.App.Tests  Startup, view-model, protection end-to-end and off-screen UI render tests
tools/                     ui-smoke.ps1, sustained-test.ps1, SentinelX.Bench, SentinelX.RuleTool (sign/verify rule packages)
```

## Runtime data

`%LOCALAPPDATA%\SentinelX\` (or the folder in `SENTINELX_DATA_ROOT`) holds `data\sentinelx.db`, `logs\*.jsonl`, `settings.json`, `session.lock` and `rules\` (installed rule packages).
The rule package shipped with the app is in `Rules\` next to the executable, and is the fallback if no installed package verifies.
SENTINEL X makes no network requests and never uploads file contents.
