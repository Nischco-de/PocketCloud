<p align="center">
  <a href="https://github.com/Nischco-de/PocketCloud">
    <img src="assets/logo.png" width="140" alt="PocketCloud logo">
  </a>
</p>

<h1 align="center">PocketCloud</h1>

<p align="center">
  <b>Your own cloud, running on an Android phone.</b><br>
  Files, photo backup and chat for the whole family. Everything stays on your phone.
</p>

<p align="center">
  <a href="https://discord.gg/BQBBERbDX"><img src="https://img.shields.io/badge/Discord-Join%20the%20server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Discord server"></a>
  <a href="https://www.youtube.com/@PocketCloudOriginal"><img src="https://img.shields.io/badge/YouTube-PocketCloud-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="PocketCloud on YouTube"></a>
  <a href="mailto:PocketCloud12@proton.me"><img src="https://img.shields.io/badge/Support-PocketCloud12%40proton.me-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email support"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.11%20Beta-orange" alt="Version 0.11 Beta">
  <img src="https://img.shields.io/badge/Android-8%2B-3DDC84?logo=android&logoColor=white" alt="Android 8+">
  <img src="https://img.shields.io/badge/Kotlin-no%20runtime%20libraries-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin, no runtime libraries">
  <img src="https://img.shields.io/badge/HTTPS-own%20certificate-2ea44f" alt="HTTPS with own certificate">
  <img src="https://img.shields.io/badge/2FA-TOTP-2ea44f" alt="Two-factor login">
  <a href="https://discord.gg/BQBBERbDX"><img src="https://img.shields.io/badge/chat-on%20Discord-5865F2?logo=discord&logoColor=white" alt="Chat on Discord"></a>
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> •
  <a href="#features">Features</a> •
  <a href="#security">Security</a> •
  <a href="#tech">Tech</a> •
  <a href="#watch-the-guide">Video guide</a> •
  <a href="#community-and-support">Community</a>
</p>

<p align="center">
  <img src="assets/social-preview.png" width="720" alt="PocketCloud">
</p>

---

PocketCloud turns an Android phone into a small cloud server for your home, similar to Nextcloud. Open it in the browser, in the native Android app, or as a network drive in Windows Explorer. No account with any provider, nothing sent to anyone else's servers.

> 🚧 **Status:** Beta 0.11. The source code will be published here later. For now, this repository describes what the project does.

<p align="center">
  <img src="screenshots/files.png" alt="Personal files">
</p>

## Watch the guide

A 5-minute walkthrough: what PocketCloud is and how to set it up.

<p align="center">
  <a href="https://youtu.be/B9YN4cY2Rio">
    <img src="https://img.youtube.com/vi/B9YN4cY2Rio/maxresdefault.jpg" width="640" alt="How to use your Phone as your own personal Cloud (in 5 Minutes)">
  </a>
</p>

## How it works

1. Install and start the **server app** on the phone. It only shows the status, the address and a 4-digit one-time code.
2. Open the address in a **browser** (or in the app), enter the code and choose a username and password. Done.
3. Everything else happens in the web interface or the Android app.

No default password, no dependency on someone else's cloud.

<p align="center">
  <img src="screenshots/setup.png" alt="First-time setup">
</p>

## Features

### Files
- Personal files for every user, plus a shared public area
- Upload large files and whole folders, resumable after interruptions
- In the public area, whoever uploads a file decides who can see, open, edit and copy it
- Favourites, recent files, trash (30 days)
- Move and copy, also between personal and public
- Create and edit text files right in the browser
- Thumbnails for photos (including HEIC) and videos
- Storage limits per user

<p align="center">
  <img src="screenshots/public.png" alt="Public files">
</p>

### Photos
- Automatic photo backup from your phone via the Android app (original quality with location, optionally only on Wi-Fi or while charging)
- Photos grouped by month, viewer with zoom, swipe and video playback

<p align="center">
  <img src="screenshots/photos.png" alt="Photos">
</p>

### Together
- Chat: one room for everybody plus direct chats
- Photos, videos, documents, voice messages, polls and events in the chat
- New messages arrive instantly

<p align="center">
  <img src="screenshots/chat.png" alt="Chat">
</p>

### Access
- Browser (PC, tablet, phone), in English and German
- Native Android app
- Network drive in Windows Explorer (WebDAV)
- On the go: port forwarding on your router and your own domain name via dynv6, with a setup wizard

### Administration
- Add users, set storage limits, handle password reset requests
- System page: CPU, memory, battery, temperature, history charts
- Warnings, for example when the phone has no screen lock or an outdated security patch

<p align="center">
  <img src="screenshots/users.png" alt="Users">
</p>

## Security

- Multiple users, passwords hashed with PBKDF2, **two-factor login** (TOTP) with recovery codes
- **HTTPS** with its own certificate (TLS 1.2/1.3). The apps verify its fingerprint
- Protection against guessing passwords and setup codes
- An admin can only reset a password if the user asked for it themselves
- See signed-in devices and sign them out one by one
- Uploaded files can never run scripts in the browser
- Files live in the app's private storage, which Android encrypts

## Tech

- Kotlin, **no runtime libraries**: own web server, own TLS certificate, own WebDAV
- Web interface in plain JavaScript and CSS, no framework
- Android 8+ for both the server and the app

## Community and support

| | |
|---|---|
| 💬 **Discord** | [Join the server](https://discord.gg/BQBBERbDX) for help, bug reports, ideas and beta feedback |
| ▶️ **YouTube** | [@PocketCloudOriginal](https://www.youtube.com/@PocketCloudOriginal) |
| 🎬 **Video guide** | [How to use your phone as your own personal cloud](https://youtu.be/B9YN4cY2Rio) |
| ✉️ **Support** | [PocketCloud12@proton.me](mailto:PocketCloud12@proton.me) |
| 🐞 **Bugs and ideas** | [Open an issue](https://github.com/Nischco-de/PocketCloud/issues) or post in `#bug-reports` / `#feature-requests` on Discord |

Never post passwords, one-time codes, certificate fingerprints or your server address in public.

---

<p align="center">
  <sub>Screenshots show sample data on a test server.</sub><br>
  <a href="https://discord.gg/BQBBERbDX">Discord</a> •
  <a href="https://www.youtube.com/@PocketCloudOriginal">YouTube</a> •
  <a href="mailto:PocketCloud12@proton.me">Email</a>
</p>
