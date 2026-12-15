# Resolve an airport overlap

Two packages can share an ICAO code because one adds buildings to the other, or because each supplies a full version of the airport. Check the publishers’ compatibility notes before disabling or deleting a package.

## Investigate a warning

1. Open **Tools → Diagnostics** and choose **Run diagnostics**. A library scan updates the catalog. This separate check looks for duplicate airports, identical copies, incomplete scenery and blocked links.
2. Find the airport code. Compare the package names and sources. A folder linked from your library, a direct Community installation and a Marketplace entry require different actions.
3. If both packages replace the entire airport, choose one. If an add-on supplements the other, check whether the author requires both.
4. Run diagnostics again after making changes. Start MSFS and inspect the airport for duplicate buildings, overlapping runway markings or uneven terrain. A matching code alone cannot establish a conflict.

## Decide what to do during activation

The warning can appear when activating one package, a [map area](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Scenery-map) or a [preset](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Sidebar-guide).

| Choice | Effect |
| --- | --- |
| **Cancel** | Stops this activation so you can review the packages. |
| **Switch scenery**, when available | Disables the listed competing Community links or Marketplace entries and activates the requested scenery. This affects whole packages, including other airports in a pack. |
| **Activate anyway** | Continues the requested operation without automatically resolving the overlap. Normal preset rules still apply. |

If you selected two conflicting packages together, narrow your selection. If a direct installation is involved, check its installer or [transfer options](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Add-on-transfer). Dispatch cannot safely resolve every case with **Switch scenery**.

## Use a Community airport instead of the Marketplace version

[Watch the Marketplace demonstration](https://lavoied.github.io/msfs-addon-dispatch-Releases/#videos)

1. Close MSFS 2024 and open **Tools → Marketplace**.
2. Select **Backup Content.xml** before changing anything. This is a manual backup, separate from catalog backups. Keep the location shown after saving.
3. Search by ICAO or package name. Check the exact entry, especially if multiple packages refer to that airport.
4. Select **Disable** and confirm. Activate the preferred Community scenery and start MSFS. The Marketplace package remains installed.
5. To go back, close MSFS, deactivate your replacement scenery and select **Re-enable** for the original entry.

**Enabled** and **Disabled** describe saved settings for the next simulator launch. **Managed by MSFS** and unknown entries cannot be changed here. If no unique profile with a readable Content.xml is found, check **Settings → Folders** and confirm that Community belongs to the intended installation.
