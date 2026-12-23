# Smart Cuff operator downloads

Choose **one** edition for Windows 10 or 11. You can download the installer without a GitHub account, Git, Python or access to the source code. Both files are named `SmartCuff_Setup.exe` and use the same installation folder.

| Edition | Choose this for | Installer | Verify |
| --- | --- | --- | --- |
| **Default** | Six cuff presets including Regular, High and CVP | [Download Default v3.1.410 for Windows](https://github.com/mmjazini/smartcuff-releases/releases/download/v3.1.410/SmartCuff_Setup.exe) | [SHA-256](https://github.com/mmjazini/smartcuff-releases/releases/download/v3.1.410/SmartCuff_Setup.exe.sha256) · [Notes](https://github.com/mmjazini/smartcuff-releases/releases/tag/v3.1.410) |
| **Valinor** | Knob-controlled pressure gauge | [Download Valinor v3.2.147 for Windows](https://github.com/mmjazini/smartcuff-releases/releases/download/v3.2.147/SmartCuff_Setup.exe) | [SHA-256](https://github.com/mmjazini/smartcuff-releases/releases/download/v3.2.147/SmartCuff_Setup.exe.sha256) · [Notes](https://github.com/mmjazini/smartcuff-releases/releases/tag/v3.2.147) |

**Already using Smart Cuff?** Keep **Help → Select Update Version → Latest** selected for automatic updates within your edition. Avoid installing an older release over a newer build. If you use development firmware, confirm compatibility with the maintainer before connecting the controller. Startup can update firmware automatically.

## First installation

1. Leave the controller disconnected for first setup. Download the installer and matching SHA-256 file from the same row.
2. In the download folder, open PowerShell and run `(Get-FileHash .\SmartCuff_Setup.exe -Algorithm SHA256).Hash`. Compare all 64 characters with the checksum file, ignoring letter case. Stop if they differ.
3. Run the verified installer. These releases are unsigned, so Windows may show **Unknown publisher**. If your organization allows unsigned software, choose **More info → Run anyway** after verifying the file.
4. Leave the setup check enabled and click **Finish**. Smart Cuff opens after verification. Confirm you have the intended edition before connecting a compatible controller. Use the **Smart Cuff** shortcut for future launches.

NI-DAQmx is optional and installed separately for NI acquisition.

[All release notes and earlier versions](https://github.com/mmjazini/smartcuff-releases/releases)

Engineering source, research downloads and source-bearing historical bundles
are restricted to authorized maintainers. Older public copies cannot be recalled.
Compiled distribution reduces readable source disclosure; it does not guarantee
protection against reverse engineering or copying.
