# Runbook: Windows Lock-Screen Image Rotation

Managed Windows endpoints show approved images on the lock screen and switch to a new one every two hours. This runbook covers deploying the rotation, replacing the images, checking that it works, and fixing it when it doesn't.

- [At a glance](#at-a-glance)
- [The scripts](#the-scripts)
- [Deployment tool options](#deployment-tool-options)
- [Procedure 1: Deploy to a new endpoint](#procedure-1-deploy-to-a-new-endpoint)
- [Procedure 2: Replace the image library](#procedure-2-replace-the-image-library)
- [Procedure 3: Force a rotation now](#procedure-3-force-a-rotation-now)
- [Procedure 4: Remove from an endpoint](#procedure-4-remove-from-an-endpoint)
- [How it works](#how-it-works)
- [Validation](#validation)
- [Troubleshooting](#troubleshooting)
- [Ground rules](#ground-rules)
- [Ownership and escalation](#ownership-and-escalation)

---

# At a glance

| Item | Location / value |
|---|---|
| Image library | `C:\ProgramData\Lockscreen\Slideshow` |
| Master script (permanent copy) | `C:\ProgramData\Lockscreen\LockscreenMasterScript\LockscreenMaster.ps1` |
| Log | `C:\ProgramData\Lockscreen\LockscreenMasterScript\LockscreenMaster.log` (rolls over to `LockscreenMaster.old.log` at 5 MB) |
| Scheduled Task | `Lock Screen Image Rotation`. Runs as SYSTEM every two hours on the even hour. |
| Registry | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\PersonalizationCSP` |
| Requirements | Windows 10 or 11 (PowerShell 5.1 built in), a deployment tool that runs scripts as SYSTEM. |

# The scripts

| Script | What it does | When to run it |
|---|---|---|
| `LockscreenMaster.ps1` | Cleans the image folder, sets the first image, secures its folders, copies itself to the permanent path and creates the Scheduled Task. Also has `-Action Rotate` (used by the task) and `-Action Remove`. | New endpoints, or to repair or rebuild an existing one. Safe to rerun: it skips endpoints that are already healthy and current. Add `-Force` to rebuild anyway. |
| `Clear-LockscreenSlideshow.ps1` | Deletes the image files in the Slideshow folder. Leaves the folder in place. | Before pushing a new image set. |
| `Refresh-LockscreenImages.ps1` | Moves images out of subfolders, removes leftover ZIPs and folders, then starts the existing task so a new image applies right away. Doesn't change the task. | After pushing new images to endpoints that already have the task. |

> **Rotation runs on the endpoint, not from your deployment tool.**
> The deployment tool only pushes images and runs these scripts. The every-two-hours rotation is handled by the Windows Scheduled Task, so no recurring schedule is needed (or wanted) in the deployment tool.

# Deployment tool options

Every procedure below needs two things: **copy images** to the Slideshow folder, and **run a script as SYSTEM**. How you do that depends on your environment.

# NinjaOne (reference deployment)

- **Images:** use **File Transfer** with destination `C:\ProgramData\Lockscreen\Slideshow` and **auto-expand .zip** checked. The scripts delete ZIP files; they don't extract them.
- **Scripts:** add the three scripts to the automation library and run them as SYSTEM. Script output (including the log lines) shows in the activity result.
- **Groups:** a one-time scheduled task can chain the steps in order (see Procedure 1).

Other RMM platforms work the same way as long as they can transfer and extract files and run PowerShell as SYSTEM.

# Group Policy (on-premises / domain)

*Adaptation; not part of the reference deployment. Validate on a test OU first.*

- **Images:** host loose image files (not a ZIP; Group Policy won't extract it) on a file share that `Domain Computers` can read. Use **Computer Configuration → Preferences → Windows Settings → Files** to copy `\\<server>\<share>\LockscreenImages\*` to `C:\ProgramData\Lockscreen\Slideshow`.
- **Scripts:** host the scripts on the same share and run `LockscreenMaster.ps1` with **Computer Configuration → Preferences → Control Panel Settings → Scheduled Tasks → Immediate Task**, running as `NT AUTHORITY\SYSTEM`, with *Apply once and do not reapply* checked. (Reapplying is harmless, since Install skips healthy endpoints.)
- **Image changes:** update the files on the share, then deploy `Refresh-LockscreenImages.ps1` the same way.

# Intune / other MDM

*Adaptation; not part of the reference deployment.*

- Package the images and scripts as a Win32 app whose install command runs `LockscreenMaster.ps1` as SYSTEM, with detection based on the Scheduled Task or the permanent script path existing.
- Publish a new app version to replace the image set.

---

# Procedure 1: Deploy to a new endpoint

1. **Get the approved images.**
   The image approver provides the images (JPG unless something else is agreed). Zip them for transfer if your tool extracts ZIPs.
2. **Push the images**
   to `C:\ProgramData\Lockscreen\Slideshow`. If you send a ZIP, it must be extracted on arrival. Otherwise the master script deletes the ZIP and stops at STEP 1.
3. **Run the master script.**
   Once the transfer has finished, run `LockscreenMaster.ps1` as SYSTEM. The default action is `Install`, so no parameters are needed.
4. **Confirm.**
   The script output should end with `DEPLOYMENT SUCCESSFUL` followed by the deployment details. If it reports `SKIPPED: Lock screen rotation is already installed and healthy`, the endpoint was already set up and nothing changed. Press `Win + L` on the endpoint to see the image.

> **Deploying to a group**
> A one-time scheduled job in your deployment tool can run all of this in order: `Clear-LockscreenSlideshow.ps1`, then the image transfer, then `LockscreenMaster.ps1`. Endpoints that are offline when it fires may be skipped, so check the results and rerun on any that missed it.

# Procedure 2: Replace the image library

1. **Get the new set** from the image approver. Image changes need approval before they go out.
2. **Clear the old images.** Run `Clear-LockscreenSlideshow.ps1`. It removes only image files and leaves the folder for the transfer.
3. **Push the new images** to `C:\ProgramData\Lockscreen\Slideshow` (extracted, as in Procedure 1).
4. **Apply them.** Run `Refresh-LockscreenImages.ps1`. It tidies the folder and triggers a rotation straight away. If it reports the task is missing or disabled, run `LockscreenMaster.ps1` instead.
5. **Confirm.** Press `Win + L` on a few endpoints to check that a new image shows.

> **Images and rotation are kept separate.**
> Replacing the images never requires changing the Scheduled Task. The image set can be swapped as often as needed without touching the rotation setup.

# Procedure 3: Force a rotation now

From an elevated PowerShell window on the endpoint (or right-click the task in Task Scheduler and choose **Run**):

```powershell
Start-ScheduledTask -TaskName "Lock Screen Image Rotation"
```

Then press `Win + L`. If the old image still shows, lock once or twice more, or sign out and back in, to clear Windows' cached copy.

# Procedure 4: Remove from an endpoint

Run `LockscreenMaster.ps1` as SYSTEM with the parameter `-Action Remove`. This deletes the Scheduled Task and the three `PersonalizationCSP` registry values.

The images and the permanent script stay on disk. Delete `C:\ProgramData\Lockscreen` as an administrator if the endpoint is being fully decommissioned.

---

# How it works

# Install

First, Install checks for an existing deployment: the task (enabled, SYSTEM, correct trigger count, correct action), the permanent script's version, the folder permissions and the images. If everything is healthy and current it logs `SKIPPED` and exits successfully without changes. Otherwise it logs each reason and continues. `-Force` skips this check.

Steps then run in order. If any step fails, the script stops there and logs which step it was.

| Step | What happens |
|---|---|
| 1. Clean the image folder | Moves images from subfolders into the root, then deletes ZIP files and subfolders. |
| 2. Verify images | Stops if the root folder has no supported images (`.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`). |
| 3. Set the first image | Runs a rotation so the endpoint shows a new image immediately. |
| 4. Secure folders and install the permanent script | Sets the image and script folders to owner Administrators, SYSTEM and Administrators Full Control, Users Read & Execute, and resets everything inside to inherit only from them. Then copies itself to the permanent path. The task runs this copy, not the deployment tool's temporary one. |
| 5. Create the task, disabled | Removes any existing task with the same name first. |
| 6. Verify the task | SYSTEM, highest privileges, 12 triggers (one per `$RotationHours` entry), correct program and arguments. |
| 7. Enable the task | |
| 8. Final check | Confirms the script, images and task, and logs the next run time. |

# Each rotation

Checks that images exist, reads the current image from the registry, and picks a random image other than the current one (so the same image never shows twice in a row). It then writes the registry values, verifies them, resets permissions on Windows' `SystemData` folder so the new image is picked up, and logs the result.

# Registry values

Path: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\PersonalizationCSP`

| Value | Set to |
|---|---|
| `LockScreenImagePath` | Full path of the selected image |
| `LockScreenImageUrl` | The same path. In testing, Windows needed this value set to actually apply the image. |
| `LockScreenImageStatus` | `1` (DWORD) |

# Scheduled Task

| Setting | Value |
|---|---|
| Name | `Lock Screen Image Rotation` |
| Runs as | SYSTEM, highest privileges |
| Program | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| Arguments | `-NoProfile -NonInteractive -ExecutionPolicy Bypass -File "C:\ProgramData\Lockscreen\LockscreenMasterScript\LockscreenMaster.ps1" -Action Rotate -ImageFolder "C:\ProgramData\Lockscreen\Slideshow" -ScriptFolder "C:\ProgramData\Lockscreen\LockscreenMasterScript"` |
| Triggers | 12 daily triggers: 00:00, 02:00, 04:00, 06:00, 08:00, 10:00, 12:00, 14:00, 16:00, 18:00, 20:00, 22:00 |
| Missed runs | Start when available: if the endpoint was off, the task runs once when it comes back. |
| Other | Runs on battery, skips a new instance if one is already running, 1-hour time limit. |

---

# Validation

Run these on the endpoint from an elevated PowerShell window.

**1. Images are present**

```powershell
Get-ChildItem "C:\ProgramData\Lockscreen\Slideshow" -File |
    Where-Object { $_.Extension -match '\.(jpg|jpeg|png|bmp|gif)$' } |
    Measure-Object
```

**2. Registry points to a real image**

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\PersonalizationCSP" |
    Select-Object LockScreenImagePath, LockScreenImageUrl, LockScreenImageStatus
```

Path and URL should match and point to a file that exists. Status should be `1`.

**3. Task is ready and succeeding**

```powershell
Get-ScheduledTask -TaskName "Lock Screen Image Rotation" | Select-Object TaskName, State
Get-ScheduledTaskInfo -TaskName "Lock Screen Image Rotation" |
    Select-Object LastRunTime, LastTaskResult, NextRunTime
```

`State` should be `Ready` and `LastTaskResult` should be `0`.

**4. The log shows a successful rotation**

```text
Verified <count> image(s).
Current registry image: C:\ProgramData\Lockscreen\Slideshow\<previous image>.jpg
Selected image: C:\ProgramData\Lockscreen\Slideshow\<new image>.jpg
Registry values written successfully.
Registry verification passed.
SystemData permissions reset.
Lock-screen rotation completed successfully.
```

**5. Folders are locked down**

```powershell
icacls "C:\ProgramData\Lockscreen\Slideshow"
icacls "C:\ProgramData\Lockscreen\LockscreenMasterScript"
```

Each should list only `NT AUTHORITY\SYSTEM:(OI)(CI)(F)`, `BUILTIN\Administrators:(OI)(CI)(F)` and `BUILTIN\Users:(OI)(CI)(RX)`, with no `(I)` inherited entries.

**6. The lock screen matches**

Press `Win + L`. The image on screen should be the one named in the registry.

> **The registry alone isn't proof.**
> A successful registry update doesn't guarantee Windows is showing the image. Always check with `Win + L` when deploying or troubleshooting.

---

# Troubleshooting

| Symptom | What to check |
|---|---|
| Lock screen never changes | Task exists and is `Ready`, `LastTaskResult` is `0`, the log has no errors, and the registry points to an existing file. If all of that checks out on a Pro edition machine, the edition is the likely cause: Microsoft documents `PersonalizationCSP` for Enterprise and Education. It generally works on Pro, but not always. |
| Registry shows the new image, screen shows an old one | Windows is showing its cached copy. Lock again, or sign out and back in. Check the log for `SystemData permissions reset.` |
| Install stops at STEP 1, or "No supported images found" | The images didn't land in the folder. Check the transfer result and that ZIPs were extracted. Fix the transfer, not the script. |
| Refresh script says the task is missing or disabled | Run `LockscreenMaster.ps1` (Install) on that endpoint. |
| Task is missing, disabled, or misconfigured | Rerun `LockscreenMaster.ps1`. It detects the problem and replaces the task, so don't edit the task by hand. |
| Install reports `SKIPPED` but the endpoint isn't working | The health check only covers the task, script version, folder permissions and images. Rerun with `-Force` to rebuild everything. |
| Install fails at STEP 4 with "Parent folder is not owned by…" | Something other than SYSTEM or Administrators owns `C:\ProgramData\Lockscreen` (or the parent of a custom folder). Find out who created it before continuing; on a clean endpoint this shouldn't happen. |
| Task has failed | Open `LockscreenMaster.log` and search for `ERROR`, `Registry verification failed` or `UNHANDLED SCRIPT ERROR`. The lines around the error show which step failed. |

---

# Ground rules

- Don't change the images on individual endpoints by hand. Use Procedure 2, with approval.
- Don't edit the Scheduled Task, registry values or folder permissions by hand except while troubleshooting. To repair, rerun the master script (with `-Force` if it reports `SKIPPED`).
- Don't move or rename the permanent master script. The task points to that exact path.
- Don't schedule rotation from your deployment tool. The Windows task already does it.
- Test any script change on a test group before rolling it out more widely, and bump `$ScriptVersion` so existing endpoints pick it up.
- Don't put credentials in any of the scripts. None are needed.

# Ownership and escalation

Suggested ownership model; adjust to your organization.

| Area | Owner |
|---|---|
| Lock-screen configuration and scripts | IT |
| Image content and approval | Designated content owner (e.g., Marketing or Communications) |
| Endpoint management | IT / deployment tool administrators |

**Escalate when:**

- The validation and troubleshooting steps above are done and the problem remains.
- The task or registry verification fails repeatedly on the same endpoint.
- The registry verifies but Windows still won't show the image.
- Several endpoints show the same unexpected behavior.

Technical changes should follow your normal change management process, and any deviation from this runbook should be documented.
