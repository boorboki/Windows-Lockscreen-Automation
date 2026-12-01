# Windows Lock-Screen Image Rotation

Show a library of approved images on the Windows lock screen of managed endpoints and switch to a new one every two hours. No user interaction, and no recurring job in your management tool: once installed, a local Scheduled Task handles the rotation.

# Why this exists

Built-in lock-screen policies (Group Policy's *Force a specific default lock screen image*, Intune device restrictions) set **one static image**. This project keeps an image library on each endpoint and rotates through it, while still using the supported `PersonalizationCSP` registry values that Windows reads for an enforced lock-screen image.

# Features

- Rotates every two hours on the even hour (12 fixed daily triggers).
- Never shows the same image twice in a row.
- Catches up after downtime: if an endpoint was off, the task runs once when it comes back.
- Images and rotation are separate: swap the image set as often as you like without touching the Scheduled Task.
- Safe to rerun. Running the master script again repairs or rebuilds an endpoint.
- Step-by-step logging with a 5 MB rollover, so failures point to the exact step.
- Clean removal with `-Action Remove`.
- No credentials required.

# Requirements

| Requirement | Notes |
|---|---|
| Windows 10 or 11 | **Enterprise or Education** is the documented target for `PersonalizationCSP`. Pro generally works, but not always. |
| PowerShell 5.1 | Built into Windows 10/11. |
| A deployment tool | Anything that can copy files to endpoints and run PowerShell as **SYSTEM**: an RMM platform, Group Policy, Intune, Configuration Manager, etc. |
| Images | `.jpg`, `.jpeg`, `.png`, `.bmp` or `.gif`. JPG recommended. |

> **Reference deployment:** this was built and tested using an RMM platform (file transfer + script execution as SYSTEM). Group Policy and Intune options are described in the runbook as adaptations; validate them in a test group first.

# Repository layout

```
.
├── README.md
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
3. **Check** by pressing `Win + L`.

Full procedures, including replacing images, forcing a rotation and removal, are in [docs/RUNBOOK.md](docs/RUNBOOK.md).

# How it works

`LockscreenMaster.ps1 -Action Install`:

1. Cleans the image folder (flattens subfolders, deletes leftover ZIPs).
2. Verifies supported images exist.
3. Runs a first rotation so a new image shows immediately.
4. Copies itself to a permanent path. The task runs this copy, not the deployment tool's temporary one.
5. Creates the Scheduled Task (disabled), verifies it, then enables it.
6. Runs a final check and logs the next run time.

Each rotation (`-Action Rotate`) picks a random image other than the current one, writes and verifies the `PersonalizationCSP` registry values, and resets permissions on Windows' `SystemData` folder so the new image is picked up.

# Default locations

| Item | Default |
|---|---|
| Image library | `C:\ProgramData\Lockscreen\Slideshow` |
| Permanent script | `C:\ProgramData\Lockscreen\LockscreenMasterScript\LockscreenMaster.ps1` |
| Log | `C:\ProgramData\Lockscreen\LockscreenMasterScript\LockscreenMaster.log` |
| Scheduled Task | `Lock Screen Image Rotation` (SYSTEM, highest privileges) |
| Registry | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\PersonalizationCSP` |

# Known limitations

- **Edition support:** Microsoft documents `PersonalizationCSP` for Enterprise and Education. On Pro it usually works but isn't guaranteed.
- **Cached images:** Windows may briefly show its cached copy after a rotation. Locking again or signing out clears it.
- **The registry isn't proof:** a verified registry write doesn't guarantee Windows is displaying the image. Always confirm with `Win + L`.

# Image content

No images are included. Use images your organization owns or is licensed to use, and set up an approval step for changes (see the runbook's ownership section).

# License

See [LICENSE](LICENSE).
