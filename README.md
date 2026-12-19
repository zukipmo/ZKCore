# ZKCore

**Performance Without Compromise.**

ZKCore is a Windows 10 and 11 optimizer for gaming PCs. It reads your hardware, shows exactly what each setting would change, applies only what you approve, checks that every change really took effect, and can undo any of them.

**[Download the latest version](../../releases/latest)**  ·  [Discord](https://discord.gg/YaatBFzsa)  ·  [TikTok @zukipmo](https://www.tiktok.com/@zukipmo)

---

## What it does

- **Quick optimize.** Pick a profile (Balanced, Competitive or Extreme) or run a Smart Scan, which looks at your hardware, your Windows version and whether the PC is a desktop or a laptop, then recommends the settings that suit it and gives the reason for each one.
- **You review everything first.** Every change is listed with a tick box before anything is applied. Preview mode shows what would change and changes nothing.
- **Game profiles.** A saved set of settings for VALORANT, Fortnite, Counter-Strike 2, Rocket League and any game you add. Profiles can be exported and shared.
- **Setting pages.** CPU, graphics, network, background apps, input, privacy, Windows clean-up and look-and-feel preferences, each setting with what it does, what it costs and a switch.
- **Benchmark.** Record frame rate, 1% lows and frame times before and after a change and compare the two runs. It uses Intel's PresentMon, which you add once; the page shows how.
- **Diagnostics.** Live temperatures, clock speeds, memory and fan readings where the PC provides them, drive health, installed driver versions with links to the makers' download pages, a mouse polling rate test and a connection test.
- **Restore.** A full history of every change with the values before and after, and an Undo button for each.

## Safety

- **Restore point first.** Before the first change on a PC, ZKCore creates a Windows restore point named `ZKCore` and confirms that Windows really has it. If it cannot be made, nothing is changed.
- **Original values are recorded.** Each setting can be put back by itself, or all of them at once.
- **Every change is verified.** A setting that did not hold is reported as failed, never as applied.
- **Laptops are protected.** Settings that hurt battery life or sleep are blocked on laptops, and the ones that need caution are marked.
- **Conflicts are caught.** Settings that work against each other are explained before anything is applied.

ZKCore never disables or changes Windows Defender, the firewall, Windows Update, Secure Boot, the TPM or the page file. It applies no overclock. It does not touch game files, inject into games or interact with anti-cheat software such as Vanguard, Easy Anti-Cheat or BattlEye. It loads no kernel driver.

A separate **Risky tweaks** page holds optional tweaks that can break things you rely on. They sit behind a permanent warning, each one lists its risk, and none of them is ever applied by a profile, a scan or any automatic step.

## What it will not show you

- **No invented readings.** A sensor the PC does not provide reads "Not available" with the reason.
- **No tracking.** There is no account and no telemetry. ZKCore uses the network only to check this page for a new version, to download an update when you ask for it, to run the connection test, and to open links in your browser.

## Install

1. Download `ZKCore.exe` from the [latest release](../../releases/latest).
2. Run it. It asks for administrator rights because it changes Windows settings.

Nothing else needs to be installed. ZKCore runs on 64-bit Windows 10 and Windows 11, with NVIDIA, AMD or Intel graphics.

**Windows may warn you the first time.** ZKCore is not yet signed with a paid publisher certificate, so Windows can show "Windows protected your PC" with an unknown publisher. Choose **More info**, then **Run anyway**. The next section shows how to check that the file is the real one first.

## Check your download

Every release lists the SHA-256 fingerprint of its `ZKCore.exe` and a VirusTotal scan of that exact file. To compare, open PowerShell in the folder with the download and run:

```
Get-FileHash .\ZKCore.exe
```

If the result matches the fingerprint in the release notes, the file is the one published here. If it does not match, delete it and tell us in the Discord.

Only download ZKCore from this page. Copies from anywhere else are not official.

## Updates

When a new version is published here, ZKCore shows a notice with the release notes. If you choose to download it, the file is checked against the fingerprint published with the release and kept only if it matches.

## Status

ZKCore is an early release. It has been run on four PCs so far: two with NVIDIA graphics, one with AMD graphics, and a laptop. It has gone well each time. Intel graphics have not been tried yet, so if something does not work on your PC, the Discord is the place to report it.

## Community

- Discord: <https://discord.gg/YaatBFzsa>
- TikTok: [@zukipmo](https://www.tiktok.com/@zukipmo)

## License and credits

Copyright (c) 2026 ZKCore. All rights reserved. ZKCore is not open source: you may use it, but you may not share modified copies, rename it or sell it.

- Frame capture uses [PresentMon](https://github.com/GameTechDev/PresentMon) by Intel (MIT license).
- Some setting values come from [WinUtil](https://github.com/ChrisTitusTech/winutil) by Chris Titus Tech (MIT license).

Made by zukipmo.
