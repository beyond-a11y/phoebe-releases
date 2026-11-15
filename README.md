# Phoebe (tester builds)

Phoebe checks a PDF against the PDF/UA rules that can be tested by machine, adds and repairs
tags, and saves the result as a new copy. Your original file is never changed. It does not make
a PDF compliant on its own, and a clean report is not a guarantee of accessibility: some things
need a person, and Phoebe says which.

This repository holds the installer only, no source. Download it from **Releases** and follow
the tester guide attached to the same release.

## Your documents stay on your computer

- Phoebe does not use the internet. Nothing is uploaded, and there is no tracking or usage
  reporting.
- Phoebe saves files only in the folder you choose.
- While it works, Phoebe creates a temporary folder whose name starts with `.phoebe-work-`
  inside the folder you chose. It can hold pieces of your PDF. Phoebe deletes it before it
  finishes. If Phoebe or your computer stops unexpectedly, the next start offers to clean it up.
- Windows and your security software keep their own records of file activity. Phoebe cannot
  change that.

Questions or problems: info@beyond-a11y.com

Beyond-A11y, LLC
