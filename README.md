# Family Arcade — releases

Download channel for a private family app. No source code here — only signed
APKs and the update manifest the app polls.

- Latest APK: https://github.com/Pvz-sys/familyarcade-releases/releases/latest/download/familyarcade.apk
- Update manifest: https://github.com/Pvz-sys/familyarcade-releases/releases/latest/download/manifest.json

Each release carries `familyarcade.apk` + `manifest.json`
(`{"version_code", "version_name", "apk_url", "notes"}`). The app checks the
manifest about once a day and shows a friendly "Get the update" banner when
`version_code` is newer than the installed build.
