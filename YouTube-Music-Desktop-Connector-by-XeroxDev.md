## Status

Version 2.3.0 of the YouTube Music Desktop Connector plugin by XeroxDev is fully functional with OpenDeck using browser technologies as of 2026-02-06.

## Notes

It was necessary to submit a fix upstream, both to the plugin (https://github.com/XeroxDev/YTMD-StreamDeck/pull/162) and a library for making plugins by the plugin's developer (https://github.com/XeroxDev/Stream-Deck-TS-SDK/pull/24), in order to make it functional with OpenDeck. The fix was to set image crossOrigin to `anonymous` to avoid CORS restrictions.

## Plugin details

- Source code URL: https://github.com/XeroxDev/YTMD-StreamDeck
- OpenAction Marketplace plugin page: https://marketplace.rivul.us/plugin/fun.shiro.ytmd
- Elgato Marketplace plugin page: https://marketplace.elgato.com/product/youtube-music-desktop-connector-4dc3acfb-f1ae-496d-8c17-26975316af2d