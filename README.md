<div align="center">

# SkinHolder

**Track and manage your Counter-Strike skin investments across every platform.**

Prices from Steam, CSFloat and Buff, recorded over time and available on desktop, mobile, web and the terminal.

</div>

---

## Overview

SkinHolder is made up of independent clients that share a single backend, plus a landing page that presents them. Each repository below is developed and released on its own.

| Project | Platform | Description |
| :--- | :--- | :--- |
| [SkinHolderDesktop](https://github.com/jagobainda/SkinHolderDesktop) | Windows | Desktop client |
| [SkinHolderApp](https://github.com/jagobainda/SkinHolderApp) | Android | Mobile client |
| [SkinHolderWeb](https://github.com/jagobainda/SkinHolderWeb) | Browser | Web client |
| [SkinHolderCLI](https://github.com/jagobainda/SkinHolderCLI) | Linux, Windows | Terminal interface and background recording service |
| [SkinHolderAPI](https://github.com/jagobainda/SkinHolderAPI) | Server | Backend API shared by all clients |
| [SkinHolderLanding](https://github.com/jagobainda/SkinHolderLanding) | Browser | Landing page for the four clients |

## Architecture

```mermaid
flowchart LR
    Desktop[SkinHolderDesktop] --> API[SkinHolderAPI]
    App[SkinHolderApp] --> API
    Web[SkinHolderWeb] --> API
    CLI[SkinHolderCLI] --> API
    API --> DB[(PostgreSQL)]
```

## Projects

### SkinHolderDesktop

Windows version of SkinHolder.

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-512BD4?style=flat&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)

[Repository](https://github.com/jagobainda/SkinHolderDesktop)

### SkinHolderApp

Android version of SkinHolder.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)

[Repository](https://github.com/jagobainda/SkinHolderApp)

### SkinHolderWeb

Web version of SkinHolder.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

[Repository](https://github.com/jagobainda/SkinHolderWeb)

### SkinHolderCLI

Terminal version of SkinHolder. Creates the same price records as the desktop client, either from an interactive terminal interface or as a background service (systemd on Linux, Windows Service on Windows) that records at scheduled hours. Ships as a single binary per platform.

![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Ratatui](https://img.shields.io/badge/Ratatui-000000?style=flat&logo=ratatui&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)

[Repository](https://github.com/jagobainda/SkinHolderCLI)

### SkinHolderAPI

Backend API for the different versions of SkinHolder, backed by a PostgreSQL database.

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

[Repository](https://github.com/jagobainda/SkinHolderAPI)

### SkinHolderLanding

Single-screen landing page that presents the web, Windows, Android and terminal versions of SkinHolder.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

[Website](https://sh.jagoba.dev) · [Repository](https://github.com/jagobainda/SkinHolderLanding)
