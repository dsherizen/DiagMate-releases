# DiagMate

**An AI troubleshooting assistant for Windows PCs.** Describe what's wrong in your own words, such as
"the printer prints gibberish", "Outlook keeps asking for my password" or "my monitors are in the
wrong order". DiagMate investigates the PC with read-only diagnostics, explains what it found in
plain English, and offers a fix that only runs if you approve it.

This repository holds the signed installers and update files only. Download the latest version from
**[Releases](https://github.com/dsherizen/DiagMate-releases/releases/latest)**.

## What it does

- **Investigates with read-only checks.** These cover event logs, devices and drivers, network and
  Wi-Fi, disk health and space, Windows Update, printers, Bluetooth, audio, display, power and
  battery, sign-in and clock, security software, and Microsoft 365 and Intune health.
- **Knows the common fixes.** 193 known-fix guides in 19 areas, including Outlook, Teams, OneDrive,
  printing, network, VPN, display and docks, sign-in, BitLocker and Defender. Click **Fixes** (or
  press Ctrl+K) to search them. Pick one and DiagMate first checks whether this PC has that problem.
- **Checks the PC by itself.** Click **Checkup** and DiagMate tests the PC for the problems it can
  spot without being told: a disk that is nearly full or failing, repeated crashes, a stuck print
  queue, protection that is switched off, and more. It uses no AI and changes nothing. An optional
  tray icon runs a few of these checks in the background and tells you when it spots a problem.
- **Proves the fix worked.** After a fix from the library, DiagMate runs the same test again and
  says plainly whether the problem is gone.
- **Explains instead of guessing.** Each case ends with a short verdict: what's going on, how sure
  it is, the evidence, and what to do next.

## What it changes, and when

- **Nothing without your approval.** Every change is shown first as the exact script, with a risk
  rating (low, medium or high) and a plain explanation. It runs only after you click Approve.
- **Most fixes can be undone.** Where a change can be reversed, the undo is saved and one click
  puts it back.
- **Read-only means read-only.** Diagnostics pass through a guard that blocks any command it
  can't prove only reads information.
- **Optional user mode.** With an admin password set, everyday users can investigate and apply
  simple fixes, but not admin-level or high-risk ones.

## What leaves your PC

- **To the AI service you choose.** Your messages and the diagnostic results go to that service, so
  DiagMate can reason about them: Anthropic, OpenRouter, or your own AI server (LM Studio or
  Ollama) if you set one up. Results can include the computer name, user names, device and printer
  names, installed programs and event-log text.
- **To GitHub, to check for updates.**
- **Nothing else.** There's no telemetry or tracking.
- **Your API key stays local.** It's stored encrypted for your Windows account.

## Requirements

- Windows 11, 64-bit.
- An API key from [Anthropic](https://console.anthropic.com) or [OpenRouter](https://openrouter.ai),
  or an AI server on your network. You pay the AI service for what you use.

## Install

1. Download `DiagMate-Setup-vX.Y.Z-x64.exe` from the latest release.
2. Windows SmartScreen may say it "protected your PC". The installer is signed with DiagMate's own
   certificate rather than a paid one, so click **More info**, then **Run anyway**.
3. Start DiagMate and enter your API key when asked.

**Silent install** (for RMM tools such as Datto, NinjaOne or Intune):
`DiagMate-Setup-vX.Y.Z-x64.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /ALLUSERS`

**Updates.** DiagMate checks for updates and asks before installing one. It only accepts an
installer signed with the same certificate as the copy you're running.

**Each release also includes:**
- `ALLOWLIST.txt` and `ALLOWLIST-hashes.csv`: the certificate, folders and file hashes that
  security tools such as ThreatLocker or Acronis need to allow DiagMate.
- `DiagMate-CodeSigning.cer`: the public signing certificate.
- `latest.json`: the update feed, including the installer's SHA256.

## Good to know

DiagMate is provided as is. Approved fixes change real system settings: read each one before you
approve it, and keep backups of anything important. Many of the known-fix guides are new, so if a
fix doesn't help, DiagMate keeps investigating, and nothing is changed without you.
