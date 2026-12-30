# Phoebe support statement

In effect from 30 December 2026. Questions: info@beyond-a11y.com.

## What this covers

Phoebe, the PDF accessibility checker and fixer from Beyond-A11y, LLC, as
installed with Beyond-A11y's Windows installer.

## Supported systems

- Windows 10 and Windows 11, 64-bit (x64). These are the versions Phoebe is
  built and tested for.
- The Microsoft Edge WebView2 Runtime, which is part of Windows 11 and comes
  with Microsoft Edge on Windows 10. Without it Phoebe opens in the default
  web browser.
- Not supported: older Windows versions, Windows on Arm (not tested), macOS
  and Linux. Phoebe's open-source code may run elsewhere from source, but
  Beyond-A11y supports only the installed Windows build.
- Install: per user, without administrator rights. A per-machine install is
  not offered yet.

Details for IT administrators: [the admin guide](https://github.com/beyond-a11y/phoebe-releases/blob/main/ADMIN-GUIDE.md).

## Supported Phoebe versions

- Fixes are made in new releases. Phoebe never updates itself; a customer
  installs a new version when they choose.
- The newest release is the supported version. Fixes, security fixes
  included, ship in it; older versions are not patched separately.
- New releases and their notes are posted at
  https://github.com/beyond-a11y/phoebe-releases/releases.

## How to report a problem

1. Email info@beyond-a11y.com.
2. In Phoebe, choose **Copy details for a bug report** and paste the result
   into the email. It holds Phoebe's version, the Windows version, timings
   and the kind of the last error, never file names, folder paths or document
   content.
3. Say what you did, what you expected and what happened instead.
4. If Beyond-A11y asks for it, attach `state\logs\phoebe.log` from Phoebe's
   install folder. It holds no file names or document text.
5. Do not send a document unless Beyond-A11y asks and you are free to share
   it.

Security problems go to the same address, with "Security" in the subject.
Please do not report them in public first.

## What to expect after you report

- Support hours: Monday to Friday, 9 to 5 Eastern.
- Fixes: we aim to release them within the same week, in the newest version.
- Security reports go to the founder and are answered as soon as possible.
- Free use, without a paid plan: help by email when time allows, with no
  promised timing. Paid plans come first.
- Enterprise plans: a reply within one business day (Monday to Friday). A
  time for a fix is not guaranteed.

## What Phoebe does and does not claim

Phoebe checks the PDF/UA rules that veraPDF and its own rules can verify,
and flags other items for human review. It does not make a PDF compliant,
and a clean report is not a guarantee of accessibility. Support covers
Phoebe working as described in its documentation; it does not cover
certifying a document.
