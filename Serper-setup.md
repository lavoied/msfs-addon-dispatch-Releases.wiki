# Set up optional image search

Serper lets you search for images inside Dispatch. You can also use [Google Images or clipboard paste](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Thumbnail-management) without setting up a key.

## Connect your account

1. Obtain your own API key from [Serper](https://serper.dev/). Keep it private and out of screenshots, reports and public issues.
2. In **0.9.9**, open **Settings → Thumbnails → Image search**. In **0.9.8**, look for **Image search** in Settings.
3. Paste the key into **Serper API key**. Set **Images per search** between 5 and 20. The default is 5.
4. Save the settings. Select an add-on and open **Details → Edit → Thumbnails** in 0.9.9.
5. Choose **Add Thumbnail via Serper API**. The search uses the add-on name, developer, airport code when available and MSFS. Select a result to add it, then choose **Set as primary** to change the cover.

Use **Show next** to request another set of results. Searches use your Serper account and its available credits.

## If a search fails

- **No search button** — Reopen Settings and check that the key was saved.
- **Search rejected** — Check your key and remaining credits.
- **Search works but an image will not download** — The source may reject the request, time out or return an unsupported image. Try another result. Dispatch also rejects downloads over 32 MB and images over 40 million pixels.
- **No useful results** — Search manually in a browser and paste the picture into the gallery.
