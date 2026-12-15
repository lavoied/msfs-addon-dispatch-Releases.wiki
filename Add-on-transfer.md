# Move an add-on between Community and the library

**0.9.9 pre-release** · [Watch how to find a direct installation](https://lavoied.github.io/msfs-addon-dispatch-Releases/#videos)

## Choose the right action

| What you have | What you want | Action |
| --- | --- | --- |
| A real package folder in Community | Manage it in Dispatch and keep it active | **Move to library** |
| A library package linked to Community | Keep its files but stop loading it | Deactivate it or use **Unlink** |
| A library package | Put the files themselves in Community | **Install directly in Community** |

Close MSFS 2024 first. Check the publisher’s instructions if an installer, license manager or updater controls the package. File verification cannot tell whether external software depends on its current path. Keep a separate copy of the package before moving it.

## From Community to the library

1. Open **Tools → Add-on transfer** and filter by **Direct installations**. Search by name or folder.
2. Find the package in the Community column. Choose the arrow pointing toward Library.
3. Choose the library root or one of its subfolders. Check both paths before confirming.
4. Wait for copying and SHA-256 verification to finish. Dispatch replaces the original Community folder with a link to the library copy. The add-on stays active.
5. Check **All active**. Later, deactivating this package removes the link and leaves the files in the library.

## From the library to Community

Choose the reverse direction and review the destination. After verification, the package becomes a direct installation. Dispatch removes the library copy and keeps the catalog record and thumbnails hidden. If you only want to stop loading an add-on, use **Unlink** instead.

## If a transfer cannot proceed

Check free space and look for an existing folder with the same name. Dispatch excludes unsupported layouts such as nested packages and protected content. Use [Marketplace](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Diagnostics-and-Marketplace) for Marketplace airport settings.

If Dispatch reports leftover files or an incomplete rollback, keep both locations intact. Record the paths and check [troubleshooting](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Troubleshooting) before retrying.
