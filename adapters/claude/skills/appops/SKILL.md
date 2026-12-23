---
name: appops
description: "Use whenever the user asks to do something in or with a supported app or on their Android phone from the PC, asks how a feature of that app works, hits an error inside the app, or invokes /appops. Covers screens, panels, settings, projects, exports, publishing, plans, integrations and driving the app (MCP, API, files, screen). Has how-to files for Nowa, the visual Flutter builder (nowa.dev: board, screen, component, theme, Circuit logic, Data panel, APIs tab, Supabase or Firebase in Nowa, Nowa AI, Instant play, Project Sync, Git panel, Save & Commit, publish, plans and credits, Connect External Agent), and a connected Android phone (adb, INSTALL_FAILED_USER_RESTRICTED, MIUI/HyperOS, preinstalled apps, call log, contacts, tap through screens, spam-blocker rules). Also for using another app that no other plugin covers, such as Figma. Not for writing, debugging or reviewing app code (fsdevops), WordPress builders, iPhone, rooting, bootloader unlock or building Android apps."
license: MIT
---

# AppOps

Operates the apps the user works in on PC and web. This skill holds the steps; each app is one how-to file. What all apps share is in `references/house-rules.md`; app rules stay in the app's file.

## Domain variants

Read top to bottom. A row matches when any trigger phrase appears in the request as whole words (case-insensitive) and none of its `!` phrases does. The first matching row wins. Checked against `evals/router/cases.json`.

| Order | Trigger phrases | File |
|---|---|---|
| 1 | nowa; nowa desktop; nowa.dev; nowa board; circuit logic; instant play; connect external agent | `references/nowa.md` |
| 2 | android phone; android device; my android; my phone; bloatware; xiaomi; adb; miui; hyperos; debloat; call log; spamblocker; spam blocker; spam-blocking app; install_failed_user_restricted; !iphone; !ios; !flutter; !kotlin; !compile; !logcat; !android app; !blocker app; !build my; !build an; !build the | `references/android.md` |

**Tie-break rules:** a request that names a supported app goes to that app's file even when it also mentions code; the code part is handed off afterwards (see Working with a developer plugin). A request about writing, refactoring or reviewing app code with no app operation is not routed here.

**Default when no row matches:** if the request is about operating an app but names none, ask one closed question and stop: "Which app is this for: Nowa, an Android phone, or another app?" For an app without a file, use the path below. Never answer the task itself in the routing step; routing only picks a file.

**How to load:** read `references/house-rules.md` first in every session, then the one app file.

## Steps
1. **Define the job** (one message, skip what's known):
   1. Which app, and which project or account inside it?
   2. What outcome (for example "a settings screen on the board", "web build published", "Git branch synced")?
   3. How to reach the app: its MCP or API (best), its files on disk, or the screen (computer use, last resort)?
   4. Live or test: is this a project people use?
2. **Read the rules and the app file** (see "How to load").
3. **Follow the fixed order** in `references/house-rules.md` §1 (plan, snapshot, operate, check, report), with the app file's own order and checks.

## App without a file
1. Say there is no file for this app yet.
2. Read the app's official docs.
3. Show a short plan with sources and get the user's yes.
4. Work under the house rules; mark unproven facts unverified.
5. Offer to save what was learned as a how-to file. Installed plugin folders are read-only and replaced on update, so save it where the user chooses, or suggest it to the plugin's repository. No private data in it.

A how-to file holds: how to detect the app, version checked, access method, safe-write rules, common jobs, known problems, checks, official docs links.

## Out of scope
iPhone, rooting, bootloader unlock and building Android apps; writing, debugging or reviewing app code; WordPress builders (use a WordPress plugin such as `wpnomy` when installed).

## Working with a developer plugin
- AppOps operates apps; it never writes, refactors or reviews code.
- When a job needs code (a Dart file, a test, a build fix), check whether a developer plugin is installed (for Flutter: `fsdevops`). If yes, hand that part to it with a short code request (`references/house-rules.md` §4). If not, give the user the manual step or a clear request they can take to a developer.
- AppOps may follow a developer plugin's rules for the app's code (for example Nowa follows fsdevops's builder-safe ownership rules). The developer plugin never depends on AppOps.

Finish with a scratchpad: app, project, job, method used, what changed, what was verified, open items.
