# Android phone from the PC

Contents: when to use; how to detect it; order of work; safety; out of scope; Connect and install; Apps and data; Screen and spam-blocking apps.

**Use when** the user wants to do something on their own Android phone from the PC - connect it with adb, fix an install that the phone cancels (MIUI or HyperOS, INSTALL_FAILED_USER_RESTRICTED), remove or disable preinstalled apps, read the call log or contacts, tap through screens, or back up and import spam-blocker rules. **Not for** iPhone, rooting, bootloader unlocking or building Android apps.

**Detect it:** a connected mobile MCP lists the device, or `adb devices` shows it (see "Connect and install").

Operates a phone; never writes app code.

**Needs:** a mobile MCP or `adb` (Android SDK Platform Tools), and USB debugging allowed by the user.

Claims in the sections below are marked **verified** (source linked), **field** (seen in use, not in official docs) or **unverified**. Phone makers change behaviour: trust the phone.

## Order of work
1. **Connect** and check the lock state ("Connect and install" below). A connected mobile MCP first, `adb` second.
2. **Plan and save a way back** (house rules section 1): the removed-apps list, a rules export, the old setting value.
3. **Do the job:**

| Job | Section below |
|---|---|
| Connect, installs that fail | Connect and install |
| Remove or disable apps, call log, contacts | Apps and data |
| Drive the screen, spam-blocking apps | Screen and spam-blocking apps |

4. **Check on the phone** and restore anything changed only for the job.

## Safety (on top of house rules section 3)
- Ask for a yes **each time** before: removing or disabling apps (one yes per named list), sending a message or placing a call, changing a setting, importing rules.
- Never factory reset, wipe or clear data. Never root or unlock the bootloader.
- The user unlocks the phone and types every PIN, password and code.
- Phone data (numbers, names, call history, messages, screen dumps, screenshots) stays out of project files, commits, memory and logs; delete temporary dumps after use.

## Out of scope
iPhone; rooting; bootloader unlock; regional number-series blocking rules; building Android apps (hand to `fsdevops` when installed, house rules section 4).

## Connect and install

### Connect
- A mobile MCP connected in the session comes first: list its devices and pass the device id on every call.
- Otherwise `adb devices`. With more than one device or emulator, add `-s <serial>` to every command (verified: https://developer.android.com/tools/adb).
- State `device` means connected, not necessarily fully booted; `offline` means not responding (verified, same page). `unauthorized`: the user accepts the USB debugging prompt on the unlocked phone (prompt verified, same page; state name field).
- Check the lock state before driving and again after any pause: take the element list or a screenshot and look for the lock screen (field). Locked: ask the user to unlock.

### Install cancelled on MIUI / HyperOS
Symptom: `INSTALL_FAILED_USER_RESTRICTED` when installing from the PC. Cause: the maker's security app shows an install prompt that cancels itself (field).

Fix, done by the user because it changes system settings (field, menu names vary by version):
1. Developer options: tap **Reset to default values** 6 times to reveal **MIUI optimization**.
2. Turn **MIUI optimization** off, then retry the install. Turn it back on afterwards if the user wants the old behaviour.

A verification log line saying the APK is allowed shows the APK itself is fine and the block is the prompt (field).

## Apps and data

### Remove preinstalled apps (debloat)
1. List first: `adb shell pm list packages` (verified: https://developer.android.com/tools/adb). Show the candidates with a plain name and the effect of removing each.
2. One yes per named list. Never remove core system, launcher, phone, keyboard or security packages; unsure means keep.
3. Remove for the main user only: `adb shell pm uninstall -k --user 0 <pkg>`. `-k` keeps the app's data (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/services/core/java/com/android/server/pm/PackageManagerShellCommand.java).
4. Restore: `adb shell cmd package install-existing <pkg>` (verified, same source). It works only for a package still on the phone, such as a preinstalled one. Removing an app the user installed deletes its APK, and `install-existing` cannot bring it back: before the yes, save the APK or confirm it can be reinstalled, and say that its kept data may not be reusable.
5. Uninstall fails (for example code -1000; field): `adb shell pm disable-user --user 0 <pkg>` (verified: https://developer.android.com/tools/adb); undo with `pm enable <pkg>`.
6. Keep a list per device of what was removed or disabled (package names and date), where the user chooses, outside any repo. Test one remove and restore before a long list.

### Read the call log and contacts
Only when asked, read-only, only the rows and columns needed. Never `content insert`, `update` or `delete`. `adb shell content query --uri <URI> --projection a:b --where <WHERE> --sort <ORDER>` (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/cmds/content/src/com/android/commands/content/Content.java).

| Data | URI | Columns |
|---|---|---|
| Call log | `content://call_log/calls` (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/provider/CallLog.java) | `number:date:type:duration:name` (verified: https://developer.android.com/reference/android/provider/CallLog.Calls) |
| Contacts | `content://com.android.contacts/data/phones` (unverified path) | `display_name:data1`; `data1` is the number (verified: https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Phone) |

A phone may refuse the shell these reads (unverified): report it, do not work around it.

The blocked-numbers list is readable only by the system, the default SMS and phone apps and carrier apps (verified: https://developer.android.com/reference/android/provider/BlockedNumberContract): ask the user to read it in the phone app.

Output goes to the chat answer only: never to files, commits, memory or logs.

## Screen and spam-blocking apps

### Drive the screen
- Element list first: the mobile MCP's list, or `adb shell uiautomator dump` then read the XML (the command prints its path) (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/cmds/uiautomator/cmds/uiautomator/src/com/android/commands/uiautomator/DumpCommand.java). Tap the centre of the node's `bounds` (verified attribute: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/cmds/uiautomator/library/core-src/com/android/uiautomator/core/AccessibilityNodeInfoDumper.java).
- Screenshot second, when the list lacks the element or the look matters.
- Git Bash rewrites `/sdcard/...` into a Windows path: set `MSYS_NO_PATHCONV=1` for the command (verified: https://github.com/git-for-windows/build-extra/blob/main/ReleaseNotes.md).
- In a file picker, sort by newest or search by name instead of scrolling (field).
- Long job: read `adb shell settings get system screen_off_timeout`, raise it (milliseconds) after a yes, and restore the old value at the end, even after a failure (verified setting: https://developer.android.com/reference/android/provider/Settings.System#SCREEN_OFF_TIMEOUT).
- Some toggles (often security ones) ignore adb taps: after one try, ask the user to tap (field).

### Spam-blocking apps (SpamBlocker as the example)
Field experience unless a line says verified; check the screens of the installed version (project: https://github.com/aj3423/SpamBlocker).
1. **Export a backup before any import**: a bad file can wipe the rules. Check that the file exists. The backup is gzip-compressed JSON (verified: https://github.com/aj3423/SpamBlocker/blob/master/app/src/main/java/spam/blocker/config/Config.kt).
2. Import only the categories needed, not the whole backup, after a yes (field example: Others + Regex). An import clears the chosen rule tables and adds the file's rules again, which is why a bad file wipes rules; the Others category also overwrites many app settings, such as contacts, repeated calls and off time (verified: https://github.com/aj3423/SpamBlocker/blob/master/app/src/main/java/spam/blocker/config/Config.kt).
3. Rule priority: allow rules rank above block rules, never equal. Never equal is the project's own rule (the same priority on an allow and a block rule can cause random behaviour), and allow above block is its default (allow 10, block 0); the exception it documents is a block rule set above 10 on purpose, to always block a number (verified: https://github.com/aj3423/SpamBlocker/issues/166). Field example: allow 10 to 15, block 5.
4. Re-open the rule list, confirm the old rules are still there and test one number in the app's own test tool if it has one. No test calls or messages without a yes.
5. The app's Recent Apps toggles ignored adb taps: the user taps them (field).

Backups and rule files can hold phone numbers: keep them out of repos.

## Finish
Finish with a scratchpad: device model and Android version, method, changes, restore steps, checks (PASS / FAIL / NOT RUN), open items.
