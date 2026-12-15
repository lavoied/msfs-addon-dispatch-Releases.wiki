# Troubleshooting

## My add-on is missing

1. Select **All add-ons** and clear the search box. Check **List** rather than relying on map markers or PDF results.
2. Check **Settings → Folders** and confirm the library drive is accessible. If the drive is disconnected, reconnect it before scanning.
3. Run **Scan the library** after adding, changing or removing files in File Explorer. A normal scan can finish without a message.
4. If the package appears in List but is missing from Map, check [airport positions](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Airport-locations-and-BGL-coordinates). If only its manual is missing, check [Documents](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Documents).

## The scan icon or a package is orange

- **Orange scan arrow** · A known package folder is missing. Hover for details. Check for a disconnected drive or moved folder before treating it as a deletion.
- **Orange triangle** · Multiple packages share a folder name. Compare the full locations and versions. Decide which copy belongs in the library before changing files. Scan again afterward.

To reorganize a package **inside the same library**, close MSFS, keep the package folder name unique and unchanged, move it to another subfolder and scan. Dispatch can match the package and redirect a verified link pointing to its former location. Renaming the folder or moving the entire library root falls outside this matching rule.

## Activation is blocked or an add-on stays inactive

Close MSFS 2024. Check that Community exists and is separate from the library. A matching name in Community may be a direct installation or a link pointing elsewhere. Do not delete an unfamiliar folder to clear the warning. Open [Diagnostics](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Diagnostics-and-Marketplace) to identify the source.

## An import or transfer stopped

- For an [archive import](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Import-and-update), check the unpacked size, available space and whether each archive contains a single unprotected package.
- For a [transfer](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Add-on-transfer), check the destination for a name collision. If a recovery message lists two paths, keep both copies until you have verified the files.

## I changed a thumbnail and Save is disabled

Image changes are immediate. In 0.9.9, **Save** applies to other fields in the editor. [Check the primary image and leave the editor](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Thumbnail-management).

## Collect information for a support request

1. Note the Dispatch version, the action you tried, what you expected and the exact message you saw.
2. Choose **Open logs folder** in Settings. In 0.9.9 it is under **Backups**. Dispatch rotates logs at 2 MiB and cleans up files older than 14 days.
3. For scenery problems, include the airport code and whether each package came from the library, Community or Marketplace. In 0.9.9, **Tools → Diagnostics** also offers **Export technical report**.
4. Review any report, log or screenshot for personal folder names and sensitive information. Remove anything you do not want to share. [GitHub issues](https://github.com/lavoied/msfs-addon-dispatch-Releases/issues) are public. Never include an API key.
