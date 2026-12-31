# Phoebe by Beyond A11y

Phoebe is a PDF accessibility checker and remediation tool for Windows. It checks a PDF against
the PDF/UA rules that can be tested by machine, adds and repairs tags, and saves the result as a
new copy. Your original file is never changed. It does not make a PDF compliant on its own, and
a clean report is not a guarantee of accessibility: some things need a person, and Phoebe says
which.

## Get Phoebe

1. **Get a code.** Start a 30-day evaluation or buy a licence through
   [beyond-a11y.com](https://www.beyond-a11y.com). Your activation code arrives by email.
2. **Download the installer** from the latest release under **Releases** on this page. It installs
   for your Windows user account and doesn't need administrator rights. Everything Phoebe needs
   (Java, veraPDF, the tagger and its models) is included.
3. **Activate.** Paste the code into **Activation code** on Phoebe's start screen and choose
   **Activate**.

Each release lists the installer's size and SHA-256, so you can check your download.

This repository holds the installer and its documents. Phoebe's own source code (MPL 2.0) is installed with
it; each release lists where to get the source of the components it bundles.

## Your documents stay on your computer

- Phoebe sends none of your documents anywhere. Nothing is uploaded, and there is no
  tracking or usage reporting. Its only network use is for subscribers: when a paid
  period is over, it sends the activation code, and nothing else, to Beyond-A11y to
  confirm the plan is still paid. The free tier and the 30-day trial never connect.
- Phoebe saves files only in the folder you choose.
- Phoebe's window is drawn by Microsoft Edge WebView2, a Windows component.
  When the window starts, WebView2 may ask Windows' Web Account Manager
  about the Microsoft account signed in to Windows, and Windows may then
  update its own sign-in caches in `%LOCALAPPDATA%\Microsoft` (TokenBroker,
  IdentityCache, OneAuth). These are Windows' files; they hold no document
  data, and nothing about your documents leaves the computer. This can
  happen whether or not Phoebe runs as administrator.
- While it works, Phoebe creates a temporary folder whose name starts with `.phoebe-work-`
  inside the folder you chose. It can hold pieces of your PDF. Phoebe deletes it before it
  finishes. If Phoebe or your computer stops unexpectedly, the next start offers to clean it up.
- Windows and your security software keep their own records of file activity. Phoebe cannot
  change that.

## Accessibility

Phoebe's own screens, its saved report and its remediation record are built to WCAG 2.2 AA. The [Accessibility Conformance Report](ACR-VPAT-2.5-WCAG.md) (VPAT 2.5, WCAG edition, 30 December 2026) covers Phoebe 0.0.37 and shows every WCAG 2.2 Level A and AA criterion supported or not applicable, except 1.4.4 Resize Text, which is partially supported.

## Support

Questions, problems or licensing: info@beyond-a11y.com

- [Support terms](SUPPORT.md): hours, response times and supported versions.
- [Guide for IT administrators](ADMIN-GUIDE.md): requirements, silent install, licences, network use and what Phoebe
  writes.
- Monthly, annual and Enterprise (25 seats) plans:
  [Phoebe on beyond-a11y.com](https://www.beyond-a11y.com/product-page/phoebe-by-beyond-a11y).

Beyond-A11y, LLC
