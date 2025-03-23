## Status

The official Discord plugin by Elgato is fully functional with OpenDeck on Linux under Wine, as of 2025-03-23.

## Notes

One minor patch to the plugin files is required. The plugin executable must be renamed to `Discord.exe` and the `CodePathWin` updated to reflect this in the `manifest.json`. This is because the plugin doesn't fire up until it detects a process named `Discord.exe` running. This patch is *already applied* in the Elgato App Store Archive version available from within OpenDeck, and was discovered by [@OmegaRogue](https://github.com/OmegaRogue).

## Plugin details

- Source code URL: source not available
- Elgato Marketplace plugin page: https://marketplace.elgato.com/product/discord-e3559f36-d31d-4529-ab1f-739955e2ac7a