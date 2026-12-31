# Ascend for Windows

Release files for Windows 10 and 11 (x64 and Arm64).

**For Straiker customers and authorized evaluators only.** By downloading, installing or using Ascend, you confirm that you are one, and that you accept the [license notice](LICENSE) and your organization's agreement with Straiker or, if there is none, the [Straiker Terms of Service](https://www.straiker.ai/legal/terms-of-service). If you don't agree, don't download or use it.

Ascend is proprietary software. You may not redistribute it, reverse engineer it or use it to build a competing product. Test only systems that you own or have permission to test. You need a Straiker key to sign in.

**[One-page quickstart (PDF)](docs/ascend-quickstart.pdf)**: install on Mac, Linux and Windows, first prompts to try.

## Install

In PowerShell:

```powershell
$env:ASCEND_RELEASE_URL='https://github.com/straiker-ai/ascend-dist/releases/latest/download'
irm "$env:ASCEND_RELEASE_URL/install.ps1" | iex
```

Open a new terminal and run `ascend`. To update, run `ascend upgrade`.

Support: support@straiker.ai
