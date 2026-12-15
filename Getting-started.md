# Set up Dispatch and verify your first add-on

Download **MSFSAddonDispatch.exe** from [Releases](https://github.com/lavoied/msfs-addon-dispatch-Releases/releases). Save it in a writable folder and launch it. The portable build includes .NET and the archive decoder. If Windows is missing WebView2, install the [Evergreen Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

## Choose the two folders

| Folder | What belongs there | Example |
| --- | --- | --- |
| Add-on library | The actual packages, organized into any number of subfolders | `D:\Flight\Library` |
| Community | The Community folder used by your MSFS 2024 installation | Use **Auto-detect** or **Browse** and check the result. |

Keep the folders separate. Neither may be inside the other. Choose the folder containing your collection, even if individual aircraft and scenery are several levels below it.

- **0.9.9 pre-release** requires both folders at first setup. If you use MSFS Addons Linker 2024, try **Detect via MSFS Addons Linker 2024** and verify the suggested library.
- **0.9.8 stable** lets you set Community later in Settings. You can organize the library in the meantime. Activation and deactivation require a valid Community folder.

## Scan and inspect the result

1. Choose **Scan the library**. The first scan reads existing packages and leaves their files in place. For an empty library, [import an archive](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Import-and-update).
2. Open **All add-ons** and search for a familiar package. Select it to check the developer and version in **Details**.
3. Open **All active**. Dispatch recognizes existing links when both the folder name and the destination match the library package. A direct installation in Community is a different case. See [Add-on transfer](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Add-on-transfer).

## Verify activation before flying

Close MSFS 2024. Activate a library package using its checkbox. A directory link in Community now points to its library folder. Deactivate it to remove that link while keeping the files. **Delete** is a separate action that can remove the package itself.

If an airport warning appears, [review the competing packages](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Diagnostics-and-Marketplace) before proceeding. Check **All active** again, then start MSFS.

After changes in File Explorer, scan again even if the scan arrow has not changed color. [What the orange indicators mean](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Troubleshooting)
