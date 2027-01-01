# TRMNL Apple Note

Turn a note from Apple Notes into an at-a-glance reminder, shopping list or daily plan on your TRMNL. The plugin shows the last shared note until you send another one.

## Quick setup

1. On your iPhone or iPad, [install the Apple Note recipe](https://trmnl.com/recipes/apple-note-191420) in TRMNL and save the plugin.
2. Open the plugin settings and copy the **Webhook URL**. The UUID is the part after the final slash.
3. Open the [Apple Note shortcut](https://www.icloud.com/shortcuts/f9cb583e81af4946a0cec64ebd0fea49) on that device and add it to Shortcuts. During setup, paste only the UUID (not the whole URL).
4. In Notes, create a short test note such as the shopping list below. Tap **Share → Apple Note**; review any first-run permission prompt to send data to TRMNL. Check the plugin preview, then your device after it refreshes.

Example:

```text
Webhook URL: https://usetrmnl.com/api/custom_plugins/your-uuid
UUID:        your-uuid
```

> Keep your Webhook URL and UUID private. Anyone with them can update your display. Only share notes whose content you are happy to send to TRMNL. The shortcut sends a snapshot, not a live sync of your Notes library.

## Usage

1. Open a note in Apple Notes.
2. Tap **Share**.
3. Select the **Apple Note** shortcut.

The shortcut sends the note to TRMNL. Editing the original note does not update the display until you share it again.

Try this synthetic example first:

```text
Shopping list
- Apples
- Oat milk
- Fresh bread
- Coffee
```

If the shortcut is missing from the share sheet, check that it is installed and [Show in Share Sheet](https://support.apple.com/en-gb/guide/shortcuts/apd163eb9f95/ios) is enabled. If the display does not update, check the UUID, first-run permission prompts, the plugin preview and your device's refresh. Do not send the webhook URL when asking for help.

In the Apple Note plugin settings, use **Text size** to choose:

- **Classic:** the original left-aligned layout and size steps.
- **Maximise** (default): extra-large, centered short notes; longer notes use
  smaller, left-aligned text. TRMNL OG and TRMNL X use separate size scales.

Changing the mode does not require changing the Shortcut or webhook URL.

All four TRMNL layouts are supported: Full, Half Horizontal, Half Vertical, and Quadrant.

### Oversized notes

The Node Serverless transform keeps only the note text (up to 500 characters,
followed by an ellipsis if shortened) and its send date. The quadrant shows a
shorter excerpt to fit its smaller layout. Attachments and unrelated
fields are not stored for display. The original payload still reaches TRMNL;
use a short, text-only note if you don't want to send the full contents.

For an existing instance connected with [GitHub Sync](https://help.trmnl.com/en/articles/15977899-github-sync),
import the latest changes into that same instance and verify **Edit Markup →
Serverless** shows the Node script. Keep the existing Shortcut and webhook URL.
Resend the note to apply the new transform. The
[TRMNL webhook request limit with Serverless](https://help.trmnl.com/en/articles/17434705-plugin-strategies)
still applies.

## Publishing a safe catalogue preview (recipe owner only)

TRMNL can display a recipe master's generated screen publicly. Keep all real notes and webhook credentials private. The [demo payload](examples/recipe-demo.json) contains only synthetic shopping-list text and a sample date; it uses the same webhook keys as the existing Shortcut.

1. Test the markup in a private copy/locally first, then sync approved changes from GitHub to the existing recipe master (ID 191420). Do not create a new published recipe.
2. Send only the demo note above through the existing Shortcut configured for the recipe master's private UUID, or use the demo JSON with the master's private webhook URL according to [TRMNL's webhook strategy](https://help.trmnl.com/en/articles/17434705-plugin-strategies). Never place that URL or UUID in GitHub, screenshots or logs.
3. Confirm the resulting full-screen preview shows the sample shopping list and no private content. In the recipe settings, select the control to set the featured preview to the current screen. Verify the [public listing](https://trmnl.com/recipes/apple-note-191420) afterward. If the master is on a playlist, keep its data synthetic or remove it from the playlist to avoid unintended preview refreshes.

The local preview config and CI render the same example. Updating this repository alone does not change the live catalogue preview. See [TRMNL's demo data guide](https://help.trmnl.com/en/articles/12772238-demo-data-for-publishing-plugins).

## Development

The repository includes a `trmnlp` preview configuration and CI rendering for empty, tiny, short, multiline catalogue, medium, and long notes in both modes on TRMNL OG and TRMNL X.

```sh
node --test test/transform.test.cjs
trmnlp lint
trmnlp serve
```

## License

This project is published under the [TRMNL Community Plugin License](LICENSE).
