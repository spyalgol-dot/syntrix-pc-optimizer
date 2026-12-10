# Syntrix PC Optimizer

A clean, modern Windows tool to clear junk, free RAM, manage startup, watch your system live — and tune your games.

## Download

**[⬇ Download the latest installer](../../releases/latest)** (Windows 10/11, 64-bit)

- `Syntrix-Setup.exe` — installer
- `Syntrix-Setup.exe.sha256` — SHA-256 checksum, to check your download is genuine

To verify the installer, run this in PowerShell in your Downloads folder and compare the result with the `.sha256` file:

```powershell
Get-FileHash .\Syntrix-Setup.exe -Algorithm SHA256
```

## What's inside

- **Junk Cleaner**, **System Monitor** (CPU / RAM / disk / GPU, network, GPU temperature), **manual RAM optimize** and **Startup Manager**
- **Disk Space Analyzer** — find the biggest folders and files, delete safely to the Recycle Bin
- **Repair** — run installed apps' own repair, DISM + SFC, and one-click fixes (restart Explorer, reset Store cache, flush DNS, reset network, reset Windows Update)
- **Diagnostics** — finds what is actually costing you latency and stutter (refresh rate, game settings, Game DVR, power plan and more), with **Fix**, **Fix all** (creates a restore point first) and **Undo fixes**
- **Games** — per-game tweaks, with clear warnings on tweaks that can cause stutter
- **In-app updates** that check each update's checksum before installing

## Free vs Pro

**Free, forever:** Junk Cleaner (all categories), System Monitor, manual RAM optimize, Startup Manager.

**[Syntrix Pro](https://playstix.gumroad.com/l/htpdy)** (subscription): per-game optimization profiles, auto-apply on game launch, and automatic RAM optimization. Subscribe, then enter your license key in the app under **Upgrade to Pro**.

## Is this safe? (Why Windows / Norton may warn you)

Syntrix is a brand-new app from an independent developer and isn't code-signed yet, so **Windows SmartScreen** and some antivirus (e.g. **Norton**) may show an "unknown publisher" warning the first time you run it. **This is a reputation warning for a new unsigned file — not a virus detection.** The app has **no bundled software, no ads, and no telemetry**. It only goes online to check for Syntrix updates on GitHub and, if you use Pro, to verify your license. You can scan the installer yourself on [VirusTotal](https://www.virustotal.com).

- **SmartScreen:** click **More info → Run anyway**.
- **Norton:** if it's quarantined, open Norton → **Security History** → find Syntrix → **Restore & exclude**, or add `C:\Program Files\Syntrix PC Optimizer` to Norton's exclusions.

Code signing to remove these warnings is on the roadmap.

See [EULA](EULA.txt) and [Privacy Policy](PRIVACY.md).
