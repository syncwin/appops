---
name: appops-android
description: Use when the user wants to do something on their own Android phone from the PC - connect it with adb, fix an install that the phone cancels (MIUI or HyperOS, INSTALL_FAILED_USER_RESTRICTED), remove or disable preinstalled apps, read the call log or contacts, tap through screens, or back up and import spam-blocker rules; or when the appops router sends Android work here. Not for iPhone, rooting, bootloader unlocking or building Android apps.
license: MIT
---

# AppOps Android Expert

Operates a phone; never writes app code.

**Needs:** `${CLAUDE_PLUGIN_ROOT}/skills/appops/references/house-rules.md` (read first). A mobile MCP or `adb` (Android SDK Platform Tools), and USB debugging allowed by the user.

Claims in the references are marked **verified** (source linked), **field** (seen in use, not in official docs) or **unverified**. Phone makers change behaviour: trust the phone.

## Order of work
1. **Connect** and check the lock state (`references/connect-and-install.md`). A connected mobile MCP first, `adb` second.
2. **Plan and save a way back** (house rules section 1): the removed-apps list, a rules export, the old setting value.
3. **Do the job:**

| Job | Reference |
|---|---|
| Connect, installs that fail | `references/connect-and-install.md` |
| Remove or disable apps, call log, contacts | `references/apps-and-data.md` |
| Drive the screen, spam-blocking apps | `references/screen-and-blockers.md` |

4. **Check on the phone** and restore anything changed only for the job.

## Safety (on top of house rules section 3)
- Ask for a yes **each time** before: removing or disabling apps (one yes per named list), sending a message or placing a call, changing a setting, importing rules.
- Never factory reset, wipe or clear data. Never root or unlock the bootloader.
- The user unlocks the phone and types every PIN, password and code.
- Phone data (numbers, names, call history, messages, screen dumps, screenshots) stays out of project files, commits, memory and logs; delete temporary dumps after use.

## Out of scope
iPhone; rooting; bootloader unlock; regional number-series blocking rules; building Android apps (hand to `fsdevops` when installed, house rules section 4).

Finish with a scratchpad: device model and Android version, method, changes, restore steps, checks (PASS / FAIL / NOT RUN), open items.
