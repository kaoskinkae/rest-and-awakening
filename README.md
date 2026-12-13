# Diagnosing instant wake on Haswell

> **Original work and credits**
>
> Thanks to the **Hackintosh Spain** contributor who explained the paired XHC rename and replacement method. Their name was not recorded in the original notes. For background, see **[Dortania’s instant wake guide](https://dortania.github.io/OpenCore-Post-Install/usb/misc/instant-wake.html)**.

[![focus · Haswell](https://img.shields.io/badge/focus-Haswell-166b72?style=flat)](https://github.com/kaoskinkae/rest-and-awakening#readme)

My Haswell system with an **iMacPro1,1** SMBIOS and a **Radeon RX 560** appeared unable to sleep. The first question was whether sleep was blocked or the machine woke immediately.

## Compare the evidence

```bash
pmset -g assertions
pmset -g log | grep -E 'Sleep|Wake' | tail -n 40
```

The first command shows current power assertions. The second shows recent sleep and wake events. Compare timestamps around a single sleep attempt. An assertion and a wake event point to different stages of the problem.

## What I tried

An initial suggestion from ChatGPT led me to test `SSDT-Mouse-Keyboard.aml`. It did not resolve the issue. A contributor on Hackintosh Spain then explained why the XHC example paired two changes.

| Component | Role in the example |
| --- | --- |
| XHC-specific rename patch | Renames the original `_PRW` to `XPRW` so the name is available |
| `SSDT-XHCSPRW.aml` | Supplies replacement wake behavior at the matching controller path |

![Screenshot](https://github.com/user-attachments/assets/6d37f0a3-b3fd-4e5a-b988-c0d596911523)

![Screenshot](https://github.com/user-attachments/assets/3cb94abd-8f71-40ce-9ac3-da81d94de4f2)

## Before testing

Inspect the source against your own ACPI tables. Avoid a global rename. Keep a bootable backup and a way to wake the machine without USB. Test the pair together, repeat the log check and verify normal wake still works. If it fails, revert both changes.

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
