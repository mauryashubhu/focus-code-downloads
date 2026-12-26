# Focus Code

A quiet, offline desktop app for practising programming: a problem, an editor and a console. It has 100 classic interview problems with 2,922 tests, in JavaScript, Python, Rust and C++. Several people can use it on one computer, each with their own code, history and accuracy.

This page has the downloads only. Focus Code is an independent project. It is not affiliated with or endorsed by LeetCode.

## Download version 1.1.2

| Computer | Download |
| --- | --- |
| Mac with an Apple chip (M1 or newer) | [Focus-Code-1.1.2-mac-arm64.dmg](https://github.com/mauryashubhu/focus-code-downloads/releases/download/v1.1.2/Focus-Code-1.1.2-mac-arm64.dmg) |
| Mac with an Intel chip | [Focus-Code-1.1.2-mac-x64.dmg](https://github.com/mauryashubhu/focus-code-downloads/releases/download/v1.1.2/Focus-Code-1.1.2-mac-x64.dmg) |
| Windows 10 or 11 (64-bit) | [Focus-Code-1.1.2-win-x64.exe](https://github.com/mauryashubhu/focus-code-downloads/releases/download/v1.1.2/Focus-Code-1.1.2-win-x64.exe) |
| Ubuntu or Debian (64-bit) | [Focus-Code-1.1.2-linux-amd64.deb](https://github.com/mauryashubhu/focus-code-downloads/releases/download/v1.1.2/Focus-Code-1.1.2-linux-amd64.deb) |
| Other Linux (64-bit) | [Focus-Code-1.1.2-linux-x86_64.AppImage](https://github.com/mauryashubhu/focus-code-downloads/releases/download/v1.1.2/Focus-Code-1.1.2-linux-x86_64.AppImage) |

## Open it the first time

The app is not signed with a paid developer certificate, so your computer warns you once. Only continue if you downloaded it from this page.

- **Mac:** open the `.dmg` and drag Focus Code to Applications. Open it. When Mac refuses, go to System Settings → Privacy & Security → Open Anyway.
- **Windows:** run the `.exe`. If "Windows protected your PC" appears, press More info → Run anyway.
- **Ubuntu or Debian:** `sudo apt install ./Focus-Code-1.1.2-linux-amd64.deb`
- **Other Linux:** `chmod +x Focus-Code-1.1.2-linux-x86_64.AppImage`, then open it.

## What each language needs

JavaScript and Python work straight away. Rust needs `rustc` from https://rustup.rs. C++ needs a compiler:

- **Mac:** `xcode-select --install`
- **Windows:** g++ from https://winlibs.com, added to PATH
- **Linux:** `sudo apt install g++`

If something is missing, the app says so when you press Run tests.

## Your work

Everything stays on your computer and nothing goes online. An optional PIN keeps others from opening your session in the app, but it does not encrypt your files. Code you run has your own permissions, like in any terminal, so only run code you trust.

## Check the download

[SHA256SUMS.txt](https://github.com/mauryashubhu/focus-code-downloads/releases/download/v1.1.2/SHA256SUMS.txt) lists the checksum of every file.

## Licence

All rights reserved. The open-source work inside the app is listed, with its licences, in [THIRD-PARTY-NOTICES.txt](https://github.com/mauryashubhu/focus-code-downloads/releases/download/v1.1.2/THIRD-PARTY-NOTICES.txt), which is also inside the app.
