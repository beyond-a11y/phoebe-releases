# Phoebe: guide for IT administrators

*For people who deploy and support Phoebe on managed Windows computers.
Beyond-A11y, LLC. For Phoebe 0.0.37. Written from the code of 0.0.29 and
brought up to date for 0.0.37 on 30 December 2026; where a behaviour is not
yet measured on an installed build, it says so.*

Phoebe is a desktop program that checks PDF files for accessibility and fixes
what it can in a new copy. It runs on the computer it is installed on. It
sends no documents anywhere. For the user's own guide, see the How-To manual
(`phoebe-how-to.html` in the install folder) or `user-guide.md`, published with
each release.

Contents:

1. [System requirements](#system-requirements)
2. [Where Phoebe installs](#where-phoebe-installs)
3. [Unsigned builds](#unsigned-builds)
4. [Silent install](#silent-install)
5. [Deploying a licence](#deploying-a-licence)
6. [Network: the subscription check](#network-the-subscription-check)
7. [What Phoebe writes, and where](#what-phoebe-writes-and-where)
8. [The log](#the-log)
9. [Upgrade and uninstall](#upgrade-and-uninstall)
10. [The 30-day trial](#the-30-day-trial)
11. [Large files: time and memory limits](#large-files-time-and-memory-limits)
12. [Software bill of materials and licences](#software-bill-of-materials-and-licences)
13. [Accessibility Conformance Report](#accessibility-conformance-report)
14. [Support](#support)

## System requirements

- **Windows 10 or Windows 11, 64-bit (x64).** These are the versions Phoebe is
  built and tested for. The installer itself does not refuse older Windows
  versions, but they are not supported. The installer also runs on Windows on
  Arm (through x64 emulation); that has not been tested.
- **Microsoft Edge WebView2 Runtime.** Phoebe shows its screens in a window of
  its own, drawn by WebView2. WebView2 is part of Windows 11, and comes with
  Microsoft Edge on Windows 10. Phoebe never downloads it. If it is missing,
  Phoebe opens its screens in the default web browser instead.
- **Memory:** at least 8 GB recommended; 16 GB is better for files of more than
  about 100 pages. These figures come from a measurement on one installed build
  (peak 4.5 GB in use on a 111-page file), not from a test on an 8 GB computer.
- **Processor:** 4 cores work; more cores make long files faster.
- **Disk:** about 3 GB free for the install. The fix and check steps also need
  room in the output folder the user picks (see "What Phoebe writes").
- **No administrator rights** are needed to install or run Phoebe.
- **Nothing else to install.** The installer brings its own Python (3.12), Java
  runtime (Eclipse Temurin 21), veraPDF 1.30.3, the draft tagger and every
  model. It does not use a Python or Java already on the computer.

## Where Phoebe installs

Phoebe installs **per user**, into the user's own profile:

- `%LOCALAPPDATA%\Programs\Phoebe` (usually
  `C:\Users\<name>\AppData\Local\Programs\Phoebe`);
- or `C:\Phoebe` (the system drive's `Phoebe` folder) when the user folder's
  name has characters outside the computer's code page. The bundled Java cannot
  start from such a folder. A standard user can create `C:\Phoebe` without
  administrator rights.

An upgrade keeps the folder the earlier version used. The installer does not
offer a choice of folder.

The installer adds two Start menu entries for that user ("Phoebe" and "Phoebe
How-To manual") and an entry under Settings > Apps. It adds nothing to the
desktop, to services or to scheduled tasks.

**Per-machine install is not offered yet.** There is no install to
`Program Files` and no machine-wide setting other than the renewal switch
below. Each Windows user who needs Phoebe installs it in their own profile.
Because the program files sit in the user profile, fleets that allow programs
only from `Program Files` and `Windows` (for example the default AppLocker
rules, or a WDAC policy) will block Phoebe until it is allowed. A per-machine
install is planned, but has no date.

## Unsigned builds

Phoebe's installer and its programs are **not code-signed yet.** Signing is
planned and depends on a certificate purchase. Until then:

- Windows SmartScreen may show "Windows protected your PC" when the installer
  is opened. The user chooses **More info**, then **Run anyway**.
- Publisher rules (AppLocker, WDAC, many endpoint products) cannot allow
  Phoebe, because there is no publisher signature. Allow it by file hash or by
  path instead. Phoebe runs `pythonw.exe` and `python.exe` from
  `<install>\python`, `java.exe` from `<install>\java\...\bin`, and loads many
  libraries (`.dll`, `.pyd`) from the install folder. The hashes change with
  every release.
- Each release's notes give the installer's size and SHA-256. Check them before
  deploying:

  ```powershell
  Get-FileHash .\phoebe-<version>-setup.exe -Algorithm SHA256
  ```

If Microsoft Defender's Controlled Folder Access is on, Phoebe cannot save into
protected folders such as Documents until its programs are allowed under
**Ransomware protection** > **Allow an app**. Phoebe's message names the
programs to allow.

## Silent install

The installer is built with Inno Setup 6. Run it as the user who will use
Phoebe (in Microsoft Intune, a Win32 app with install behaviour **User**).
Run as SYSTEM or as another account, it installs into that account's profile.

| Switch | What it does |
| --- | --- |
| `/SILENT` | No wizard pages; a progress window shows. |
| `/VERYSILENT` | No windows at all. |
| `/SUPPRESSMSGBOXES` | Message boxes take their default answer. Use with `/SILENT` or `/VERYSILENT`. |
| `/LOG="<file>"` | Writes setup's log to that file. It records each Phoebe process found running and the exit code of each `taskkill` call. |
| `/LICENCE=<path>` | Copies a licence file into Phoebe's licence folder (see "Deploying a licence"). |
| `/NOCLOSEAPPLICATIONS`, `/FORCECLOSEAPPLICATIONS` | Standard Inno Setup switches. They change only the Windows Restart Manager step, not Phoebe's own stop step described below. |

Example:

```bat
phoebe-0.0.37-setup.exe /VERYSILENT /SUPPRESSMSGBOXES /LOG="%TEMP%\phoebe-setup.log" /LICENCE="\\server\share\phoebe\site.phoebe-licence"
```

A silent install does not start Phoebe afterwards.

### Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Installed. |
| 7 | Not installed, because Phoebe was still running (see below). Nothing was changed. Run setup again later. |
| 1 | Setup stopped before installing. This is the code when the file named by `/LICENCE=` does not exist: setup checks for it first and installs nothing. |
| Other codes | Inno Setup's standard codes (for example 2 or 5: the install was cancelled). |

### When Phoebe is running during an upgrade

Setup does not use PowerShell, a script host or administrator rights to stop
Phoebe. It finds the processes running from Phoebe's install folder (by
process id, never by name, so another `python.exe` or `java.exe` is never
touched), then:

1. asks Phoebe to close (`taskkill /T` without `/F`) and waits up to 30
   seconds;
2. repeats this up to 3 rounds, because a Phoebe that was just started can
   start a helper process after the first look;
3. under `/SILENT` or `/VERYSILENT`:
   - if a check or fix is in progress, setup stops nothing and ends with
     **exit code 7**;
   - if no check or fix is in progress and something is still running (an
     idle helper), setup force-stops it (`taskkill /F /T`) and waits up to 20
     seconds;
   - if Phoebe still could not be stopped after 3 rounds, setup ends with
     **exit code 7**;
4. in an interactive install, setup asks the person before force-stopping
   Phoebe. If they answer **No**, setup cannot go on; when it then ends, the
   exit code is 7.

If setup cannot ask Windows which processes are running, it goes on as if
none is; the Restart Manager step that follows still sees Phoebe's files in
use.

## Deploying a licence

Checking and fixing one file at a time is free and needs no licence. A licence
unlocks the paid feature (fixing several files at once). Three ways to give a
computer a licence:

1. **The user pastes the activation code** from the purchase email into
   Phoebe's window (or runs `phoebe activate PHB1-...`). Phoebe keeps it in
   `<install>\licence\activation.phoebe-licence`.
2. **`/LICENCE=<path>` at install.** Setup copies the file, under its own name,
   into `<install>\licence\` (adding `.phoebe-licence` to the name if it lacks
   it). The file can be a signed licence file from Beyond-A11y, or a text file
   holding an activation code. Phoebe reads every `*.phoebe-licence` file in
   that folder and uses the best one.
3. **The `PHOEBE_LICENCE` environment variable**, set to the full path of a
   licence file (for example on a file share). When it is set, Phoebe reads
   **only** that file and ignores the licence folder, including a code the
   user activated. If the file is missing, Phoebe says so and the paid feature
   stays locked.

Notes:

- Phoebe checks every licence on the computer, with Beyond-A11y's public key.
  Activating sends nothing anywhere.
- A time-limited code that is activated in the window counts its days from
  the day it was activated. The same code deployed as a file uses the dates in
  the code.
- A licence keeps working for 14 days after it ends (grace days).
- **Seats are a term of the contract.** A licence states its number of seats,
  and the screen shows it. Phoebe reports no usage to Beyond-A11y, so keep your
  own count of the people who use it.
- A **subscription code** is renewed automatically only when it was activated
  in Phoebe's window or with `phoebe activate`. A subscription code deployed
  through `PHOEBE_LICENCE` is never renewed by Phoebe: replace the file each
  period, or ask info@beyond-a11y.com for each period's code.

## Network: the subscription check

Phoebe makes **one** kind of network connection, and only for subscribers.

- **When:** when Phoebe's window starts, if the paid feature was activated on
  this computer with a subscription code, and the period that was paid for is
  over. It tries again at each start until the plan is confirmed or the grace
  days end. It never runs before the paid period is over.
- **What is sent:** the activation code, and nothing else. No document, file
  name, computer name, user name, Phoebe version or usage data. The request is
  an HTTPS `POST` with the code in a small JSON body and the User-Agent
  `Phoebe`. As with any connection, the server sees the network address it
  comes from.
- **Where:** `https://malimbeba-licensing-webhook.vercel.app/api/renew`, port
  443. For a firewall allowlist the host is
  `malimbeba-licensing-webhook.vercel.app`. Moving it to a beyond-a11y.com
  name is planned; this guide will name the new host when it moves.
- **What comes back:** a new code with a later date, or that the plan is
  unpaid or has ended. Phoebe accepts a new code only if Beyond-A11y signed it
  for the same subscription.
- **Who never connects:** the free tier, the 30-day trial, licence files, and
  a code deployed through `PHOEBE_LICENCE`.
- **It never blocks Phoebe.** The check runs beside the window, never before
  it, and waits at most 6 seconds for an answer. If it fails, nothing changes
  that day: the paid feature keeps working for the 14 grace days. Single-file
  checking and fixing never depend on it.
- **What the user sees:** the licence note on Phoebe's start screen says what
  happened: renewed, plan ended, could not be reached (naming the host to
  allow, and the grace days left), or turned off.
- **Proxies:** Phoebe uses `HTTPS_PROXY` and `NO_PROXY` when they are set,
  otherwise the Windows proxy setting (a fixed proxy server and its bypass
  list). A proxy address with a user name and password in it (Basic
  authentication) works. **Not supported:** proxy auto-configuration (PAC
  files, WPAD) and proxies that need Windows sign-in (NTLM, Kerberos). Behind
  those, the check fails quietly and the grace days apply.

### Turning the check off

Any one of these turns it off. Nothing is then sent, and the paid feature
works until the end of the code's grace days.

- the environment variable `PHOEBE_NO_RENEWAL` set to `1` (also `true`, `yes`
  or `on`);
- the registry value `DisableRenewal`, a DWORD set to `1` (any non-zero
  number), under
  `HKEY_LOCAL_MACHINE\Software\Beyond-A11y\Phoebe` or
  `HKEY_CURRENT_USER\Software\Beyond-A11y\Phoebe`.

With the check off, keep a subscription going by deploying each period's code
(ask info@beyond-a11y.com), for example through `PHOEBE_LICENCE`.

### Other network use

None. Phoebe's screens are served by Phoebe itself on `127.0.0.1` (the
computer talking to itself) on a free port, and accept no connections from
other computers. Phoebe calls no hosted AI service and downloads no models.
Its window turns off WebView2's own update checks, SmartScreen lookups and
background networking for Phoebe's process. A Process Monitor recording of the
installed 0.0.37 on 25 December 2026, over 10 scenarios, found no connection
off the computer. A subscription check was not one of those scenarios.

## What Phoebe writes, and where

**Document data** is written only inside the output folder the user chooses:

- the fixed copy, the report and the remediation record, only where the user
  says;
- while a check or fix runs, a temporary working folder named
  `.phoebe-work-...` inside that output folder. It can hold pieces of the PDF
  (the checker and the draft tagger write them while decoding fonts and
  compressed data; the tagger also writes an empty `.probe` file there). Phoebe
  deletes it before the operation finishes, on success or failure. If Phoebe
  or the computer stops mid-run, the folder can stay. At the next start Phoebe
  asks the user to pick earlier output folders so it can remove leftovers.
  Phoebe keeps no list of past folders, so it cleans only the folders the user
  picks.

**In Phoebe's install folder**, none of it document content:

| What | Where | When |
| --- | --- | --- |
| First-launch date | `state\first-launch.txt` | Written once, on the first start of the window or the first batch run. One ISO date (for example `2026-12-17`), no time, no name. Kept through upgrades. |
| Run-in-progress marker | `state\run-<process id>-<random>.phoebe-run` | While a check or fix runs. Holds the single character `1`. Deleted when the run ends; one left by a crash makes the next start offer the cleanup. |
| Writability probe | `state\probe-<process id>-<random>` | An empty file, created and deleted at once on each start, to learn whether `state` can be written. |
| Log | `state\logs\phoebe.log` and `phoebe.log.1` | While the window runs. See "The log". |
| Window profile | `state\webview2` | WebView2's profile, in private mode (no cache, cookies or history kept). Removed when the window closes. |
| Activation | `licence\activation.phoebe-licence` | When the user activates. The code and the day it was activated. Replaced by a renewed code. |
| Licence files | `licence\*.phoebe-licence` | Copied by setup from `/LICENCE=`. |

Phoebe writes nothing to the registry, the user's roaming profile or the system
temporary folder. It reads the registry only for the renewal switch and to find
the WebView2 runtime.

Outside Phoebe's control: Windows itself records file-system activity (the
file-system journal), and security software may write its own logs from
inside Phoebe's process.

Phoebe's window is drawn by Microsoft Edge WebView2, a Windows component. When
the window starts, WebView2 may ask Windows' Web Account Manager about the
Microsoft account signed in to Windows, and Windows may then update its own
sign-in caches in `%LOCALAPPDATA%\Microsoft` (TokenBroker, IdentityCache,
OneAuth). These are Windows' files; they hold no document data, and nothing
about your documents leaves the computer. This can happen whether or not Phoebe
runs as administrator.

## The log

- **Where:** `<install>\state\logs\phoebe.log`. Written only when Phoebe runs
  without a console (the Start menu entry). From a command window, the same
  lines go to the console instead.
- **Format:** UTF-8 text. Each line starts with the local time in ISO 8601
  form with its offset, for example `2026-12-17T09:41:05-05:00`.
- **Rotation:** at 2 MB the file is renamed `phoebe.log.1` (replacing the one
  before) and a new `phoebe.log` starts. At most two files of about 2 MB each.
- **What it holds:** what Phoebe did and what went wrong:
  - request lines from the window to Phoebe's local server, such as
    `phoebe-ui: GET /capabilities 200`, with no query string;
  - timing lines starting `PHOEBE-TIME`, with start and finish times, seconds,
    page count, file size in bytes and the number of findings, without the
    file's name;
  - an error that stops Phoebe or one of its threads, by its type and where in
    Phoebe's own code it happened, without the error's message.
- **What it leaves out:** file names, folder paths, query strings, document
  text and error messages (an error message can hold a path). Tests check that
  request lines carry no query string and that timing lines carry no file
  name.
- **For support:** the user can also choose **Copy details for a bug report**
  in Phoebe's window. It copies Phoebe's version, the Windows version,
  timings and the kind of the last error, never file names, paths or document
  content.

## Upgrade and uninstall

**Upgrade:** run the new installer over the old one, silently or not. Setup
stops a running Phoebe as described under "Silent install", replaces the
program files, and keeps the `state` and `licence` folders: the first-launch
date, the activation and any licence files stay. Phoebe never updates itself;
each upgrade is a new installer you deploy when you choose.

**Uninstall:** from Settings > Apps, or silently:

```bat
"%LOCALAPPDATA%\Programs\Phoebe\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES
```

(use `C:\Phoebe\unins000.exe` if Phoebe was installed there). Close Phoebe
first: the uninstaller does not run Phoebe's stop step. Uninstalling removes
the whole install folder, including `state` and `licence`. The user's own reports and fixed copies
stay where they saved them.

**Detection rule** (for Intune or another deployment tool), either of:

- the registry key
  `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall\{7D3E7B9C-0E5A-4F3B-9C8B-2A1F6E5D4C3B}_is1`,
  value `DisplayVersion` equal to the version you deployed;
- the folder
  `%LOCALAPPDATA%\Programs\Phoebe\python\Lib\site-packages\phoebe-<version>.dist-info`
  exists (setup removes the earlier version's folder of this name on upgrade).

## The 30-day trial

- The trial gives the paid feature for 30 days from the first launch on the
  computer. It needs no account, card or code, and connects to nothing.
- Upgrading keeps the first-launch date.
- Phoebe's licensing works offline, so the trial, codes and licence files go by
  the computer's own date. Keep managed computers on network time.
- When the trial ends, checking and fixing one file at a time stays free.

## Large files: time and memory limits

- **veraPDF time limit per file:** 60 seconds plus 1 second per page, never
  less than 120 seconds and never more than 3,600 seconds (one hour). For a
  file whose pages Phoebe cannot count, it estimates one page per 100 KB.
- **Java memory:** every Java process Phoebe starts gets a heap cap
  (`-Xmx`) of half the computer's memory, at least 512 MB and at most 4,096 MB.
  If the memory cannot be read, Java's own default applies.
- Measured on one computer: a 160-page file took 4.8 seconds in veraPDF, and
  an 800-page copy of it 5.7 seconds. Pages full of images and fonts take
  longer.

## Software bill of materials and licences

- Each installer ships with a CycloneDX 1.5 software bill of materials,
  `phoebe-<version>-sbom.cdx.json`, next to it. It names every bundled
  component with its version, licence and package URL, including the Python
  and Java runtimes and the model files.
- `THIRD_PARTY_LICENSES.md` (in the install folder) lists every bundled
  component and its licence. The build refuses to make an installer when a
  bundled Python package is missing from it.
- Phoebe's own code is open source under the Mozilla Public License 2.0.

## Accessibility Conformance Report

Phoebe's published Accessibility Conformance Report (VPAT 2.5, WCAG edition,
29 November 2026) covers **Phoebe 0.0.24** and the changes made for the next
build after its screen reader evaluation:
<https://github.com/beyond-a11y/phoebe-releases/blob/main/ACR-VPAT-2.5-WCAG.md>.
It has not been updated for later versions. It describes the screens as opened
in the user's own browser; from 0.0.27 Phoebe opens them in its own window.

## Support

- Email: info@beyond-a11y.com (questions, problems, security reports).
- Include the text from **Copy details for a bug report**, and, if asked,
  `state\logs\phoebe.log`. Do not send documents unless Beyond-A11y asks and
  you are free to share them.
- Hours: Monday to Friday, 9 to 5 Eastern.
- Enterprise plans: a reply within one business day (Monday to Friday). A time
  for a fix is not guaranteed.
- Free use, without a paid plan: help by email when time allows, with no
  promised timing.
- Fixes: we aim to release them within the same week, in the newest version.
  The newest release is the supported version; older versions are not patched
  separately.
- Security problems: the same address, with "Security" in the subject. They go
  to the founder and are answered as soon as possible. Please don't report them
  in public first.
