# Screen and spam-blocking apps

## Drive the screen
- Element list first: the mobile MCP's list, or `adb shell uiautomator dump` then read the XML (the command prints its path) (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/cmds/uiautomator/cmds/uiautomator/src/com/android/commands/uiautomator/DumpCommand.java). Tap the centre of the node's `bounds` (verified attribute: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/cmds/uiautomator/library/core-src/com/android/uiautomator/core/AccessibilityNodeInfoDumper.java).
- Screenshot second, when the list lacks the element or the look matters.
- Git Bash rewrites `/sdcard/...` into a Windows path: set `MSYS_NO_PATHCONV=1` for the command (verified: https://github.com/git-for-windows/build-extra/blob/main/ReleaseNotes.md).
- In a file picker, sort by newest or search by name instead of scrolling (field).
- Long job: read `adb shell settings get system screen_off_timeout`, raise it (milliseconds) after a yes, and restore the old value at the end, even after a failure (verified setting: https://developer.android.com/reference/android/provider/Settings.System#SCREEN_OFF_TIMEOUT).
- Some toggles (often security ones) ignore adb taps: after one try, ask the user to tap (field).

## Spam-blocking apps (SpamBlocker as the example)
All field experience; check the screens of the installed version (project: https://github.com/aj3423/SpamBlocker).
1. **Export a backup before any import**: a bad file can wipe the rules. Check that the file exists.
2. Import only the categories needed, not the whole backup, after a yes.
3. Rule priority: allow rules rank above block rules, never equal.
4. Re-open the rule list, confirm the old rules are still there and test one number in the app's own test tool if it has one. No test calls or messages without a yes.

Backups and rule files can hold phone numbers: keep them out of repos.
