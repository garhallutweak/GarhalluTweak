# GarhalluTweak — Frequently Asked Questions

## Is GarhalluTweak free?

Yes. GarhalluTweak is free and open source under the GNU GPL v3.0.

## Windows says "Windows protected your PC". Is it a virus?

No. The app is not code-signed yet, so SmartScreen shows this warning for new programs.
Click **More info → Run anyway**. You can also scan the file on [VirusTotal](https://www.virustotal.com).

## Does it work on Windows 7 or 8?

Only Windows 10 and Windows 11 are supported.

## Can I undo the changes?

Yes. Open **Options → Safety** and press **Undo last session**. Every registry change is recorded in `C:\ProgramData\GarhalluTweak\Undo\undo.jsonl`.

For file and service changes, use the backup created before the first tweak of the run, or the daily System Restore point.

## Where are my backups stored?

Automatic backups are `.gtbackup` files in `C:\ProgramData\GarhalluTweak\Backups`. The newest 5 are kept. You can create a manual backup from **Options → Safety**.

## What is a `.gtprofile` file?

A profile stores which tweaks are enabled. Save your setup, share it, or load it on another PC. Loading shows a preview of what will change before anything is applied.

## The app cannot check for updates. Why?

If you are behind a corporate proxy, the update check may be blocked. GarhalluTweak uses your Windows proxy settings and credentials. If the proxy still requires interactive authentication, updates are skipped and manual check shows a friendly message.

## Which languages are included?

English, Turkish, German, French, Spanish, Italian, Portuguese, Dutch, Polish, Russian, Ukrainian, Arabic, Bulgarian, Chinese, Czech, Greek, Persian, Croatian, Hungarian, Indonesian, Japanese, Korean, Kurdish, Nepali, Romanian, Traditional Chinese, Urdu and Vietnamese.

## How can I help?

- Report bugs and request features in [Issues](https://github.com/garhallutweak/GarhalluTweak/issues).
- Join the Discord: https://discord.gg/knerapack
- Improve translations by opening a pull request.
