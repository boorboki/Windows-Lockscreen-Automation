# Changelog

# 2.1

- Install skips endpoints that already have a healthy, current deployment (exit 0). Use `-Force` to reinstall anyway.
- `Write-Log` writes to the host instead of the output stream, so function return values (success/failure) are reliable.

# 2.0

- 12 fixed daily triggers (every two hours on the even hour) with start-when-available, replacing a startup trigger and state file.
- Rotation never repeats the current image when more than one is available.
- Corrected the `PersonalizationCSP` registry path.
- Fixed trigger creation: `-At` now receives a DateTime (Windows PowerShell 5.1 requirement).
- Fixed `-MultipleInstances` value (`Ignore` → `IgnoreNew`).
- Log moved next to the permanent script and rolls over to `LockscreenMaster.old.log` at 5 MB.
- Remove also clears the three registry values.
- Added `Clear-LockscreenSlideshow.ps1` and `Refresh-LockscreenImages.ps1` for replacing the image set without touching the task.

# 1.0

- Initial version.
