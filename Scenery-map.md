# Plan a flight with the offline map

[Watch the area selection demo](https://lavoied.github.io/msfs-addon-dispatch-Releases/#videos) · [How Dispatch locates airports](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Airport-locations-and-BGL-coordinates)

## Focus on your route

1. Select **Scenery → Map**. Choose a subcategory such as *Airports*, then narrow the results by country, developer or tag. Your own scenery subcategories work here too.
2. Point at a destination and turn the mouse wheel to zoom around it. Drag the map to pan. Use **Fit to results** to bring the matching locations back into view.
3. Zoom in when several airports share a marker. In **Settings → Map**, the country grouping threshold controls when country markers appear. **Provinces and states** toggles regional boundaries where available.

A red marker means inactive scenery, green means active, and a partially active group contains a mixture. Check the counts when several packages overlap.

## Activate a single airport or a whole area

Close MSFS first. For one airport, hover over its marker and press **Space**, or double-click the airport marker.

For a route with several stops, choose **Select an area** and drag a rectangle around them. Read the add-on count and how many are already active. Activate the inactive ones or deactivate the active ones. Choose **Cancel** or press Escape to leave selection mode without applying it.

**The package is the unit of activation.** A pack containing three airports has three positions. Selecting one can activate all three, even when two lie outside your rectangle. The add-on count can therefore differ from the number of visible markers.

If two scenery packages cover the same airport, review the [conflict warning](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Diagnostics-and-Marketplace). To save the resulting active set, [create a preset](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Sidebar-guide).

## Why is a package missing?

Clear filters, then try **Fit to results**. Object libraries are excluded from the map. For scenery with no position, switch back to **Scenery → List** and select **Without coordinates**. Use [Location diagnostics](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Airport-locations-and-BGL-coordinates) to investigate.
