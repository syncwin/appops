# Connect and install

## Connect
- A mobile MCP connected in the session comes first: list its devices and pass the device id on every call.
- Otherwise `adb devices`. With more than one device or emulator, add `-s <serial>` to every command (verified: https://developer.android.com/tools/adb).
- State `device` means connected, not necessarily fully booted; `offline` means not responding (verified, same page). `unauthorized`: the user accepts the USB debugging prompt on the unlocked phone (prompt verified, same page; state name field).
- Check the lock state before driving and again after any pause: take the element list or a screenshot and look for the lock screen (field). Locked: ask the user to unlock.

## Install cancelled on MIUI / HyperOS
Symptom: `INSTALL_FAILED_USER_RESTRICTED` when installing from the PC. Cause: the maker's security app shows an install prompt that cancels itself (field).

Fix, done by the user because it changes system settings (field, menu names vary by version):
1. Developer options: tap **Reset to default values** 6 times to reveal **MIUI optimization**.
2. Turn **MIUI optimization** off, then retry the install. Turn it back on afterwards if the user wants the old behaviour.

A verification log line saying the APK is allowed shows the APK itself is fine and the block is the prompt (field).
