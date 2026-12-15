# Airport locations and BGL coordinates

For map controls and area selection, see [Scenery map](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Scenery-map).

Open **Details → Location** for a scenery add-on. If you see **BGL coordinates**, Dispatch read the position from an airport record inside the scenery package. The point represents the airport location defined by the scenery creator. It may be some distance from the terminal or a runway threshold.

## How Dispatch reads a scenery package

1. During a scan, Dispatch reads the package's `layout.json` to find its `.bgl` files.
2. It looks for supported airport records in those files and converts the encoded latitude and longitude to decimal degrees. It ignores coordinates outside the valid range and the placeholder pair `0, 0`.
3. It keeps the first valid position for each airport code. For records without a code, it groups identical coordinate pairs.

A package with two airports can therefore appear at **two separate locations** on the map. For example, a package containing Kangel Danda (VNKL) and Phaplu (VNPL) has a point for each airport. Activating either point activates the whole package.

## Why a BGL position can differ from OurAirports

For a single airport with a code, Dispatch checks the bundled OurAirports database. If the code has one match within **10 km** of the BGL point, Dispatch can use its country, region and municipality. The map still uses the BGL coordinates.

The 10 km limit applies only to those place details. A scenery creator may reuse a local code that identifies a different airport elsewhere. A large difference is a reason to check the match, not proof that the scenery is misplaced.

If the country is unknown, Dispatch checks the point against its offline country boundaries. For packages with multiple airports, it performs this check separately for each point.

## What if there are no BGL coordinates?

Some scenery packages add buildings, vegetation or other objects without defining an airport. A BGL file can also be missing, unreadable or use a record format Dispatch does not recognize.

If a scan finds no usable airport position, Dispatch keeps any location already saved in the catalog. Otherwise, it can look up a saved airport code or infer one from a folder name such as `example-airport-cyul-montreal`. The lookup must return exactly one match. **OurAirports** in the Location section identifies this source.

If no position is available, the add-on remains in the library. Switch to **Scenery → List** and select **Without coordinates** to find these packages.

## Check a specific airport

1. Select the add-on and open **Details → Location**.
2. Click **Refresh location information** (⟳) to analyze that package again.
3. In **Location diagnostics**, expand **View analysis details** when available. Review the BGL filenames, detected codes and coordinates. For a single airport, look for the distance to the reference point when a match is available.

Refreshing can update the location in the Dispatch catalog. It leaves the original scenery files unchanged.
