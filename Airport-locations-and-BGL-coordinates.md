# Airport Locations

Open **Details → Location** to check where a scenery package appears on the map.

| Source | Meaning |
| --- | --- |
| **BGL coordinates** | A position read from airport data inside the scenery package. |
| **OurAirports** | A reference position matched to a known airport code. |

The point represents the airport location, which may differ from the terminal or runway threshold. A package can have several airport locations; activation still applies to the whole package.

## Check a Missing or Unexpected Position

1. Select the scenery and open **Details → Location**.
2. Use **Refresh location information** to analyze it again.
3. Expand **View analysis details** in Location diagnostics when available.

Some scenery adds objects without defining an airport. Unsupported or unreadable airport data can also leave a package without coordinates. It remains available in **Scenery → List → Without coordinates**.

Refreshing updates the catalog location and leaves scenery files unchanged.

[Map controls and area selection →](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Scenery-map)
