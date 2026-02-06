## Status

Version 1.2.1 of the Stocks plugin by exension is **non-functional** with OpenDeck under Wine, as of 2026-02-06. It is recommended to use the [Tickertap](https://github.com/nekename/OpenDeck/wiki/Tickertap-by-Matextrem) plugin as a replacement.

## Notes

The plugin attempts to write its log file using an absolute path that references the data directory of Elgato Stream Deck software, and fails to progress to registration, printing `OpenFile Log: open C:\users\username\AppData\Roaming\Elgato\StreamDeck\Plugins\com.exension.stocks.sdPlugin\stocks.log: Path not found.` to stdout. 

## Plugin details

- Source code URL: https://github.com/shayne/stock-ticker-stream-deck-plugin
- OpenAction Marketplace plugin page: https://marketplace.rivul.us/plugin/com.exension.stocks
- Elgato Marketplace plugin page: https://marketplace.elgato.com/product/stocks-48907651-231b-4981-917e-db58885a64f8