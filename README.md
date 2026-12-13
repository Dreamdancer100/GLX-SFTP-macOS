🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX SFTP macOS

### Your server tool for the Mac.

*Files, terminal and your whole server list in one window: SFTP, SSH, FTP and FTPS with two panes side by side.* ⚡

![Platform](https://img.shields.io/badge/Platform-Mac-0078D6) ![License](https://img.shields.io/badge/License-Trial_14_days-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-sftp-macos/)

---

## 📸 Screenshots

<p align="center">
<a href="screenshots/01.png"><img src="screenshots/01.png" width="49%" alt="Favorites on the left, double-click connects; each connection opens files and terminal in a tab" title="Favorites on the left, double-click connects; each connection opens files and terminal in a tab"></a>
<a href="screenshots/02.png"><img src="screenshots/02.png" width="49%" alt="Server files and terminal side by side in one tab" title="Server files and terminal side by side in one tab"></a>
</p>

## 📖 About GLX SFTP macOS

### Your everyday server tool

GLX SFTP is the program for everyone who looks after websites, home servers, Proxmox, Raspberry Pi or rented virtual servers. You connect via SFTP and SSH, see on the left and right exactly what you need right now, and keep all servers neatly organised in folders on the left. No more jumping between PuTTY, WinSCP and FileZilla.

### Two panes, freely selectable

Each connection opens in its own tab. Inside, two panes side by side show either the files on your Mac, the files on the server or the SSH terminal. You switch with one click right above the pane, and another click swaps left and right.

Work like with a classic FTP program (Mac left, server right) or like with MobaXterm or Cyberduck (server files and terminal). Drag the divider with the mouse; GLX SFTP remembers your choice for the next connections.

### Simply drag files across

Drag files and whole folders from the Mac pane to the server pane and back, directly into a subfolder if you like. You can also drag files in from the Finder. Uploads first go under a temporary name, so there is never a half file on the server.

A bar shows every transfer with progress, speed and remaining time, and each one can be cancelled. If a file already exists, you decide: overwrite or skip.

### Edit files directly on the server

A double-click opens a file from the server in your usual program, for example a configuration, a script or an HTML page. After saving, GLX SFTP asks whether the change should go to the server. On top come new folders, rename, delete, change permissions (also as a number such as 644) and showing or hiding hidden files.

### Terminal with its own designs

The SSH terminal works as usual, also with programs such as nano, htop or mc. Selected text is copied to the clipboard immediately, a right-click pastes. Choose from 12 colour designs, font, font size and cursor. Every server can get its own design, so you always see at once which machine you are working on.

### SFTP, SSH, FTP and FTPS

Besides SFTP and SSH, GLX SFTP also speaks FTP and FTPS, explicit and implicit via port 990, for example for webspace without SSH access. Log in with a password or a key (PuTTY .ppk and OpenSSH).

### Take over all servers in a few clicks

You don't have to type anything. GLX SFTP finds the saved servers from PuTTY, KiTTY, MobaXterm, WinSCP, FileZilla, Cyberduck and the OpenSSH config file. Tick what you want to take over, and the folders from the old program are kept. Exported files from another Mac can be loaded too.

The other way round, GLX SFTP also saves your server list for these programs, for example for a colleague who still uses PuTTY or FileZilla. Passwords are never passed on.

### Favourites, folders and your own icons

Your servers are listed on the left, sorted in folders and any number of subfolders, reordered by dragging. A search finds every server instantly, a double-click connects.

Every server and folder can get its own icon. More than 300 icons in categories are included, and you add your own images (PNG, SVG, ICO, JPG and more) in your own libraries. You can even give the buttons in the top bar your own icons.

### Secure from the start

Passwords are stored encrypted, only your own user account can read them. On the first connection GLX SFTP shows the server's fingerprint and remembers it. If the server later reports differently, no connection is made. The same applies to certificates with FTPS.

### Pleasant to use

12 program designs from light to dark, German and English, detailed in-app help with search and tooltips on every button. The window adapts to any size; when it gets smaller, the buttons move closer together. GLX SFTP runs only once, every further connection opens as a tab.

### Try it now for 14 days

You can try GLX SFTP for 14 days with all features free of charge. After that your favourites, icons and settings remain; to connect and transfer you need the full version. Updates come directly in the program.

---

## ✨ Features

- 🚀 **Two panes:** Mac files, server files or terminal on each side, with swap and ready-made views.
- 🧩 **Drag from Finder:** Drag files between Mac and server, also straight from Finder.
- ⚙️ **Copy, cut and paste:** On the server and on your Mac with Cmd+C, Cmd+X and Cmd+V; pasting into the other pane transfers the files.
- 🔒 **Never overwrites by accident:** Existing names get a copy suffix; deleting on the Mac moves files to the Trash.
- 📂 **SFTP, SSH, FTP and FTPS:** Explicit and implicit FTPS on port 990, SSH terminal included.
- ⚡ **Import your servers:** From FileZilla, Cyberduck, OpenSSH config and exports of PuTTY, KiTTY, MobaXterm and WinSCP; save them back for those programs.
- 🎨 **Favourites with icons:** Folders, 300+ included icons and your own icon libraries.
- 🌍 **Mac shortcuts:** Cmd+N new connection, Cmd+K quick connect, Cmd+W disconnect, Cmd+Backspace delete.
- 🛠️ **Native Mac app:** Intel and Apple silicon, Mac window buttons, runs once and brings the open window to the front.
- 📊 **12 designs, two languages:** German and English, built-in help, 14-day trial.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🔌 Protocols

| Protocol | Default port | Note |
|---|---|---|
| SFTP | 22 | Files and SSH terminal in the same tab |
| SSH terminal | 22 | Colour terminal, copy by selecting |
| FTP | 21 | for web space without SSH, no terminal |
| FTPS explicit | 21 | encrypted |
| FTPS implicit | 990 | encrypted |

- Log in with a **password** or a **key file**: PuTTY keys (.ppk) and OpenSSH keys (id_rsa, id_ed25519 and others), also with passphrase
- The server **fingerprint** is shown and remembered on the first connection. If it changes later, GLX SFTP does not connect. With FTPS the same applies to self-signed certificates
- Start folder per connection, e.g. the web folder of your domain
- **Quick connect** for servers you only need once

### 🪟 Two panes side by side

- Left and right each **Mac, server or terminal**, with a swap button
- Ready views: server and terminal, Mac and server, Mac and terminal or just one pane
- Divider movable with the mouse
- Every connection in its own tab

### 📂 Files

- **Drag** files between Mac and server, also straight from Finder
- **Copy, cut, paste** on the server and on the Mac (⌘C, ⌘X, ⌘V), pasting into the other pane uploads or downloads
- Dragging onto a folder moves, hold ⌥ to copy. If the name exists, the copy is called "Name (Kopie)", nothing is overwritten
- Uploads go to a temporary name first, so there is never a half file on the server. For existing files: overwrite or skip
- Rename, **change permissions**, copy path, delete, show or hide hidden files
- Deleting on the Mac moves files to the Trash
- **Edit files directly:** a double-click opens the file in the matching app, after saving GLX SFTP asks whether to upload the change
- Bar with every transfer: progress, speed, remaining time, cancel

### 💻 Terminal

- Selecting text copies it at once, right-click pastes
- **12 terminal designs:** GLX Neon, Classic, Solarized Dark, Solarized Light, Monokai, Dracula, Nord, Gruvbox, One Dark, Matrix, Amber, Paper
- Font, font size, line spacing and cursor shape adjustable
- Every favourite can get its own terminal design, e.g. red for the live server and green for the test server
- An uncoloured prompt (e.g. `root@server:~#` on Ubuntu) is coloured in the chosen design, can be switched off
- Terminal button changes the terminal to the folder currently shown

### ⭐ Favourites and icons

- Favourites in **folders with any number of sub-folders**, sort by dragging, search across name, server, user and notes
- Right-click: connect, edit, choose icon, duplicate, delete, for folders "Connect all inside"
- Save favourites and load them on another computer (without passwords)
- **More than 300 bundled icons** in categories (computers, systems, internet, company, security, tools, folders, colours, menu icons)
- Own icon libraries with PNG, SVG, ICO, JPG, GIF, WEBP or BMP, import whole folders at once
- Own icons for the toolbar buttons as well

### 🔄 Servers from other programs

| Import from | Save for |
|---|---|
| FileZilla (sitemanager.xml) | FileZilla |
| Cyberduck (.duck) | Cyberduck (folder with .duck files) |
| OpenSSH (config) | OpenSSH (for Terminal, VS Code and others) |
| PuTTY and KiTTY (.reg) | PuTTY and KiTTY |
| MobaXterm (.ini, .mxtsessions) | MobaXterm |
| WinSCP (.reg, .ini) | WinSCP |
| GLX SFTP backup | GLX SFTP on another PC or Mac |

Folder structures are kept, duplicate servers are skipped. Saved passwords from FileZilla and WinSCP can be taken over, passwords are never included when saving for other programs.

### ⌨️ Mac keys

⌘N new connection, ⌘K quick connect, ⌘W disconnect, ⌘C and ⌘V in the terminal, ⌘⌫ delete. Quitting always asks first. GLX SFTP runs only once, a second start brings the open window to the front.

### ⚙️ Settings

- **12 designs:** GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silver shell, High contrast
- **Languages:** German and English
- Download folder, double-click behaviour (edit or just download), menu icons, terminal
- Help in the app with 12 topics
- Updates from glx-tools.de, digitally signed and checked before starting

### 🔗 Works together with

- **GLX SFTP for Windows**: same features, the backup can be exchanged between PC and Mac
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- macOS 12 or newer
- Intel Mac or Apple silicon

---

## 🧪 Trial & License

Free for 14 days, then a licence from [glx-tools.de](https://glx-tools.de).

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-sftp-macos/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX SFTP macOS belongs to these GLX program groups:

**GLX SFTP** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-sftp&type=repositories)
- [GLX SFTP](https://github.com/Dreamdancer100/GLX-SFTP) – SFTP, SSH, FTP and FTPS client for Windows

**macOS** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-macos&type=repositories)
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – remote support from your Mac
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Note macOS](https://github.com/Dreamdancer100/GLX-Note-macOS) – fast text editor for macOS with syntax highlighting
- [GLX Radio macOS](https://github.com/Dreamdancer100/GLX-Radio-macOS) – internet radio player for macOS

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
