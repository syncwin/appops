# Apps and data

## Remove preinstalled apps (debloat)
1. List first: `adb shell pm list packages` (verified: https://developer.android.com/tools/adb). Show the candidates with a plain name and the effect of removing each.
2. One yes per named list. Never remove core system, launcher, phone, keyboard or security packages; unsure means keep.
3. Remove for the main user only: `adb shell pm uninstall -k --user 0 <pkg>`. `-k` keeps the app's data (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/services/core/java/com/android/server/pm/PackageManagerShellCommand.java).
4. Restore: `adb shell cmd package install-existing <pkg>` (verified, same source). It works only for a package still on the phone, such as a preinstalled one. Removing an app the user installed deletes its APK, and `install-existing` cannot bring it back: before the yes, save the APK or confirm it can be reinstalled, and say that its kept data may not be reusable.
5. Uninstall fails (for example code -1000; field): `adb shell pm disable-user --user 0 <pkg>` (verified: https://developer.android.com/tools/adb); undo with `pm enable <pkg>`.
6. Keep a list per device of what was removed or disabled (package names and date), where the user chooses, outside any repo. Test one remove and restore before a long list.

## Read the call log and contacts
Only when asked, read-only, only the rows and columns needed. Never `content insert`, `update` or `delete`. `adb shell content query --uri <URI> --projection a:b --where <WHERE> --sort <ORDER>` (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/cmds/content/src/com/android/commands/content/Content.java).

| Data | URI | Columns |
|---|---|---|
| Call log | `content://call_log/calls` (verified: https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/provider/CallLog.java) | `number:date:type:duration:name` (verified: https://developer.android.com/reference/android/provider/CallLog.Calls) |
| Contacts | `content://com.android.contacts/data/phones` (unverified path) | `display_name:data1`; `data1` is the number (verified: https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Phone) |

A phone may refuse the shell these reads (unverified): report it, do not work around it.

The blocked-numbers list is readable only by the system, the default SMS and phone apps and carrier apps (verified: https://developer.android.com/reference/android/provider/BlockedNumberContract): ask the user to read it in the phone app.

Output goes to the chat answer only: never to files, commits, memory or logs.
