# Installing Kestrel on Windows: verify first

Windows may show **“Windows protected your PC”** when a downloaded installer has insufficient reputation. The supplied 1.5.6 screenshots show **Unknown publisher**. This warning does not, by itself, establish that a file is safe or malicious.

## Before continuing

1. Download the **Windows Setup .exe** only from the [official release](https://github.com/xRedxDevilx/kestrel-clipper-releases/releases/latest). GitHub's **Source code (zip/tar.gz)** links archive this public documentation repository; they are not the installer or Kestrel's private application source.
2. Check that the version and filename match the release. For **1.5.6**, the asset is `Kestrel.Clipper.Setup.1.5.6.exe`.
3. Compare the downloaded file's SHA-256 with **SHA256SUMS.txt on the same official release**. You can use Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\Kestrel.Clipper.Setup.1.5.6.exe"
```

For 1.5.6, the expected hash is:

```text
86bc561870df81c0731ae474780a2fd53afe7390679ea0acb0787c53699c75a5
```

Adjust the path if your browser saved it elsewhere. A matching checksum confirms it matches the published file; it is not a malware-free guarantee. Future versions have different checksums.

## Understand the two screens

![Two supplied Windows warning screenshots with arrows pointing to More info, then Run anyway only after checking the official download and checksum](images/windows-install-verification.png)

**Screen 1:** Read the warning. **More info** displays the application's details.

**Screen 2:** Check the filename and publisher information. If you have verified the official download and matching checksum, trust its source, and choose to proceed, **Run anyway** starts this installer. Otherwise choose **Don't run** and contact support.

Do not continue if Windows reports malware, the hash differs, the source/details are unexpected, or you are unsure. Do not disable Defender, SmartScreen or Smart App Control, or add exclusions to install Kestrel. On managed PCs, contact your administrator if policy blocks installation.

The diagram is an annotated illustration based on the supplied 1.5.6 warning screens. Exact spacing and appearance can differ on your PC. It explains the controls; it is not a Windows endorsement or a guarantee of safety.

Original screenshots: [first warning](images/windows-warning-original.png) · [expanded file details](images/windows-warning-details-original.png).

## Why this happens and what will improve it

SmartScreen considers publisher and file reputation. The current screenshot shows an unidentified publisher. Code signing provides a verifiable publisher identity and is the recommended improvement for future releases, but even signed new files can receive reputation warnings.

See [Microsoft's explanation of SmartScreen reputation](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

Need help? Use [Whop support](https://whop.com/kestrel-clipper/kestrel-clipper-43/) or [report an installation issue](https://github.com/xRedxDevilx/kestrel-clipper-releases/issues). Include the version and warning text, not your licence key.

[Return to setup](SETUP.md) · [Download hub](../README.md)
