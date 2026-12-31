# Display Dimmer

Display Dimmer by Vantari Works lets you adjust brightness and contrast for free on **Windows and Mac**. Control a laptop screen and external monitors together, or dim just one display while the others stay unchanged.

| [Download for Windows](https://apps.microsoft.com/detail/9NBWHFCLN6CM?cid=github) | [Download for Mac](https://displaydimmer.com/install-mac) |
| :---: | :---: |
| Windows 10 and 11 | macOS 14 or later · Apple silicon and Intel |
| <sub>[![Reported Windows installs](https://badges.displaydimmer.com/windows/reported-installs.svg)](https://displaydimmer.com/privacy)</sub> | <sub>[![Reported Mac installs](https://badges.displaydimmer.com/mac/reported-installs.svg)](https://displaydimmer.com/privacy-mac)</sub> |
| <a href="https://displaydimmer.com/"><img src="docs/images/windows-main.webp" alt="Display Dimmer for Windows controlling one external monitor" width="400"></a> | <a href="https://displaydimmer.com/mac"><img src="docs/images/mac-main.png" alt="Display Dimmer for Mac adjusting two displays together" width="400"></a> |
| [Windows features](https://displaydimmer.com/) · [Release notes](https://displaydimmer.com/changelog) | [Mac features](https://displaydimmer.com/mac) · [Homebrew](#get-started-on-mac) · [Release notes](https://displaydimmer.com/mac/changelog) |

<details>
<summary>See Settings on Windows and Mac</summary>

These App rules set brightness to 70% for the browser and 50% for the code editor. Contrast and color temperature stay unchanged.

<p align="center">
  <strong>Windows</strong><br>
  <a href="docs/images/windows-app-rules.png"><img src="docs/images/windows-app-rules.png" width="630" alt="Windows Settings with Microsoft Edge at 70% and the Visual Studio rule open at 50%"></a>
</p>

<p align="center">
  <strong>Mac</strong><br>
  <a href="docs/images/mac-app-rules.png"><img src="docs/images/mac-app-rules.png" width="630" alt="Mac Settings with Safari at 70% and the Xcode rule open at 50%"></a>
</p>

</details>

Display Dimmer can change a compatible monitor’s hardware brightness directly through **DDC/CI**. If the screen is still too bright at its lowest setting, you can use software dimming to go lower on supported displays.

[Mac guides](https://displaydimmer.com/mac/guides) · [Windows Local Automation](local-automation/README.md) · [Support](https://displaydimmer.com/support)

## Display Dimmer for Mac

[![Reported Mac installs](https://badges.displaydimmer.com/mac/reported-installs.svg "Each Mac app profile that has shared usage data counts once.")](https://displaydimmer.com/privacy-mac) &nbsp; <sup>Updated twice daily</sup>

Use your MacBook and an external monitor at different brightness levels, or select **All displays** to adjust them together. Display Dimmer uses native brightness controls on supported built-in and Apple displays, DDC/CI on compatible external monitors, and software dimming where supported.

- **Free** includes brightness and contrast for each screen, hardware and software dimming, and a combined mode. Two hotkeys and idle dimming apply to all displays.
- **Pro** adds schedules, app rules, color temperature, presets, linked display groups, more hotkeys and additional triggers. You can try Pro for free and keep using the free features after the trial ends.

Pro is a one-time purchase. Mac and Windows licenses are separate. [Compare Free and Pro for Mac](https://displaydimmer.com/mac/free-and-pro)

### Get started on Mac

[Download Display Dimmer for Mac](https://displaydimmer.com/install-mac). In **Finder → Downloads**, double-click the **DMG**. Drag **Display Dimmer** to **Applications**, then eject the disk image.

Or run this command in Terminal to install the same app from our [Homebrew tap](https://github.com/VantariWorks/homebrew-tap).

```sh
brew install --cask vantariworks/tap/display-dimmer
```

Open **Display Dimmer** from **Applications** and choose the display you want to adjust.

- [Adjust an external monitor without changing your MacBook screen](https://displaydimmer.com/mac/second-monitor-brightness)
- [Dim a screen below its hardware minimum](https://displaydimmer.com/mac/screen-dimmer)
- [Choose between hardware brightness and software dimming](https://displaydimmer.com/mac/ddc-vs-gamma)
- [Troubleshoot Mac display controls](https://displaydimmer.com/mac/troubleshooting)

## Windows Monitor Brightness Control

[![Reported Windows installs](https://badges.displaydimmer.com/windows/reported-installs.svg)](https://displaydimmer.com/privacy) &nbsp; <sup>Updated twice daily</sup>

On Windows 10 and 11, Display Dimmer controls hardware brightness through DDC/CI or WMI and uses GPU gamma for software dimming. **Display Dimmer does not use a translucent desktop overlay to dim the screen.**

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

### DDC/CI and Software Dimming

- **External monitors.** DDC/CI lets Display Dimmer adjust the same brightness setting you change with the monitor’s buttons. You may need to enable DDC/CI in the monitor’s menu. Docks, adapters and KVM switches can affect support.
- **Built-in screens.** On supported laptops, Display Dimmer uses Windows Management Instrumentation (WMI) to adjust the panel’s hardware brightness.
- **Software dimming.** When hardware control is unavailable, disabled or unreliable, Display Dimmer can adjust the GPU gamma ramp. This darkens the image sent to the display while leaving its hardware brightness setting unchanged. HDR, graphics drivers and other color tools can affect the result.
- **Hardware + software.** This optional mode uses hardware brightness first. Once the display reaches its lowest hardware setting, moving the slider lower adds gamma dimming.

The standard Contrast slider adjusts the image in software. See [DDC/CI vs. gamma dimming](https://displaydimmer.com/ddc-vs-gamma) for setup instructions and examples.

### Brightness Automation

Display Dimmer can adjust monitor brightness automatically based on the time of day or the app you are using.

Schedules are useful for day and night brightness changes. App rules are useful for games, video players, design tools, presentations, and other programs that benefit from a different brightness level.

When an automation rule ends normally, Display Dimmer restores the previous brightness level so the display setup remains predictable.

A manual brightness adjustment pauses only automated brightness. Contrast and temperature continue independently. Manual contrast and temperature adjustments pause only their own level, and presets pause only the levels they include. The main window and Settings show the paused levels and offer Resume actions for saved automation. Resume keeps unfinished Settings edits. When an interrupted session ends, Display Dimmer keeps the user's current levels and allows a later automation session to take control normally.

### Global Hotkeys and Brightness Keys

Global hotkeys can adjust brightness, contrast, and display settings without opening the main app window.

Display Dimmer also supports physical brightness keys on compatible keyboards and devices.

### Local Automation

Display Dimmer Pro for Windows can be controlled locally from PowerShell, AutoHotkey, Task Scheduler, Stream Deck, Arduino sensor projects, and other tools.

Display Dimmer 2.2.12 added saved preset listing and recall to API revision 1.2, alongside guarded `--resume-automation` for returning control after a temporary brightness change. The wire protocol remains version 1. Check the running app's advertised capabilities before using each feature. An updated CLI alone does not establish support.

[View the Display Dimmer Local Automation documentation and examples](local-automation/README.md)

IT can also activate a direct-purchase Pro license with a standalone command in
the intended Windows user profile, even while the app is Free. That operation
does not require a running app or enable Local automation. See
[IT license deployment](local-automation/docs/it-license-deployment.md) and
[managed Store updates](local-automation/docs/managed-store-updates.md).

### Display Dimmer Pro

The free edition includes hardware and software brightness control and contrast adjustments. For **All displays**, it also includes idle dimming, [one schedule](https://displaydimmer.com/schedules), [one app rule](https://displaydimmer.com/app-rules) and two global hotkeys.

The optional one-time Pro upgrade for Windows includes the following features.

- More schedules and app rules
- More global hotkeys
- Per-display automation and hotkey targeting
- Saved display presets
- Linked display groups
- Unlimited color-temperature control and a blue light filter
- Advanced display controls
- All Pro themes
- CLI and local automation

You can save up to 300 schedules, 300 app rules, 300 hotkeys and 300 presets.

**No subscription.**

Existing direct-purchase Pro keys remain supported, including valid
historical keys affected by removed purchase variants. Update the app before
restoring an affected key. Use the same key to restore your purchase.

## Install Display Dimmer

- **Windows** · [Get Display Dimmer from the Microsoft Store](https://apps.microsoft.com/detail/9NBWHFCLN6CM?cid=github) (product ID `9NBWHFCLN6CM`). [GitHub releases](https://github.com/VantariWorks/display-dimmer/releases) · [Windows changelog](CHANGELOG-WINDOWS.md)
- **Mac** · [Download and install Display Dimmer for Mac](https://displaydimmer.com/install-mac). [Mac changelog](https://displaydimmer.com/mac/changelog)

## Support and Compatibility Help

[Contact support](https://displaydimmer.com/support) or email [support@displaydimmer.com](mailto:support@displaydimmer.com). For display issues, please include the following details.

- Display Dimmer version
- Windows or macOS version
- Monitor model
- Connection type, such as HDMI, DisplayPort, USB-C, dock, or adapter
- Mac model or Windows graphics adapter
- Whether HDR is enabled
- Whether DDC/CI is enabled in the monitor's built-in menu
- What happened before the issue started, such as sleep or resume, reconnecting a display, changing HDR, switching ports, or using a dock

## Compatibility Notes

- Windows 10 and Windows 11 are supported. On Mac, you need macOS 14 Sonoma or later on Apple silicon or Intel.
- The app interface is currently in English.
- Hardware brightness depends on your monitor and connection. The standard contrast slider adjusts the image in software. Advanced raw VCP controls on Windows also depend on the monitor and connection.
- Software dimming is available when hardware brightness control is unavailable or unreliable.

[Windows privacy policy](https://displaydimmer.com/privacy) · [Mac privacy policy](https://displaydimmer.com/privacy-mac) · [Privacy summary](PRIVACY.md)

## Repository Purpose

Vantari Works maintains this repository for Windows and Mac support, release notes, local automation documentation and examples. [Mac release notes](https://displaydimmer.com/mac/changelog) are available on the official website.

The Display Dimmer application source code is not currently published in this repository.
