# Import archives and update an existing package

[Watch the ZIP demonstration](https://lavoied.github.io/msfs-addon-dispatch-Releases/#videos) · Already have an unpacked folder? Put it in your library and [scan](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Getting-started).

## Review the queue

1. Select one or more **ZIP, RAR or 7z** files in File Explorer and drop them onto Dispatch. **Add new addon** opens the file picker.
2. Wait for inspection. Each archive must contain a single MSFS package. Password-protected archives and archives containing multiple packages are unsupported. If two archives target the same folder, remove one from the queue.
3. Review each entry. Check whether Dispatch proposes a new installation or an **Update**. For an update, verify the existing folder and version. Dispatch keeps the existing library subfolder.
4. Check the name, category, subcategory, tags and source link. Use **+** to create a subcategory. A correction to the main category here applies to the import. Use **Details → Edit** in 0.9.9 to override the category across future scans.
5. Start the import. You can continue editing properties such as tags and subcategories during extraction. Choose **Done** to finish and return to the library.

## What happens during an update?

Close MSFS before replacing an active package. Dispatch extracts into a temporary location and validates the new package before replacing the previous version. This avoids leaving obsolete files from a previous installation in the new one.

**Disk space** · Hover over the space indicator to compare the expanded size with available space. The existing installation stays in place during extraction. Allow for the expanded batch plus a 5% reserve of at least 512 MiB. Free space on the library drive and choose **Refresh** if needed.

**Progress** · A counter such as 1/3 identifies the archive currently being processed. With 7z, the displayed amount extracted is estimated from the decoder’s percentage.

**Cancellation** · Choose **Cancel import** and confirm during extraction. The current extraction stops, its temporary files are cleaned up and remaining archives are skipped. A 7z operation may take time to stop. Completed installations remain. Cancellation is unavailable during final installation and catalog updates. Choose **Done** to finish the entries already installed.
