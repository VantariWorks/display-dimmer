# Unattended Pro activation for IT

Use the **Windows Pro license key** from your Display Dimmer purchase email.
The same command works for direct purchases paid through Stripe or PayPal and
for eligible older Lemon Squeezy keys. An order number, invoice number or
payment confirmation cannot activate Pro.

| Purchase | How to activate |
| --- | --- |
| [Windows direct checkout](https://displaydimmer.com/buy-windows) | Supply the emailed key to the CLI as shown below. |
| Earlier Windows purchase through Lemon Squeezy | Supply the original Windows key to the same command. |
| Microsoft Store | Use **Restore Pro** in the app with the purchasing Store account. |
| Display Dimmer for Mac | Activate in the Mac app. Windows and Mac licenses are separate. |

## Scope and prerequisites

- Use the matching app and CLI from the current Windows package. This guide
  covers 2.2.23. Stripe and PayPal keys require 2.2.19 or later. The command
  supports legacy Lemon Squeezy keys from 2.2.12 onward.
- The command can activate a Free installation with Local automation off.
  It runs once, without opening Display Dimmer or changing display levels.
- Run as the Windows user who will use Display Dimmer. The encrypted entitlement
  is saved in that user's profile with current-user DPAPI. Activation applies to that profile alone.
  SYSTEM, LocalService, NetworkService, anonymous identity, and unavailable or
  malformed user identity are refused.
  Running an IT tool as SYSTEM does not unlock the signed-in user's profile.
  Avoid using custom service accounts for
  activation. The CLI may accept one, but the license will belong to the service account.
- The app need not be running. If it is already running, exit and restart it after
  activation so it reloads the entitlement. The command does not restart it.
- Allow outbound HTTPS to `licenses.displaydimmer.com`. The app verifies the
  signed activation receipt before saving it. Stripe and PayPal handle payment.
  No payment credentials or provider options belong in the deployment script.
- Eligible older keys may also need access to the [Lemon Squeezy License API](https://docs.lemonsqueezy.com/api/license-api).
  Current direct keys stay with the Display Dimmer licensing service.

Plan for the Windows profiles that will actually use Pro. Activating two users
on the same computer can consume two activations. Allow for replacement PCs,
reimaging and pilot testing.

## Command forms

For deployment, pass the key through standard input.

```text
DisplayDimmer.Cli.exe --activate-license --license-key-stdin --silent
```

Send the key as one line through redirected standard input, then close input.
Interactive stdin is refused. Input is bounded to 512 characters and must arrive
within 10 seconds. Use `--json` instead of `--silent` when a structured result is
needed. Do not combine the two output modes or add display/API command options.

The convenience forms `--activate-license <key>` and
`--activate-license=<key>` are also accepted. A key passed in arguments may be
visible in process listings, command history, transcripts, and deployment logs;
use redirected stdin from the deployment system's secret store instead.

This standalone CLI operation bypasses the named pipe. It does not
change wire `apiVersion` or the Local automation capability revision. Normal
display-control commands still require the app running, Pro, and Local automation.

## PowerShell deployment helper

The function below receives a `SecureString` supplied by your deployment secret
store and invokes the CLI under the current Windows user. It never places the key
in process arguments, a key file, or output. The key necessarily exists briefly
in process memory while being written to the child process. Do not print it,
include it in a transcript, or embed it in a checked-in script.

```powershell
function Invoke-DisplayDimmerLicenseActivation {
    param(
        [Parameter(Mandatory = $true)]
        [string] $CliPath,
        [Parameter(Mandatory = $true)]
        [System.Security.SecureString] $LicenseKey
    )

    $startInfo = New-Object System.Diagnostics.ProcessStartInfo
    $startInfo.FileName = $CliPath
    $startInfo.Arguments = '--activate-license --license-key-stdin --silent'
    $startInfo.UseShellExecute = $false
    $startInfo.CreateNoWindow = $true
    $startInfo.RedirectStandardInput = $true
    $startInfo.RedirectStandardOutput = $true
    $startInfo.RedirectStandardError = $true

    $activationProcess = New-Object System.Diagnostics.Process
    $activationProcess.StartInfo = $startInfo
    $keyPointer = [IntPtr]::Zero
    try {
        if (-not $activationProcess.Start()) {
            throw 'Could not start the Display Dimmer CLI.'
        }
        # Drain both output streams so the child cannot block on a full pipe.
        $stdoutTask = $activationProcess.StandardOutput.ReadToEndAsync()
        $stderrTask = $activationProcess.StandardError.ReadToEndAsync()
        try {
            $keyPointer = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($LicenseKey)
            $activationProcess.StandardInput.WriteLine(
                [Runtime.InteropServices.Marshal]::PtrToStringBSTR($keyPointer))
        }
        finally {
            if ($keyPointer -ne [IntPtr]::Zero) {
                [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($keyPointer)
                $keyPointer = [IntPtr]::Zero
            }
            $activationProcess.StandardInput.Close()
        }
        $activationProcess.WaitForExit()
        $null = $stdoutTask.GetAwaiter().GetResult()
        $null = $stderrTask.GetAwaiter().GetResult()
        return $activationProcess.ExitCode
    }
    finally {
        $activationProcess.Dispose()
    }
}

# Supply $deploymentLicenseKey from your IT secret store as a SecureString.
# This script runs in the intended user's context, not SYSTEM.
$cliPath = (Get-Command DisplayDimmer.Cli.exe -ErrorAction Stop).Source
$activationExit = Invoke-DisplayDimmerLicenseActivation `
    -CliPath $cliPath -LicenseKey $deploymentLicenseKey

switch ($activationExit) {
    0 { 'Pro is activated or already activated. Restart Display Dimmer if it is running.' }
    1 { throw 'Activation input or arguments were invalid.' }
    4 { throw 'Run activation in the intended supported Windows user account.' }
    5 { throw 'Activation was refused or could not be persisted. Investigate without replacing the cache.' }
    7 { throw 'Activation is busy or its network result is uncertain. Reconcile before retrying.' }
    default { throw "Unexpected Display Dimmer activation exit code: $activationExit" }
}
```

The helper runs the CLI once without an automatic retry loop. Resolve the installed CLI in the intended user's environment. A device
deployment that has no user context must schedule the activation step for that
user's session or logon rather than activating a service account.

## Exit codes and safe repeat deployment

| Code | Activation meaning |
| ---: | --- |
| `0` | Activated and saved, or a valid local entitlement already has the same key. |
| `1` | Invalid arguments or key input, including stdin redirect requirements/length bounds. |
| `4` | Unsupported or unrecognized Windows account context. |
| `5` | Permanent refusal, invalid provider response, existing-cache conflict, or persistence failure. |
| `7` | Busy, stdin timeout/unavailable, cancellation, or transient network failure; the provider result may be uncertain. |

Activation output contains fixed result messages only; it does not include the
key, customer details, raw provider response, or activation instance. `--silent`
suppresses successful result output; failures still write a fixed message to
stderr. Use the process exit code for deployment decisions. The activation-specific
JSON is a CLI result, not the Local automation wire response.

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

A cross-process lock serializes cache read, activation, and save with GUI
activation for that user. Lock contention has a bounded wait. A valid same-key
cache makes repeated deployment a successful no-op. A different key or an
unreadable existing cache is refused, so deployment cannot silently overwrite
an existing entitlement or repeatedly consume seats by discarding a damaged
cache. Do not delete the cache as an automated recovery step.

If a request times out or the receipt cannot be saved, check the result
before retrying. Keep the local state intact. After fixing a storage problem,
retry the same key in the same Windows profile. If the outcome is still
uncertain, contact [Display Dimmer support](https://displaydimmer.com/support)
with the exit code and outcome. Keep the full key out of logs and tickets.

## Fleet rollout

Pilot a few profiles first. Confirm that the app shows Pro after reopening it,
then deploy in small, centrally scheduled batches. Track successful activations
against the license allowance. Pause the rollout on repeated timeouts, rate
limits or storage errors. Review uncertain results before starting another batch.

## Managed app updates

Activation leaves no resident CLI process and does not change update settings.
See [managed Store updates](managed-store-updates.md) for the difference between
in-app reminders, user-initiated installation and automatic Store updates.
