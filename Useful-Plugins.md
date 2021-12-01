# Useful Plugins

If you have written a useful plugin for Highlight.js, please feel free to add it to the list below.  If you're thinking about it, please have a look at our [plugin API](https://highlightjs.readthedocs.io/en/latest/plugin-api.html).  We're also happy to answer questions on [our Discord](https://discord.gg/M24EbU7ja9) if you need help.

### Plugins

- [LineifyPlugin](https://github.com/hallvard/highlightjs-lineify): Restructures the output of Highlight.js to elements corresponding to lines,  to simplify line-oriented code listings. Highlighting lines and adding line numbers can be achieved by setting attributes on the parent (code) element.
- [Line Number Plugin](https://github.com/taufik-nurrohman/highlight.ln.js): Add line number feature to Highlight.js.
- [Language Autoloader Plugin](https://github.com/taufik-nurrohman/highlight.jit.js): JIT (Just in Time) plugin for Highlight.js to load language files automatically via CDN, efficiently.
- [lineToDiv](https://github.com/deleterium/highlightjs-lineToDiv): Simple plugin that transforms each line in a div element. User can configure class name and/or sequential id's for lines. With this set, it is possible to add line numbers with `::before` css property, manage eventListeners for clicks in each line, or dynamically change attributes for a specific line.
- Add your plugin here... 😀

### Legacy Plugins

Some functionality has been removed from the core library with the newest releases but can be added back via plugins.  There are often better ways than using plugins though, see the [version 11 upgrade notes](https://github.com/highlightjs/highlight.js/blob/main/VERSION_11_UPGRADE.md).

- Former `useBR` functionality [#2259](https://github.com/highlightjs/highlight.js/issues/2559) (not maintained)
- Former `tabReplace` functionality [#2874](https://github.com/highlightjs/highlight.js/issues/2874) (not maintained)
- Former HTML merging functionality [#2889](https://github.com/highlightjs/highlight.js/issues/2889) (not maintained, currently broken)

