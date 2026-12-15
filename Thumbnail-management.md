# Edit details and manage thumbnails

Select a single add-on and open **Details**. The panel stays open while you browse, so check the displayed name before making changes. These instructions show the published **0.9.9 pre-release**.

**Using 0.9.8 stable?** Select the add-on and choose **Details → Edit**. The gallery appears directly in the editor. The separate **Thumbnails** button shown below is part of 0.9.9.

## Edit the catalog entry

Choose **Edit**. You can shorten the display name, correct the category, assign a subcategory and tags, or add notes and a source URL. A name change affects the catalog and leaves the package manifest intact. The developer and installed version are read-only.

Use **Save** to keep changes to the entry or **Cancel** to discard them. A category correction made here persists across scans. An [import-time correction](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Import-and-update) has a different scope.

## Replace the cover

1. In **Details → Edit**, choose **Thumbnails** in the upper-right corner of the picture.
2. Add an image using one of the methods below. You can keep the original and several alternatives.
3. Choose **Set as primary** under the image you want on the cover. Look for **Primary** and check the cover in the library.
4. Click **Thumbnails** again to collapse the gallery. If you edited other fields, save those separately.

![The published 0.9.9 editor with the Thumbnails button, gallery, search and paste controls](https://raw.githubusercontent.com/lavoied/msfs-addon-dispatch-Releases/main/images/demo-thumbnails.jpg)

| Image source | How to add it |
| --- | --- |
| Screenshot or image on the clipboard | Copy the picture itself, then choose **Paste image from clipboard**. |
| Web browser | Choose **Search Google Images**, copy an image in the browser and paste it in Dispatch. |
| In-app search | [Configure Serper](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Serper-setup), choose **Add Thumbnail via Serper API** and select a result. |

## Why is Save still gray?

Thumbnail changes take effect immediately. If you changed only images, the metadata **Save** button can stay disabled. **Cancel** leaves those image changes in place but discards unsaved edits to fields such as notes. Check the name and notes before leaving the editor.

## Browse or remove an image

Use the arrows on the cover or in Details to browse multiple images. Browsing alone leaves the primary choice unchanged.

Use the small **× on the thumbnail inside the gallery** to remove an image. Be careful with the separate delete action on the library card. Removing a package image from the gallery leaves its source file in place. A later scan will not automatically restore that removed thumbnail.

[Watch the cover demonstration](https://lavoied.github.io/msfs-addon-dispatch-Releases/#videos)
