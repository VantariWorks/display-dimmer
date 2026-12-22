# Display Dimmer

**Official GitHub repository for Display Dimmer by Vantari Works.**

Display Dimmer lets you adjust brightness and contrast on Windows 10 and Windows 11. It can change a display’s hardware brightness directly through DDC/CI or WMI, or dim the image using GPU gamma. **Display Dimmer for Windows does not use a translucent desktop overlay to dim the screen.**

[Official website](https://displaydimmer.com/) · [Microsoft Store](https://apps.microsoft.com/detail/9NBWHFCLN6CM?cid=github) · [Releases](https://github.com/VantariWorks/display-dimmer/releases) · [Local Automation](local-automation/README.md) · [Support](https://displaydimmer.com/support)

![Display Dimmer Windows monitor brightness and contrast controls in the light theme](docs/images/light-theme-ui-image.png)

## Windows Monitor Brightness Control

Use the same brightness slider for a laptop screen and an external monitor, even when they use different dimming methods. You can choose the method for each screen in **Settings → Displays**.

### Features

- Adjust brightness and contrast for built-in screens and external monitors
- Control individual displays or all displays together
- Preserve relative brightness levels when adjusting all displays
- Control hardware brightness on compatible external monitors (DDC/CI) and built-in screens (WMI)
- Use software dimming on its own or combine it with hardware brightness
- Preview color temperature for 30 minutes a day with Free or use it without a time limit with Pro
- Enable or disable DDC/CI separately for each display
- Schedule brightness changes and create app-specific or fullscreen rules
- Dim screens automatically after a period of inactivity
- See which automated levels a manual change has paused, and resume saved schedules or app rules from the main window or Settings
- Browse compact schedule, app-rule, and hotkey cards that expand for editing
- Save brightness, contrast, and temperature combinations as Pro presets
- Recall presets from the main window, tray, hotkeys, schedules, app rules, or command line
- Choose which levels a custom schedule or app rule changes
- Scroll over the tray icon to adjust the selected displays in 5% steps
- Use global hotkeys for brightness, contrast, and display actions
- Use supported physical brightness keys
- Use CLI and local automation with PowerShell, AutoHotkey, Task Scheduler, Stream Deck, and other tools
- Start with Windows and reapply brightness on launch
- Run quietly from the Windows system tray
- Choose from light, dark, system, and additional Pro themes

## DDC/CI and Software Dimming

- **External monitors.** DDC/CI lets Display Dimmer adjust the same brightness setting you change with the monitor’s buttons. You may need to enable DDC/CI in the monitor’s menu. Docks, adapters and KVM switches can affect support.
- **Built-in screens.** On supported laptops, Display Dimmer uses Windows Management Instrumentation (WMI) to adjust the panel’s hardware brightness.
- **Software dimming.** When hardware control is unavailable, disabled or unreliable, Display Dimmer can adjust the GPU gamma ramp. This darkens the image sent to the display while leaving its hardware brightness setting unchanged. HDR, graphics drivers and other color tools can affect the result.
- **Hardware + software.** This optional mode uses hardware brightness first. Once the display reaches its lowest hardware setting, moving the slider lower adds gamma dimming.

The standard Contrast slider adjusts the image in software. See [DDC/CI vs. gamma dimming](https://displaydimmer.com/ddc-vs-gamma) for setup instructions and examples.

## Brightness Automation

Display Dimmer can adjust monitor brightness automatically based on the time of day or the app you are using.

Schedules are useful for day and night brightness changes. App rules are useful for games, video players, design tools, presentations, and other programs that benefit from a different brightness level.

When an automation rule ends normally, Display Dimmer restores the previous brightness level so the display setup remains predictable.

In Display Dimmer 2.2.15, a manual brightness adjustment pauses only automated brightness; contrast and temperature continue independently. Manual contrast and temperature adjustments pause only their own level, and presets pause only the levels they include. The main window and Settings show the paused levels and offer Resume actions for saved automation. Resume keeps unfinished Settings edits. When an interrupted session ends, Display Dimmer keeps the user's current levels and allows a later automation session to take control normally.

## Global Hotkeys and Brightness Keys

Global hotkeys can adjust brightness, contrast, and display settings without opening the main app window.

Display Dimmer also supports physical brightness keys on compatible keyboards and devices.

## Local Automation

Display Dimmer Pro can be controlled locally from PowerShell, AutoHotkey, Task Scheduler, Stream Deck, Arduino sensor projects, and other tools.

Display Dimmer 2.2.12 adds saved preset listing and recall to API revision 1.2, alongside guarded `--resume-automation` for returning control after a temporary brightness change. The wire protocol remains version 1. Check the running app's advertised capabilities before using each feature; an updated CLI alone does not establish support.

[View the Display Dimmer Local Automation documentation and examples](local-automation/README.md)

IT can also activate a direct-purchase Pro license with a standalone command in
the intended Windows user profile, even while the app is Free. That operation
does not require a running app or enable Local automation. See
[IT license deployment](local-automation/docs/it-license-deployment.md) and
[managed Store updates](local-automation/docs/managed-store-updates.md).

## Display Dimmer Pro

The free edition includes hardware and software brightness control and contrast adjustments. For **All displays**, it also includes idle dimming, [one schedule](https://displaydimmer.com/schedules), [one app rule](https://displaydimmer.com/app-rules) and two global hotkeys.

Display Dimmer Pro is an optional one-time upgrade that unlocks:

- More schedules and app rules
- More global hotkeys
- Per-display automation and hotkey targeting
- Saved display presets
- Linked display groups
- Unlimited color-temperature control and a blue light filter
- Advanced display controls
- All Pro themes
- CLI and local automation

Schedules, app rules, and hotkeys each have a 300-item safety limit; the preset
library supports up to 300 saved presets.

**No subscription.**

Existing direct-purchase Pro keys remain supported in 2.2.12, including valid
historical keys affected by removed purchase variants. Update the app before
restoring an affected key; use the same key rather than purchasing again.

## Install Display Dimmer

Display Dimmer is available from the Microsoft Store:

[Download Display Dimmer for Windows](https://apps.microsoft.com/detail/9NBWHFCLN6CM?cid=github)

Microsoft Store product ID: `9NBWHFCLN6CM`

- [View GitHub releases](https://github.com/VantariWorks/display-dimmer/releases)
- [View the changelog](CHANGELOG.md)

## Support and Compatibility Help

For help with Display Dimmer, monitor compatibility, DDC/CI, software dimming, or other issues:

- [Display Dimmer support](https://displaydimmer.com/support)
- [Privacy policy](https://displaydimmer.com/privacy) | [PRIVACY.md](PRIVACY.md)
- Email: support@displaydimmer.com

When reporting a monitor-control issue, please include:

- Display Dimmer version
- Windows version
- Monitor model
- Connection type, such as HDMI, DisplayPort, USB-C, dock, or adapter
- GPU or graphics adapter
- Whether HDR is enabled
- Whether DDC/CI is enabled in the monitor's built-in menu
- What happened before the issue started, such as sleep or resume, reconnecting a display, changing HDR, switching ports, or using a dock

## Compatibility Notes

- Display Dimmer is currently available for Windows 10 and Windows 11.
- The app interface is currently in English.
- Hardware brightness and advanced raw VCP controls depend on the monitor and display path. The app's normal contrast control is software-based.
- Software dimming is available when hardware brightness control is unavailable or unreliable.

## Repository Purpose

This repository is maintained by Vantari Works for Display Dimmer support information, release notes, local automation documentation, and other public resources.

The Display Dimmer application source code is not currently published in this repository.
