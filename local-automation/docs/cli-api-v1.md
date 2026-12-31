# Display Dimmer Command-Line/API Reference

This document describes Display Dimmer's local command-line automation API.

API **1.1**, introduced in Display Dimmer 2.2.10, added temperature control. The wire protocol, pipe name, and integer `apiVersion` remain version **1**. `--api-version` still prints `1`; it is not a feature-capability check. The 2.2.10 app advertised `apiRevision: "1.1"` and temperature capabilities. Older apps can omit capability metadata; missing fields must not be interpreted as support. This reference keeps its existing `cli-api-v1.md` URL for compatibility.

Display Dimmer 2.2.12 adds saved preset listing and recall to API revision **1.2**. The wire `apiVersion` remains `1`; the running app advertises `apiRevision: "1.2"`, `"presets"` for recall, and `"list-presets"` for listing in its capabilities. Check the relevant capability before calling preset commands on older installations.

Display Dimmer 2.2.11 introduced conditional brightness automation resume in API revision **1.2** (`resume-automation` capability); 2.2.12 retains it. It lets a temporary brightness controller release a manual schedule/app-rule interruption without writing a stale pre-override level. Cooperative named-source brightness handoff to schedules and app rules was already available in 2.2.10; it is a separate, pre-existing contract.

Display Dimmer for Windows 2.2.23 uses wire API **1**, revision **1.2**. Check the running app’s capabilities before using a command. The API revision alone cannot tell you which automation behavior is available.

Since 2.2.22, Triggers can also control contrast and color temperature. Schedule and app-rule flags do not identify active or paused Triggers. Configure Triggers, WMI and **Hardware + software** in Settings. The CLI has no switch to enable those modes.

Since **2.2.15**, manual brightness, contrast and temperature commands hold only the level they change in an active schedule or app rule. Other included levels continue running. Preset recall holds its included levels and leaves omitted levels under their existing automation or manual control. Earlier app versions can pause an entire brightness-containing rule after a manual brightness change; the unchanged API revision is not a way to detect this difference.

The user-facing executable is the Display Dimmer command-line tool (`DisplayDimmer.Cli.exe`).

For display control, it lets local scripts and tools send commands to the already-running Display Dimmer app. The app owns display discovery, DDC/CI, software dimming, schedules, app rules, hotkeys, linked displays, diagnostics, and UI state. The CLI sends the request and exits.

For a shorter user-facing guide, see [Control Display Dimmer From Local Scripts](local-automation-api.md). For runnable samples, see [examples](../examples).

## Design Summary

- Local-only. No network listener.
- Current-user named pipe IPC with an explicit pipe ACL.
- `DisplayDimmer.Cli.exe` is the command to call from scripts.
- Local automation is a Display Dimmer Pro feature.
- The running Display Dimmer app owns monitor control.
- Commands are serialized inside the app.
- Watch streams observe cached app state and do not perform hardware polling.
- Brightness commands are live-only by default.
- `--save` is required to change saved brightness settings.
- Temperature is temporary by default, with a separate unsaved session baseline. Manual temperature set/adjust commands accept `--save`; contrast remains live-only.
- Temperature ownership is independent of brightness ownership. A temperature-only override does not interrupt rule-driven brightness.
- `--set-brightness` with `--source cli`, or no `--source`, behaves like a manual live override.
- `--set-brightness` with any other `--source <name>` is cooperative external automation when `--save` is omitted: it stands down when a schedule or app rule owns brightness and remembers a fresh handoff value. Contrast-only and temperature-only rules leave brightness available and keep running. From 2.2.13 onward, an active unsuppressed Trigger also owns brightness and blocks a cooperative write. A named brightness request with `--save` keeps manual/saved override behavior.

Security note: the local automation pipe is created with a current-user Windows ACL. Other Windows accounts are not granted access. Any process running in your Windows account can still send commands, so this is a local automation feature, not an authentication boundary between programs in the same account session.

For app privacy information, see [Display Dimmer privacy](https://displaydimmer.com/privacy).

## Entry Point

Use:

```powershell
DisplayDimmer.Cli.exe
```

For scripts that need an executable path, resolve the installed command:

```powershell
$cliPath = (Get-Command DisplayDimmer.Cli.exe -ErrorAction Stop).Source
```

For display control, use the CLI from the same Display Dimmer version that is currently running. For display commands the CLI is only a client; the running app owns the Local automation server and response shape. Local automation is opt-in from Display Dimmer > Settings > General > Behavior > Advanced > Local automation and requires Display Dimmer Pro.

The WPF app can parse the same arguments internally, but the console companion is the right entry point for scripts because it provides normal stdout, stderr, and exit codes.

## Unattended Pro Activation (CLI only, 2.2.12+)

`DisplayDimmer.Cli.exe --activate-license --license-key-stdin --silent` activates
a direct Windows Pro key without starting the app or
requiring Pro or Local automation. Stripe and PayPal keys require 2.2.19 or later.
The command supports legacy Lemon Squeezy keys from 2.2.12 onward.
Supply one key line through redirected stdin,
then close input; input is bounded to 512 characters with a 10-second deadline.
Use `--json` instead of `--silent` for a structured result. Convenience forms
`--activate-license <key>` and `--activate-license=<key>` are accepted, but keys
in arguments may appear in process listings/history; prefer the
[IT deployment guide](it-license-deployment.md).

Entitlement belongs to the current Windows user and is encrypted with that user's
DPAPI. Built-in SYSTEM/LocalService/NetworkService accounts, anonymous identity and
unavailable/malformed user identity are refused; this does not
unlock every profile on a computer. Restart an already-running Display Dimmer
after success. A valid same-key cache succeeds without a provider call. A different
key or unreadable existing cache is refused. A shared bounded cross-process lock
serializes GUI/CLI activation; network POSTs are not automatically retried.

Activation exit codes are `0` activated/already activated, `1` invalid input,
`4` unsupported account, `5` permanent/protocol/storage/cache conflict, and `7`
busy/input timeout/network/cancellation. A transient result may follow a provider-side
activation; reconcile it before retrying. Text/JSON never includes license or
customer data; `--silent` suppresses success output and failures retain fixed stderr messages.

The activation `--json` result has this shape (example: a new activation):

```json
{"provider":"lemonsqueezy","scope":"currentUser","outcome":"activated","success":true,"exitCode":0,"restartRequired":true}
```

For compatibility, `provider` returns `"lemonsqueezy"` even for
keys purchased through Stripe or PayPal. Use `exitCode`, `success` and `outcome`
to check activation. The purchase receipt identifies the payment method.

`restartRequired` is true for a successful new or same-key result: restart only if
the GUI was already running. The result has no wire API version, license key,
customer fields or provider response body. `outcome` is a fixed machine-readable
value, not remote error text. Success outcomes are `activated` and
`alreadyActivated`. Failure outcomes are `invalidArguments`, `invalidInput`,
`stdinRequired`, `wrongAccount`, `existingLicensePresent`, `invalidLicense`,
`wrongProduct`, `storageError`, `protocolError`, `operationFailed`, `activationBusy`,
`networkUnavailable`, `cancelled`, `inputTimeout`, and `inputUnavailable`.

The CLI requests cancellation after 30 seconds. The key must arrive within
10 seconds. The direct activation request has a 12-second HTTP timeout.
A timeout can occur after the server has accepted the activation.

This is a one-shot process: run it once per intended app user during deployment
or first logon. It exits after the activation result/cache write and leaves no
resident CLI process, enabled API server or background licensing poll. No hotkey
or on/off switch is needed for this command. An already-running app still needs
restart to reload the cache; the command does not launch or restart the GUI.

This is not a named-pipe API command and adds no Local automation capability.
Wire API **1** and the version's existing API revision remain unchanged. Do not
combine activation with display commands or their options. Microsoft Store add-on
restore remains a separate app flow. See the [deployment guide](it-license-deployment.md)
for a secret-safe PowerShell helper, account scope and central fleet staggering.

## Quick Start

Install or update Display Dimmer from the Microsoft Store, then start Display Dimmer from the Start menu or tray. Open Display Dimmer > Settings > General > Behavior > Advanced > Local automation, unlock Pro if prompted, and turn on **Local automation**.

Open PowerShell and set a `$cli` variable for the command:

```powershell
$cli = "DisplayDimmer.Cli.exe"
```

List displays:

```powershell
& $cli --list-displays
```

You can also copy display target IDs from the same Local automation window.

Set brightness for one display:

```powershell
& $cli --set-brightness 70 --target dd_your_stable_id
```

Set contrast for a display:

```powershell
& $cli --set-contrast 55 --target dd_your_stable_id
```

A manual contrast command holds the current schedule/app-rule contrast owner until you use Resume (or `--resume-automation`) or that owning rule ends/changes. Brightness and temperature automation continue independently. Contrast remains live-only: it updates the session restore level without changing saved contrast, and still rejects `--save` and `--source`.

Get state:

```powershell
& $cli --get-state --target dd_your_stable_id --pretty
```

For scripts, add JSON:

```powershell
& $cli --set-brightness 70 --target dd_your_stable_id --json
```

## Saved Preset Recall (API 1.2)

Create a preset in Display Dimmer > Settings > Presets first. Listing and recalling presets require Pro, Local automation enabled, and the Display Dimmer app running.

List saved preset names and IDs:

```powershell
DisplayDimmer.Cli.exe --list-presets
DisplayDimmer.Cli.exe --list-presets --pretty
```

The default text output shows names and IDs. Use `--json` for compact JSON or `--pretty` for indented JSON. The matching raw API request is `{ "apiVersion": 1, "command": "list-presets" }`. The response includes a `presets` array in saved order, with this item shape:

```json
{
  "id": "your_preset_id",
  "name": "Evening",
  "requiresTarget": false
}
```

`requiresTarget` is `false` for a preset with saved displays and `true` for an older preset that needs an explicit target when recalled. An empty collection is a successful response with `presets: []`; text output says `No saved presets.` Listing includes saved presets only, so unsaved Settings edits are not included. It does not recall a preset or read/write monitor hardware. `--target` and modifying options are not valid with `--list-presets`.

Copy an `id` from this list into a script when it should keep working after the preset is renamed; renaming preserves the preset ID. Newer presets contain their saved display targets. Apply one by name or ID without `--target`:

```powershell
DisplayDimmer.Cli.exe --apply-preset "Evening" --json
DisplayDimmer.Cli.exe --apply-preset "your_preset_id" --json
```

The matching raw API request is `{ "apiVersion": 1, "command": "apply-preset", "preset": "Evening" }`. Supplying `--target` for a preset with saved displays returns `targetUnsupportedForFixedPreset`: its saved displays cannot be retargeted. An older preset without saved displays instead requires exactly one `--target` expression: `all`, a stable display ID from `--list-displays`, `primary`, or a linked group target ID. For example: `DisplayDimmer.Cli.exe --apply-preset "Older preset" --target primary --json`. Repeated targets are invalid for either kind of preset.

The request uses the app's normal manual preset path. Since 2.2.15, only its included controls receive manual holds; omitted controls remain under their existing automation or manual ownership. The main window and Settings show which levels are paused; other included rule levels continue running. A successful response means the app accepted the request for available controls and displays, not that a physical monitor write was verified. Use `--get-state` to inspect the app's effective levels. `--save`, `--source`, `--brightness-mode`, and separate level fields are not valid with this command.

## Conditional Brightness Automation Resume (API 1.2)

An ordinary `--set-brightness ... --source cli` interrupts active brightness automation. Since 2.2.15, contrast and temperature from that schedule or app rule continue unless separately held. API 1.2 adds a CLI way for a temporary controller to release **that manual interruption** without writing a stale pre-override level:

```powershell
DisplayDimmer.Cli.exe --resume-automation --target dd_your_stable_id --expected-brightness 20 --json
```

The equivalent named-pipe request is `{"apiVersion":1,"command":"resume-automation","target":"dd_your_stable_id","expectedBrightness":20}`.

For a temporary script override, use the stable physical display target ID returned by `--get-state` so the script can confirm it is resuming the same display. The CLI also accepts the other supported target forms, including multiple displays. The command compares the app's **tracked** brightness with `--expected-brightness` for each resolved display. On a mismatch, that display returns `expectedBrightnessMismatch` and retains its existing ownership state. On success, Display Dimmer clears that display's brightness schedule/app-rule interruption and requests a fresh rule evaluation; `"Resume requested"` does not promise that a rule is still active or that hardware has already finished moving. Poll `--get-state` to observe the resulting level and owner. The command does not write brightness, change saved settings, or release a temperature override. It does not accept `--source` or `--save`.

This differs from the pre-existing named-source handoff: `--set-brightness ... --source <name>` without `--save` stands down when a schedule or app rule owns brightness and remembers a fresh external value for later handoff. Contrast-only and temperature-only rules leave brightness available. From 2.2.13 onward, an active unsuppressed Trigger also owns brightness and blocks a cooperative write. Cooperative updates do not clear existing manual interruptions. The 2.2.10 app supports that cooperative handoff, but its CLI cannot explicitly release a manual brightness interruption.

`--resume-automation` checks the expected brightness. It can also release manual contrast holds on the targeted schedules and app rules, and manual Trigger interruptions. Only use it when you intend those changes. For temperature alone, use `--resume-temperature`. Since 2.2.22, a manual temperature resume also clears the current Trigger’s temperature pause on the target.

Only use `--resume-automation` after recording that the target was *not already interrupted* before your temporary override. The level comparison protects against a different later level, but cannot distinguish another manual action that happened to choose the same percentage. A newer manual action at that same percentage is an unresolved ambiguity; automation clients should avoid blindly releasing another user's intervention.

## Commands

| Command | Purpose |
|---|---|
| `--help` | Print CLI help. |
| `--version` | Print Display Dimmer version text. |
| `--api-version` | Print the CLI/API protocol version. |
| `--activate-license <key>` or `--activate-license --license-key-stdin` | Standalone direct Windows Pro key activation for the current Windows user; no running app/API required. Prefer redirected stdin. |
| `--list-displays` | List connected displays and copy-paste target IDs. |
| `--get-state` | Return display state and automation state. |
| `--list-presets` | List saved Pro preset names, IDs, and whether recall requires a target. Read-only; no target accepted. |
| `--apply-preset <name-or-id>` | Recall a saved Pro preset on its saved displays; an older preset without saved displays needs one explicit target. Omitted controls stay unchanged. |
| `--resume-automation` | Release brightness schedule/app-rule interruption when the tracked brightness still matches `--expected-brightness`. |
| `--set-brightness <0-100>` | Set absolute live Display Dimmer brightness through the normal app-owned brightness path. |
| `--adjust-brightness <-100..100>` | Adjust Display Dimmer brightness relative to current value through the normal app-owned brightness path. |
| `--set-contrast <0-100>` | Set live Display Dimmer contrast through the normal software/gamma contrast path. |
| `--adjust-contrast <-100..100>` | Adjust live Display Dimmer contrast through the normal software/gamma contrast path. |
| `--set-temperature <value>` | Set app-owned temperature, using native units by default or explicit Kelvin. |
| `--adjust-temperature <delta>` | Adjust temperature relative to the applicable manual/source intent. |
| `--update-external-temperature <value>` | Refresh a named controller's standby temperature intent without applying it. |
| `--resume-temperature` | Release manual temperature intervention, or retire one named source's temperature intent. |
| `--update-external-brightness <0-100>` | Refresh a standing-by external brightness value without applying it, so automation can hand off cleanly later. |
| `--set-ddc enabled\|disabled` | Change the saved DDC/CI preference; disabling uses a safe neutral-gamma handoff. |
| `--list-vcp` | List Display Dimmer's known VCP controls and any monitor-advertised values. |
| `--get-vcp <code-or-name>` | Read an advanced DDC/CI VCP feature from a monitor. |
| `--set-vcp <code-or-name> <value>` | Write an allowed advanced DDC/CI VCP feature. High-impact writes require `--force`. |
| `--watch` | Stream local Display Dimmer state changes as JSON Lines. Requires `--json`. |

## Options

| Option | Applies to | Purpose |
|---|---|---|
| `--target <target>` | `--get-state`, older preset recall, brightness commands, `--resume-automation`, contrast commands, temperature commands, DDC preference commands, VCP commands, `--update-external-brightness` | Select a display, linked group, or `all`. Required for display-changing commands, external-intent refresh, VCP commands, and older preset recall. Forbidden for `--list-presets`, `--watch`, and for recalling a preset with saved displays. Repeat `--target` only for commands that allow multiple targets; older preset recall accepts one target expression. |
| `--expected-brightness <0-100>` | `--resume-automation` | Release brightness interruption only if the display still has this tracked level. |
| `--license-key-stdin` | standalone `--activate-license` | Read one key line from redirected stdin (512-character bound, 10-second deadline). |
| `--silent` | standalone `--activate-license` | Suppress successful activation output; failures retain fixed stderr. Inspect process exit code. Cannot combine with `--json`. |
| `--json` | all commands that return structured data | Print compact JSON. |
| `--pretty` | Local automation commands that return structured data | Print indented JSON. Implies `--json`; not accepted with standalone license activation. |
| `--save` | brightness set/adjust; manual temperature set/adjust | Change the saved baseline. Temperature rejects a named cooperative source together with `--save`; omit source or use `cli`. Not valid with contrast, VCP, DDC preference, external-intent refresh, or resume commands. |
| `--temperature-unit native\|kelvin` | temperature set/adjust and `--update-external-temperature` | Select signed native units (default) or approximate Kelvin input. Not valid with resume or unrelated commands. |
| `--brightness-mode gamma\|software\|ddc` | `--set-brightness` | Force the normal Display Dimmer brightness route for this command. `gamma` and `software` safely disable DDC at neutral gamma before applying the requested value; `ddc` enables DDC first. This is not a raw VCP write. |
| `--force` | `--set-vcp` | Allow a high-impact VCP write. Such writes require a target that resolves to exactly one display; lower-risk multi-target VCP writes do not require `--force`. |
| `--verify` / `--no-verify` | `--set-vcp` | Override VCP readback verification. Verification is skipped for commands that can change input or power state. |
| `--source <name>` | brightness set/adjust/refresh and all temperature commands | Use `cli` or omit source for manual control. Other names identify cooperative controllers; brightness set/adjust with `--save` still uses manual/saved override behavior. Temperature considers temperature ownership only, not brightness ownership. Temperature refresh requires an explicit non-`cli` name; named temperature resume retires only that source. Contrast does not accept source. |
| `--timeout <ms>` | IPC commands | Override the Local automation timeout. |
| `--no-start` | reserved | Reserved for future app-start behavior. |

From 2.2.13 onward, an explicit `--brightness-mode gamma`, `software`, or `ddc` first disables normal WMI brightness for the target, then selects the requested route. The existing background worker releases WMI ownership; the command does not wait for native hardware confirmation. Without `--brightness-mode`, brightness commands keep the current WMI/DDC/software preference. `--set-ddc` remains specific to the DDC preference and does not toggle WMI.

`--set-ddc` examples use `enabled` and `disabled`. For script convenience, the parser also accepts `enable`, `disable`, `on`, `off`, `true`, `false`, `1`, and `0`.

### Direct Named-Pipe Temperature Requests

The raw command names omit the CLI's leading dashes. Use `temperature` for set/refresh and `adjustTemperature` for adjustments. `temperatureUnit` is `native` or `kelvin`, with omission meaning native. Send one `target` or a `targets` array, not both.

```json
{"apiVersion":1,"command":"set-temperature","target":"dd_your_stable_id","temperature":4000,"temperatureUnit":"kelvin","source":"desk-temperature"}
```

```json
{"apiVersion":1,"command":"adjust-temperature","target":"dd_your_stable_id","adjustTemperature":-200,"temperatureUnit":"kelvin"}
```

```json
{"apiVersion":1,"command":"update-external-temperature","target":"dd_your_stable_id","temperature":4000,"temperatureUnit":"kelvin","source":"desk-temperature"}
```

```json
{"apiVersion":1,"command":"resume-temperature","target":"dd_your_stable_id","source":"desk-temperature"}
```

Manual set/adjust may add `"save":true`; cooperative sources may not. Resume must omit numeric temperature fields, unit, and save. Existing commands reject conflicting temperature fields. Prefer the installed CLI unless a direct pipe client is needed; the CLI provides the established connection, output, and exit-code behavior.

## Display IDs

Use `--list-displays` first:

```powershell
DisplayDimmer.Cli.exe --list-displays
```

Example:

```text
2 display(s):
  dd_your_stable_id | Display 1 (Odyssey G61SD) | session=display_1 | brightness=84 | contrast=50 | mode=software | automationInterrupted=false
    set: DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id
    json: DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id --json
  dd_your_second_stable_id | Display 2 (Odyssey G5) | session=display_2 | brightness=84 | contrast=50 | mode=software | automationInterrupted=false
    set: DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_second_stable_id
    json: DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_second_stable_id --json
```

Supported target forms:

| Target | Meaning |
|---|---|
| `all` | All currently connected displays. Each display still returns its own success or error result. |
| `primary` | Current Windows primary display, resolved dynamically by the running app at command execution time. |
| `dd_...` target ID | Recommended ID for scripts. Preserved across ordinary reconnects when the physical display is uniquely identified. |
| `display_1`, `display_2`, etc. | Session aliases from `sessionId`; useful for quick tests, but weaker than `dd_...` target IDs. |

Linked display groups also have `dd_...` target IDs in the `linkedGroups` section of `--list-displays --json`. Targeting a linked group expands to its currently connected members with display control enabled inside the running Display Dimmer app. Each selected member returns its own success or error result; disconnected members and members with display control disabled are omitted.

For scripts and sensor bridges, use the `targetId` value from `--list-displays`. Prefer `dd_...` target IDs. If the only available `targetId` is `display_1`, `display_2`, or another display number, treat it as session-only and rerun `--list-displays` after hotplug, docking, driver updates, or display layout changes.

Display Dimmer resolves saved `dd_...` targets across ordinary monitor power cycles and reconnects, even when Windows changes `DISPLAYn` or the volatile driver-instance part of the display path. If more than one live display is an equally strong match, the command returns `ambiguousTarget` instead of choosing one.

JSON may include raw `identity` and `deviceName` fields for troubleshooting. They are not stable public script targets. Do not build saved scripts around `\\.\DISPLAY1`-style device names.

To target a specific set of displays, repeat `--target`:

```powershell
DisplayDimmer.Cli.exe --set-brightness 55 --target dd_your_stable_id --target dd_your_second_stable_id
```

Do not use comma-separated target lists. `--target all` must be used by itself.

Important: `primary` is not a stable ID. It is resolved by the running Display Dimmer app when the command executes. If the Windows primary display changes after a restart, dock change, hotplug, or display settings change, `--target primary` follows the new primary display.

Important: `sessionId` values like `display_1` still work, but they are not the ID to save long term. They describe the current Windows display session and can change after hotplug, docking, driver, or layout changes. A `dd_...` target ID is safer because it comes from Display Dimmer's stable display identity.

## Common Examples

List displays in human-readable form:

```powershell
DisplayDimmer.Cli.exe --list-displays
```

List displays as compact JSON:

```powershell
DisplayDimmer.Cli.exe --list-displays --json
```

List displays as readable JSON:

```powershell
DisplayDimmer.Cli.exe --list-displays --pretty
```

Get state for all displays:

```powershell
DisplayDimmer.Cli.exe --get-state --target all --pretty
```

Get state for one display:

```powershell
DisplayDimmer.Cli.exe --get-state --target dd_your_stable_id --pretty
```

Get state for the current primary display:

```powershell
DisplayDimmer.Cli.exe --get-state --target primary --pretty
```

Set one display to 70:

```powershell
DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id
```

Set one display to 40 through software/gamma by disabling DDC/CI first:

```powershell
DisplayDimmer.Cli.exe --set-brightness 40 --brightness-mode gamma --target dd_your_stable_id
```

Set one display to 70 through DDC/CI by enabling DDC/CI first:

```powershell
DisplayDimmer.Cli.exe --set-brightness 70 --brightness-mode ddc --target dd_your_stable_id
```

Change only the saved DDC/CI preference:

```powershell
DisplayDimmer.Cli.exe --set-ddc disabled --target dd_your_stable_id
DisplayDimmer.Cli.exe --set-ddc enabled --target dd_your_stable_id
```

Set the current primary display to 70:

```powershell
DisplayDimmer.Cli.exe --set-brightness 70 --target primary
```

Set all displays to 40:

```powershell
DisplayDimmer.Cli.exe --set-brightness 40 --target all
```

Set two specific displays to 55:

```powershell
DisplayDimmer.Cli.exe --set-brightness 55 --target dd_your_stable_id --target dd_your_second_stable_id
```

Raise one display by 10:

```powershell
DisplayDimmer.Cli.exe --adjust-brightness +10 --target dd_your_stable_id
```

Lower one display by 10:

```powershell
DisplayDimmer.Cli.exe --adjust-brightness -10 --target dd_your_stable_id
```

Send a command from a sensor integration:

```powershell
DisplayDimmer.Cli.exe --set-brightness 72 --target dd_your_stable_id --source arduino-sensor
```

Watch Display Dimmer state changes:

```powershell
DisplayDimmer.Cli.exe --watch --json
```

Save brightness intentionally:

```powershell
DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id --save
```

Use a longer timeout:

```powershell
DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id --timeout 10000
```

### Software Brightness After Updating

Since 2.2.15, the upgrade brightness safety check can keep a low software-brightness request at a brighter level. Open the main window to review the brightness notice before relying on very low software levels. This protection does not raise hardware brightness. Check `--get-state` for the effective brightness; accepting a command is not proof that its requested level reached the display.

## Temperature Control (API 1.1)

Temperature commands use the same software/gamma color control as Display Dimmer's Temperature slider. They leave hardware brightness, contrast, DDC preferences, and brightness-rule interruption state unchanged. They do not edit schedules or app rules. Local automation still requires Pro and explicit opt-in; the free temperature preview does not unlock the CLI server. Hiding the Temperature slider does not disable CLI temperature control.

### Units And Relative Values

| Unit | Absolute set/refresh | Relative adjustment | Neutral |
|---|---|---|---|
| `native` (default) | `-100..100` | `-200..200` | `0` |
| `kelvin` | `2500..8300` | `-5800..5800` | `6500` |

Native values are signed tint values, **not** the UI slider's `0..100` position. Negative native values are warm, positive values are cool. Lower Kelvin values are warmer. Out-of-range absolute values are rejected; valid relative deltas clamp the resulting target to the unit's endpoints. Values and deltas are integers; negative arguments and `--option=value` syntax are supported.

Kelvin is an approximate reference derived from the app's RGB tint policy, not measured or calibrated display output. The 201 native settings produce 108 distinct approximate Kelvin readouts. Input selects the nearest native setting; equal-distance choices prefer the smaller absolute tint. Endpoints map explicitly to native `-100` and `100`, and `6500` maps to neutral `0`.

Consecutive Kelvin adjustments retain the exact requested target within the current intent, so repeated `-1` K or `+1` K commands accumulate even when one step does not change the rounded readout. This also applies to consecutive manual `--save` adjustments. Native commands, manual replacement, resume/reset, or ownership replacement reset that accumulation context. Only the resolved native baseline is saved, not a fractional or Kelvin remainder.

```powershell
DisplayDimmer.Cli.exe --set-temperature 4000 --temperature-unit kelvin --target all --json
DisplayDimmer.Cli.exe --adjust-temperature -200 --temperature-unit kelvin --target primary --json
DisplayDimmer.Cli.exe --set-temperature -50 --target primary --json
DisplayDimmer.Cli.exe --set-temperature 0 --target primary --json
```

Warm settings reduce the blue channel relative to red. Neutral and cool settings are not blue-light-reducing settings. Setting neutral is still a temperature command that may own the target; it is **not** a release/resume command.

### Manual Temperature And Saving

Omit `--source`, or use `--source cli`, to make a manual temperature change. When a temperature rule or controller currently owns the target, manual temperature masks temperature only; that rule's brightness continues normally. Per-app temperature normally outranks schedule temperature, and a brightness-only rule does not acquire temperature ownership. A rule with explicit neutral temperature `0` does acquire it.

Without an active temperature owner, a manual CLI change becomes an unsaved session baseline. Future temperature rules may take control normally; when they finish, that session baseline returns. It survives unrelated settings saves but is not persisted by them. A later UI/hotkey/manual temperature change, explicit temperature resume, reset, or app restart replaces or retires it.

Use `--save` only to change the persisted manual temperature baseline:

```powershell
DisplayDimmer.Cli.exe --set-temperature 4000 --temperature-unit kelvin --target primary --source cli --save --json
DisplayDimmer.Cli.exe --adjust-temperature -100 --temperature-unit kelvin --target primary --save --json
```

Temperature save does not promote unrelated temporary brightness or contrast. Successful saved results report `persistenceStatus: "queued"`: the baseline was accepted and disk saving scheduled. This is not confirmation that disk persistence has completed. Settings-writer retry/diagnostics handle a later write failure. Hardware application is also queued, not verified by the command result.

Saving requires a strong, stable persistence identity for the physical display. If that identity is unavailable, the display result fails with `temperatureSaveUnavailable` before changing its temperature or saved baseline. Live temperature commands can still work. Rerun `--list-displays` and inspect stable targeting; do not substitute a recycled Windows display number to bypass this safeguard.

`--save` is rejected with named cooperative temperature sources, refresh, or resume. Brightness's existing save/source behavior is unchanged; contrast still does not accept save or source.

### Cooperative Temperature And Freshness

Use a stable, unique source label for a controller that should cooperate with temperature rules:

```powershell
DisplayDimmer.Cli.exe --set-temperature 4000 --temperature-unit kelvin --target dd_your_stable_id --source desk-temperature --json
DisplayDimmer.Cli.exe --update-external-temperature 4000 --temperature-unit kelvin --target dd_your_stable_id --source desk-temperature --json
```

Named set/adjust applies when temperature is available for external control; while a temperature rule or manual temperature override owns the display, it defers and refreshes the handoff intent instead. Refresh-only always records standby intent without applying gamma, taking visible ownership, changing saved/session baselines, or interrupting rules. It requires an explicit named, non-`cli` source.

The app remembers the latest accepted external temperature intent per physical display, not a stack of source values. Relative named adjustments use that source's applicable current intent; otherwise they start from the effective temperature. Do not use brightness fields such as `scheduleActive` or `perAppInterrupted` to infer temperature ownership. Inspect `temperatureOwner` and `temperatureAutomationInterrupted`.

Freshness lasts **five seconds**. Refresh desired intent regularly while standing by. Expiration removes eligibility for a future handoff, not an already-applied tint. If a controller stops while its tint remains unowned, that tint can remain visible. Once a temperature rule or manual action replaces it, an expired external tint must not return. A releasing rule hands off directly to fresh external intent, otherwise to the unsaved manual session baseline or saved temperature.

State reports fresh external intent separately from current intended temperature. A fresh intent can be deferred, and an already-applied external tint can remain after `externalTemperatureActive` becomes false. Heartbeat timestamps are not watch events.

### Resume And Source-Safe Release

```powershell
DisplayDimmer.Cli.exe --resume-temperature --target primary --json
DisplayDimmer.Cli.exe --resume-temperature --target dd_your_stable_id --source desk-temperature --json
```

Plain resume (or source `cli`) clears manual temperature interruption and the unsaved manual CLI baseline, then reveals the applicable rule, external temperature, or saved baseline. It does not retire a named controller: an already-applied external tint can remain even if its standby intent has expired. Use that controller's named resume to retire it. Plain resume does not clear brightness interruption. The existing scoped **Resume automation** UI/hotkey action also releases manual temperature intervention when resuming automation.

Named resume retires only that source's current remembered/applied temperature. A stopped or older source cannot clear a newer source's value. It does not release an unrelated manual temperature override. Resume accepts targets/source, but no temperature value, unit, or save flag. Explicit release is recommended in a controller's cleanup path; abrupt termination cannot guarantee it runs.

External state is retired when a display detaches or becomes unavailable, on reset, on temperature/Pro access loss, and when Local automation shuts down. Scripts should reacquire current stable targets and re-read state after reconnect rather than assuming a recycled Windows display number identifies the same monitor.

### Availability And Validation

The CLI rejects duplicate command flags and conflicting command combinations. The running app validates raw requests independently: missing/ambiguous targets, invalid units/ranges, conflicting fields, temperature fields on unrelated commands, unavailable control, and disallowed save/source combinations are rejected before the corresponding mutation. Every physical result must still be checked for multi-target and linked-group commands.

Raw request JSON must not repeat a top-level property. Property names are compared case-insensitively after JSON escape decoding, so both `temperature`/`Temperature` and escaped equivalents count as duplicates. Repeated properties return `errorCode: "malformedRequest"` with exit code `1` before request values are bound or any command executes. This applies to all commands, not only temperature. Valid legacy requests and unique unknown extension properties retain their existing compatibility behavior.

For an older running app, missing temperature capabilities means unsupported; update and restart the app before sending temperature commands. Do not infer support from an updated CLI's `--api-version` output.

## Advanced DDC/CI VCP Commands

VCP commands are for monitor-specific DDC/CI features. They go through the running Display Dimmer app and the same local named pipe, but they are raw hardware reads/writes rather than Display Dimmer's app-owned brightness/contrast path. They do not update Display Dimmer's brightness slider, software/gamma contrast slider, saved brightness/contrast values, schedules, or app rules.

Quick rule: use normal brightness, contrast, and temperature commands when you want Display Dimmer's sliders, saved state, schedules, app rules, and handoff behavior to stay in sync. Use VCP commands only when you intentionally want a raw monitor DDC/CI feature.

| Goal | Use | What it changes |
|---|---|---|
| Normal Display Dimmer brightness | `--set-brightness <0-100>` | Updates Display Dimmer's tracked brightness and uses the app's normal DDC/CI-or-gamma brightness route. |
| Force software/gamma brightness | `--set-brightness <0-100> --brightness-mode gamma` | Safely disables DDC/CI at neutral gamma, then applies the requested software/gamma brightness. |
| Force DDC/CI brightness | `--set-brightness <0-100> --brightness-mode ddc` | Enables DDC/CI first, then updates Display Dimmer brightness through the normal DDC-capable path. |
| Normal Display Dimmer contrast | `--set-contrast <0-100>` | Updates Display Dimmer's software/gamma contrast state. It does not change the monitor OSD contrast value. |
| Raw monitor brightness VCP | `--set-vcp 0x10 <value>` | Writes monitor hardware brightness directly. The valid range is monitor-reported, often but not always 0-100. It does not update Display Dimmer brightness state or sliders. |
| Raw monitor contrast VCP | `--set-vcp ddc-contrast <value>` | Writes monitor hardware contrast directly. The valid range is monitor-reported, often but not always 0-100. It does not update Display Dimmer contrast state or sliders. |
| DDC/CI preference | `--set-ddc enabled` / `--set-ddc disabled` | Changes the saved preference; an enabled-to-disabled transition also sets and saves gamma brightness at 100%. |

Use normal Display Dimmer commands for app-owned brightness and contrast:

```powershell
DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id
DisplayDimmer.Cli.exe --set-contrast 50 --target dd_your_stable_id
```

If DDC/CI is enabled and healthy for a display, normal `--set-brightness` can still use DDC/CI internally because that is Display Dimmer's regular brightness route. If DDC is disabled, unavailable, unreliable, or not appropriate, Display Dimmer can use software/gamma fallback instead. When the command applies, it updates Display Dimmer's tracked brightness state and participates in the same UI, `--save`, schedule, and app-rule handoff model described in Automation Interaction. `--source cli` is the manual-override path; named sources are cooperative external automation.

Use `--brightness-mode` when a script intentionally wants to switch the display route before setting brightness:

```powershell
DisplayDimmer.Cli.exe --set-brightness 35 --brightness-mode gamma --target dd_your_stable_id
DisplayDimmer.Cli.exe --set-brightness 35 --brightness-mode ddc --target dd_your_stable_id
```

`--brightness-mode gamma` and `--brightness-mode software` disable DDC/CI first, move through a safe neutral 100% gamma handoff, then set the requested brightness. `--brightness-mode ddc` enables DDC/CI first, then sets the requested brightness through Display Dimmer's normal DDC-capable brightness path. These commands change the saved DDC/CI preference for that display.

Use `--set-ddc` when a script needs to change the saved DDC/CI preference:

```powershell
DisplayDimmer.Cli.exe --set-ddc disabled --target dd_your_stable_id
DisplayDimmer.Cli.exe --set-ddc enabled --target dd_your_stable_id
```

When `--set-ddc` changes the saved preference from enabled to disabled, it uses the same safety handoff as Settings: Display Dimmer sets and saves gamma brightness at 100%, preserves gamma contrast, and cancels pending low DDC brightness so low hardware and gamma dimming are not stacked accidentally. Repeating `--set-ddc disabled` while DDC/CI is already disabled is a no-op. If the General setting requests a DDC reset, monitor hardware brightness is restored separately. Enabling DDC/CI starts a background brightness read so Display Dimmer can adopt the monitor's current hardware level instead of immediately writing the software-dimming level to it. The command reply can arrive before this handoff completes, and newer brightness requests take precedence. `--set-ddc` saves the preference automatically, without `--save`.

### Extra-Dark Dimming

From 2.2.12, disabling DDC cancels stale prepared ordinary brightness writes, and native writes to the same display wait for the preceding provider to return. A raw command can fail or time out if an already-started driver call does not return; check the response and each target result, and stop this sequence on failure. This does not make multiple commands/displays an atomic transaction or promise FIFO ordering. Wire API version 1 is unchanged.

For everyday dimming below a monitor’s minimum, try **Settings > Displays > Dimming options > Hardware + software** on a supported display. Then use `--set-brightness` without `--brightness-mode`. The app handles both ranges on one slider.

If your script needs independent control of both layers, follow these steps.

1. Establish neutral 100% gamma through `--brightness-mode gamma`, which also safely disables DDC/CI.
2. Read raw VCP `0x10` and its monitor-reported maximum, then write a cautious low hardware value with verification.
3. Apply the intended software/gamma brightness explicitly.

From 2.2.13 onward, disable all Triggers that can target this display before capturing its state, allow any hardware brightness cap to finish restoring, and keep those Triggers disabled through dimming and restoration. The CLI schedule/app-rule state flags do not report Trigger caps or interruptions, so the sample guard cannot verify this prerequisite.

This recipe requires DDC/CI hardware brightness VCP `0x10`; it is not a WMI laptop-backlight recipe. The CLI does not provide WMI enable, capture, or restore commands.

This deliberately combines raw monitor hardware brightness with Display Dimmer gamma dimming. VCP `0x10` values are monitor-specific and are not necessarily percentages. The pattern requires Display Dimmer > Settings > General > Behavior > **Restore hardware brightness on exit (DDC/CI and WMI)** to be turned off, and the script must capture enough state to restore both layers. See [Automation Recipes](../examples/automation-recipes/README.md#extra-dark-dimming) for cautious copy-paste commands, validation, and restore behavior.

Normal `--set-contrast` stays on Display Dimmer's software/gamma contrast path. It does not change the monitor's hardware OSD contrast setting.

Use VCP only when you intentionally want to read or write the monitor's raw DDC/CI hardware value:

```powershell
DisplayDimmer.Cli.exe --set-vcp ddc-contrast 50 --target dd_your_stable_id
```

`--set-vcp ddc-contrast` writes hardware VCP `0x12` directly. It does not update Display Dimmer's normal software/gamma contrast slider or saved contrast setting. Use `--set-contrast` when you want Display Dimmer's in-app contrast state to change.

Use `--set-brightness` for normal brightness control. You can still send numeric raw VCP `0x10`, but treat it as an advanced explicit hardware-control escape hatch for diagnostics or the documented extra-dark recipe rather than a named brightness command. `--set-vcp 0x10` writes hardware brightness directly and does not update Display Dimmer's normal brightness slider or saved brightness setting.

Raw DDC/CI VCP commands require the monitor's DDC/CI path to respond, but they do not require Display Dimmer's DDC brightness preference to be enabled. They do not switch the display into DDC brightness mode, do not use software/gamma fallback, and do not participate in automation handoff. `--force` does not override disconnected displays, unsupported monitor features, DDC/CI timeouts, or failed monitor reads/writes.

Use VCP for advanced monitor controls such as input source, monitor audio, raw hardware contrast, color gains, color presets, power mode, and display usage time.

Inspect known VCP controls first:

```powershell
DisplayDimmer.Cli.exe --list-vcp --target all --pretty
DisplayDimmer.Cli.exe --list-vcp --target dd_your_stable_id --pretty
```

`--list-vcp` lists Display Dimmer-supported VCP features and adds monitor capability hints when the display returns a capabilities string. It is not a full raw MCCS capability dump.

Capability hints are monitor-specific and advisory. If `vcpCapabilityAdvertised` is `null`, Display Dimmer did not get a reliable capabilities answer for that display. Display Dimmer still enforces its own VCP allowlist, force requirements, target restrictions, DDC/VCP timeouts, and verification policy. For writes where a capabilities string is available, Display Dimmer checks whether the requested feature/value is advertised by the monitor. Some monitors do not report reliable capabilities, so scripts should still handle VCP write failures.

In human `--list-vcp --pretty` output, `advertised=true` means the monitor's capabilities string reported that VCP feature. `advertised=false` means Display Dimmer knows the VCP code, but the monitor did not advertise it. `advertised=null` in JSON means Display Dimmer did not get a reliable capability answer for that display.

Read a VCP feature:

```powershell
DisplayDimmer.Cli.exe --get-vcp input-source --target all --pretty
DisplayDimmer.Cli.exe --get-vcp input-source --target dd_your_stable_id --pretty
DisplayDimmer.Cli.exe --get-vcp 0xC0 --target dd_your_stable_id --pretty
```

Write an allowed VCP feature:

```powershell
DisplayDimmer.Cli.exe --set-vcp input-source hdmi1 --target dd_your_stable_id --force
DisplayDimmer.Cli.exe --set-vcp volume 25 --target dd_your_stable_id
DisplayDimmer.Cli.exe --set-vcp volume 25 --target dd_your_stable_id --target dd_your_second_stable_id
DisplayDimmer.Cli.exe --set-vcp ddc-contrast 50 --target dd_your_stable_id
```

Numeric VCP `0x10` remains available for advanced explicit raw monitor brightness control and diagnostics:

```powershell
DisplayDimmer.Cli.exe --set-vcp 0x10 70 --target dd_your_stable_id
```

Raw numeric `0x10` is accepted, but it is intentionally not shown in `--list-vcp` because normal brightness control should use `--set-brightness`.

`--set-vcp` allows multi-target writes only for numeric raw VCP `0x10`, raw hardware contrast (`ddc-contrast`, `0x12`), and monitor volume (`0x62`). High-impact commands such as input switching, power mode, mute/screen blank, color presets, and RGB gains require a target that resolves to exactly one display even when `--force` is used.

`--force` is required for high-impact VCP writes such as input switching, power mode, color presets, RGB gains, and mute/screen-blank controls. Without `--force`, Display Dimmer only allows lower-risk continuous controls such as monitor volume, raw DDC contrast, and numeric raw VCP `0x10`.

Supported names:

| Name | Code | Write | Common use |
|---|---:|---|---|
| `ddc-contrast` | `0x12` | yes | raw monitor hardware contrast |
| `color-preset` | `0x14` | yes | monitor color preset |
| `red-gain` | `0x16` | yes | red gain |
| `green-gain` | `0x18` | yes | green gain |
| `blue-gain` | `0x1A` | yes | blue gain |
| `input-source` | `0x60` | yes | VGA/DVI/DisplayPort/HDMI input switching by named values; use numeric values for other monitor-specific inputs. |
| `volume` | `0x62` | yes | monitor audio volume |
| `mute` | `0x8D` | yes | monitor audio mute |
| `usage-time` | `0xC0` | read only | display usage time |
| `power-mode` | `0xD6` | yes | monitor power mode |
| `mccs-version` | `0xDF` | read only | MCCS/VCP version |

Common `input-source` values are monitor-dependent, but many displays use `0x0F` for DisplayPort-1, `0x10` for DisplayPort-2, `0x11` for HDMI-1, and `0x12` for HDMI-2.

VCP `0x10` is intentionally not listed as a named brightness feature. Use `--set-brightness` for normal brightness control; use numeric `0x10` only when you intentionally want a raw VCP write.

Common `power-mode` values are also monitor-dependent. Some displays use `0x01` for on and `0x04` or `0x05` for standby/off. Power-mode writes are intentionally not shown as copy-paste examples because a monitor in standby may not accept a later DDC command to wake back up.

Audio mute is available as an advanced raw VCP control when supported by the monitor. On some monitors this VCP code can blank the screen rather than only muting audio, so it is treated as a high-impact command and requires `--force`.

Display Dimmer intentionally blocks unsupported raw VCP writes such as factory reset codes. If a monitor-specific command is needed later, add it deliberately instead of exposing every possible code.

VCP writes are serialized with other local API commands and rate-limited before reaching DDC/CI. This avoids flooding slow monitors when a script repeats a command quickly. `--set-vcp` is independent of Display Dimmer's DDC brightness preference, but the monitor's DDC/CI path still has to accept the raw read/write. `--force` does not override a disconnected display, unsupported feature, timeout, or failed monitor write.

## Output Modes

Human output is meant for a user at a terminal:

```text
Applied brightness to 1 of 1 display(s).
  ok     dd_your_stable_id | Display 1 (Odyssey G61SD) | brightness=70 | previous=84 | mode=software
```

JSON output is meant for scripts:

```powershell
DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id --json
```

Compact JSON is one line. Pretty JSON is easier to read:

```powershell
DisplayDimmer.Cli.exe --get-state --target dd_your_stable_id --pretty
```

## JSON Response Shape

An illustrative successful `--get-state` response from the current API 1.2 app has this shape:

```json
{
  "apiVersion": 1,
  "apiRevision": "1.2",
  "capabilities": ["temperature", "temperature-kelvin", "external-temperature", "presets", "list-presets", "resume-automation"],
  "success": true,
  "partial": false,
  "exitCode": 0,
  "errorCode": null,
  "message": "Display state returned.",
  "automationInterrupted": false,
  "displays": [],
  "linkedGroups": [],
  "results": []
}
```

The running server supplies `apiRevision` and `capabilities`. An older server can omit them, and a CLI-generated error when the app is unavailable has no server capability metadata. Treat missing capability metadata as unsupported, not as an empty current-server capability list.

`presets` is returned by `--list-presets` as an array in saved order. Each object contains `id`, `name`, and `requiresTarget`. An empty array means no saved presets; it is not an error.

`displays` is used by `--list-displays` and `--get-state` for physical displays.

`linkedGroups` is used by `--list-displays`, `--get-state`, and `--watch` snapshots for linked display group targets. It is separate from `displays` so existing scripts that enumerate physical displays keep the same meaning.

`results` contains per-display outcomes for brightness (including `--resume-automation`), contrast, temperature, external-intent refresh, DDC preference, and VCP commands. Preset recall instead returns request acceptance; use `--get-state` to inspect the resulting app levels.

## Display Fields

Example display object:

```json
{
  "id": "dd_your_stable_id",
  "targetId": "dd_your_stable_id",
  "sessionId": "display_1",
  "identity": "\\\\?\\DISPLAY#SAM7779#5&1B564525&0&UID4355#{E6F07B5F-EE97-4A90-B076-33F57BF4EAA7}",
  "name": "Display 1 (Odyssey G61SD)",
  "deviceName": "\\\\.\\DISPLAY1",
  "isConnected": true,
  "isPrimary": true,
  "controlEnabled": true,
  "controlMode": "software",
  "ddcEnabled": false,
  "ddcWriteEnabled": false,
  "supportsBrightness": true,
  "supportsContrast": true,
  "brightness": 84,
  "contrast": 50,
  "scheduleActive": true,
  "scheduleInterrupted": false,
  "perAppActive": false,
  "perAppInterrupted": false,
  "automationInterrupted": false,
  "externalBrightnessActive": false,
  "externalBrightness": null,
  "externalBrightnessSource": null
}
```

Key fields:

| Field | Meaning |
|---|---|
| `targetId` | Recommended value to copy into CLI commands. Prefer `dd_...` values for saved scripts. If this is `display_1`, treat it as session-only. |
| `sessionId` | Alias such as `display_1`; useful for quick tests, weaker than `dd_...` target IDs. |
| `identity` | Raw Display Dimmer/Windows identity for diagnostics. Not a public stable target form. |
| `deviceName` | Windows display device name for diagnostics. Do not use `\\.\DISPLAY1`-style names in saved scripts. |
| `isPrimary` | Whether this is the current Windows primary display. |
| `controlMode` | `ddc`, `wmi`, `software`, `disabled`, or `unknown`. `wmi` means the internal panel's verified WMI hardware route is active. |
| `brightness` | Current Display Dimmer brightness state. |
| `scheduleActive` | A schedule is active or currently eligible for this display; it can be covered by an app rule or include only contrast/temperature. Not proof of brightness ownership. |
| `scheduleInterrupted` | A schedule brightness hold or explicit whole-rule override exists for this display. Since 2.2.15, other included levels may still run. |
| `perAppActive` | An app rule contributes an included level on this display, including contrast/temperature-only rules. Not proof of brightness ownership. |
| `perAppInterrupted` | An app-rule suspension exists for this display. Since 2.2.15, this can be a brightness-only hold while other included levels still run. |
| `automationInterrupted` | `scheduleInterrupted \|\| perAppInterrupted`; not a complete per-level pause summary. |
| `externalBrightnessActive` | A cooperative external controller has a fresh handoff value for this display. |
| `externalBrightness` | The latest cooperative external brightness value, when present. |
| `externalBrightnessSource` | Source name that supplied the cooperative external brightness value. |
| `temperature` | Current intended native temperature (`-100..100`). App state, not hardware readback. |
| `approximateTemperatureKelvin` | Approximate Kelvin for the current intended native temperature. |
| `savedTemperature` | Manual native baseline selected for persistence; its disk write may still be queued. Not the temporary CLI session baseline. |
| `temperatureAvailable` | Whether temperature control is currently available for this display. |
| `temperatureOwner` | Current temperature ownership layer. Independent of brightness ownership. |
| `temperatureAutomationInterrupted` | A manual temperature override is masking temperature automation. Does not mean brightness is interrupted. |
| `externalTemperatureActive` | A fresh external temperature intent is eligible for handoff. Not a promise that it is currently applied. |
| `externalTemperature` | Native target of the fresh external intent, when present. |
| `externalTemperatureSource` | Source label supplying that fresh intent, when present. |

The interruption flags above retain their existing contract; no per-level contrast-pause flag was added in 2.2.15. A rule can be partially paused while still active, and a contrast-only hold can exist without either brightness interruption flag. Inspect `temperatureAutomationInterrupted` separately for temperature. These flags do not report Trigger interruptions. In particular, `automationInterrupted: false` does not prove that every level is automated or that a later `--resume-automation` will preserve an existing manual contrast intervention.

Temperature fields are additive and nullable. An older running app can omit them; missing values mean unavailable information, not neutral temperature or supported access. Activity flags do not identify the owner of each level. The interruption booleans do not summarize every held level, and the API does not expose a separate brightness-owner field. A brightness-only rule need not own temperature; an explicit neutral temperature rule does. For each display, one selected app rule supplies its included brightness, contrast, and temperature levels. A schedule can supply levels that app rule leaves unchanged; another matching app rule cannot fill those omitted levels. App rules take priority over schedules for levels they include. Preset-linked rules use the preset's saved display targets and levels, not unapplied Presets edits.

`temperatureOwner` values are `manual`, `perApp`, `schedule`, `external`, `session`, and `saved`, in priority order. Check `temperatureAvailable` separately; an owner label is not an availability guarantee. `external` can remain the effective owner after the remembered intent expires. The fresh `externalTemperatureSource` field is not a persistent identity for that held tint.

## Linked Group Fields

Example linked group object:

```json
{
  "id": "dd_linked_group_id",
  "targetId": "dd_linked_group_id",
  "identity": "__LINKED_DISPLAYS__:desk",
  "name": "Desk pair",
  "isEnabled": true,
  "isConnected": true,
  "connectedMemberCount": 2,
  "totalMemberCount": 2,
  "memberTargetIds": ["dd_first_display", "dd_second_display"],
  "memberIdentities": ["display identity 1", "display identity 2"]
}
```

Use `targetId` to control the linked group. Display Dimmer expands the group to currently connected members with display control enabled and deduplicates overlapping targets before writing. Each selected member returns its own success or error result. Group listing metadata includes connected members whose control is disabled, but group-targeted commands omit those members. A disabled group or a group with no connected enabled members fails target resolution.

## Brightness Result Fields

Example result:

```json
{
  "displayId": "dd_your_stable_id",
  "targetId": "dd_your_stable_id",
  "sessionId": "display_1",
  "identity": "\\\\?\\DISPLAY#...",
  "deviceName": "\\\\.\\DISPLAY1",
  "name": "Display 1 (Odyssey G61SD)",
  "success": true,
  "previousBrightness": 84,
  "brightness": 70,
  "controlMode": "software",
  "errorCode": null,
  "message": "Applied."
}
```

For `--target all` or repeated `--target`, inspect every item in `results`. Some displays can succeed while others fail. `Applied.` means Display Dimmer accepted the command and completed the app-side apply path for that display. DDC/CI monitors can still have visible hardware latency after the CLI returns.

## Temperature Result Fields

Temperature commands return the same per-physical-display result identity and error fields as brightness commands, plus the following additive fields:

| Field | Meaning |
|---|---|
| `previousTemperature` | Intended native temperature before the command. |
| `temperature` | Canonical native value of the accepted request, which can differ from effective temperature when deferred or refresh-only. |
| `approximateTemperatureKelvin` | Approximate Kelvin corresponding to that accepted native value. |
| `requestedTemperatureKelvin` | Exact requested Kelvin target for Kelvin set/adjust/refresh, including accumulation and clamping; absent for native input. |
| `effectiveTemperature` | Current effective/intended native temperature after the state change. |
| `effectiveApproximateTemperatureKelvin` | Approximate Kelvin corresponding to `effectiveTemperature`. |
| `temperatureDisposition` | `applied`, `deferred`, `refreshed`, or `released`. |
| `persistenceStatus` | `queued` only for a successful explicit temperature save. Absent for unsaved commands. |

`applied` means the app accepted the intended temperature and queued any necessary gamma work. `deferred` means a cooperative request updated intent while another temperature owner remained effective. `refreshed` means standby intent was recorded without applying it. `released` means resume/release was processed, including a harmless no-op when that source no longer owns anything. None is measured hardware confirmation.

For example, a cooperative request for 4000 K may resolve to native `-50` while an active neutral rule remains effective:

```json
{
  "targetId": "dd_your_stable_id",
  "success": true,
  "previousTemperature": 0,
  "temperature": -50,
  "approximateTemperatureKelvin": 4000,
  "requestedTemperatureKelvin": 4000,
  "effectiveTemperature": 0,
  "effectiveApproximateTemperatureKelvin": 6500,
  "temperatureDisposition": "deferred"
}
```

This is an illustrative result fragment. Always check the response exit code, overall `success`/`partial`, and every item in `results`. A queued save is not a disk-write guarantee; a target can also disappear before queued gamma work executes.

## VCP Result Fields

Example result:

```json
{
  "displayId": "dd_your_stable_id",
  "targetId": "dd_your_stable_id",
  "sessionId": "display_1",
  "identity": "\\\\?\\DISPLAY#...",
  "deviceName": "\\\\.\\DISPLAY1",
  "name": "Display 1 (Odyssey G61SD)",
  "success": true,
  "vcpCode": 96,
  "vcpCodeHex": "0x60",
  "vcpName": "input-source",
  "vcpDescription": "input source",
  "vcpCodeType": "nonContinuous",
  "previousVcpValue": 15,
  "previousVcpValueHex": "0xF",
  "vcpValue": 17,
  "vcpValueHex": "0x11",
  "vcpCapabilityAdvertised": true,
  "vcpRequiresForce": true,
  "vcpVerified": false,
  "vcpVerificationStatus": "skippedAfterHardwareStateChange",
  "controlMode": "ddc",
  "errorCode": null,
  "message": "VCP feature write accepted."
}
```

`vcpMax` and `vcpMaxHex` are returned for continuous controls such as numeric raw VCP `0x10`, raw DDC contrast, monitor volume, and RGB gains. They are intentionally omitted for non-continuous controls such as input source, mute, power mode, and color preset because monitor APIs do not define a reliable maximum for those controls.

If verification is requested and monitor readback does not match the requested value, Display Dimmer includes `vcpActualValue` and `vcpActualValueHex` with the value that was read back.

## Exit Codes

The table below applies to Local automation commands. Standalone license activation uses the [activation-specific outcomes](#unattended-pro-activation-cli-only-2212).

| Code | Meaning |
|---:|---|
| `0` | Success. |
| `1` | Invalid arguments. |
| `2` | Display Dimmer app or Local automation unavailable. |
| `3` | Target not found. |
| `4` | Unsupported command or operation. |
| `5` | Operation failed. |
| `6` | Partial success. |
| `7` | Timeout. |

Scripts should check both the process exit code and the JSON response.

PowerShell example:

```powershell
$json = DisplayDimmer.Cli.exe --set-brightness 70 --target dd_your_stable_id --json
$exit = $LASTEXITCODE
$response = $json | ConvertFrom-Json

if ($exit -ne 0 -or -not $response.success) {
    Write-Error "Display Dimmer command failed: $($response.errorCode) $($response.message)"
}
```

## Automation Interaction

This section describes the existing **brightness** contract. Temperature uses the independent ownership and release behavior in [Temperature Control](#temperature-control-api-11).

Command-line brightness changes are live-only by default. `--source` decides whether the command behaves like a manual override or like cooperative external automation.

### Manual Override Mode

By default, `--set-brightness` takes control immediately. Pass `--source cli` when you want that intent to be explicit in a saved script:

```powershell
DisplayDimmer.Cli.exe --set-brightness 65 --target dd_your_stable_id --source cli
```

In this mode:

- A script can send `--set-brightness` without the next schedule tick immediately snapping brightness back.
- Active app rules become suspended for the targeted display identities.
- Schedule interruption is coordinated with the effective app rule and any schedule levels contributing underneath it; a covered schedule is not an independent extra pause.
- The app UI and `--get-state` expose that interruption.
- Saved brightness changes only when `--save` is passed.
- The override state is owned by the running app session and follows the same resume/apply behavior as existing slider and hotkey overrides.

Before a manual/script override:

```json
{
  "scheduleActive": true,
  "scheduleInterrupted": false,
  "automationInterrupted": false
}
```

After a manual/script override:

```json
{
  "scheduleActive": true,
  "scheduleInterrupted": true,
  "automationInterrupted": true
}
```

The schedule still matches the current time, but a manual/script override is holding one or more levels. Since 2.2.15, use **Resume schedules** or **Resume app rules** in Settings, or the corresponding Resume action in the main window, to resume saved automation. Resume keeps unfinished Settings edits; Apply saves those edits separately. Source-specific Resume preserves the priority of any higher-priority app rule; it does not force a covered schedule to replace that rule.

You can also choose **Resume automation** in the main window. For a temporary script override, use the guarded `--resume-automation` command only after recording an unpaused rule and checking the expected brightness, as described above.

An interrupted schedule's hold expires when that schedule occurrence ends or changes. This state cleanup preserves the current manual levels instead of forcing an older brightness back; a later distinct schedule occurrence can take control normally. An app-rule suspension clears when no matching app rule is still running for that display (for example, after closing the app), so a later matching app launch can take control normally.

### Cooperative External Automation Mode

Use a named source such as `--source desk-light-sensor` when the script should cooperate with Display Dimmer schedules and app rules:

```powershell
DisplayDimmer.Cli.exe --set-brightness 65 --target dd_your_stable_id --source desk-light-sensor
```

With `--save` omitted, a named brightness source applies when no schedule or app rule owns brightness on the target. Otherwise it stands down and refreshes the external handoff value instead of interrupting the rule. Contrast-only and temperature-only rules leave brightness available and keep running. From 2.2.13 onward, an active unsuppressed Trigger also owns brightness and blocks a cooperative write. Adding `--save` to a named brightness request uses manual/saved override behavior instead.

## Sensor And External Automation Pattern

Decide first whether the sensor should win over Display Dimmer automation or cooperate with it.

### Sensor Wins / Manual Override

Use this mode when a script should dim or restore immediately even if a schedule or app rule is active:

```powershell
DisplayDimmer.Cli.exe --set-brightness 65 --target dd_your_stable_id --source cli
```

This behaves like moving the Display Dimmer slider or using a hotkey. It interrupts schedules and suspends app rules for the targeted display identities until you resume or reapply them, the interrupted schedule occurrence ends or changes, or no matching app rule remains running for that display.

### Cooperative Sensor

A cooperative sensor script usually works best like this:

1. Read sensor value.
2. Smooth/filter noisy input.
3. Map the value to `0-100` brightness.
4. Send `--set-brightness <value> --target <target> --source <name>` without `--save`; the app checks brightness ownership before applying it.
5. Avoid sending every tiny value change.
6. Poll `--get-state` before sending another command.
7. Enter standby when Display Dimmer automation owns brightness, or use the conservative activity-flag policy below.
8. Keep reading the sensor while standing by.
9. While standing by, refresh the latest desired value with `--update-external-brightness`.
10. Resume sensor control after Display Dimmer automation releases brightness on the target.

The following activity flags provide a conservative standby policy. They can also be true for contrast/temperature-only rules, so they do not prove brightness ownership. For channel-aware cooperation, send a named brightness request without `--save` and let the running app perform its brightness-owner check:

```json
{
  "scheduleActive": true,
  "scheduleInterrupted": false
}
```

```json
{
  "perAppActive": true,
  "perAppInterrupted": false
}
```

Do not rely only on the combined `automationInterrupted` field when deciding whether an app rule should take over. A schedule can still be interrupted while an app rule is correctly taking control.

For scripts that prefer conservative standby on any active schedule/app rule:

- If `perAppActive=true` and `perAppInterrupted=false`, stand by.
- If the sensor has already sent a command and then sees `scheduleActive=true` and `scheduleInterrupted=false`, stand by.
- While standing by, keep polling `--get-state`.
- While standing by, keep `--update-external-brightness` fresh so automation release can hand off directly to the sensor value.
- When neither an uninterrupted app rule nor an uninterrupted schedule is active, send the latest sensor brightness and take control again.
- While the sensor is active, reassert if `--get-state` shows the live brightness differs from the sensor's desired value. This covers manual slider movement while the sensor is running.

Example cooperative apply:

```powershell
DisplayDimmer.Cli.exe --set-brightness 65 --target dd_your_stable_id --source desk-light-sensor
```

Arduino example integrations:

- [Arduino light sensor](../examples/arduino-light-sensor) - cooperative sensor handoff by default.
- [Arduino motion sensor](../examples/arduino-motion-sensor) - no-motion manual override by default.

### Apply Now Versus Update Intent

Use `--set-brightness ... --source cli` when the external controller should take control immediately and interrupt Display Dimmer automation:

```powershell
DisplayDimmer.Cli.exe --set-brightness 65 --target dd_your_stable_id --source cli
```

Use `--set-brightness ... --source <name>` without `--save` when the external controller is cooperative and should stand down if Display Dimmer automation owns brightness:

```powershell
DisplayDimmer.Cli.exe --set-brightness 65 --target dd_your_stable_id --source desk-light-sensor
```

Use `--update-external-brightness` when automation currently owns brightness and the external controller only needs to keep its latest desired value fresh:

```powershell
DisplayDimmer.Cli.exe --update-external-brightness 65 --target dd_your_stable_id --source desk-light-sensor
```

`--update-external-brightness` does not move the monitor and does not interrupt schedules or app rules. It stores a short-lived external intent in the running app. When a schedule/app rule later releases that display, Display Dimmer can resume directly to the fresh external value instead of briefly restoring the last manual baseline first.

The intent is intentionally short-lived. A sensor bridge should refresh it while standing by. If the bridge exits or stops sending heartbeats, Display Dimmer falls back to normal saved/manual restore behavior.

## Task Scheduler Example

In the Task Scheduler UI, set **Program/script** to the path returned by:

```powershell
$cliPath = (Get-Command DisplayDimmer.Cli.exe -ErrorAction Stop).Source
$cliPath
```

Arguments:

```text
--set-brightness 40 --target dd_your_stable_id --source cli
```

Use "Run only when user is logged on" for display control tasks. Windows display APIs generally do not behave correctly from service/session 0 tasks.

## Watch Stream

Use:

```powershell
DisplayDimmer.Cli.exe --watch --json
```

`--watch` emits JSON Lines: one compact JSON object per line. Parse each line as a separate JSON document; do not try to parse the whole command output as one JSON array.

The stream starts with a `snapshot` event, then emits `stateChanged` only when Display Dimmer's tracked state changes. Display entries use the same fields as `--get-state`, including brightness/contrast, separate temperature value/ownership/availability, and fresh external intent. Watch envelopes advertise the running server's `apiRevision` and `capabilities` just like one-shot responses. Existing brightness automation fields do not describe temperature ownership.

Initial snapshot shape:

```json
{"apiVersion":1,"apiRevision":"1.2","capabilities":["temperature","temperature-kelvin","external-temperature","presets","list-presets","resume-automation"],"event":"snapshot","timestampUtc":"2026-09-06T00:00:00Z","state":{"automationInterrupted":false,"displays":[]}}
```

State change shape:

```json
{"apiVersion":1,"apiRevision":"1.2","capabilities":["temperature","temperature-kelvin","external-temperature","presets","list-presets","resume-automation"],"event":"stateChanged","timestampUtc":"2026-09-06T00:00:01Z","state":{"automationInterrupted":true,"displays":[]}}
```

PowerShell example:

```powershell
$cli = "DisplayDimmer.Cli.exe"

& $cli --watch --json | ForEach-Object {
    if (-not [string]::IsNullOrWhiteSpace($_)) {
        $event = $_ | ConvertFrom-Json

        if ($event.event -eq "snapshot") {
            Write-Host "Initial state: $($event.state.displays.Count) display(s)"
        }

        if ($event.event -eq "stateChanged") {
            foreach ($display in $event.state.displays) {
                Write-Host "$($display.name): brightness=$($display.brightness) mode=$($display.controlMode)"
            }
        }
    }
}
```

Sensor standby example:

```powershell
DisplayDimmer.Cli.exe --watch --json | ForEach-Object {
    if (-not [string]::IsNullOrWhiteSpace($_)) {
        $event = $_ | ConvertFrom-Json

        if ($event.state) {
            foreach ($display in $event.state.displays) {
                $perAppOwns = $display.perAppActive -and -not $display.perAppInterrupted
                $scheduleOwns = $display.scheduleActive -and -not $display.scheduleInterrupted

                if ($perAppOwns -or $scheduleOwns) {
                    Write-Host "$($display.name): stand by and send --update-external-brightness."
                } else {
                    Write-Host "$($display.name): sensor may send --set-brightness."
                }
            }
        }
    }
}
```

Notes:

- `--watch` requires `--json`.
- `--pretty` is not valid with `--watch` because JSON Lines must stay one object per line.
- `--target` is not supported for watch in this build.
- For multi-display sensors, make the standby decision per display. A fullscreen app rule on display 2 should not stop sensor control for display 1.
- The stream is local-only and uses the same current-user named pipe as one-shot commands.
- The stream reports the state Display Dimmer is already tracking. It is not guaranteed hardware readback and does not poll DDC/CI or gamma hardware directly.
- Unchanged state is coalesced, so scripts should not expect periodic heartbeat events.
- Temperature value, ownership, availability, and external freshness transitions can produce state changes. Refresh timestamps and Kelvin accumulation that does not change reported state do not produce heartbeat noise.
- If Display Dimmer is not running, the CLI returns the normal `appUnavailable` JSON error and exits.
- Stop the command with Ctrl+C or by terminating the process.

## PowerShell Tips

For manual reading, use `--pretty`:

```powershell
DisplayDimmer.Cli.exe --get-state --target all --pretty
```

For scripts, use `--json`:

```powershell
$state = DisplayDimmer.Cli.exe --get-state --target all --json | ConvertFrom-Json
```

Relative adjustments with negative numbers are supported:

```powershell
DisplayDimmer.Cli.exe --adjust-brightness -10 --target dd_your_stable_id
```

If another script asks for a CLI path, resolve the installed command:

```powershell
$cliPath = (Get-Command DisplayDimmer.Cli.exe -ErrorAction Stop).Source
```

## Troubleshooting

### Start With A Diagnostic Command

When a command does not behave as expected, rerun it with JSON:

```powershell
DisplayDimmer.Cli.exe --set-brightness 45 --target dd_your_stable_id --source cli --json --pretty
```

Check:

- `success`: overall success.
- `partial`: at least one target succeeded and at least one failed.
- `exitCode`: process result for scripts.
- `errorCode`: stable error name.
- `message`: human-readable summary.
- `results`: per-display target, mode, value, success, and error details.

### PowerShell Cannot Find DisplayDimmer.Cli.exe

Make sure Display Dimmer is installed or updated from the Microsoft Store. For display control, start the app and enable Local automation; standalone license activation does not require app startup.

Check the installed command path:

```powershell
(Get-Command DisplayDimmer.Cli.exe -ErrorAction Stop).Source
```

If this fails, check Windows app execution aliases or open Display Dimmer > Settings > General > Behavior > Advanced > Local automation and copy a command from the Local automation window.

### Display Dimmer is not running

The CLI returns exit code `2` with `errorCode: "appUnavailable"` when the local automation pipe does not exist.

Example human output (message shortened):

```text
Display Dimmer CLI error: Display Dimmer is not running, not ready, Local automation is locked, or Local automation is turned off.
```

Representative JSON output (message shortened):

```json
{
  "apiVersion": 1,
  "success": false,
  "partial": false,
  "exitCode": 2,
  "errorCode": "appUnavailable",
  "message": "Display Dimmer is not running, not ready, Local automation is locked, or Local automation is turned off.",
  "automationInterrupted": false,
  "displays": [],
  "linkedGroups": [],
  "results": []
}
```

This is a CLI-generated error, so there is no server `apiRevision` or `capabilities`. The `message` may append a transport error detail; scripts should use `exitCode` and `errorCode` instead of matching that text.

Start Display Dimmer from the Start menu or tray, open Display Dimmer > Settings > General > Behavior > Advanced > Local automation, unlock Pro if prompted, turn on **Local automation**, then run the CLI command again.

If this happens from Task Scheduler but not from a normal PowerShell window, the task is probably running in the wrong user/session. Run the task as the same Windows user as Display Dimmer and use "Run only when user is logged on".

### JSON output is missing expected fields

The CLI is probably talking to a different running app version.

The running app owns the Local automation server and response shape. Update Display Dimmer from the Microsoft Store, restart Display Dimmer, and use the CLI from the same release.

### Target not found

Run:

```powershell
DisplayDimmer.Cli.exe --list-displays
```

Then use the displayed `targetId`. Prefer a `dd_...` target ID, such as `dd_your_stable_id`, for saved scripts. If the displayed `targetId` is `display_1`, rerun `--list-displays` after display changes before relying on it.

For linked display groups, copy the group's `targetId` from `linkedGroups` in JSON output. If a linked group has no connected members, the group target can be present but fail when a command expands it.

### Partial success

For `--target all`, repeated `--target`, or linked group targets, one display can succeed while another fails.

Use:

```powershell
DisplayDimmer.Cli.exe --set-brightness 45 --target all --json --pretty
```

Then inspect each item in `results`. Common examples are a connected target with brightness control disabled, or a raw VCP command where one connected monitor has a usable DDC/CI path and another does not. Linked groups expand to currently connected members with display control enabled; absent or control-disabled members are omitted, not returned as failed results.

### Command succeeds but brightness does not move

Check the command source and automation state.

If you used a named source such as `--source desk-light-sensor` without `--save`, Display Dimmer treats the command as cooperative external automation. When an uninterrupted schedule or app rule owns brightness on the target, the command can refresh the handoff value without moving the display. From 2.2.13 onward, an active unsuppressed Trigger also owns brightness and blocks a cooperative write.

By default, `--set-brightness` acts like a manual override and can interrupt Display Dimmer automation. Pass `--source cli` when you want that intent to be explicit in a saved script:

```powershell
DisplayDimmer.Cli.exe --set-brightness 45 --target dd_your_stable_id --source cli
```

If the command uses raw VCP, remember that VCP writes do not update Display Dimmer's sliders or saved brightness/contrast state.

### Schedule resumes, then immediately pauses again

Something is still sending external brightness commands.

A sensor bridge can conservatively stand by when it sees `scheduleActive=true` and `scheduleInterrupted=false`; this also includes schedules that do not own brightness. If it keeps sending manual override commands, each command is treated as a new manual/script override and pauses the schedule again. Cooperative sensor scripts should use a named `--source <name>` and `--update-external-brightness` while standing by.

### App rule starts, then immediately pauses again

Something is still sending external brightness commands.

A sensor script can conservatively stand by when `perAppActive=true` and `perAppInterrupted=false`; contrast/temperature-only app rules can also report that state. Otherwise the next manual override command will suspend the app rule again. Cooperative sensor scripts should use a named `--source <name>` and `--update-external-brightness` while standing by.

### Temperature command is deferred, unavailable, or appears unchanged

Check the running server's temperature capabilities, `temperatureAvailable`, and each result's `temperatureDisposition`. Named temperature sources intentionally defer under temperature ownership; brightness ownership fields alone do not decide this. Use `--source cli` only for deliberate manual temperature control, or keep standby intent fresh with `--update-external-temperature`.

Compare accepted `temperature`/`requestedTemperatureKelvin` with `effectiveTemperature`. Kelvin is quantized, so a tiny relative adjustment may be accepted without changing the readout yet. Setting neutral does not resume a rule; use `--resume-temperature`. A queued save confirms scheduled persistence, not completed disk I/O. If visible output still differs from intended state, collect diagnostics rather than repeatedly writing raw monitor color controls.

### Command succeeds but hardware changes slowly

DDC/CI monitors can be slow or flaky. Display Dimmer updates its cached app state after a short coalescing window, then lets delayed hardware DDC failures flow through the existing diagnostics pipeline.

For rapid script writes, absolute brightness/contrast commands use the latest accepted value. Relative brightness/contrast adjustments preserve the pending adjustment intent before Display Dimmer applies the final value.

Temperature commits intended state within the serialized background command path and reuses the dedicated latest-wins gamma worker. Success does not wait for gamma readback, and hardware coalescing does not reorder accepted live/save/resume state changes.

### VCP command fails

VCP commands require the target monitor's DDC/CI path to respond. They do not require Display Dimmer's DDC brightness preference to be enabled, and they do not change that saved preference. `--force` allows high-impact writes after you choose a target that resolves to one display, but it does not override disconnected displays, unsupported monitor features, DDC/CI timeouts, or monitor read/write failures.

If `--list-vcp --pretty` shows `advertised=false`, Display Dimmer knows the VCP code but the monitor did not advertise it in its capabilities string. The monitor may still accept some features, but scripts should handle failure.

High-impact VCP commands such as input switching, power mode, mute/screen blank, color presets, and RGB gains require a target that resolves to exactly one display. Linked groups that expand to multiple displays are rejected for these high-impact writes.

### Watch command seems quiet

`--watch --json` emits an initial `snapshot`, then emits `stateChanged` only when Display Dimmer's tracked state changes. It is not a periodic heartbeat.

`--pretty` is not valid with `--watch`, and per-target watch filtering is not implemented in this build.

## Current Limits

Standalone license activation has its separate account/input/deployment limits above.

- The app must already be running for these display-control/API commands.
- `--target primary` is a dynamic selector, not a stable automation ID.
- `--watch` streams full state changes only in this build; per-target watch filtering is not implemented.
- Brightness commands use Display Dimmer's normal brightness path: DDC/CI when enabled and healthy, software/gamma fallback when needed.
- `--brightness-mode` can switch one `--set-brightness` command to software/gamma or DDC first; this changes the saved DDC/CI preference for that display.
- `--set-ddc` changes the saved DDC/CI preference; an enabled-to-disabled transition also sets and saves gamma brightness at a neutral 100% safety baseline.
- Contrast commands use Display Dimmer's normal software/gamma contrast path. They are live-only and do not support `--save`.
- Temperature uses the app-owned gamma color path without changing the DDC brightness preference. Kelvin input/readouts are approximate and cannot guarantee a measured color temperature or blue-light reduction amount.
- Temperature commands control values and ownership; they do not create or edit schedules or app rules.
- VCP commands are advanced DDC/CI commands. Support and values are monitor-specific. Multi-target `--set-vcp` is allowed only for numeric raw VCP `0x10`, raw DDC contrast, and monitor volume; high-impact writes stay single-display only.
- Transitions/fades are not part of v1.
- Network APIs are not part of v1.
- `dd_...` target IDs are intended for saved scripts on the same machine, but they are not a permanent cross-hardware contract.
- Normal brightness/contrast success means Display Dimmer completed the app-side apply path and updated its cached state; DDC/CI monitors can still have visible hardware latency. VCP success means the allowed DDC/CI VCP read/write call was accepted by the monitor path, not guaranteed visible hardware behavior.

## Recommended Compatible Contract

For external tools, use this small stable subset first:

```text
--list-displays --json
--get-state --target <target> --json
--set-brightness <0-100> --target <target> --source cli --json
--set-brightness <0-100> --brightness-mode gamma|ddc --target <target> --json
--adjust-brightness <-100..100> --target <target> --source cli --json
--set-ddc enabled|disabled --target <target> --json
--set-contrast <0-100> --target <target> --json
--adjust-contrast <-100..100> --target <target> --json
```

Repeat `--target` when a script should affect a specific set of displays:

```text
--set-brightness <0-100> --target <target-a> --target <target-b> --json
```

For temperature-capable API 1.1 servers, add:

```text
--set-temperature <native-value> --target <target> --json
--set-temperature <kelvin> --temperature-unit kelvin --target <target> --json
--adjust-temperature <delta-kelvin> --temperature-unit kelvin --target <target> --json
--update-external-temperature <kelvin> --temperature-unit kelvin --target <target> --source <name> --json
--resume-temperature --target <target> --json
--resume-temperature --target <target> --source <name> --json
```

Use `--save` only when you explicitly want to change saved Display Dimmer brightness or manual temperature settings. Check the running server's capabilities before using the temperature extension; integer wire protocol version `1` alone does not establish support.

Use VCP commands only for advanced monitor-specific workflows:

```text
--list-vcp --target <target> --json
--get-vcp input-source --target <target> --json
--set-vcp 0x10 70 --target <target> --json
--set-vcp ddc-contrast 50 --target <target> --json
--set-vcp input-source hdmi1 --target <single-target> --force --json
--set-vcp volume 25 --target <target-a> --target <target-b> --json
```


