# AppOps (App Operator)

A Claude plugin with one skill and a how-to file per app you work in, so Claude uses each app the right way: its screens, settings, projects, exports, publishing, plans and integrations. **Nowa** (the visual Flutter builder) is first, then an **Android** phone from the PC; more apps follow.

**Download:** [appops.plugin](https://github.com/syncwin/appops/releases/latest/download/appops.plugin) (always the latest release)

## How it works
`/appops` (or just ask to do something in a supported app) reads the file for your app, then:
1. Plans the change and gets one approval.
2. Saves a way back (Git commit, export, history).
3. Operates the app the best available way: its MCP or API, its documented files, then keyboard shortcuts, then the screen.
4. Checks the result where users see it, and reports PASS / FAIL / NOT RUN.

## Works alone or with a developer plugin
AppOps never writes code. When a job needs code it hands a short request to a developer plugin (for Flutter: `fsdevops`) if installed, or gives you the manual step. AppOps may follow a developer plugin's rules for that app's code; developer plugins never depend on AppOps.

## Apps
| App | File | Checked on |
|---|---|---|
| Nowa | `references/nowa.md` | Nowa 3.16.4 (28 Oct 2026) |
| Android phone | `references/android.md` | Official docs and AOSP source (22 Dec 2026); connect, read the screen, install over an existing app, and remove and restore a preinstalled app passed on a phone with Android 13 and MIUI 14 (23 Dec 2026) |

An app without a file: AppOps reads its official docs, shows a plan, waits for your yes, and offers to save a how-to file.

`appops-nowa` and `appops-android` are now part of `appops`; the old names no longer work.

## Install
```
/plugin marketplace add <path-or-repo>
/plugin install appops@syncwin-appops
```

## License
MIT. See `CREDITS.md`. Contact: support@syncwin.com.
