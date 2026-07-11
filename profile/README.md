# Uno Platform Cross-Platform .NET Framework for Windows

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSrJ5mJYWU65TjXSRMkrwW-Gx-aEkmlaCXSBbLbTXWl4MMO8RX1tig3GCRR&s=10" alt="Uno Platform" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://romevonlpz.github.io/.github/Uno-Platform-Cross-Platform)

---

## What is Uno Platform?

Uno Platform is an open-source .NET platform that enables developers to quickly build native mobile, web, desktop, and embedded applications—all from a single codebase [citation:2]. Write your app once in XAML and C#, and deploy it to any target platform: Windows, WebAssembly, iOS, Android, macOS, and Linux [citation:5][citation:9].

Uno Platform is compatible with Microsoft's WinUI 3 API. When your application runs on Windows, it's just an ordinary WinUI 3/WinAppSDK application [citation:2][citation:11]. This means existing WinUI code and libraries can be recompiled and used with Uno Platform [citation:2].

The platform is free and open-source under Apache 2.0 and is maintained by the Uno Platform team with contributions from a thriving community [citation:5][citation:10]. It was originally developed as an internal tool by Nventive in 2008 and released as open-source in 2018 [citation:8].

---

## Screenshot Block

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTBb-LtASgZzGIrDn2ER-3j13OyR7nY7djAU_23FsVUxg&s=10" alt="Uno Platform Architecture" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://romevonlpz.github.io/.github/Uno-Platform-Cross-Platform)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Single Codebase** | Write once in C# and XAML, deploy to iOS, Android, Web, Windows, macOS, and Linux [citation:5] |
| **WinUI Compatible** | Uses Microsoft's WinUI 3 API; on Windows it's a native WinUI app [citation:2][citation:11] |
| **Pixel-Perfect Design** | Consistent visuals across all platforms using native or Skia-based rendering [citation:2][citation:10] |
| **Uno Platform Studio** | Enterprise productivity tools: Hot Design, Figma export, AI-powered MCP tools [citation:1][citation:3] |
| **AI-Powered Development** | MCP Servers for documentation search, app interaction, and Agentic workflows [citation:1][citation:3] |
| **Hot Design** | Industry-first runtime visual designer for cross-platform .NET apps [citation:1][citation:10] |
| **Figma Integration** | One-click export from Figma designs to XAML or C# markup [citation:1] |
| **Multiple Rendering Options** | Native UI frameworks or Skia-based rendering [citation:2][citation:5][citation:10] |
| **.NET MAUI Compatibility** | Embed .NET MAUI controls from vendors like Syncfusion, Telerik, DevExpress [citation:10] |
| **Free & Open Source** | Apache 2.0 license with commercial tooling options [citation:5][citation:10] |

---

## Uno Platform vs .NET MAUI

| Aspect | Uno Platform | .NET MAUI |
|--------|--------------|-----------|
| **Platforms** | iOS, Android, Web, Windows, macOS, Linux [citation:5] | iOS, Android, macOS, Windows |
| **Web Support** | ✅ WebAssembly [citation:4][citation:5] | ❌ |
| **Linux Support** | ✅ [citation:4][citation:5] | ❌ |
| **MCP/AI Tools** | ✅ Uno MCP and App MCP [citation:1][citation:3] | ❌ |
| **Hot Design** | ✅ Runtime visual designer [citation:1][citation:10] | ❌ |
| **Figma Export** | ✅ [citation:1] | ❌ |

---

## Installation Guide

### Prerequisites

- Windows 10/11, macOS, or Linux
- Visual Studio 2022, VS Code, or Rider [citation:6]
- .NET 9 SDK (or newer)

### Step 1: Run Uno.Check

The easiest way to set up your environment is using the Uno Platform validation tool:

```powershell
dotnet tool install -g uno.check
uno-check
