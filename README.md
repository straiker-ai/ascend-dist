# Ascend

The AI red-team agent from [Straiker](https://straiker.ai): it tests AI apps and agents, from your terminal or VS Code.

This repository publishes the Windows release files. The source lives in a private repository.

## Windows 10 or 11 (x64 or Arm64)

In PowerShell:

```powershell
$env:ASCEND_RELEASE_URL = 'https://github.com/straiker-ai/ascend-dist/releases/latest/download'; irm "$env:ASCEND_RELEASE_URL/install.ps1" | iex
```

No administrator rights are needed. The installer checks every file against the release's checksums before it unpacks it. Open a new terminal when it ends.

Not available on Windows yet: artifact scans, and the capture browser for web chat pages with no API.

## macOS or Linux

Node.js 20 or later:

```sh
npm install -g @straiker-ai/ascend
```

## Start

```sh
ascend
```

Paste your Straiker key when it asks. To create one, open the Straiker Console and go to **Settings > API Keys**. In VS Code or Cursor, reload the window and open **Ascend** in the activity bar.

Only connect and test agents you are authorized to test.

## Update

- Windows: `ascend upgrade`
- macOS or Linux: `npm install -g @straiker-ai/ascend`
