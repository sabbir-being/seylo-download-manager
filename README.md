<p align="center">
  <img src="logo.svg" width="96" height="96" alt="SDM logo">
</p>

<h1 align="center">SDM, Seylo Download Manager</h1>

<p align="center">
  Fast, resumable downloads for Windows and Android, with a browser extension that sends your downloads and videos straight to SDM.
</p>

<p align="center">
  <a href="https://github.com/sabbir-being/seylo-download-manager/releases/latest/download/SDM-Setup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sabbir-being/seylo-download-manager/releases/download/android-v0.3.1/SDM-0.3.1.apk"><b>Download for Android</b></a>
  &nbsp;·&nbsp;
  <a href="https://seylo.chat/sdm">seylo.chat/sdm</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sabbir-being/seylo-download-manager/releases">All versions</a>
</p>

---

## What it does

- **Faster downloads.** Each file is split into parts that download over several connections at once.
- **Pause and resume.** Stop any time, close SDM or restart your PC, and continue where it stopped.
- **Videos from popular sites.** Paste a video page link or use the button on the video, then pick the quality, from 1080p down to audio only (MP3).
- **Browser extension.** Takes over downloads in Chrome, Edge, Brave, Opera and Vivaldi, adds "Download with SDM" to links, and puts a download button on videos.
- **Queue and scheduler.** Run downloads at night, limit how many run at once, and set a speed limit.

## Install

1. Download **[SDM-Setup.exe](https://github.com/sabbir-being/seylo-download-manager/releases/latest/download/SDM-Setup.exe)** and run it. It installs for your Windows user only and does not need administrator rights.
2. Windows may show **"Windows protected your PC"**, because SDM is new and not yet code-signed. Click **More info**, then **Run anyway**.
3. Open SDM and click **Set up** on the "Connect your browser" banner. SDM walks you through adding its extension to your browser in about a minute.

**Needs:** Windows 10 or 11, 64-bit.

Everything SDM needs comes in the installer, including the tools for HD video and MP3, so it works straight away. SDM also starts with Windows and waits in the tray, so the browser can always hand downloads to it (you can turn this off in Settings).

## Android

1. On your phone, download **[SDM-0.3.1.apk](https://github.com/sabbir-being/seylo-download-manager/releases/download/android-v0.3.1/SDM-0.3.1.apk)** and open it.
2. Android asks to allow **Install unknown apps** for your browser the first time. Allow it, go back, and tap **Install**.
3. To download, tap **Share** in YouTube, Facebook, Chrome or any app and pick **SDM**. Or open SDM and tap **Add link**.

Files are saved in **Downloads/SDM**. SDM checks for a new version each time you open it and shows an **Update** button.

**Needs:** Android 8 or newer, 64-bit (almost every phone from the last several years).

## Updating

SDM updates itself. When a new version is out, it shows **"SDM x.y is ready"** with what is new; click **Update now** and it installs and restarts in a moment. Your downloads and settings stay. Every update is signed by Seylo, and SDM refuses anything else.

If SDM then says the browser extension needs a reload, open your browser's extensions page and click the reload arrow on **SDM Integration**.

Using version 0.2.x? It cannot update itself yet: install the newest version once from the link above.

## Check your download

Each release lists the SHA-256 of `SDM-Setup.exe` in `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\SDM-Setup.exe -Algorithm SHA256
```

## Notes

- SDM downloads only what you ask it to. Downloads offered by the browser always show a confirmation window first.
- Protected streaming services (paid movie and music services with copy protection) are not supported.
- Download only what you have the right to. Many sites' terms limit downloading.
- SDM is not affiliated with any of the sites or browsers mentioned.
- SDM includes FFmpeg (LGPL) and yt-dlp (Unlicense). Licences and source links are in `THIRD-PARTY-NOTICES.txt` in SDM's install folder.

Made by [Seylo](https://seylo.chat).
