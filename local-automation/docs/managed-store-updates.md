# Managed Microsoft Store updates

This guide covers Display Dimmer for Windows from 2.2.21 onward.

## What Display Dimmer does

Starting in 2.2.21, you can install an available Microsoft Store update from
Display Dimmer. The app reopens after a successful installation. When the
in-app path is unavailable, you can check the Microsoft Store directly.

Three things affect when a user sees an update.

- **Reminder.** Display Dimmer checks [the announced Windows version](https://displaydimmer.com/latest-version.txt)
  at most once in 24 hours during normal use. Users can postpone a reminder or
  dismiss it for that version.
- **Availability.** Microsoft Store determines which package it can offer this
  device. During a gradual rollout, a newer release can appear in the changelog
  before a particular device receives it.
- **Automatic updates.** Windows can independently update Store apps. Dismissing
  a Display Dimmer reminder does not turn off Store updates.

Display Dimmer does not block use or revoke Pro at a mandatory update
deadline. Microsoft describes how apps can enforce the [mandatory update flag](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/package-updates-from-store#mandatory-package-updates).

## Managed controls

On supported managed Windows Pro, Enterprise, Education and IoT Enterprise
devices, the IT administrator can configure either:

- MDM: `./Device/Vendor/MSFT/Policy/Config/ApplicationManagement/AllowAppStoreAutoUpdate`
  with integer value `0` (not allowed).
- Group Policy: enable **Computer Configuration > Administrative Templates >
  Windows Components > Store > Turn off Automatic Download and Install of updates**.

These control automatic updates for Store apps on the device; they do not pin
only Display Dimmer to a selected version. Check OS/management support and the
organization's other app-update requirements before applying them. An MDM or
deployment tool's explicit app install/update action is a separate management
decision; this guide does not promise to block it.

After disabling automatic Store updates, plan how IT will deliver updates.
The app can still display a reminder. Check which manual update paths your
organization permits before relying on this policy for a controlled rollout.

## Activation is separate

The one-shot IT activation command works before Pro or Local automation is
enabled and does not enable an updater or resident CLI process. It saves the
license only for the invoking Windows user. If the GUI is already open, restart
it after successful activation. Plan seats per activated user profile and pace
new activations centrally; consult [IT license deployment](it-license-deployment.md)
alongside this page.

## Sources

- [Microsoft: mandatory package updates](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/package-updates-from-store#mandatory-package-updates)
- [Microsoft: AllowAppStoreAutoUpdate scope and values](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-applicationmanagement#allowappstoreautoupdate)
- [Microsoft: packaged-app Group Policy](https://learn.microsoft.com/en-us/windows/msix/group-policy-msix#turn-off-automatic-download-and-install-of-updates)
