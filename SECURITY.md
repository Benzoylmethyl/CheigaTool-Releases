# CheigaTool security

## Report a security issue

[Send a private report to the maintainer](https://github.com/Benzoylmethyl/CheigaTool-Releases/security/advisories/new)

Include your CheigaTool version, Windows version, what happened and the smallest set of steps needed to reproduce it. Use a dummy file if possible. Leave out passwords, tokens, private links, personal documents and identifying screenshots. Keep security issues out of public bug reports.

Fixes ship in the [latest stable Windows x64 release](https://github.com/Benzoylmethyl/CheigaTool-Releases/releases/latest). Older releases stay available for reference. They do not receive separate patches.

## Check a download

Use the **setup.exe** file from the official release. The first installer does not have a Windows Authenticode publisher signature. Windows may show an unknown publisher. Leave Windows security protections on.

1. On the release page, find the SHA-256 digest beside the installer under **Assets**.
2. In File Explorer, open the folder where you saved the file. Open PowerShell there.
3. Run the following command, changing the filename to match the version you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\CheigaTool-0.6.0-setup.exe' | Select-Object -ExpandProperty Hash
```

The 64 characters should match the digest after `sha256:`. Capitalisation does not matter. If they differ, **do not run the file**. A matching digest tells you that your copy matches the asset on GitHub. It cannot tell you whether software is safe to run.

If you use the GitHub CLI, you can also verify the release attestation for immutable releases. Use the exact tag and matching filename.

```powershell
gh release verify-asset v0.6.0 .\CheigaTool-0.6.0-setup.exe --repo Benzoylmethyl/CheigaTool-Releases
```

## How updates work

The current Windows app checks the [official update feed](https://github.com/Benzoylmethyl/CheigaTool-Releases/releases/latest/download/latest.json). It verifies the installer signature and the signed version using the public key built into CheigaTool. If verification fails, keep your current copy and report the issue privately.

The release files ending in `.sig` and `.json` are for the updater. You only need the installer for a new PC.

## Optional AI models

The app downloads model data only when you request it. CheigaTool checks the size and SHA-256 of each model against the catalogue in the app before storing or using it. If a check fails, remove the affected model and download it again from **AI tools**. A legitimate model download never asks you to run an installer or a script.
