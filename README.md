# Ascend for Windows

Release files for Windows 10 and 11 (x64 and Arm64), for Straiker customers.

In PowerShell:

```powershell
$env:ASCEND_RELEASE_URL='https://github.com/straiker-ai/ascend-dist/releases/latest/download'
irm "$env:ASCEND_RELEASE_URL/install.ps1" | iex
```

Open a new terminal and run `ascend`. To update, run `ascend upgrade`.

Support: support@straiker.ai
