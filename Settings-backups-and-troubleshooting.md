# Settings, backups and restore

Dispatch stores user data under `%LOCALAPPDATA%\MSFSAddonDispatch`. Paste that path into the File Explorer address bar. The portable executable can be replaced independently of this folder.

## What should I back up?

| What you want to protect | What to do |
| --- | --- |
| Catalog records, stored thumbnails, presets and pinned views | Create a **catalog backup** in Settings. |
| Package files, package images and PDF manuals | Keep separate copies of the original library folders. |
| Marketplace airport settings | Use **Tools → Marketplace → Backup Content.xml** before changes. |
| Folder choices, interface preferences and custom settings | Record them separately. Catalog restore does not restore these preferences. |

A catalog backup alone cannot rebuild a library after a drive failure. Keep a copy of important backups on another drive.

## Create a catalog backup

1. Open **Settings → Backups** in 0.9.9. In 0.9.8, look for **Catalog backups** in Settings.
2. Choose **Back up now** and wait for confirmation.
3. Choose **Open folder** to locate the saved `.dispatch.sqlite` file.

With **Automatic weekly backup** enabled, Dispatch keeps the four most recent automatic backups. Manual and safety copies are separate. Older catalog-only backups can remain on disk without appearing in the restore list.

## Restore a previous state

1. Check that the library drive is connected and that the configured folders are correct.
2. Select **Restore…**. Check the date and type of the backup before confirming.
3. Close and reopen Dispatch. At startup it saves a safety copy, then replaces the database, presets and pinned views with the selected backup.
4. Review **All active**. Restoring a preset definition does not apply it or change Community links. If the library files have changed since the backup, verify the folder paths before scanning.

## Settings worth checking in 0.9.9

- **Folders** · In 0.9.9, folder changes take effect immediately, even if you later choose **Cancel**. Changing the library location does not move your packages.
- **Appearance** · Choose day or night mode and adjust cover size.
- **Categories** · Add or rename subcategories. Removing one hides the filter and keeps the add-on records.
- **Thumbnails** · [Configure optional image search](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Serper-setup).
- **Updates** · A startup check can alert you to a new version. You decide when to install it.

[Find logs and troubleshoot a problem](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Troubleshooting)
