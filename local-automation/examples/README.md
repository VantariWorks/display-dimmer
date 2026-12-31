# Examples

These examples show how to use `DisplayDimmer.Cli.exe` to control Display Dimmer from scripts, scheduled tasks, C# apps, and sensor projects.

The examples assume Display Dimmer is installed from the Microsoft Store and already running in the same Windows user session as the script or tool.

Open PowerShell in the downloaded repository's `local-automation` folder before
running examples with relative paths such as `.\examples\...`.

For the standalone license command that works before Pro or app startup, use
[IT license deployment](../docs/it-license-deployment.md). The display-control
requirements below still apply to these examples.

## Requirements

- Display Dimmer installed from the Microsoft Store.
- Display Dimmer running.
- Display Dimmer Pro.
- Local automation enabled in Display Dimmer:
  Settings > General > Behavior > Advanced > Local automation
- `DisplayDimmer.Cli.exe` is available from PowerShell.

Check that the CLI is available:

```powershell
DisplayDimmer.Cli.exe --list-displays
```

If PowerShell cannot find the command, check Windows app execution aliases or reinstall/update Display Dimmer from the Microsoft Store.

## Choose A Target

Most examples need a display target.

Run:

```powershell
DisplayDimmer.Cli.exe --list-displays
```

Copy the `targetId` for the physical display or linked display group you want to control.

Recommended target forms:

- `primary` for the current Windows primary display.
- `all` for every controllable display.
- `dd_...` for physical displays or linked display groups in saved scripts and long-term automation.
- `display_1`, `display_2`, etc. only for quick session tests.

If a display only has a `display_N` target, rerun `--list-displays` after docking, hotplug, GPU driver changes, or display layout changes. Linked group target IDs are stable `dd_...` IDs when the group exists.

## Available Examples

- [Windows inactivity dimmer](windows-inactivity-dimmer/)
  Dims all eligible displays after five minutes without keyboard or mouse input and resumes previously active automation or restores unchanged displays when input returns. Includes a dry run and a Task Scheduler logon helper.

- [Automation recipes](automation-recipes/)
  Shows practical command patterns for manual overrides, cooperative sensors, handoff updates, linked groups, and scheduled scripts.

- [C# client](csharp-client/)
  Shows how a C# app can call `DisplayDimmer.Cli.exe`, parse JSON, choose a display, set brightness, and read state back.

- [Task Scheduler](task-scheduler/)
  Shows how to create a Windows Task Scheduler task that calls `DisplayDimmer.Cli.exe` at a chosen time.

- [AutoHotkey shortcuts](autohotkey/)
  Shows how to bind `DisplayDimmer.Cli.exe` commands to Ctrl+Alt keyboard shortcuts.

- [Stream Deck and macro buttons](stream-deck/)
  Shows Program/Arguments recipes for Stream Deck and similar macro tools.

- [Arduino light sensor](arduino-light-sensor/)
  Shows a cooperative sensor workflow where a Windows bridge reads serial data, stands by for schedules/app rules, and keeps a handoff brightness value fresh.

- [Arduino motion sensor](arduino-motion-sensor/)
  Shows a plain motion/presence workflow where idle dimming acts like a manual override by default.

- [Arduino motion sensor + Nokia LCD](arduino-motion-sensor-lcd/)
  Shows the same motion workflow with a Nokia 5110 / PCD8544 LCD status display.

## Saved Preset Examples (2.2.12 and later)

Save a Pro preset in Settings > Presets first. Check the running app's
`list-presets` and `presets` capabilities, then list and recall saved presets:

```powershell
DisplayDimmer.Cli.exe --list-presets --json
DisplayDimmer.Cli.exe --apply-preset "Evening" --json
```

Use a stable preset ID from the list when a script must survive renaming.
New presets contain their saved displays; do not add `--target`. Only older
presets with `requiresTarget: true` need one explicit target expression.
See [preset recall](../docs/cli-api-v1.md#saved-preset-recall-api-12), the
[preset recipe](automation-recipes/README.md#recall-a-saved-preset),
[Stream Deck button](stream-deck/README.md#recall-a-saved-preset),
[AutoHotkey shortcut](autohotkey/README.md#recall-a-saved-preset), or
[manual Task Scheduler action](task-scheduler/README.md#run-a-saved-preset).
The existing sensor bridges and brightness task-registration helper remain
brightness-focused; they do not gain preset parameters automatically.

## Automation Compatibility

Since 2.2.15, Display Dimmer keeps brightness, contrast and temperature control separate. A manual brightness command pauses only automated brightness; a manual contrast or temperature command pauses only that level. A preset pauses the levels it includes and leaves the others under their existing control.

The examples retain their existing conservative checks. `scheduleActive` and `perAppActive` can describe color-only rules, while the brightness-interruption flags do not summarize every paused level. A bridge may therefore stand by even when a color-only rule leaves brightness available. See the [state-field reference](../docs/cli-api-v1.md#display-fields) for the exact fields and limitations.

`--resume-automation` also releases manual contrast holds, and from 2.2.13 onward it can release Trigger interruptions. Its expected-brightness check does not protect a manual contrast choice or identify Trigger ownership. Use these temporary-dimming examples only when releasing those interruptions is intended. `--resume-temperature` is separate.

Check the running app's capabilities before using preset or Resume commands. API revision 1.2 alone does not distinguish the older whole-rule behavior from 2.2.15's separate-level behavior.

After updating, review any brightness safety notice in the main window before testing very low software brightness. The app can keep a low request at a brighter level while that protection applies; use `--get-state` to inspect the effective brightness.

## Script Guidance

Use JSON output when another tool needs to inspect success, errors, or partial success:

```powershell
DisplayDimmer.Cli.exe --set-brightness 40 --target primary --json --pretty
```

Use `--source cli` for scripts that should act like manual overrides and pause the corresponding automated level. That is usually the right choice for buttons, hotkeys, task actions, and no-motion dimming.

API 1.2 `--resume-automation` is for a temporary brightness override whose script recorded an active, unpaused rule before dimming and can verify the same physical display still has its own dim level. The inactivity watcher, motion bridges, and toggle recipe use it. One-way buttons and scheduled actions deliberately remain manual; named-source sensor handoff already works without it. The running app must advertise `resume-automation` in `--get-state` capabilities. Its expected-level check cannot distinguish a newer user action that chose the same percentage.

From 2.2.13 onward, the state flags used by these examples do not expose Trigger ownership or interruptions. A cooperative named brightness write still stands down for an active unsuppressed Trigger, but sample resume decisions based only on schedule/app-rule flags cannot identify a Trigger-only interruption. `--resume-automation` releases targeted Trigger interruptions too; do not infer that release is safe from those flags alone.

Automation resume also releases manual contrast holds on the targeted schedule/app rules. The expected-brightness check does not compare contrast, so do not use this command when an existing manual contrast intervention must remain in place. Temperature intervention has its own `--resume-temperature` command.

Temperature manual control interrupts temperature only, leaving automated brightness running. Use native signed values or `--temperature-unit kelvin`; Kelvin is approximate. Ordinary temperature changes are session-only; manual `--save` queues temperature persistence without promoting unrelated live brightness/contrast. Named cooperative temperature sources cannot save. Do not reuse brightness standby flags for temperature: brightness-only rules do not own temperature.

If a script, hotkey, macro, or sensor needs to dim lower than normal brightness `0`, use the [extra-dark dimming recipe](automation-recipes/README.md#extra-dark-dimming). It safely establishes neutral gamma before an explicit, verified raw VCP `0x10` hardware-brightness write and the final gamma dim.

Use a named source without `--save` for cooperative sensor bridges that should stand down while Display Dimmer automation owns brightness. The app checks brightness ownership; contrast/temperature-only rules can keep running. Examples that filter on `perAppActive` or `scheduleActive` use a conservative policy and can also stand by for those rules. A named brightness request with `--save` is a manual saved override:

```powershell
DisplayDimmer.Cli.exe --set-brightness 45 --target primary --source cli
DisplayDimmer.Cli.exe --update-external-brightness 45 --target primary --source desk-light-sensor
```

For durable scheduled scripts, prefer a stable `dd_...` target ID. For quick shortcuts that should follow the current Windows primary monitor, use `primary`.

PowerShell bridge scripts use one-dash parameters such as `-Port COM7` and `-Target all`. `DisplayDimmer.Cli.exe` commands use two-dash options such as `--target all`. In the Arduino examples, `COM7` is only an example; replace it with the port shown in Arduino IDE under Tools > Port.

## Troubleshooting

- `appUnavailable`: Display Dimmer is not running, Local automation is off, or the script is running as a different Windows user.
- `targetNotFound`: rerun `DisplayDimmer.Cli.exe --list-displays` and use the current `targetId`.
- `partial=true` with `errorCode=partialSuccess`: one or more targets failed; use `--json --pretty` to see per-display results.
- Task Scheduler issues: use "Run only when user is logged on" and run the task as the same Windows user as Display Dimmer.
