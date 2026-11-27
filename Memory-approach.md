# Memory approach

Chromium runs each site in its own process, so a loaded page cannot be made much smaller. The savings come from what surrounds the pages and from how tabs are managed.

| Lever | Effect |
|---|---|
| Sleeping tabs on a timer | Background tabs are unloaded after a set idle time (proposed default 15 minutes) instead of only under memory pressure. Pinned tabs and tabs playing audio are exempt |
| Auto-archive | Unpinned tabs are closed after a set time (proposed default 24 hours) and kept in a searchable archive |
| Native interface | The sidebar and command bar are part of the browser's own interface, not web pages, so they add no extra processes |
| Built-in blocking | Pages load fewer scripts, so each tab is lighter |
| Fewer background services | Unused Chromium services are removed |

Site isolation is not weakened to save memory.

## How it is measured

A fixed set of 20 sites, measured after 5 minutes idle, counting the memory of all browser processes, compared with Chrome on the same machine. The target number is set at the end of Phase 0. See [issue 4](https://github.com/EltyCodeSpace/BrowserLT/issues/4).
