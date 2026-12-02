# Windows Lock-Screen Image Rotation

Show a library of approved images on the Windows lock screen of managed endpoints and switch to a new one every two hours. No user interaction, and no recurring job in your management tool: once installed, a local Scheduled Task handles the rotation.

# Why this exists

Built-in lock-screen policies (Group Policy's *Force a specific default lock screen image*, Intune device restrictions) set **one static image**. This project keeps an image library on each endpoint and rotates through it, while still using the `PersonalizationCSP` registry values that Windows reads for an enforced lock-screen image.

# Features

- Rotates every two hours on the even hour (12 fixed daily triggers).
- Never shows the same image twice in a row.
- Catches up after downtime: if an endpoint was off, the task runs once when it comes back.
- Images and rotation are separate: swap the image set as often as you like without touching the Scheduled Task.
- Safe to rerun: Install skips endpoints that already have a healthy, current deployment and rebuilds anything that isn't. `-Force` rebuilds regardless.
- Step-by-step logging with a 5 MB rollover, so failures point to the exact step.
- Clean removal with `-Action Remove`.
- No credentials required.

# Requirements

| Requirement | Notes |
|---|---|
| Windows 10 or 11 | **Enterprise or Education** is the documented target for `PersonalizationCSP`. Pro generally works, but not always. |
| Windows PowerShell 5.1 | Built into Windows 10/11. |
| A deployment tool | Anything that can copy files to endpoints and run PowerShell as **SYSTEM**: an RMM platform, Group Policy, Intune, Configuration Manager, etc. |
| Images | `.jpg`, `.jpeg`, `.png`, `.bmp` or `.gif`. JPG recommended. |

> **Reference deployment:** built and tested with **NinjaOne** (File Transfer + scripts run as SYSTEM). Group Policy and Intune options are described in the runbook as adaptations; validate them on a test group first.

# Repository layout

```
.
├── README.md
├── CHANGELOG.md
├── LICENSE
├── docs/
│   └── RUNBOOK.md                     # Deployment, validation, troubleshooting
└── scripts/
    ├── LockscreenMaster.ps1           # Install / Rotate / Remove
    ├── Clear-LockscreenSlideshow.ps1  # Delete images before pushing a new set
    └── Refresh-LockscreenImages.ps1   # Apply a new image set immediately
```

# Quick start

1. **Copy your images** to `C:\ProgramData\Lockscreen\Slideshow` on the endpoint (loose files, or a ZIP your tool extracts on arrival).
2. **Run** `LockscreenMaster.ps1` as SYSTEM. The default action is `Install`, so no parameters are needed.
3. **Check** that the output ends with `DEPLOYMENT SUCCESSFUL`, then press `Win + L`.

Full procedures, including replacing images, forcing a rotation and removal, are in [docs/RUNBOOK.md](docs/RUNBOOK.md). Each script has built-in help:

```powershell
Get-Help .\scripts\LockscreenMaster.ps1 -Full
```

# How it works

`LockscreenMaster.ps1` (Install):

1. Skips the endpoint if the task, permanent script version and images are all healthy (unless `-Force`).
2. Cleans the image folder (flattens subfolders, deletes leftover ZIPs) and verifies images exist.
3. Runs a first rotation so a new image shows immediately.
4. Copies itself to a permanent path. The task runs this copy, not the deployment tool's temporary one.
5. Creates the Scheduled Task (disabled), verifies it, then enables it.
6. Runs a final check and logs the next run time.

Each rotation (`-Action Rotate`) picks a random image other than the current one, writes and verifies the `PersonalizationCSP` registry values, and resets permissions on Windows' `SystemData` folder so the new image is picked up.

# Configuration

Defaults live in the `param` block and configuration section at the top of `LockscreenMaster.ps1`:

| Setting | Default | Purpose |
|---|---|---|
| `$ImageFolder` | `C:\ProgramData\Lockscreen\Slideshow` | Image library. |
| `$ScriptFolder` / `$ScriptPath` | `C:\ProgramData\Lockscreen\LockscreenMasterScript\…` | Permanent script copy. |
| `$LogFolder` | `C:\ProgramData\Lockscreen\LockscreenMasterScript` | Log location. |
| `$TaskName` | `Lock Screen Image Rotation` | Scheduled Task name. |
| `$RotationHours` | `0, 2, 4 … 22` | Hours of the day the task runs. |
| `$LogMaxSizeMB` | `5` | Log size before it rolls to `LockscreenMaster.old.log`. |
| `$ScriptVersion` | `2.1` | Bump this whenever you change the script; Install reinstalls endpoints running a different version. |

The helper scripts take `-TargetPath` / `-ImageFolder` and `-TaskName` parameters with the same defaults.

> **Changing locations:** edit the defaults in the script rather than passing `-ImageFolder` or `-ScriptPath` at install time. The Scheduled Task calls the script with `-Action Rotate` only, so scheduled rotations always use the script's defaults. Keep `$ScriptFolder`, `$ScriptPath` and `$LogFolder` consistent, and match the helper scripts' defaults.
>
> **Changing the schedule:** the task verification expects 12 triggers. If you change the number of entries in `$RotationHours`, update the trigger-count checks in `Test-ScheduledTaskConfiguration` too.

# Security considerations

- **Runs as SYSTEM.** The Scheduled Task runs the permanent script as SYSTEM with `-ExecutionPolicy Bypass`, so anyone who can modify that file or its folder controls code that runs as SYSTEM. By default, standard users can create files under `C:\ProgramData`, which means a user could pre-create these folders or files before install. Consider restricting `C:\ProgramData\Lockscreen` to SYSTEM and Administrators (Users read-only), and sign the script if your organization uses code signing.
- **SystemData permission reset.** After each rotation the script runs `icacls /reset` on `C:\ProgramData\Microsoft\Windows\SystemData`, which replaces that folder's normally restricted permissions with the ones it inherits from its parent. This was needed for Windows to reliably pick up the new image, but it does change a protected Windows folder. Review it for your environment.
- **No credentials** are used or needed. Don't add any.

# Known limitations

- **Edition support:** Microsoft documents `PersonalizationCSP` for Enterprise and Education. On Pro it usually works but isn't guaranteed.
- **Cached images:** Windows may briefly show its cached copy after a rotation. Locking again or signing out clears it.
- **The registry isn't proof:** a verified registry write doesn't guarantee Windows is displaying the image. Always confirm with `Win + L`.

# Image content

No images are included. Use images your organization owns or is licensed to use, and set up an approval step for changes (see the runbook's ownership section).

# License

[MIT](LICENSE)
